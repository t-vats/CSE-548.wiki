# CSE 506 — Midterm Study Guide
## Process Scheduling, System Calls, Multicore & Scalability
**Professor Dongyoon Lee — Stony Brook University — MS in CS**

> **How to use this guide:** This merges all 5 slide decks into one continuous document. Every keyword from the slides is **bolded and elaborated**. Each major section ends with **Extra Exam Questions + Answers**. Optimized for dense reading — fewer pages, more content.

---

# PART 1: SYSTEM CALLS (lec05)

## 1.1 Isolation & Hardware Protection

**Isolation** = keeping user applications separated from the kernel so a buggy/malicious app cannot crash or compromise the OS.

**Protection Rings (x86):** Hardware privilege levels.
- **Ring 0** = Kernel / hypervisor (full privilege)
- **Ring 1 & 2** = OS services (rarely used)
- **Ring 3** = Applications (least privilege)
- Only Ring 0 and Ring 3 are typically used.

**CPL (Current Privilege Level):** 2 bits in the **CS (Code Selector) register** that indicate the privilege level of the currently running code.
- CPL = 0 → privileged/kernel mode
- CPL = 3 → user mode

**What Ring 0 protects (registers only accessible at CPL=0):**
- **FLAGS register** — IF (interrupt flag), IOPL (I/O privilege level)
- **Control registers** — CR0 (enable/disable CPU features), CR2 (page fault address), CR3 (page directory address)
- **I/O registers**

**How to switch Ring 3 → Ring 0:** Controlled transfer via **system call** using `int`, `sysenter`, or `syscall` instructions. These set CPL to 0 and switch to KERNEL_CS/KERNEL_DS segments. Returning sets CPL back to 3 and switches to USER_CS/USER_DS.

## 1.2 System Calls

**System Call** = the one and only way for a user-space application to enter the kernel to request OS services or privileged operations (e.g., accessing hardware).
- Acts as a layer between hardware and user processes
- Provides an abstract hardware interface for user space
- Ensures system security and stability

**Examples of syscalls:**
| Category | Syscalls |
|----------|----------|
| Process mgmt/scheduling | `fork`, `exit`, `execve`, `nice`, `{get,set}priority`, `{get,set}pid` |
| Memory management | `brk`, `mmap` |
| File system | `open`, `read`, `write`, `lseek`, `stat` |
| IPC | `pipe`, `shmget` |
| Time | `{get,set}timeofday` |
| Others | `{get,set}uid`, `connect` |

**Syscall Table:** `linux/arch/x86/entry/syscalls/syscall_64.tbl`
- Format: `<number> <abi> <name> <entry point>`
- **Syscall ID** = unique integer, sequentially assigned (e.g., 0=read, 1=write, 2=open, 332=statx)
- **ABI** = "common", "64", or "x32"

**sys_call_table:** The `.tbl` file is translated at kernel build time (via `syscalltbl.sh`) into an **array of function pointers**:
```c
asmlinkage const sys_call_ptr_t sys_call_table[_NR_syscall_max+1] = {
    [0 ... _NR_syscall_max] = &sys_ni_syscall,
    [0] = sys_read, [1] = sys_write, [2] = sys_open, ...
};
```

**Syscall implementation (e.g., write):**
```c
SYSCALL_DEFINE3(write, unsigned int, fd, const char __user *, buf, size_t, count) {
    return ksys_write(fd, buf, count);
}
```
- `SYSCALL_DEFINEn` = macro defining a syscall with n parameters.
- `__user` = annotation marking a user-space address.

## 1.3 Invoking a Syscall

**Syscalls are rarely invoked directly** — most are wrapped by **Libc / POSIX API** (e.g., `fopen()` → `open()`, `read()` → `read()`).

**x86 instructions to invoke a syscall:**
| Instruction | Architecture | Notes |
|-------------|--------------|-------|
| `int $0x80` | x86-32 | Old, software interrupt 128 |
| `sysenter` | x86-32 | Fast system call |
| `syscall` | x86-64 | Fast system call (modern) |

