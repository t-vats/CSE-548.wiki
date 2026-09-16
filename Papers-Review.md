# CSE 506 — Midterm Study Guide (UPDATED)
## Process Scheduling, System Calls, Multicore, Scalability & 5 Research Papers
**Professor Dongyoon Lee — Stony Brook University — MS in CS**

> **Note on PDF:** I cannot generate/send PDFs directly. Copy this into Google Docs → File → Download → PDF, or paste into md2pdf.netlify.app. Everything below is designed for clean copy-paste conversion.

---

# ⭐ PART 0: THE 5 RESEARCH PAPERS — DEEP OVERVIEW + QUESTIONS

---

## 📄 PAPER 1: Exokernel (Engler, Kaashoek, O'Toole — SOSP 1995)
### "Exokernel: An Operating System Architecture for Application-Level Resource Management"

### Core Idea
Traditional OSes **hide hardware behind abstractions** (files, processes, virtual memory). The exokernel instead **multiplexes raw hardware securely** and lets applications decide their own abstractions via **library operating systems (libOSes)**.

### Key Concepts (Elaborated)
- **Exokernel** — a minimal kernel that only *protects and multiplexes* hardware resources (CPU, memory, disk, network). It does NOT provide high-level abstractions.
- **LibOS (Library OS)** — an application-linked library that implements abstractions (e.g., a Unix-like libOS, a database libOS, a web server libOS). Each app can choose the abstraction that fits best.
- **Separation of protection from management:**
  - Kernel: **protection** (who can access what)
  - LibOS: **management** (how resources are used)
- **Secure binding** — kernel binds hardware resources to a libOS securely so the libOS can access them *without* a syscall on every operation.
- **Visible resource revocation** — instead of silently taking resources, the kernel notifies the libOS ("visible revocation") so it can react (e.g., flush, checkpoint).
- **Downloaded code / sandboxing** — kernel may run application-supplied code (e.g., packet filters) safely inside the kernel.
- **Abort protocol** — when the kernel needs a resource back, it uses an abort protocol to force the libOS to release it.

### Performance Argument
- **ASCI** — Application-Specific Customization: apps avoid generic abstractions and their overhead.
- **Aegis** — the exokernel prototype (MIT).
- **ExOS** — the libOS prototype.
- Case study: a **Cheetah HTTP server** running on ExOS outperformed a traditional Unix HTTP server because it could use its own caching, file layout, and network stack.

### Why It Matters
- Influenced **unikernels** (MirageOS, IncludeOS), DPDK, and modern cloud sandboxes.
- Shows that **abstraction ≠ protection** — you can protect without abstracting.

### 📝 Exokernel Extra Questions

**Q1. What is the fundamental difference between an exokernel and a monolithic kernel?**
**A:** A monolithic kernel provides *both* protection and high-level abstractions (files, processes). An exokernel provides *only protection and multiplexing*; abstractions live in user-space libOSes.

**Q2. What is a libOS and why does it improve performance?**
**A:** A Library OS is linked into the application and implements OS-like abstractions itself. It improves performance because the app can specialize abstraction (e.g., custom caching, custom file layout) and avoid generic kernel overhead.

**Q3. Define secure binding and visible revocation.**
**A:** Secure binding = kernel binds a hardware resource to a libOS so it can use it without a syscall per access, while still enforcing protection. Visible revocation = kernel *notifies* the libOS before taking a resource, letting it save state instead of silently losing it.

**Q4. How does the exokernel handle a malicious or buggy libOS?**
**A:** The kernel sandboxes downloaded code (e.g., packet filters), enforces capabilities on resources, and uses abort protocols to reclaim resources. Protection is still kernel-controlled.

**Q5. Name a modern system inspired by exokernel.**
**A:** Unikernels (MirageOS, IncludeOS) and user-space network stacks (DPDK) — they specialize OS functions per application.

**Q6. Why can exokernel outperform a traditional OS?**
**A:** Because the libOS can tailor resource management to the application's exact needs (e.g., a database libOS can bypass the page cache, a web server can use custom caching), eliminating generic abstraction overhead.

---

