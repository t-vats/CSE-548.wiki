**Operating System Design**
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
##Big abstraction: File and directories
 * Kernel is in charge of file management,disk layout,etc.
 * Simple interface: file descriptors for I/O
  *no specialized I/O
 * Permissions per a file or a directory

**Monolithic Kernel: Pros and Cons**
* Pros
 * easy for subsystems to cooperate
 * all codes run with kernel priveledges
*Cons
 *complex
 *3rd party device drivers
 * too big abstraction (?)