**Passing syscall ID and parameters (x86-64):**
- Syscall ID → `%rax`
- Args → `rdi, rsi, rdx, r10, r8, r9`

**Assembly example (write "Hello, world!"):**
```asm
mov $1, %rax      # syscall id: write
mov $1, %rdi      # 1st arg: fd (stdout)
mov $msg, %rsi    # 2nd arg: msg
mov $len, %rdx    # 3rd arg: length
syscall           # user → kernel
mov $60, %rax     # syscall id: exit
xor %rdi, %rdi    # 1st arg: 0
syscall
```

**Handling the syscall interrupt:**
- **entry_SYSCALL_64** — the kernel syscall interrupt handler (in `entry_64.S`), registered at CPU init.
- Registered at the **IA32_LSTAR MSR** register, set at boot by `syscall_init()`.
- It calls `do_syscall_64`, which does: `regs->ax = sys_call_table[nr](regs);`

**Returning kernel → user:**
| Instruction | Architecture |
|-------------|--------------|
| `iret` | x86-32 (old interrupt return) |
| `sysexit` | x86-32 (fast return) |
| `sysret` | x86-64 (fast return) |

## 1.4 User vs. Kernel Memory Safety

**Memory model:**
- **User space cannot access kernel memory** (forbidden)
- **Kernel must never blindly follow a pointer into user space** (dangerous — can crash kernel)

**Safe access functions:**
- `copy_from_user(void *to, const void __user *from, unsigned long n)` — copy user → kernel
- `copy_to_user(void __user *to, const void *from, unsigned long n)` — copy kernel → user

These validate the user address; if invalid → return `-EFAULT`. If the page is swapped out, the kernel may sleep during swap-in.

**Example: sys_gettimeofday:**
```c
SYSCALL_DEFINE2(gettimeofday, struct timeval __user *, tv, struct timezone __user *, tz) {
    if (likely(tv != NULL)) {
        struct timespec64 ts;
        ktime_get_real_ts64(&ts);
        if (put_user(ts.tv_sec, &tv->tv_sec) || ...) return -EFAULT;
    }
    if (unlikely(tz != NULL)) {
        if (copy_to_user(tz, &sys_tz, sizeof(sys_tz))) return -EFAULT;
    }
    return 0;
}
```
- `likely()` / `unlikely()` = branch hints for the compiler.
- `put_user()` = write a single value to user space.

## 1.5 Improving Syscall Performance

**Hardware approach:** Add a new fast syscall instruction (`int 0x80` → `syscall`).

**Software approaches:**
1. **vDSO (virtual dynamically linked shared object)** — kernel mechanism exporting kernel routines to user space. No context-switch overhead. Example: `gettimeofday()` — kernel maps the page containing current time read-only into user space.
2. **FlexSC (Exception-less System Call, OSDI 2010)** — batches syscalls to reduce overhead.

### 📝 Extra Questions — System Calls

**Q1. What exactly is a "ring" and why does x86 have 4 but use only 2?**
**A:** Protection rings are hardware-enforced privilege levels. Rings 0–3 exist, but modern OSes only need Ring 0 (kernel) and Ring 3 (user). Rings 1–2 were intended for OS services/drivers but are unused because the kernel/driver split is handled in software, not hardware.

**Q2. Why is `syscall` faster than `int 0x80`?**
**A:** `int 0x80` goes through the full interrupt descriptor table (IDT) lookup and does more privilege/stack work. `syscall` uses MSR registers (IA32_LSTAR) to jump directly to the handler, avoiding IDT overhead and enabling faster register/stack setup.

**Q3. What happens if the kernel dereferences a bad user pointer directly (without copy_from_user)?**
**A:** The kernel could crash (kernel panic) or access arbitrary memory, since it runs at Ring 0 with no page-fault protection for user addresses. `copy_from_user` validates the address and returns `-EFAULT` safely.

**Q4. Why are syscalls "the only way" for user space to enter the kernel?**
**A:** They are the single controlled transfer point that switches CPL 3→0. Interrupts and exceptions also enter kernel mode, but for a *user application requesting OS service*, the syscall is the only intentional, sanctioned path.