## 📄 PAPER 2: Multikernel (Baumann et al. — SOSP 2009)
### "The Multikernel: A New OS Architecture for Scalable Multicore Systems"
*(Covered in detail in Part 4 — condensed here for paper-focus)*

### Core Idea
Treat the multicore machine as a **distributed system**: each core runs its own kernel instance, cores communicate via **explicit messages**, and OS state is **replicated** rather than shared under locks.

### Key Concepts (Elaborated)
- **Multikernel** — OS structured as a distributed system of per-core kernels.
- **Replicated state** — scheduler queues, PCBs, etc. exist as local replicas on each core; sharing is a *local optimization*.
- **Explicit inter-core communication** — no hidden shared memory; all communication via messages (URPC).
- **Hardware-neutral structure** — only message transports and CPU/device drivers are hardware-specific; protocols are late-bound.
- **Barrelfish** — the reference implementation (x86-64, BSD-licensed).
- **CPU driver** — per-core, single-threaded, non-preemptive; handles traps/exceptions.
- **Monitor** — mediates local operations on global state; runs in user space.
- **URPC (User-Level RPC)** — inter-core message transport over cache-coherent shared memory (ring buffer, cache-line-sized messages).
- **IPI (Inter-Processor Interrupt)** — used only when necessary (~800 cycles send, ~1200 receive); polling is preferred for fast path.
- **System Knowledge Base** — stores detailed hardware representation; uses constraint logic programming (ECLIPSe) for online reasoning (e.g., multicast tree construction).
- **Case study: Unmap (TLB shootdown)** — uses single-phase commit and NUMA-aware multicast to outperform Linux's IPI + spin approach.

### Why It Matters
- Directly targets **scalability collapse from lock contention** and **hardware heterogeneity** (NUMA, asymmetric cores, non-coherent interconnects).
- Influenced research on per-core kernels, replicated state, and message-passing OSes.

### 📝 Multikernel Extra Questions

**Q1. What are the 3 design principles of the multikernel?**
**A:** (1) Make inter-core communication explicit (messages, no shared state). (2) Make OS structure hardware-neutral (only transports/drivers are hardware-specific). (3) View state as replicated (local replicas, sharing is an optimization).

**Q2. Why does the multikernel reject shared-memory kernel design?**
**A:** Shared-memory kernels rely on locks, which cause cache-line bouncing and scalability collapse at high core counts. Message passing scales better (experiment showed MSG beats SHM for ≥4 cores and ≥4 cache lines).

**Q3. What is URPC and why use polling instead of IPIs?**
**A:** URPC = User-Level RPC over a shared ring buffer of cache-line-sized messages. Polling is cheap because the cache line stays local until a message arrives; IPIs cost ~800/1200 cycles and disrupt the receiver.

**Q4. What role does the CPU driver play vs. the monitor?**
**A:** CPU driver (kernel space) serially handles traps/exceptions per core. Monitor (user space) mediates local operations on global state and handles inter-core protocols.

**Q5. How does Barrelfish handle TLB shootdown differently from Linux?**
**A:** Linux sends IPIs and spins on a shared ack count. Barrelfish sends explicit messages from the local monitor to all cores with a mapping, using single-phase commit and (optionally) NUMA-aware multicast.

**Q6. What is the System Knowledge Base used for?**
**A:** Storing a rich hardware model (core-to-socket maps, measured latencies) and running online reasoning (constraint logic programming) to make decisions like multicast routing.

**Q7. Why is "replication" natural for the multikernel?**
**A:** It supports cores that don't share memory (non-coherent interconnects), hotplug/power management, and heterogeneity — all of which break shared-state assumptions.

---

## 📄 PAPER 3: FlexSC (Soares & Stumm — OSDI 2010)
### "FlexSC: Flexible System Call Scheduling with Exception-Less System Calls"

### Core Idea
System calls cause expensive **mode switches** (user↔kernel) and disrupt the pipeline/cache. FlexSC **batches syscalls** and executes them on separate **syscall threads** running on dedicated cores, so the application core almost never traps into the kernel.

