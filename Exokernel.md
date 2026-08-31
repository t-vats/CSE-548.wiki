# Operating System Design**
* OS Design
  1. What kind of system calls?
  2. What abstractions?
* OS architectures 
  1. Monolithic Kernel (traditional)
  2. Microkernel
  3. Exokernel (today's paper)

# Monolithic Kernel
1. one big program
2. e,g. Unix,Linux, Windows
3. Big abstractions

## Big abstraction: Processing
* Kernel is in charge of scheduling
 * Scheduling is hidden from process
* Kernel provides each process with its own virtual CPU
 * On context switch,
  * Save all registers of old process
  * Restore all registers for new process

## Big abstraction: Virtual Memory
 * Kernel is in charge of memory management
  * Physical memory, MMU etc are hidden from a process
 * Optimizations
  * Lazy page table fill
  * copy-on-write fork
  * Demand Paging
  * Share physical memory for executables and libraries
## Big abstraction: File and directories
 * Kernel is in charge of file management,disk layout,etc.
 * Simple interface: file descriptors for I/O
  *no specialized I/O
 * Permissions per a file or a directory

**Monolithic Kernel: Pros and Cons**
* Pros
 * easy for subsystems to cooperate
 * all codes run with kernel priveledges
*Cons
 * complex
 * 3rd party device drivers
 * too big abstraction (?)

## Too Big Abstraction
* Abstraction may be too big/general than needed -> slow
* Context switch
    1. Process may know it does not use some(e.g, floating-point) regs
    2. kernel (blindly)save/restore all registers
* Disk Layout
   1. Database may want to lay out data as a B-tree on a raw disk
   2. Kernel does not expose block input output interface
   3. Kernel only exposes read(), write(), etc.

# Monolithic Kernel <-> Microkernel
* Much small kernel
   1. Mostly basic IPC layer + some scheduling and virtual memory
* Traditional OS services are offered as processess (servers)


## Microkernel: Lessons
* A small kernel == a fast IPC layer
   1. OS servuce processes
   2. New user-level servers example X server
* Pros: Modularity
* Cons : May be hard to do cross module optimization
* 1st gen: [Mach](https://www.cs.cmu.edu/afs/cs/project/mach/public/www/mach.html) by Richard Rashid and Avie Tevanian
   1. later, Mach + BSD -> NeXT -> MacOS
* 2nd gen: L4 [mu-kernal](http://os.inf.tu-dresden.de/L4/overview.html)

# Exokernel

* Exokernel: an opearting systen architecture for application resource management.
    1. written by dawsonR.engler, Mfrank kaashoek and James O'Toole Jr.
    2. SOSP 1995
* Application can deal with:
    1. scheduling: saving/restore on context switch
    2. page faults: managing TLB entries.

## Exokernel: Apps + Library OS

## Exokernel
* Kernel exposes:
   1. hardware(Memory,Disk,CPU etc.)
   2. Allocation
   3. Revocation
   4. Names

## Background: MSP CPU
* Risk architecture
* MMU
  * no page table support
  * only(larger) TLB
* Kernel manages TLB
    1. OnTLB fault, kernel adds a new TLB entry covering the faulting virtual address.

## Exokernel: App-level Memory Management
* Kernel exposes:
    1. Physical pages and VA -> PA MMU mappings
* Syscalls (app -> kernel)
    1. pa= AllocPage()
    2. TLBWrite (va,pa, permissions)
    3. Grant (env,pa): allow another process to acces pa
    4. DeAllocPage (pa)
* Upcalls (kernel -> app)
    1. PageFault (va,info)

# Exokernel: App-level Momery Management
* What if we run out of physical pages?
   1. Kernel asks an app to give up a page.
   2. An app decides which page to give up.
* Upcalls (kernel -> apps)
   1. Please ReleaseMemory(amount)
* Syscalls (app ->kernel)
   1. DeAllocPage (pa)
* Nice kernel and bad app
   1. kernel may force ....