**Q5. What is the role of the syscall ID in %rax?**
**A:** It indexes into `sys_call_table[]` to select which kernel function handles the request. Without it, the kernel wouldn't know which service to perform.

**Q6. How does vDSO avoid a syscall entirely?**
**A:** The kernel maps a small read-only page into user space containing code + data (e.g., current time). The user-space call reads this page directly, so no CPL switch/context switch is needed.

---

# PART 2: MULTICORE PROCESSORS (lec04 intro)

## 2.1 Moore's Law & The Shift to Multicore

**Moore's Law** = the observation that transistor count per chip doubles ~every 2 years. It's been sustained, but **single-thread performance stopped scaling** around 2005.

**Three Walls that ended single-core scaling:**
1. **Power Wall** — Dynamic power: **Power = C × V² × freq**. As frequency and voltage rise, power/heat explodes. Power density approached nuclear-reactor levels (see Borkar graph). Cannot keep raising frequency.
2. **Memory Wall** — Processor performance grew much faster than DRAM latency/bandwidth. The **processor–memory performance gap** means cores stall waiting for memory.
3. **ILP Wall** — Instruction-Level Parallelism (ILP) = executing multiple instructions per cycle (CPI < 1). Achieved via branch prediction, deep pipelines, superscalar, out-of-order (OOO). Hard to extract more ILP.

**The new normal: multi-core.** Since ~2007, doubled transistors go into *more cores* instead of faster single cores.

**Examples:**
- **Intel Pentium D (2005):** 230M transistors @ 90nm, 2 cores @ 3.8 GHz, 31-stage pipeline, 3-wide superscalar, 2MB L2, 130W.
- **Intel Core i7 (4th gen, 2013):** 1.5B transistors @ 22nm, 4 cores @ 3.5 GHz, 14-stage pipeline, 4-wide superscalar, 8MB L3, 84W.

**Key architecture terms:**
- **Superscalar** = issuing multiple instructions per cycle.
- **Pipeline depth** = number of stages; deeper = higher latency but more throughput.
- **OOO (Out-of-Order)** = executing instructions as operands become ready, not program order.
- **CPI (Cycles Per Instruction)** = average cycles per instruction; <1 means >1 IPC.

### 📝 Extra Questions — Multicore Basics

**Q1. Why can't we just keep increasing clock frequency?**
**A:** Power = C·V²·freq. Increasing frequency requires increasing voltage, and power/heat grows quadratically with voltage. The chip would overheat (power wall), so frequency scaling stopped ~2005.

**Q2. What is the memory wall and how does multicore make it worse?**
**A:** CPU speed grew faster than memory speed, so cores wait on DRAM. With many cores sharing memory bandwidth, contention increases, making the gap worse.

**Q3. Define ILP and give 2 techniques to exploit it.**
**A:** ILP = parallelism among instructions in a single stream. Techniques: superscalar execution (issue >1 instruction/cycle) and out-of-order execution (execute ready instructions first).

**Q4. Why did Moore's Law "continue" but via cores?**
**A:** Transistors still doubled, but using them for a single faster core hit the three walls. So architects replicated cores on the same die → multicore.

---

# PART 3: PROCESS SCHEDULING (lec06-scheduler)

## 3.1 Multitasking & the Scheduler

**Multitasking** = simultaneously interleaving execution of >1 process.
- **Single core:** scheduler gives the *illusion* of concurrent processes.
- **Multi-core:** scheduler enables *true parallelism*.