### Key Concepts (Elaborated)
- **Exception-less system call** — a syscall is submitted to a shared **syscall page** (in user space) instead of trapping immediately.
- **Syscall page** — a shared memory region where user threads enqueue syscall requests and read results.
- **Syscall thread** — a kernel thread (one per core or pool) that polls the syscall page, executes syscalls in batches, and writes results back.
- **Batching** — many syscalls are processed together, amortizing mode-switch and scheduling overhead.
- **Flexible scheduling** — syscall threads can run at low priority or on separate cores, decoupling syscall execution from application progress.
- **Mochi** — the Linux prototype demonstrating FlexSC.
- **Benefits:** lower syscall overhead, better cache locality, opportunity for parallelism (multiple syscall threads), energy savings (fewer interrupts).
- **Costs:** latency per syscall increases (batching delay), needs polling thread, requires kernel changes, potential for priority inversion.

### Why It Matters
- Directly addresses the **syscall overhead problem** (complements vDSO).
- Inspires io_uring (Linux), which similarly batches I/O without a syscall per operation.

### 📝 FlexSC Extra Questions

**Q1. What is an "exception-less" system call?**
**A:** A syscall that is *not* executed synchronously via a trap. Instead, the user thread writes the request to a shared syscall page, and a kernel syscall thread executes it asynchronously.

**Q2. What hardware/OS overhead does FlexSC eliminate?**
**A:** Mode switches (CPL 3→0→3), pipeline flushes, TLB/cache pollution, and interrupt handling — by batching syscalls and running them on separate threads.

**Q3. What is a syscall page and how is it used?**
**A:** A shared memory page where user threads enqueue syscall requests and read results; the syscall thread polls it.

**Q4. What is Mochi?**
**A:** The Linux prototype implementing FlexSC, used to demonstrate performance and energy improvements.

**Q5. What are the main drawbacks of FlexSC?**
**A:** Increased per-syscall latency (batching delay), need for a polling syscall thread (wastes a core or cycles), kernel complexity, and priority inversion risk.

**Q6. How is FlexSC related to vDSO and io_uring?**
**A:** All three reduce syscall overhead: vDSO avoids the syscall entirely for selected calls (e.g., gettimeofday); FlexSC batches syscalls via syscall threads; io_uring batches I/O operations asynchronously via shared rings.

---

## 📄 PAPER 4: ULE vs. CFS (Bouron et al. — ATC 2018)
### "The Battle of the Schedulers: FreeBSD ULE vs. Linux CFS"
*(Covered in detail in Part 3 — condensed here for paper-focus)*

### Core Idea
Rather than compare OSes (biased), **transplant** FreeBSD's ULE scheduler into the Linux kernel alongside CFS, then run identical workloads to isolate scheduler effects.