**Processor Scheduler** = decides which process runs next, when, and for how long. Goals:
- Best use of CPU (don't waste cycles on waiting processes)
- Give higher priority to higher-priority processes
- Do not starve low-priority processes

**Types of multitasking OS:**
| Type | Behavior | Examples |
|------|----------|----------|
| **Cooperative** | Process runs until it *voluntarily* yields; OS cannot enforce fairness | Old Windows 3.1, Go runtime |
| **Preemptive** | OS can interrupt a process after its timeslice expires (based on priority) | Almost all modern OSes |

**How can a preemptive scheduler take control of an infinite loop?**
→ It uses a **hardware timer interrupt** to regain control periodically, regardless of what the process does.

## 3.2 Scheduling Policy Components

**Scheduling policy** = a set of rules determining what runs when.

**1. I/O-bound vs. CPU-bound:**
- **I/O-bound** — spends most time waiting for I/O (disk, network, keyboard, mouse); runs for short durations; **response time is important**.
- **CPU-bound** — heavy CPU use (MATLAB, scientific computation); **caches stay hot** when run for long.

**2. Process priority:**
- Rank processes by worth/need for CPU.
- Higher priority runs before lower priority.

**3. Timeslice:**
- How much time a process executes before being preempted.
- Too long → bad interactive performance. Too short → high context-switch overhead.

## 3.3 Linux CFS (Completely Fair Scheduler)

**CFS** = Linux's default scheduler for normal tasks. **Does NOT differentiate I/O vs. CPU-bound tasks.**

**Two priority ranges in Linux:**
| Range | Values | Meaning |
|-------|--------|---------|
| **Nice value** | -20 to +19 (default 0) | Higher nice = LOWER priority |
| **Real-time priority** | 0 to 99 | Higher = higher priority |

- Real-time processes always execute before standard (nice) processes.
- View with: `ps ax -eo pid,ni,rtprio,cmd`

**CFS fairness principle:** At each moment, each process of the same priority has received an *exact same amount* of CPU time. If n tasks could run in parallel, give each 1/n of CPU. CFS runs a process for some time, then swaps it for the runnable process that has run the *least*.

**Dynamic timeslice:**
- **No default timeslice** — CFS calculates it based on the number of runnable processes.
- `timeslice = weight of task / total weight of runnable tasks`
- **Targeted Latency (TL):** period during which all runnable processes should be scheduled at least once (e.g., 20ms).
- **Minimum Granularity:** floor at 1 ms (default).

**CFS examples:**
- Same priority (A=B=C=D nice): each gets 1/n of TL. E.g., TL=20ms, 2 tasks → 10ms each; 4 tasks → 5ms each.
- Different priorities: A nice=0 (weight higher) gets 15ms, B nice=5 gets 5ms.
- A nice=10, B nice=15: A gets 15ms, B gets 5ms.

**CFS in practice (text editor vs. video encoder):**
- Text editor = I/O-bound, latency-sensitive.
- Video encoder = CPU-bound, background.
- CFS gives each ~50% of CPU.
- When the text editor wakes up, CFS sees it has used *less* CPU than the encoder, so the editor **preempts** the encoder.
- Result: good interactive performance + good background performance.

**CFS implementation:**
- Maintains an **rbtree (red-black tree)** of tasks indexed by **vruntime** (virtual runtime) — this is the **runqueue**.
- Always picks the task with the **smallest vruntime** = the **left-most node**.
- `struct sched_entity` contains `vruntime` and `struct rb_node run_node`.

**Linux Scheduling Classes:**
- **Real-time tasks**, **normal tasks (CFS)**, **idle tasks**
- Two soft real-time classes: **SCHED_FIFO**, **SCHED_RR**, **SCHED_DEADLINE** (best effort, no guarantee).
- Each class maintains its own runqueue; CFS deals with normal tasks only.
- Real-time task of any class always runs before non-realtime (CFS, SCHED_OTHER).
- Call chain: `schedule() → pick_next_task() → for_each_class()`

**Scheduling system calls:**
- `sched_getscheduler`, `sched_setscheduler`
- `nice`
- `sched_getparam`, `sched_setparam`
- `sched_get_priority_max`, `sched_get_priority_min`
- `sched_getaffinity`, `sched_setaffinity`
- `sched_yield`

**Code example highlights:**
- `sched_getscheduler(pid)` returns SCHED_OTHER for a normal process.
- `nice(1)` adjusts nice value.
- `sched_setscheduler(pid, SCHED_FIFO, &sp)` with `sp.sched_priority = 99` switches to real-time FIFO.
- `sched_setaffinity(pid, cpu_set_size, &cs)` pins process to CPUs 0 and 1.
- `sched_yield()` yields the CPU.

## 3.4 FreeBSD ULE

**ULE scheduling classes:** real-time, timeshare (normal) → interactive tasks + batch tasks, idle.

**ULE runqueues:**
- **Real-time queue** — real-time tasks
- **Timeshare interactive queue** — priority-based queue
- **Batch queue** — calendar queue
- **Idle queue** — idle tasks

**Priority-based queues** (real-time + interactive): array `qs[]` indexed by priority (95 high → 171 low). Same-priority threads linked in a list.

**Calendar-based queues** (batch tasks): circular queue with two pointers — **runq** and **insq**.
- `NQUEUE = number of batch priorities + 1`
- Run at `runq` until empty, then increment.
- Insert at: `(insq + priority - MINBATPRi) % NQUEUE`
- Increment `insq` every 10 ms, or with `runq` when `runq == insq`.

**ULE run selection order:**
1. If any real-time or interactive threads → select from first thread in highest-priority nonempty queue.
2. If any batch-queue threads → run calendar queue starting from current `runq` entry.
3. If any idle-queue threads → select from first thread in highest-priority nonempty queue.

**ULE scheduler goals:**
- Identify and give low latency to interactive threads
- Differentiate time waiting for CPU vs. waiting for user input
- Only migrate threads when necessary (processor affinity)
- Understand CPU hierarchy (preference order for running)
- Constant scheduling time independent of number of threads

**Interactive vs. Batch variables:**
| Variable | Meaning |
|----------|---------|
| `p_nice` | -20 to +20 (0 normal) |
| `td_runtime` | recent CPU utilization |
| `td_slptick` | recent voluntary sleep time |
| `td_priority` | current priority |
| `td_user_pri` | priority when running user level |

- `td_runtime` accumulates running ticks; `td_slptick` accumulates sleeping ticks.
- **Decay** when their sum exceeds 5 seconds: `td_runtime = (td_runtime/5)*4`, same for `td_slptick`.
- Recompute priority on wakeup or tick.
- **Interactive if `td_slptick` exceeds `td_runtime`.**

## 3.5 ULE vs. CFS (Bouron et al., ATC 2018)

**Paper:** "The Battle of the Schedulers: FreeBSD ULE vs. Linux CFS"
- Extracted 2,950 lines of ULE from FreeBSD 11.1
- Replaced 17,900 lines of CFS in Linux 4.9
- **Transplanting** approach: put ULE into Linux alongside CFS so everything else is identical → no bias.

**Common characteristics:** per-CPU run queues, at context switch select only from local run queue, at wakeup select CPU, periodically or when local queue empty perform load balancing.

**4 Key Design Differences:**

**Difference #1 — Dealing with interactive tasks:**
- **CFS:** fair, no distinction. Tasks ordered by runtime; pick top of runqueue. No starvation.
- **ULE:** keeps interactive and batch in *separate* runqueues. Interactive has **absolute priority** over batch.
- **Experiment:** 80 interactive threads + 1 batch thread on a single core.
  - CFS: both get ~50% CPU — no starvation.
  - ULE: interactive gets full core; **batch starves**.
- **"Auto-starvation"** in ULE can occur between threads of a single application — can be good (avoids CPU over-subscription) or bad.

**Difference #2 — Preemption:**
- **CFS:** full preemption enabled by default (waking task can preempt).
- **ULE:** no full preemption by default; only kernel threads can preempt.
- **Experiment:** Apache (communication-intensive) on single core.
  - CFS: request injector gets preempted by workers at every request → further requests delayed → performance drops.
  - ULE: injector not preempted → better throughput.
- **Table:** CFS: 257s total, 3891 req/s. ULE: 185s total, 5405 req/s.

**Difference #3 — Load balancing:**
| CFS | ULE |
|-----|-----|
| Complex metric w/ heuristics | Load = number of tasks |
| Hierarchical (NUMA) | Non-hierarchical (SMP) |
| Every 4 ms | Every 0.5–1.5s (random) |
| Migrates multiple tasks at once | Migrates at most one task |
- **Experiment:** 512 identical C-ray threads pinned to core 0, then unpinned; measure time to reach stable state.
  - ULE: **perfect balancing** but **slow** (4 minutes — migrates one at a time).
  - CFS: fast (400 migrations in <0.2s) but **NUMA heuristics can leave it stuck imbalanced**.

**Difference #4 — Thread placement:**
- **CFS:** heuristic restricts list of suitable cores, then takes the less loaded one.
- **ULE:** chooses among *all* cores the one with minimum number of tasks.
- **Impact:** ULE's load is always uniform (relieves load balancer). CFS's heuristic subset can worsen balancing at high spawn rates.

**Conclusion:** Scheduling is hard, even harder on multicore. No scheduler performs better on all workloads.

## 3.6 Linux EEVDF (Earliest Eligible Virtual Deadline First)

**Motivation:** CFS doesn't let processes express **latency requirements**. Nice values give more CPU time, but that's not the same. Real-time classes are privileged and can harm the rest of the system.

**EEVDF:**
- Presented in 1995 by Ion Stoica & Hussein Abdel-Wahab
- Proposed by **Peter Zijlstra** in 2023
- **Merged in Linux 6.6 (2024)**
- Like CFS, divides CPU fairly; nice value adjusts the fair share.

**Lag (for fairness):**
- **Lag** = difference between the CPU time a process *should have gotten* and *actually got*.
- Example: 1 second, 5 processes → each should get 200ms. Some get too much, some too little.
- **Positive lag** = hasn't received fair share → should be scheduled sooner.
- **Negative lag** = got too much → not eligible.

**Lag example:**
- Initially A=B=C: Lag = 0,0,0
- After scheduling A for 30ms: Lag_A=-20, Lag_B=10, Lag_C=10 → A not eligible
- After scheduling B for 30ms: Lag_A=-10, Lag_B=-10, Lag_C=20 → A,B not eligible
- After scheduling C for 30ms: Lag_A=0, Lag_B=0, Lag_C=0

**Eligible Process & Eligible Time:**
- A process is **eligible** iff its lag ≥ 0.
- Negative lag → not eligible; there is a future **eligible time** when its entitlement catches up.

**Virtual Deadline (for latency):**
- The earliest time by which a process should have received its due CPU time.
- **Virtual Deadline = time slice + eligible time**
- Example: 10ms slice + 20ms eligible time → virtual deadline 30ms in future.
- **EEVDF runs the process with the earliest virtual deadline first.**
- Scheduling choice driven by: **fairness (lag → eligible time)** and **amount of time currently due**.

**Addressing the Latency Problem:**
- New **latency-nice** priority value (besides nice).
- Lower latency-nice = tighter latency = **shorter time slice**.
- Indifferent to latency = longer slices.
- Same nice value → same total CPU, but low-latency process gets it in **more, shorter slices**.

**EEVDF summary:**
- Runs process with earliest virtual deadline first.
- Shorter slices → closer virtual deadlines → executed first.
- Latency-sensitive processes (small CPU need) respond quickly.
- Non-latency processes get longer slices → better throughput.
- **No tricky scheduler heuristics needed.**

### 📝 Extra Questions — Scheduling

**Q1. Difference between cooperative and preemptive multitasking?**
**A:** Cooperative: process yields voluntarily; OS cannot enforce fairness (Windows 3.1, Go runtime). Preemptive: OS interrupts after timeslice via timer interrupt (all modern OSes).

**Q2. Why is defining a fixed timeslice tricky?**
**A:** Too long → poor interactive response. Too short → high context-switch overhead. CFS solves this by computing timeslice dynamically from the number of runnable tasks and weights.

**Q3. In CFS, what is vruntime and why an rbtree?**
**A:** vruntime = virtual runtime (weighted CPU time consumed). The rbtree keeps tasks ordered by vruntime so the minimum (left-most node) is found in O(log n). CFS always picks the smallest vruntime for fairness.

**Q4. How does CFS handle an I/O-bound text editor vs. CPU-bound encoder?**
**A:** CFS tracks actual CPU used. The editor sleeps often, so its vruntime stays low. When it wakes, it has the lowest vruntime → it preempts the encoder. This gives good interactivity without explicit I/O/CPU classification.

**Q5. What is ULE's "auto-starvation" and is it always bad?**
**A:** Interactive threads in ULE have absolute priority, so they can starve batch threads — even within the same application. It can be *good* because it avoids CPU over-subscription, but *bad* because batch work never progresses.

**Q6. Why did ULE achieve "perfect balancing" but slowly?**
**A:** ULE's load metric is just task count and it migrates at most one task per balancing event, so it eventually reaches a perfectly uniform state — but takes minutes. CFS migrates many at once (fast) but its NUMA heuristics can leave it stuck.

**Q7. Explain EEVDF's lag with an example.**
**A:** With 3 tasks and a 30ms slice each: after A runs, A's lag = -20 (over-served), B,C = +10 (under-served). B and C remain eligible; A must wait until its lag catches up to 0.

**Q8. How does EEVDF solve CFS's latency problem without real-time classes?**
**A:** By adding a **latency-nice** value. Lower latency-nice → shorter time slice → earlier virtual deadline → scheduled sooner. Total CPU share stays fair (same nice), but latency-sensitive tasks get it in smaller, more frequent chunks. No privileged real-time class needed.

**Q9. What is the difference between eligible time and virtual deadline?**
**A:** Eligible time = when a process's lag becomes ≥0 (it may run). Virtual deadline = eligible time + time slice (when it *should* have received its due CPU). EEVDF picks the earliest virtual deadline among eligible processes.

**Q10. Compare CFS and EEVDF in one line each.**
**A:** CFS = pick smallest vruntime (pure fairness). EEVDF = pick earliest virtual deadline among eligible (fairness + latency awareness).

---

# PART 4: MULTICORE OS & SCALABILITY (lec04)

## 4.1 The Multikernel (Baumann et al., SOSP 2009)

**Problem:** How to structure an OS for future multicore systems? Scalability + heterogeneity/hardware diversity.

**System diversity examples:** Sun Niagara T2, AMD Opteron (Istanbul), Intel Nehalem (Beckton) — different cache/interconnect topologies. **The interconnect matters.**

**Core diversity:** programmable NICs, GPUs, FPGAs (in CPU sockets); on-die: performance asymmetry, SIMD/SSE streaming instructions, virtualization support.

**Traditional OS structure:** shared-memory kernel on every core, data structures protected by locks, everything else is a device.

**Multikernel proposal:** structure the OS as a **distributed system**.

**3 Design Principles:**
1. **Make inter-core communication explicit** — all communication via **messages** (no shared state).
2. **Make OS structure hardware-neutral** — only hardware-specific parts are message transports and CPU/device drivers. Late-bind protocol/transport implementations.
3. **View state as replicated** — potentially shared state accessed as local replicas (scheduler queues, PCBs). Supports non-shared-memory domains, hotplug, power management.

**Message passing vs. shared memory experiment (4×4-core AMD):**
- **Shared memory (SHM):** each core updates same memory locations, no locking. Cache-coherence migrates modified lines; processor stalls. Latency grows with cores and data size.
- **Message passing (MSG):** single server core updates memory; clients send RPCs. Operation+result in one cache line. Latency grows more slowly.
- **Result:** messaging is faster for ≥4 cores and ≥4 cache lines.
- **Tradeoff:** shared memory better for few cores / small data; messaging better at scale.

**Replication vs. sharing:**
- Traditional OSes: shared state → fine-grained locking → clustered objects → distributed state/replica maintenance.
- Multikernel: reverse direction. Sharing is a *local optimization* for closely-coupled cores, decided at runtime. Basic model remains split-phase.

**Barrelfish:**
- From-scratch multikernel implementation, x86-64 multiprocessors (ARM soon), open source (BSD).
- **CPU driver** — serially handles traps/exceptions (single-threaded, non-preemptive per core).
- **Monitor** — mediates local operations on global state.
- **URPC (User-Level RPC)** — inter-core message transport over cache-coherent shared memory.
- Non-original ideas used: minimize shared state (Tornado, K42, Corey), URPC, single-threaded non-preemptive kernel per core, capabilities (seL4), upcall dispatch, push policy into apps, EDF per-core scheduling, Devil for device registers.

**Case study: Unmap (TLB shootdown):**
- Send message to every core with a mapping, wait for acknowledgements.
- Linux/Windows: kernel sends IPIs, spins on shared ack count.
- Barrelfish: user request to local monitor, single-phase commit to remote cores.
- Communication protocols: Broadcast vs. Unicast vs. Multicast vs. NUMA-aware Multicast.

**System knowledge base:** stores hardware representation, does online reasoning (constraint logic programming, ECLIPSe port). Used to construct multicast routing trees.

**URPC implementation:**
- Channel = shared ring buffer; messages are cache-line sized.
- Sender writes next line; receiver polls on last word.
- Polling is cheap (line local until message arrives). IPIs cost ~800 cycles to send, ~1200 to receive on 4×4 AMD.
- IPIs used only for: low-latency ops even when tasks running, and waking power-saving cores (MONITOR/MWAIT).

**Other results:** no penalty for shared-memory (SPLASH, OpenMP), network throughput 951.7 Mbit/s (same as Linux), pipelined web server static 640 Mbit/s vs 316 Mbit/s for lighttpd/Linux.

## 4.2 Linux Scalability Analysis (Boyd-Wickizer et al., OSDI 2010)

**Scalability** = application does N times as much work on N cores as on 1 core.
- Limited by **Amdahl's Law** (serial fractions), locks, shared data structures, shared hardware (DRAM, NIC).

**Why look at the kernel?** Many apps spend time in kernel (Exim on uniprocessor: 70%). If kernel doesn't scale, apps won't.

**Method:**
- Off-the-shelf **48-core x86** machine, recent Linux.
- Run application on **in-memory file system** (avoid disk bottleneck).
- Find bottlenecks (oprofile), fix, re-run.
- Stop when a non-trivial app fix is needed or hardware bottleneck (DRAM).

**Machine:** 6 cores × 8 chips AMD (48 cores), 8 DRAM nodes, NUMA.

**7 apps studied:** memcached, PostgreSQL, Psearchy, Exim, Apache, gmake, Metis.

**Exim collapse:** Throughput scales to ~10,000 msg/s at 40 cores, then **collapses to 4,000 msg/s at 48 cores**; kernel time skyrockets.

**Bottleneck #1: Reading mount table (`lookup_mnt`)**
```c
struct vfsmount *lookup_mnt(struct path *path) {
    struct vfsmount *mnt;
    spin_lock(&vfsmount_lock);
    mnt = hash_get(mnts, path);
    spin_unlock(&vfsmount_lock);
    return mnt;
}
```
- Critical section is short, but **spin_lock/unlock cost more than the critical section** (500–4000 cycles).
- **Linux ticket spinlock:** `t = atomic_inc(&lock->next_ticket); while (t != lock->current_ticket);` + unlock increments current_ticket.
- Problem: all cores spin on the *same* cache line → **scalability collapse** (Anderson 90). Cache-line bouncing congests the interconnect.
- **Solutions:** scalable locks (MCS 91), message passing (Baumann 09), avoid locks in common case.
- **Fix used: per-core mount caches.** Common case hits per-core hash; only on miss take global lock. Invalidate per-core tables when mount table modified.
- **Result:** throughput scales to ~11,705 msg/s at 48 cores (no collapse).

**Bottleneck #2: Reference counting (`dput`)**
```c
void dput(struct dentry *dentry) {
    if (!atomic_dec_and_test(&dentry->ref)) return;
    dentry_free(dentry);
}
```
- A single atomic instruction limits scalability.
- **Reading the ref count is slow:** 120–4000 cycles depending on congestion; **delays memory operations from other cores** (hardware cache