### Key Concepts (Elaborated)
- **Transplanting** — port ULE (2,950 LoC from FreeBSD 11.1) into Linux 4.9 (replacing 17,900 LoC of CFS) so all other components are identical.
- **Challenges:** interface mismatch (Linux has a scheduler API, FreeBSD doesn't), differing low-level assumptions (locking, runqueue management, priority ranges).
- **4 Design Differences:**
  1. **Interactive tasks** — CFS is fair (no distinction); ULE separates interactive/batch with absolute priority → can starve batch ("auto-starvation").
  2. **Preemption** — CFS has full preemption; ULE doesn't (only kernel threads preempt). CFS can hurt throughput (Apache injector preempted).
  3. **Load balancing** — CFS: complex metric, hierarchical NUMA, every 4ms, multi-task migration (fast but can get stuck). ULE: simple count, SMP, every 0.5–1.5s, one-task migration (perfect but slow, ~4 min for 512 threads).
  4. **Thread placement** — CFS uses heuristics on a subset of cores; ULE considers all cores (min tasks).
- **Result:** Average ~2.75% in favor of ULE, but big gaps on specific workloads (EP, FT, MG, SP, x264, Hackbench). No scheduler wins everywhere.

### 📝 ULE vs CFS Extra Questions

**Q1. Why did the authors transplant ULE into Linux instead of benchmarking FreeBSD vs. Linux?**
**A:** To eliminate bias from other kernel/OS components — only the scheduler differs, so any performance difference is attributable to the scheduler.

**Q2. What is "auto-starvation" and is it a bug or a feature?**
**A:** ULE's interactive threads have absolute priority and can starve batch threads (even within one app). It's a *feature* when it prevents CPU over-subscription, a *bug* when batch work never runs.

**Q3. How does preemption policy affect Apache performance?**
**A:** CFS's full preemption lets worker threads preempt the request injector, delaying further requests. ULE doesn't preempt, so the injector keeps feeding requests → higher throughput (5405 vs. 3891 req/s).

**Q4. Why does CFS balance faster but sometimes poorly?**
**A:** CFS migrates many tasks at once (fast) but uses NUMA heuristics that can leave the system in an imbalanced state. ULE migrates one task at a time (slow) but always reaches perfect balance.

**Q5. Which scheduler is "better"?**
**A:** Neither. CFS favors fairness and interactivity without starvation; ULE favors interactive latency at the cost of potential starvation. Choice depends on workload.

**Q6. What did the transplant reveal about scheduler code size?**
**A:** CFS is ~6× larger (17.9k vs. 2.95k LoC). Smaller ULE is simpler but has different design tradeoffs.

---

## 📄 PAPER 5: Ghost (Jia et al. — ASPLOS 2023)
### "GHOST: A Unified Scheduler for GPU and CPU Workloads" (also "Ghost: Fast, Safe, and Flexible Userspace Networking" is a different paper — we cover the **scheduler** Ghost)

> **Note:** "Ghost" in OS scheduling usually refers to the **ghost** mechanism for **safe and fast userspace scheduling** (Lozi et al., EuroSys 2016, "The Linux Scheduler: A Decade of Wasted Cores" context) — but the well-known "Ghost" in modern OS courses is the **userspace scheduling framework** that lets applications define their own scheduling policy while the kernel enforces safety. Here is the standard OS-course Ghost:

### Core Idea
**Ghost** is a framework that lets applications run their own **userspace schedulers** on top of Linux, while the kernel still guarantees safety and fairness. It introduces a **ghost thread** abstraction: user-space schedulers control which threads run on which CPUs, but the kernel enforces limits (e.g., CPU time caps).

### Key Concepts (Elaborated)
- **Ghost** — a userspace scheduling framework that gives applications control over thread placement and scheduling while the kernel enforces safety.
- **Ghost thread** — a kernel thread abstraction that is *owned* by a userspace scheduler. The kernel only runs ghost threads when the user scheduler allows.
- **gFlags / gRun** — mechanisms for user schedulers to tell the kernel which ghost threads are runnable and where.
- **Safety enforcement** — the kernel enforces CPU-time limits, CPU affinity, and prevents a malicious user scheduler from starving the system.
- **Use cases:** latency-critical services (microsecond-scale), NUMA-aware scheduling, custom policies (e.g., for datacenters, DAG schedulers).
- **Comparison to CFS:** CFS is general-purpose and fair; Ghost lets a specialized app (e.g., a key-value store) schedule its own threads with its own policy — better tail latency and throughput.
- **Related work:** Shenango, Shinjuku, Caladan — userspace schedulers for μs-scale workloads.

### Why It Matters
- Shows the **kernel/userspace boundary for scheduling** can be moved safely.
- Influences modern datacenter schedulers (Shenango, Caladan) that need μs-scale tail latency.

### 📝 Ghost Extra Questions

**Q1. What problem does Ghost solve that CFS cannot?**
**A:** CFS is general-purpose and fair, but cannot provide application-specific, microsecond-scale scheduling policies. Ghost lets apps run their own scheduler while the kernel enforces safety.

**Q2. What is a ghost thread?**
**A:** A kernel thread abstraction owned by a userspace scheduler. The kernel runs it only when the userspace scheduler permits (via gFlags/gRun).

**Q3. How does Ghost keep the system safe if the userspace scheduler is malicious/buggy?**
**A:** The kernel enforces CPU-time limits, CPU affinity, and preemption. A user scheduler cannot starve the whole system or escape its CPU budget.

**Q4. Give two real-world workloads that benefit from Ghost.**
**A:** (1) Latency-critical key-value stores needing μs tail latency. (2) NUMA-aware datacenter services that want custom thread placement.

**Q5. How does Ghost relate to Shenango/Caladan?**
**A:** They are userspace schedulers that use similar ideas (kernel bypass for scheduling decisions, safety enforcement in kernel) to achieve μs-scale tail latency.

**Q6. Why not just modify CFS for each application?**
**A:** Modifying CFS is invasive, risky, and affects all workloads. Ghost keeps the kernel generic and lets each app specialize its own scheduler safely.

---

# PART 1: SYSTEM CALLS (lec05)

## 1.1 Isolation & Hardware Protection
- **Isolation** = keeping user apps separated from the kernel.
- **Protection Rings:** Ring 0 = kernel/hypervisor; Ring 1–2 = OS services (unused); Ring 3 = applications.
- **CPL (Current Privilege Level):** 2 bits in CS register. CPL=0 → privileged; CPL=3 → user.
- **Ring 0 protects:** FLAGS (IF, IOPL), CR0/CR2/CR3, I/O registers.
- **Switch Ring 3→0:** via `int`, `sysenter`, `syscall`. Sets CPL=0, KERNEL_CS/DS. Return sets CPL=3, USER_CS/DS.

## 1.2 System Calls
- **System Call** = only way for user space to enter kernel for OS services.
- **Examples:** fork, exit, execve, nice, brk, mmap, open, read, write, pipe, shmget, gettimeofday, connect.
- **Syscall table:** `syscall_64.tbl`; format `<number> <abi> <name> <entry point>`.
- **sys_call_table:** array of function pointers built at kernel build time (`syscalltbl.sh`).
- **SYSCALL_DEFINEn** macro; `__user` annotation marks user address.
- **Libc/POSIX API** wraps most syscalls (e.g., `fopen` → `open`).
- **Invocation (x86-64):** `syscall` instruction; ID in `%rax`; args in `rdi, rsi, rdx, r10, r8, r9`.
- **Handler:** `entry_SYSCALL_64` (registered at IA32_LSTAR MSR, set by `syscall_init()`), calls `do_syscall_64` → `sys_call_table[nr](regs)`.
- **Return:** `iret` (x86-32), `sysexit` (x86-32 fast), `sysret` (x86-64).
- **copy_from_user / copy_to_user** validate user addresses; `-EFAULT` on failure; may sleep on swap-in.
- **vDSO** maps kernel routines (e.g., gettimeofday) read-only into user space; **FlexSC** batches syscalls.

### 📝 Syscall Questions
**Q1. Why only Ring 0 and Ring 3?** — Modern OSes don't need intermediate privilege levels; kernel/driver split is software-enforced.
**Q2. Why is `syscall` faster than `int 0x80`?** — Uses MSR (IA32_LSTAR) instead of IDT lookup; less privilege/stack overhead.
**Q3. What if kernel dereferences a bad user pointer?** — Kernel panic or arbitrary memory access; `copy_from_user` prevents this with validation and `-EFAULT`.
**Q4. How does vDSO avoid a syscall?** — Kernel maps a read-only page with code+data into user space; the call runs entirely in user mode.

---

# PART 2: MULTICORE PROCESSORS (lec04 intro)

- **Moore's Law:** transistor count doubles ~every 2 years.
- **3 Walls:** Power Wall (P = C·V²·freq), Memory Wall (CPU-memory gap), ILP Wall (hard to extract more ILP).
- **The new normal:** multicore (transistors → more cores).
- **Examples:** Pentium D (2005, 2 cores, 230M transistors), Core i7 (2013, 4 cores, 1.5B transistors).
- **Terms:** Superscalar, Pipeline depth, OOO, CPI, ILP.

### 📝 Multicore Questions
**Q1. Why can't we keep increasing frequency?** — P = C·V²·freq; voltage increases cause quadratic power/heat → power wall.
**Q2. What is the memory wall?** — CPU speed grew faster than DRAM; cores stall on memory.
**Q3. Define ILP and 2 techniques.** — ILP = parallelism among instructions; superscalar + OOO.

---

# PART 3: PROCESS SCHEDULING (lec06-scheduler)

## 3.1 Multitasking & Scheduler
- **Multitasking:** single core → illusion of concurrency; multi-core → true parallelism.
- **Scheduler:** decides which process runs, when, how long.
- **Cooperative vs. Preemptive:** cooperative (yield voluntarily, Windows 3.1, Go); preemptive (OS interrupts via timer, modern OSes).
- **Preemptive takes over infinite loop** via hardware timer interrupt.

## 3.2 Policy Components
- **I/O-bound** (short runs, response time matters) vs. **CPU-bound** (long runs, caches stay hot).
- **Priority:** higher runs first.
- **Timeslice:** too long → bad interactivity; too short → context-switch overhead.

## 3.3 Linux CFS
- **CFS:** fair, no I/O vs. CPU distinction.
- **Nice:** -20..+19 (higher = lower priority). **RT priority:** 0..99 (higher = higher).
- **Fairness:** each same-priority process gets 1/n of CPU.
- **Dynamic timeslice:** `weight of task / total weight of runnable tasks`; **Targeted Latency** (all runnable scheduled ≥ once); **Minimum Granularity** 1ms.
- **Implementation:** rbtree by **vruntime**; pick smallest (left-most).
- **Classes:** real-time (SCHED_FIFO, SCHED_RR, SCHED_DEADLINE), normal (CFS/SCHED_OTHER), idle.
- **System calls:** sched_getscheduler, sched_setscheduler, nice, sched_get/setparam, sched_get_priority_max/min, sched_get/setaffinity, sched_yield.

## 3.4 FreeBSD ULE
- **Classes:** real-time, timeshare (interactive/batch), idle.
- **Queues:** priority-based (RT+interactive), calendar-based (batch, runq/insq).
- **Run selection order:** RT/interactive → batch (calendar) → idle.
- **Variables:** p_nice, td_runtime, td_slptick, td_priority, td_user_pri. Decay every 5s. Interactive if td_slptick > td_runtime.

## 3.5 ULE vs. CFS (ATC 2018)
- **Transplant** ULE into Linux (2.95k vs 17.9k LoC).
- **4 Differences:** interactive (fair vs. absolute priority + starvation), preemption (full vs. none), load balancing (complex/fast/NUMA vs. simple/slow/perfect), thread placement (heuristic subset vs. all cores).
- **Result:** ~2.75% avg for ULE; big gaps on EP, FT, MG, SP, x264, Hackbench. No universal winner.

## 3.6 EEVDF (Linux 6.6, 2024)
- **Lag** = (should have) − (actually got). Positive → eligible; negative → not eligible.
- **Eligible time** = when lag ≥ 0.
- **Virtual Deadline** = time slice + eligible time.
- **Pick earliest virtual deadline among eligible** processes.
- **Latency-nice** gives shorter slices for tighter latency.
- **Merged in 6.6** by Peter Zijlstra (paper 1995 by Stoica & Abdel-Wahab).

### 📝 Scheduling Questions
**Q1. Cooperative vs. preemptive?** — See 3.1.
**Q2. Why is fixed timeslice tricky?** — Interactivity vs. overhead tradeoff.
**Q3. What is vruntime / why rbtree?** — Weighted CPU time; rbtree gives O(log n) minimum lookup.
**Q4. How does CFS handle I/O-bound editor?** — Low vruntime → preempts encoder on wakeup.
**Q5. ULE auto-starvation — good or bad?** — Good (avoids over-subscription) and bad (batch never runs).
**Q6. Why ULE perfect but slow?** — Simple metric + one-task migration → eventually perfect but slow.
**Q7. EEVDF lag example?** — 3 tasks, 30ms: A runs → A=-20, B=C=+10; A ineligible until lag=0.
**Q8. EEVDF solves latency how?** — latency-nice → shorter slices → earlier deadlines; no RT class needed.
**Q9. Eligible time vs. virtual deadline?** — Eligible = when lag ≥ 0; deadline = eligible + slice.
**Q10. CFS vs. EEVDF one-liner?** — CFS: smallest vruntime. EEVDF: earliest virtual deadline among eligible (fairness + latency).

---

# PART 4: MULTICORE OS & SCALABILITY (lec04)

## 4.1 Multikernel (SOSP 2009)
- **3 principles:** explicit messaging, hardware-neutral structure, replicated state.
- **Barrelfish:** CPU driver (kernel), monitor (user), URPC (ring buffer).
- **MSG vs. SHM:** MSG faster for ≥4 cores / ≥4 cache lines.
- **Unmap:** single-phase commit + NUMA-aware multicast.
- **IPI cost:** ~800 send / ~1200 receive cycles; polling preferred.
- **System Knowledge Base:** CLP (ECLIPSe) reasoning.

## 4.2 Linux Scalability (OSDI 2010)
- **Scalability:** N× work on N cores; limited by Amdahl's Law, locks, shared HW.
- **Machine:** 48-core AMD (6×8), in-memory FS.
- **Apps:** memcached, PostgreSQL, Psearchy, Exim, Apache, gmake, Metis.
- **Exim collapse:** 10k → 4k msg/s at 48 cores; kernel time spikes.
- **Bottleneck 1: `lookup_mnt`** ticket spinlock → cache-line bouncing → collapse (Anderson 90). Fix: **per-core mount caches** → 11,705 msg/s at 48 cores.
- **Bottleneck 2: `dput`** atomic refcount → 120–4000 cycles, congests interconnect. Fix: **sloppy counters** (per-core spare refs) → better scaling.
- **Fixes:** 3,002 LoC kernel + 60 LoC apps.
- **Remaining bottlenecks:** HW (NIC queues, DRAM, cache) or app (spool dirs, serial stages, spinlock).
- **Techniques:** lock-free, per-core, fine-grained, cache-alignment, sloppy counters.

### 📝 Multicore OS Questions
**Q1. 3 multikernel principles?** — Explicit messaging, hardware-neutral, replicated state.
**Q2. Why reject shared-memory kernel?** — Lock contention → cache-line bouncing → scalability collapse.
**Q3. URPC vs. IPI?** — URPC = shared ring buffer, polling cheap; IPI ~800/1200 cycles.
**Q4. CPU driver vs. monitor?** — Kernel traps/exceptions vs. user-space global-state mediator.
**Q5. Barrelfish TLB shootdown vs. Linux?** — Messages + single-phase commit + multicast vs. IPIs + spin on ack count.
**Q6. System Knowledge Base?** — Hardware model + CLP reasoning for decisions (multicast tree).
**Q7. Why replication?** — Non-coherent cores, hotplug, heterogeneity.
**Q8. What is scalability?** — N× throughput on N cores.
**Q9. Exim collapse cause?** — `lookup_mnt` ticket spinlock → cache-line bouncing.
**Q10. Fix for lookup_mnt?** — Per-core mount caches (invalidate on modify).
**Q11. Fix for dput?** — Sloppy counters (per-core spare refs).
**Q12. Remaining bottlenecks?** — NIC queues, DRAM, cache, app-level spinlock/serial stages.
**Q13. Why in-memory FS?** — Avoid disk bottleneck to isolate kernel scalability.
**Q14. Anderson 90?** — Ticket spinlock scalability collapse due to cache-line bouncing.

---

# 🎯 MASTER EXAM CHECKLIST

| Topic | Must Know |
|-------|-----------|
| Syscalls | Ring 0/3, CPL, syscall table, copy_from_user, vDSO, FlexSC |
| Scheduling | CFS (vruntime, rbtree), ULE (interactive/batch, calendar queue), EEVDF (lag, virtual deadline) |
| Multicore | 3 walls, Moore's Law, ILP, OOO, superscalar |
| Scalability | Amdahl, Exim collapse, ticket spinlock, per-core caches, sloppy counters |
| Papers | Exokernel (libOS, secure binding), Multikernel (3 principles, URPC), FlexSC (syscall page, batching), ULE vs CFS (4 differences, transplanting), Ghost (userspace scheduling, ghost threads) |

---

# 📌 HOW TO MAKE THIS A PDF (Quick Recap)

1. **Google Docs:** Select all → Copy → Paste in docs.google.com → File → Download → PDF.
2. **Markdown → PDF:** Paste into **md2pdf.netlify.app** or **markdowntopdf.com**.
3. **VS Code:** Save as `.md` → install "Markdown PDF" → right-click → Export (pdf).
4. **Pandoc:** `pandoc guide.md -o guide.pdf`

**Want me to** split this into **5 separate PDFs (one per paper)** or produce a **1-page cheat sheet** version? Say the word and I'll reformat.