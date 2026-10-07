# Operating Systems — Beginner to Interview-Level Notes

> **Language:** English only  
> **Purpose:** Build complete conceptual clarity from beginner level and provide a fast interview-revision reference.  
> **Style:** Learn the logic first, then the definition, then the interview angle.

---

## Table of Contents

### Part 1 — OS Foundations
1. [What is an Operating System?](#1-what-is-an-operating-system)
2. [Program vs Process](#2-program-vs-process)
3. [Process States](#3-process-states)
4. [PCB — Process Control Block](#4-pcb--process-control-block)
5. [Context Switching](#5-context-switching)
6. [CPU Scheduling](#6-cpu-scheduling)
7. [Scheduling Algorithms](#7-scheduling-algorithms)
8. [Starvation and Aging](#8-starvation-and-aging)
9. [Concurrency vs Parallelism](#9-concurrency-vs-parallelism)

### Part 2 — Processes and Communication
10. [Process Creation with `fork()`](#10-process-creation-with-fork)
11. [PID and `fork()` Return Value](#11-pid-and-fork-return-value)
12. [`exit()`, `wait()`, and `exec()`](#12-exit-wait-and-exec)
13. [Zombie Processes](#13-zombie-processes)
14. [Orphan Processes](#14-orphan-processes)
15. [IPC — Inter-Process Communication](#15-ipc--inter-process-communication)
16. [Shared Memory](#16-shared-memory)
17. [Message Passing](#17-message-passing)
18. [System Calls](#18-system-calls)
19. [User Mode and Kernel Mode](#19-user-mode-and-kernel-mode)

### Part 3 — Synchronization
20. [Race Condition](#20-race-condition)
21. [Critical Section](#21-critical-section)
22. [Requirements of a Critical-Section Solution](#22-requirements-of-a-critical-section-solution)
23. [Mutex](#23-mutex)
24. [Semaphore](#24-semaphore)
25. [Mutex vs Semaphore](#25-mutex-vs-semaphore)
26. [Monitor](#26-monitor)
27. [Producer-Consumer Problem](#27-producer-consumer-problem)
28. [Readers-Writers Problem](#28-readers-writers-problem)
29. [Dining Philosophers Problem](#29-dining-philosophers-problem)

### Part 4 — Deadlocks
30. [What is Deadlock?](#30-what-is-deadlock)
31. [Four Necessary Conditions](#31-four-necessary-conditions)
32. [Deadlock Prevention](#32-deadlock-prevention)
33. [Deadlock Avoidance](#33-deadlock-avoidance)
34. [Safe and Unsafe States](#34-safe-and-unsafe-states)
35. [Banker's Algorithm](#35-bankers-algorithm)
36. [Deadlock Detection](#36-deadlock-detection)
37. [Deadlock Recovery](#37-deadlock-recovery)

### Part 5 — Memory Management
38. [Why Memory Management is Needed](#38-why-memory-management-is-needed)
39. [Logical vs Physical Address](#39-logical-vs-physical-address)
40. [MMU](#40-mmu)
41. [Paging](#41-paging)
42. [Pages and Frames](#42-pages-and-frames)
43. [Page Table](#43-page-table)
44. [TLB](#44-tlb)
45. [Internal Fragmentation](#45-internal-fragmentation)
46. [External Fragmentation](#46-external-fragmentation)
47. [Virtual Memory](#47-virtual-memory)
48. [Demand Paging](#48-demand-paging)
49. [Page Fault](#49-page-fault)
50. [Page Replacement](#50-page-replacement)
51. [FIFO Page Replacement](#51-fifo-page-replacement)
52. [LRU Page Replacement](#52-lru-page-replacement)
53. [Optimal Page Replacement](#53-optimal-page-replacement)
54. [Why Perfect LRU is Expensive](#54-why-perfect-lru-is-expensive)
55. [Locality of Reference](#55-locality-of-reference)
56. [Thrashing](#56-thrashing)
57. [Segmentation](#57-segmentation)
58. [Paging vs Segmentation](#58-paging-vs-segmentation)

### Part 6 — OS Structure and Evolution
59. [Monolithic Kernel](#59-monolithic-kernel)
60. [Microkernel](#60-microkernel)
61. [Monolithic vs Microkernel](#61-monolithic-vs-microkernel)
62. [OS Evolution](#62-os-evolution)
63. [Batch Processing](#63-batch-processing)
64. [Multiprogramming](#64-multiprogramming)
65. [Time Sharing](#65-time-sharing)
66. [Multiprocessing](#66-multiprocessing)

### Part 7 — Interview Quick Revision
67. [One-Line Definitions](#67-one-line-definitions)
68. [High-Value Comparisons](#68-high-value-comparisons)
69. [Interview Questions](#69-interview-questions)
70. [Rapid-Fire Self Test](#70-rapid-fire-self-test)
71. [Final Mental Map](#71-final-mental-map)

---

# Part 1 — OS Foundations

## 1. What is an Operating System?

An **Operating System (OS)** is system software that manages computer resources and provides services to application programs.

Think of the OS as the **manager between applications and hardware**.

```text
Applications
    ↓
Operating System
    ↓
Hardware
```

The OS manages:

- CPU
- Main memory
- Processes
- Files
- I/O devices
- Storage
- Security and protection
- Communication between processes

### Core idea

Applications should not directly control hardware whenever that would be unsafe. The OS provides controlled access.

### Interview answer

> An operating system is system software that manages hardware and software resources and provides an interface and services for application programs.

---

## 2. Program vs Process

A **program** is a passive set of instructions stored somewhere, such as a file.

A **process** is a program that is currently executing, together with its execution state and resources.

### Simple mental model

```text
Program = recipe
Process = recipe currently being cooked
```

One program can have multiple processes.

Example:

```text
Same application
    ↓
Process A
Process B
```

### Interview question

**Q: What is the difference between a program and a process?**

**Answer:**

> A program is a passive collection of instructions, while a process is an active instance of a program in execution.

---

## 3. Process States

A process commonly moves through states such as:

```text
        ┌─────────┐
        │   New   │
        └────┬────┘
             ↓
        ┌─────────┐
        │  Ready  │
        └────┬────┘
             │
             │  scheduler dispatch
             ↓
        ┌─────────┐
        │ Running │
        └────┬────┘
             │
       ┌─────┼─────┐
       │     │     │
       │     │     └───────────────┐
       │     │                     ↓
       │     │                  ┌───────────┐
       │     │                  │ Terminated│
       │     │                  └───────────┘
       │     │
       │     └─────────────┐
       │                   ↓
       │               ┌─────────┐
       │               │Waiting  │
       │               │Blocked  │
       │               └────┬────┘
       │                    │ I/O complete / event occurs
       │                    ↓
       └──────────────► ┌─────────┐
                        │  Ready  │
                        └─────────┘
```

Another common transition is:

```text
Running ──> Ready   (time slice ends / preempted)
Ready   ──> Running (CPU assigned by scheduler)
Running ──> Waiting (I/O request or event wait)
Waiting ──> Ready  (I/O completes / event occurs)
Running ──> Terminated (process finishes)
```

### Important meanings

- **New:** process is being created.
- **Ready:** process can run but is waiting for CPU.
- **Running:** CPU is executing it.
- **Waiting/Blocked:** process is waiting for an event, often I/O.
- **Terminated:** execution has finished.

### Important distinction

**Ready** means:

> "I need the CPU."

**Waiting** means:

> "I cannot continue until some event/resource is available."

---

## 4. PCB — Process Control Block

The OS needs a place to store important information about every process.

That structure is the **PCB**.

Think of PCB as the process's **record/identity card**.

A PCB can contain information such as:

- PID
- Process state
- Program counter
- CPU registers
- Scheduling information
- Memory-management information
- I/O information
- Accounting information

### Program Counter

The **program counter (PC)** tells the CPU where the process should continue execution.

Example:

```text
Instruction 1
Instruction 2
Instruction 3  ← next instruction
Instruction 4
```

If the process is interrupted, the OS saves the relevant state so it can later resume correctly.

### Interview answer

> PCB is a kernel data structure that stores the information required to manage and resume a process.

---

## 5. Context Switching

Suppose:

```text
Process A is running
```

The OS decides that Process B should run.

The OS must:

1. Save A's execution state.
2. Store that state in A's PCB.
3. Load B's saved state from B's PCB.
4. Resume B.

```text
A Running
   ↓
Save A's context
   ↓
Load B's context
   ↓
B Running
```

This is a **context switch**.

### Why is it overhead?

During the save/load work, the CPU is not performing the application's useful work.

Therefore:

> Context switching is necessary for multitasking, but it introduces overhead.

### Interview question

**Q: Why does a very small Round-Robin time quantum increase overhead?**

Because the CPU switches between processes more frequently, causing more context switches.

---

# Part 2 — Processes and Communication

## 6. CPU Scheduling

If multiple processes are ready, the OS must decide:

> Which process should get the CPU next?

That is **CPU scheduling**.

---

## 7. Scheduling Algorithms

### FCFS — First Come, First Served

The process that arrives first runs first.

```text
P1 → P2 → P3
```

Simple, but a long process at the front can make short processes wait.

---

### SJF — Shortest Job First

The process with the shortest CPU burst is selected first.

```text
Short job → Long job
```

It can provide low average waiting time under appropriate assumptions.

### Main problem

**Starvation** can occur for long processes if short jobs keep arriving.

---

### Priority Scheduling

The scheduler chooses according to priority.

If low-priority processes continually wait because higher-priority processes keep arriving, starvation can occur.

### Solution: Aging

Gradually increase the priority of a waiting process.

```text
Waiting too long
      ↓
Priority increases
      ↓
Eventually gets CPU
```

---

### Round Robin

Each ready process receives a **time quantum**.

Example:

```text
P1 → P2 → P3 → P1 → P2 → P3
```

If the quantum is too large, behavior becomes similar to FCFS.

If it is too small, context-switch overhead increases.

### Interview point

> Round Robin is strongly associated with interactive/time-sharing systems because it gives processes repeated opportunities to use the CPU.

---

## 8. Starvation and Aging

### Starvation

A process waits for an unreasonably long time because other processes keep getting selected.

Example:

```text
Low-priority process
      ↓
High-priority processes keep arriving
      ↓
Low-priority process keeps waiting
```

### Aging

A technique to reduce starvation by increasing the priority of a process the longer it waits.

### Memory trick

```text
Starvation = waiting too long
Aging      = increase priority while waiting
```

---

## 9. Concurrency vs Parallelism

### Concurrency

Multiple tasks make progress during overlapping time periods, often by switching.

On one CPU core:

```text
P1 → P2 → P1 → P2
```

### Parallelism

Multiple tasks actually execute at the same time on different execution resources.

For example, multiple CPU cores:

```text
Core 1 → P1
Core 2 → P2
```

### Simple analogy

- **Concurrency:** one chef rapidly switches between dishes.
- **Parallelism:** two chefs cook two dishes at the same time.

---

# Part 3 — Process Creation and IPC

## 10. Process Creation with `fork()`

On Unix-like systems, `fork()` creates a new process.

Before:

```text
Parent
```

After:

```text
Parent
   |
 Child
```

The child starts as a new process with its own process identity.

### Key point

> `fork()` creates a new process.

---

## 11. PID and `fork()` Return Value

Every process has a **PID (Process ID)**.

Example:

```text
Parent PID = 100
Child PID  = 200
```

When `fork()` succeeds:

- In the **parent**, `fork()` returns the child's PID.
- In the **child**, `fork()` returns `0`.
- On failure, `fork()` returns `-1` in the calling process.

Example:

```cpp
pid_t pid = fork();

if (pid == 0) {
    // Child
}
else if (pid > 0) {
    // Parent
}
else {
    // fork failed
}
```

### Critical clarification

If the child PID is `200`, the parent receives `200` from `fork()`.

The child does **not** receive `200` from `fork()`; it receives `0`.

---

## 12. `exit()`, `wait()`, and `exec()`

### `exit()`

Terminates the calling process.

```text
Process
   ↓
exit()
   ↓
Process terminates
```

The process can provide an exit status.

---

### `wait()`

A parent can use `wait()` to wait for a child and collect its termination status.

Conceptually:

```text
Parent
   ↓
wait()
   ↓
waits for child
   ↓
collects child's status
```

This is important for cleaning up terminated children.

---

### `exec()`

`exec`-family functions **replace the current process's program image** with another program.

Important:

> `exec()` does not create a new process.

The process remains the same process, so its PID remains the same, but its executable program is replaced.

---

### Why `fork()` + `exec()`?

A shell can:

```text
Shell
  ↓
fork()
  ↓
Child
  ↓
exec("ls")
```

The child becomes the `ls` program while the parent shell remains available.

If the shell directly replaced itself with `ls`, the shell would no longer be running as the shell process.

### Memory trick

```text
fork() = create another process
exec() = replace the current program image
wait() = wait/collect child termination
exit() = terminate
```

---

## 13. Zombie Processes

Suppose:

```text
Child terminates
Parent is still alive
Parent has not collected the child's termination status
```

The OS may retain a small process-table entry for the terminated child so that the parent can obtain its exit status.

That terminated child is called a **zombie**.

```text
Parent: Alive
Child:  Terminated
wait(): not yet performed
        ↓
     Zombie
```

### Important correction

Zombie information is associated with the **process table**, not the page table.

### Why does the OS keep the entry?

Because the parent may still need the child's termination status.

### What happens when the parent calls `wait()`?

The parent collects the child's status and the zombie entry can be removed.

### Does a zombie execute?

No.

### Does it consume CPU?

No.

### Why can many zombies be a problem?

They consume process-table entries, which are a limited kernel resource.

### Important nuance

A zombie does not necessarily remain forever. If the parent eventually terminates, the system can arrange for the terminated child to be reaped.

---

## 14. Orphan Processes

An orphan is the opposite situation:

```text
Parent terminates
Child is still running
```

The child becomes an orphan and can be adopted/re-parented by a suitable system process.

```text
Parent: Terminated
Child:  Alive
        ↓
     Orphan
```

### Memory trick

```text
Zombie = child dies first
Orphan = parent dies first
```

---

## 15. IPC — Inter-Process Communication

Processes are isolated from one another.

Therefore, processes need controlled mechanisms to communicate and exchange data.

**IPC** means **Inter-Process Communication**.

Two major approaches:

1. Shared memory
2. Message passing

---

## 16. Shared Memory

The OS establishes a shared memory region that multiple processes can access.

Conceptually:

```text
Process A ──┐
            ├── Shared Memory
Process B ──┘
```

### Advantage

Large amounts of data can be exchanged efficiently because processes can communicate through the shared region instead of repeatedly copying data through a message interface.

### Important problem

If multiple processes modify shared data concurrently, synchronization is required.

Otherwise:

```text
Shared data
   ↓
Race condition
```

### Interview answer

> Shared memory is fast because processes communicate through a common memory region, but synchronization is required to protect concurrent access.

---

## 17. Message Passing

Processes communicate by sending and receiving messages.

```text
Process A
   ↓ send
Message
   ↓
Process B
```

### Advantage

Processes do not need to directly share a memory region.

### Trade-off

Communication can involve more copying or kernel involvement than an efficient shared-memory design.

### Memory trick

```text
Shared memory = share a region
Message passing = send messages
```

---

## 18. System Calls

A **system call** is a controlled interface through which a user program requests a service from the OS kernel.

Examples include:

```text
fork()
exec()
wait()
exit()
open()
read()
write()
close()
```

### Function call vs system call

A normal function call generally invokes code within the program or a library.

A system call requests a kernel service.

Example:

```text
User program
   ↓
system call
   ↓
Kernel
   ↓
resource/service
```

### Why are system calls needed?

Applications should not have unrestricted direct access to protected OS resources.

---

## 19. User Mode and Kernel Mode

Modern systems separate execution privileges into modes.

### User mode

Normal applications run with restricted privileges.

Examples:

```text
Browser
Editor
Game
```

### Kernel mode

The kernel runs with high privileges and can perform protected operations.

### Typical flow

```text
Application
   ↓
System call
   ↓
Kernel mode
   ↓
OS performs protected operation
   ↓
Return to user mode
```

### Why?

**Protection and isolation.**

A faulty application should not be able to freely modify arbitrary kernel memory or hardware state.

---

# Part 4 — Synchronization

## 20. Race Condition

A race condition occurs when multiple threads/processes access shared state concurrently and the result depends on their execution timing/order.

Example:

```cpp
count++;
```

This is not necessarily one indivisible machine operation. Conceptually:

```text
read count
add 1
write count
```

If two threads interleave these operations, updates can be lost.

Example:

```text
Initial count = 5

Thread A reads 5
Thread B reads 5
Thread A writes 6
Thread B writes 6

Final = 6
```

Expected:

```text
7
```

### Interview answer

> A race condition occurs when concurrent access to shared state causes the result to depend on execution timing.

---

## 21. Critical Section

A **critical section** is the part of a program that accesses shared data/resources and therefore requires controlled synchronization.

Example:

```cpp
lock();

balance++;

unlock();
```

The protected `balance++` operation is inside a critical section.

### Important distinction

```text
Critical section = the sensitive code region
Race condition  = the synchronization problem that can occur
```

A critical section itself is not a bug.

---

## 22. Requirements of a Critical-Section Solution

A classical solution should satisfy:

### 1. Mutual Exclusion

At most one process/thread can be inside the critical section at a time.

```text
P1 inside
P2 must wait
```

### 2. Progress

If no process is inside the critical section and some processes want to enter, the decision about who enters should not be postponed indefinitely.

### 3. Bounded Waiting

A process should not wait forever while other processes repeatedly enter.

This requirement is closely related to preventing starvation.

---

## 23. Mutex

A **mutex** provides mutual exclusion.

Think:

```text
One key
One owner
```

Example:

```cpp
mutex.lock();

balance++;

mutex.unlock();
```

If one thread owns the mutex, another thread trying to lock it must wait until it becomes available.

### Typical use

Protect a critical section when only one thread/process should access a resource at a time.

---

## 24. Semaphore

A semaphore is a synchronization primitive represented by a counter and operations commonly described as:

```text
wait() / P()
signal() / V()
```

### Binary semaphore

Value is typically:

```text
0 or 1
```

### Counting semaphore

Can represent multiple available resource units:

```text
0, 1, 2, 3, ...
```

Example:

```text
10 parking spaces
semaphore = 10
```

Each acquired space decreases the count; releasing a space increases it.

### Key conceptual distinction

A mutex has an ownership concept.

A semaphore is a synchronization/counting mechanism and does not have the same ownership requirement.

---

## 25. Mutex vs Semaphore

| Mutex | Semaphore |
|---|---|
| Primarily mutual exclusion | Synchronization/resource counting |
| Ownership concept | No mutex-style ownership |
| Commonly protects one critical section | Can represent multiple resource units |
| Lock/unlock style | Wait/signal style |
| One-key analogy | Counting-token analogy |

### Easy analogy

```text
Mutex     = one bathroom key
Semaphore = parking-space counter
```

### Important nuance

A binary semaphore can provide behavior similar to mutual exclusion in some designs, but it is not identical to a mutex because ownership semantics differ.

---

## 26. Monitor

A **monitor** is a higher-level synchronization construct that combines:

- Mutual exclusion
- Shared state
- Procedures that operate on that state
- Condition variables for waiting/signaling

The main idea is to make synchronization safer and easier to structure than manually coordinating semaphore operations everywhere.

### Simple mental model

```text
Monitor
  ├── shared data
  ├── synchronized operations
  └── condition variables
```

### Interview answer

> A monitor is a high-level synchronization construct that provides mutual exclusion for its shared data and supports condition-based waiting and signaling.

---

## 27. Producer-Consumer Problem

There is a shared bounded buffer.

```text
Producer → Buffer → Consumer
```

Producer adds items.

Consumer removes items.

### If buffer is full

Producer must wait.

```text
Full
 ↓
Producer waits
```

Consumer can consume an item.

### If buffer is empty

Consumer must wait.

```text
Empty
 ↓
Consumer waits
```

Producer can produce an item.

### Common semaphore design

For buffer size `N`:

```text
empty = N
full  = 0
mutex = 1
```

- `empty` counts empty slots.
- `full` counts filled slots.
- `mutex` protects the buffer's critical section.

### Memory trick

```text
Producer needs empty space.
Consumer needs full space.
Mutex protects the buffer.
```

---

## 28. Readers-Writers Problem

There are two categories of users of shared data:

- Readers: only read.
- Writers: modify.

### Allowed

```text
Reader + Reader = allowed
```

Multiple readers can usually read simultaneously because they do not modify the data.

### Not allowed simultaneously

```text
Reader + Writer = not allowed
Writer + Writer = not allowed
```

A writer needs exclusive access.

### Main issue

If readers are continually admitted, a writer may wait indefinitely.

That is **writer starvation**.

A reader-preference policy can favor readers; a writer-preference policy can favor writers. Fair policies attempt to prevent indefinite starvation for either side.

---

## 29. Dining Philosophers Problem

Five philosophers sit around a table with one fork between each pair.

Each philosopher needs two forks to eat.

A problematic sequence is:

```text
P1 holds left fork, waits for right
P2 holds left fork, waits for right
P3 holds left fork, waits for right
P4 holds left fork, waits for right
P5 holds left fork, waits for right
```

Everyone waits forever.

This demonstrates **deadlock**.

The problem is famous because it combines resource allocation, synchronization, and deadlock concerns.

---

# Part 5 — Deadlocks

## 30. What is Deadlock?

A deadlock occurs when a set of processes/threads are permanently waiting for resources or events that cannot become available because the processes are waiting on one another.

Simple example:

```text
P1 holds R1 and waits for R2
P2 holds R2 and waits for R1
```

Neither can proceed.

---

## 31. Four Necessary Conditions

Deadlock requires all four conditions to hold simultaneously.

### 1. Mutual Exclusion

At least one resource is non-shareable.

Example:

```text
one printer
```

### 2. Hold and Wait

A process holds at least one resource while waiting for another.

```text
holds R1
waits for R2
```

### 3. No Preemption

A resource cannot simply be forcibly taken away; it must be released appropriately.

### 4. Circular Wait

A circular chain exists:

```text
P1 waits for P2
P2 waits for P3
P3 waits for P1
```

### Golden rule

> If even one necessary condition is guaranteed not to hold, deadlock cannot occur under that model.

---

## 32. Deadlock Prevention

Prevention tries to structurally prevent at least one of the four necessary conditions.

Examples:

- Reduce or eliminate hold-and-wait.
- Allow preemption where safe and possible.
- Impose an ordering on resource acquisition to prevent circular wait.

### Mental model

```text
Prevention
=
Make deadlock conditions impossible
```

---

## 33. Deadlock Avoidance

Avoidance does not necessarily forbid every condition.

Instead, the OS evaluates resource-allocation decisions and grants requests only when the resulting state remains safe.

### Mental model

```text
"Can I give this resource
without moving the system into an unsafe state?"
```

The classic algorithm is the **Banker's Algorithm**.

---

## 34. Safe and Unsafe States

### Safe state

A state is safe if there exists some order, called a **safe sequence**, in which every process can obtain what it still needs, finish, and release its resources.

Example:

```text
P2 finishes
  ↓
releases resources
  ↓
P1 finishes
  ↓
releases resources
  ↓
P3 finishes
```

### Unsafe state

An unsafe state has no guaranteed safe sequence under the model.

Important:

> Unsafe does not mean deadlock has already happened.

It means the system cannot guarantee that all processes can finish without getting stuck.

---

## 35. Banker's Algorithm

Banker's Algorithm is a classic deadlock-avoidance algorithm.

The key idea:

> Grant a request only if the resulting state remains safe.

Typical data:

- `Available`
- `Max`
- `Allocation`
- `Need`

where:

```text
Need = Max - Allocation
```

### High-level procedure

1. Start with the available resources.
2. Find a process whose remaining `Need` can be satisfied.
3. Pretend it finishes.
4. Add its allocated resources back to the available pool.
5. Repeat.
6. If every process can be ordered this way, a safe sequence exists.

### Interview answer

> Banker's Algorithm avoids deadlock by granting resources only when the resulting allocation leaves the system in a safe state.

---

## 36. Deadlock Detection

Detection asks:

> Has a deadlock occurred?

For a resource-allocation graph with **single instances of each resource type**, a cycle indicates deadlock.

Example:

```text
P1 → R2
R2 → P2
P2 → R1
R1 → P1
```

There is a cycle.

For single-instance resources:

```text
Cycle ⇒ Deadlock
```

### Important nuance

For multiple instances of resource types, the relationship between cycles and deadlock is more complicated; a cycle alone is not always sufficient.

---

## 37. Deadlock Recovery

Once deadlock is detected, the system needs a way to break it.

Common strategies:

### 1. Process termination

Terminate one or more processes to break the dependency.

### 2. Resource preemption

Take a resource from one process when the system can safely do so.

### 3. Rollback

Return a process to an earlier safe checkpoint/state.

### Mental model

```text
Detection = "Is there a deadlock?"
Recovery  = "How do we break it?"
```

---

# Part 6 — Memory Management

## 38. Why Memory Management is Needed

Many processes share RAM.

The OS must:

- Allocate memory.
- Track which regions are in use.
- Protect one process from another.
- Translate addresses.
- Support efficient use of limited RAM.
- Support virtual memory.

---

## 39. Logical vs Physical Address

### Logical address

The address generated/used by a process from its virtual address space.

### Physical address

The actual location in physical RAM.

Conceptually:

```text
CPU
 ↓
Logical / Virtual Address
 ↓
MMU
 ↓
Physical Address
 ↓
RAM
```

A process does not need to know the exact physical RAM location where its data is stored.

---

## 40. MMU

**MMU = Memory Management Unit**

It is hardware that performs memory-address translation and protection-related functions.

Conceptually:

```text
Logical address
      ↓
     MMU
      ↓
Physical address
```

The exact translation mechanism depends on the memory-management scheme.

---

## 41. Paging

Paging divides:

- Logical/virtual memory into fixed-size **pages**.
- Physical memory into fixed-size **frames**.

Example:

```text
Page 0 → Frame 5
Page 1 → Frame 2
Page 2 → Frame 8
```

Pages do not need to occupy contiguous physical frames.

### Why is this useful?

A process can be placed in scattered free frames instead of requiring one large contiguous block.

This largely eliminates **external fragmentation** in basic paging.

### Trade-off

Paging can cause **internal fragmentation**, especially in the last allocated page.

---

## 42. Pages and Frames

If:

```text
Page size = 4 KB
```

then:

```text
Page 0 = 4 KB
Page 1 = 4 KB
Page 2 = 4 KB
```

Physical memory has frames of the same size:

```text
Frame 0 = 4 KB
Frame 1 = 4 KB
Frame 2 = 4 KB
```

A page can fit into any free frame.

---

## 43. Page Table

The page table maps virtual pages to physical frames.

Example:

| Page | Frame |
|---|---:|
| 0 | 5 |
| 1 | 2 |
| 2 | 8 |
| 3 | 1 |

So:

```text
Page 2 → Frame 8
```

### Interview answer

> A page table stores the mapping from virtual page numbers to physical frame numbers.

---

## 44. TLB

**TLB = Translation Lookaside Buffer**

It is a small, fast cache containing recently used address-translation entries.

Without a TLB, a translation may require consulting the page table before accessing the actual data.

With a TLB:

```text
CPU
 ↓
TLB lookup
 ├── Hit  → translation available quickly
 └── Miss → consult page table
```

### Interview answer

> TLB is a high-speed cache for recently used page-table translations, reducing address-translation overhead.

### Important distinction

TLB is not the page table.

```text
Page table = complete mapping structure for a process/address space
TLB        = small fast cache of recently used translations
```

---

## 45. Internal Fragmentation

Internal fragmentation is wasted space **inside an allocated fixed-size block**.

Example:

```text
Page size = 8 KB
Process needs = 33 KB
```

Pages required:

```text
ceil(33 / 8) = 5
```

Allocated:

```text
5 × 8 = 40 KB
```

Waste:

```text
40 - 33 = 7 KB
```

So internal fragmentation is:

```text
7 KB
```

### Formula

```text
Pages = ceil(Process Size / Page Size)

Internal Fragmentation
= (Pages × Page Size) - Process Size
```

---

## 46. External Fragmentation

External fragmentation is free memory that exists in separated holes.

Example:

```text
| P1 | Free | P2 | Free | P3 |
```

The total free memory may be enough for a request, but it may not exist as one contiguous region.

### Memory trick

```text
Internal = waste inside allocated block
External = free space scattered outside allocated blocks
```

Paging largely removes external fragmentation because fixed-size frames can be allocated non-contiguously.

---

## 47. Virtual Memory

Virtual memory allows a process to have a virtual address space larger than the currently available physical RAM.

The OS can keep some pages in RAM and other pages on secondary storage.

Conceptually:

```text
Virtual address space
        ↓
Some pages → RAM
Other pages → Disk
```

This creates the abstraction that the process has a large memory space.

---

## 48. Demand Paging

Demand paging means:

> Load a page into RAM only when the page is actually needed.

Example:

```text
Process has pages 0–99
```

The OS does not need to load all 100 pages immediately.

If page 5 is needed:

```text
Page 5 not in RAM
       ↓
Page fault
       ↓
Load page 5 from storage
       ↓
Resume execution
```

### Interview answer

> Demand paging loads pages into physical memory on demand rather than loading the entire process in advance.

---

## 49. Page Fault

A page fault occurs when a process references a virtual page that is not currently present in physical RAM.

### High-level flow

```text
CPU references page
       ↓
Page not in RAM
       ↓
Page fault
       ↓
OS checks the reference
       ↓
Locate page on storage
       ↓
Find a free frame or choose a victim page
       ↓
Load required page
       ↓
Update page table/TLB as needed
       ↓
Restart the interrupted instruction
```

### Important

A page fault is not necessarily a programming error.

It is a normal virtual-memory mechanism.

### Why can it be expensive?

Storage access is much slower than RAM access.

---

## 50. Page Replacement

Suppose:

```text
Page fault occurs
+
RAM has no free frame
```

The OS must choose a page to remove so the required page can be loaded.

This is **page replacement**.

Common algorithms:

- FIFO
- LRU
- Optimal

---

## 51. FIFO Page Replacement

**FIFO = First In, First Out**

Remove the page that entered memory earliest.

Example:

```text
Frames: [1][2][3]
Arrival order: 1 → 2 → 3
```

If page 4 arrives:

```text
1 is removed
4 enters
```

### Advantage

Simple.

### Problem

The oldest page is not necessarily the least useful page.

FIFO can also exhibit **Belady's anomaly** for some reference strings: increasing the number of frames can sometimes increase page faults.

---

## 52. LRU Page Replacement

**LRU = Least Recently Used**

Remove the page that has not been used for the longest time.

Example:

```text
Page 1 = used recently
Page 2 = used recently
Page 3 = not used for a long time
```

When replacement is needed:

```text
Page 3 → remove
```

### Why is LRU attractive?

Programs often exhibit temporal locality:

```text
Recently used → likely to be used again
```

### Problem

Perfect LRU requires tracking recent usage, which creates implementation overhead.

---

## 53. Optimal Page Replacement

The **Optimal** algorithm replaces the page whose next use is farthest in the future.

It gives the minimum possible number of page faults for a known future reference string.

Example idea:

```text
Page A → used soon
Page B → used later
Page C → never used again
```

Evict C.

### Important

Perfect future knowledge is not available to a real OS.

Therefore, Optimal is mainly used as a theoretical benchmark for comparing practical algorithms.

---

## 54. Why Perfect LRU is Expensive

To implement exact LRU, the system needs accurate information about when pages were last used.

Conceptually:

```text
Page 1 → last used at t=100
Page 2 → last used at t=150
Page 3 → last used at t=120
```

Maintaining such information for every memory access can be expensive.

Therefore, real systems generally use **LRU approximations** rather than a perfect textbook LRU implementation.

### Interview answer

> Perfect LRU is expensive because exact recent-use information must be maintained; practical systems therefore use hardware-assisted or software approximations.

---

## 55. Locality of Reference

Programs tend to access a relatively small, related set of memory locations during a period of execution.

Two important types:

### Temporal Locality

If something was recently accessed, it is likely to be accessed again soon.

Example:

```cpp
sum++;
sum++;
sum++;
```

The variable `sum` has temporal locality.

### Spatial Locality

If one memory location is accessed, nearby locations are likely to be accessed soon.

Example:

```cpp
arr[0]
arr[1]
arr[2]
arr[3]
```

### Why locality matters

It explains why:

- CPU caches work well.
- TLBs work well.
- LRU-like replacement works well.
- Virtual-memory systems can perform effectively despite not keeping every page in RAM.

### Memory trick

```text
Temporal = same/related data again
Spatial  = nearby data
```

---

## 56. Thrashing

Thrashing occurs when the system spends excessive time handling page faults and moving pages between RAM and secondary storage, leaving little time for useful execution.

Example:

```text
Page fault
↓
Load page
↓
Another page fault
↓
Load another page
↓
Another page fault
...
```

### Result

Performance collapses.

### Interview answer

> Thrashing is excessive paging activity that causes the system to spend much more time handling page faults than executing useful work.

---

## 57. Segmentation

Segmentation divides a program's logical address space into variable-sized segments.

Typical logical segments:

```text
Code
Data
Stack
Heap
```

Example:

```text
Segment 0 → Code
Segment 1 → Data
Segment 2 → Stack
Segment 3 → Heap
```

### Why segmentation?

It represents memory according to the logical structure of a program.

### Address format

A segmented logical address can be viewed as:

```text
Segment number + Offset
```

### Problem

Segments are variable-sized, so segmentation can suffer from **external fragmentation**.

---

## 58. Paging vs Segmentation

| Paging | Segmentation |
|---|---|
| Fixed-size pages | Variable-size segments |
| Physical memory uses fixed-size frames | Segments represent logical units |
| Page number + offset | Segment number + offset |
| Not based on program's logical structure | Based on logical program structure |
| Can cause internal fragmentation | Can cause external fragmentation |
| Reduces external fragmentation | Can suffer from external fragmentation |

### Easy mental model

```text
Paging     = fixed-size physical-management blocks
Segmentation = logical program units
```

---

# Part 6 — OS Structure and Evolution

## 59. Monolithic Kernel

A monolithic kernel places many major OS services inside kernel space.

Conceptually:

```text
Applications
     ↓
Monolithic Kernel
     ↓
Hardware
```

Services may include:

- Process management
- Memory management
- File systems
- Device drivers
- Networking

### Advantage

Kernel components can communicate directly and efficiently.

### Disadvantage

A serious bug in a kernel component can potentially affect the whole kernel/system.

---

## 60. Microkernel

A microkernel keeps only a minimal set of core mechanisms in the kernel, while other services can run outside the kernel.

Conceptually:

```text
Applications
    ↓
User-space services
    ↓
Microkernel
    ↓
Hardware
```

Core mechanisms may include:

- Scheduling
- Basic memory management
- IPC

Other services may be moved to user space.

### Advantage

Better isolation and fault containment.

### Disadvantage

More IPC and communication overhead can occur.

---

## 61. Monolithic vs Microkernel

| Monolithic | Microkernel |
|---|---|
| More services inside kernel | Minimal core in kernel |
| Often lower communication overhead | More IPC may be required |
| Potentially faster | Potentially more overhead |
| Larger trusted kernel | Smaller kernel core |
| Kernel component failures can have broader impact | Better fault isolation |

### Important real-world nuance

Modern systems do not always fit perfectly into one textbook category. Linux is commonly described as a monolithic kernel with modular features; Windows uses a hybrid architecture; Apple platforms use a hybrid architecture based on the XNU kernel.

---

# 62. OS Evolution

A simplified conceptual progression is:

```text
Batch processing
      ↓
Multiprogramming
      ↓
Time sharing / multitasking
      ↓
Multiprocessing
```

These ideas address different problems.

---

## 63. Batch Processing

Jobs are collected and executed with little or no interactive user involvement during execution.

Example:

```text
Job 1
Job 2
Job 3
Job 4
```

The system processes them as a batch.

### Main goal

Automation and efficient job processing.

### Limitation

Poor interactivity.

---

## 64. Multiprogramming

Multiple programs are kept available in memory so the CPU can switch to another program when the current one is waiting for I/O.

Example:

```text
P1 running
 ↓
P1 waits for disk
 ↓
CPU runs P2
```

### Main goal

> Keep the CPU busy and improve CPU utilization.

---

## 65. Time Sharing

The CPU is divided into small time slices, allowing processes/users to receive frequent opportunities to execute.

Example:

```text
P1 → P2 → P3 → P1 → P2 → P3
```

### Main goal

> Improve responsiveness and interactive use.

### Connection to Round Robin

Round Robin is a common scheduling approach associated with time-sharing systems.

---

## 66. Multiprocessing

A system has multiple processing units/cores that can execute multiple tasks in parallel.

Example:

```text
Core 1 → P1
Core 2 → P2
Core 3 → P3
Core 4 → P4
```

### Main goal

> Actual parallel execution and increased processing capacity.

### Important distinction

```text
Multiprogramming = keep one CPU busy by switching among programs
Multiprocessing  = multiple processors/cores can execute in parallel
```

---

# Part 7 — Interview Quick Revision

## 67. One-Line Definitions

| Topic | One-line definition |
|---|---|
| OS | Software that manages system resources and provides services to applications |
| Program | Passive set of instructions |
| Process | Program in execution |
| PCB | Kernel structure containing process-management information |
| Context switch | Save one execution context and load another |
| PID | Unique process identifier |
| `fork()` | Creates a new process on Unix-like systems |
| `exec()` | Replaces the current process's program image |
| `wait()` | Waits for/collects child termination |
| `exit()` | Terminates a process |
| Zombie | Terminated child whose termination status has not yet been collected |
| Orphan | Running child whose parent has terminated |
| IPC | Mechanisms for communication between processes |
| Race condition | Result depends on concurrent execution timing/order |
| Critical section | Code region accessing shared data/resource |
| Mutex | Mutual-exclusion synchronization primitive |
| Semaphore | Counter-based synchronization primitive |
| Monitor | High-level synchronization construct with mutual exclusion and condition variables |
| Deadlock | Processes permanently wait for resources/events held by one another |
| Paging | Fixed-size pages mapped to fixed-size physical frames |
| Page table | Maps virtual pages to physical frames |
| TLB | Cache of recent address translations |
| Page fault | Referenced page is not currently in RAM |
| Demand paging | Load pages only when they are needed |
| Virtual memory | Abstraction allowing a process to use a virtual address space larger than physical RAM |
| FIFO | Replace oldest-arriving page |
| LRU | Replace least recently used page |
| Optimal | Replace page whose next use is farthest in future |
| Internal fragmentation | Waste inside allocated fixed-size blocks |
| External fragmentation | Scattered free space between allocated blocks |
| Segmentation | Variable-sized logical memory segments |
| Thrashing | Excessive paging that severely reduces useful execution |
| System call | Controlled request from user software to the kernel |
| User mode | Restricted execution mode for applications |
| Kernel mode | Privileged execution mode for the OS kernel |

---

# 68. High-Value Comparisons

## Process vs Program

```text
Program = passive
Process = active execution
```

## Ready vs Waiting

```text
Ready   = waiting for CPU
Waiting = waiting for event/I/O/resource
```

## Mutex vs Semaphore

```text
Mutex     = mutual exclusion + ownership
Semaphore = counter-based synchronization
```

## Zombie vs Orphan

```text
Zombie = child terminated, parent still exists and has not collected status
Orphan = parent terminated, child still runs
```

## Shared Memory vs Message Passing

```text
Shared memory  = communicate through shared region
Message passing = communicate through messages
```

## Concurrency vs Parallelism

```text
Concurrency  = overlapping progress
Parallelism  = simultaneous execution
```

## Prevention vs Avoidance

```text
Prevention = break a necessary deadlock condition
Avoidance  = grant resources only when state remains safe
```

## Detection vs Recovery

```text
Detection = identify deadlock
Recovery  = break deadlock
```

## Paging vs Segmentation

```text
Paging       = fixed-size pages
Segmentation = variable-size logical segments
```

## FIFO vs LRU

```text
FIFO = oldest arrival leaves
LRU  = least recently used leaves
```

## Internal vs External Fragmentation

```text
Internal = waste inside allocated block
External = scattered free holes outside blocks
```

## Multiprogramming vs Time Sharing

```text
Multiprogramming = improve CPU utilization
Time sharing     = improve responsiveness
```

---

# 69. Interview Questions

## Process and Scheduling

1. What is the difference between a program and a process?
2. What information is stored in a PCB?
3. What is a context switch?
4. Why is context switching considered overhead?
5. What is the difference between ready and waiting states?
6. What is starvation?
7. How does aging solve starvation?
8. Compare FCFS, SJF, Priority Scheduling, and Round Robin.
9. What happens if the Round-Robin time quantum is too small?
10. What is the difference between concurrency and parallelism?

## `fork()`, `exec()`, Zombie, Orphan

11. What does `fork()` do?
12. What does `fork()` return in the parent?
13. What does `fork()` return in the child?
14. What happens if `fork()` fails?
15. What is the difference between `fork()` and `exec()`?
16. Why are `fork()` and `exec()` often used together?
17. What does `wait()` do?
18. What does `exit()` do?
19. What is a zombie process?
20. Why does the OS keep a zombie's process-table entry?
21. Does a zombie consume CPU?
22. What is an orphan process?
23. What happens to an orphan?
24. Is a zombie stored in the page table?

## IPC and Synchronization

25. What is IPC?
26. Compare shared memory and message passing.
27. What is a race condition?
28. What is a critical section?
29. What are the three requirements of a critical-section solution?
30. What is mutual exclusion?
31. What is bounded waiting?
32. What is a mutex?
33. What is a semaphore?
34. What is the difference between binary and counting semaphores?
35. Can a binary semaphore behave similarly to a mutex? What is the ownership difference?
36. What is a monitor?
37. Explain the producer-consumer problem.
38. What do `empty`, `full`, and `mutex` represent in a bounded-buffer solution?
39. Why can multiple readers read simultaneously?
40. Why must a writer have exclusive access?
41. What is writer starvation?
42. Explain the dining philosophers problem.

## Deadlocks

43. What is deadlock?
44. What are the four necessary conditions for deadlock?
45. If one of the four conditions is absent, can deadlock occur?
46. What is deadlock prevention?
47. What is deadlock avoidance?
48. What is a safe state?
49. What is an unsafe state?
50. Does unsafe always mean deadlocked?
51. What is Banker's Algorithm?
52. What is deadlock detection?
53. What does a cycle in a resource-allocation graph mean?
54. Is a cycle always sufficient for deadlock with multiple resource instances?
55. What are common deadlock-recovery methods?

## Memory Management

56. What is the difference between logical and physical addresses?
57. What does the MMU do?
58. What is paging?
59. What is a page?
60. What is a frame?
61. What is a page table?
62. What is a TLB?
63. Why does a TLB improve performance?
64. What is internal fragmentation?
65. What is external fragmentation?
66. How does paging reduce external fragmentation?
67. What is virtual memory?
68. What is demand paging?
69. What is a page fault?
70. What happens during a page fault?
71. What is page replacement?
72. Compare FIFO, LRU, and Optimal replacement.
73. Why is perfect LRU expensive?
74. Why is Optimal page replacement not directly implementable in a real OS?
75. What is locality of reference?
76. Explain temporal and spatial locality.
77. What is thrashing?
78. What is segmentation?
79. Compare paging and segmentation.

## OS Structure and Evolution

80. What is a monolithic kernel?
81. What is a microkernel?
82. Compare monolithic and microkernel architectures.
83. What is batch processing?
84. What is multiprogramming?
85. What is time sharing?
86. What is multiprocessing?
87. Why was multiprogramming introduced?
88. Why was time sharing introduced?
89. What is the difference between multiprocessing and multiprogramming?

---

# 70. Rapid-Fire Self Test

Try answering these without looking above.

### Q1
A process is ready but not executing. Why?

**Answer:** It is waiting for CPU time.

### Q2
A process cannot continue until disk I/O completes. Which state?

**Answer:** Waiting/blocked.

### Q3
What creates a new process?

**Answer:** `fork()` on Unix-like systems.

### Q4
What replaces the current program image?

**Answer:** `exec()`.

### Q5
Parent alive, child terminated, parent has not collected status.

**Answer:** Zombie.

### Q6
Parent terminates, child continues.

**Answer:** Orphan.

### Q7
Two threads update shared data without synchronization.

**Answer:** Race condition can occur.

### Q8
One thread at a time must enter a critical section.

**Answer:** Mutual exclusion; a mutex is a common mechanism.

### Q9
Ten identical resources must be counted.

**Answer:** Counting semaphore is a natural synchronization primitive.

### Q10
Buffer full.

**Answer:** Producer waits.

### Q11
Buffer empty.

**Answer:** Consumer waits.

### Q12
Multiple readers, no writer.

**Answer:** Multiple readers can generally proceed together.

### Q13
P1 holds R1 and waits for R2; P2 holds R2 and waits for R1.

**Answer:** Deadlock.

### Q14
Which four conditions are required for deadlock?

**Answer:** Mutual exclusion, hold and wait, no preemption, circular wait.

### Q15
What does Banker's Algorithm try to preserve?

**Answer:** A safe state.

### Q16
Virtual page is not in RAM.

**Answer:** Page fault.

### Q17
What maps pages to frames?

**Answer:** Page table.

### Q18
What caches recent page-table translations?

**Answer:** TLB.

### Q19
Page size 8 KB, process size 33 KB.

**Answer:** 5 pages and 7 KB internal fragmentation.

### Q20
Recently used page is likely to be used again.

**Answer:** Temporal locality.

### Q21
Nearby memory locations are likely to be accessed together.

**Answer:** Spatial locality.

### Q22
Too many page faults and very little useful execution.

**Answer:** Thrashing.

### Q23
Fixed-size memory blocks?

**Answer:** Paging.

### Q24
Logical code/data/stack units?

**Answer:** Segmentation.

### Q25
One core rapidly switches among processes.

**Answer:** Concurrency, not true parallel execution.

---

# 71. Final Mental Map

The whole set of concepts can be connected like this:

```text
                    OPERATING SYSTEM
                           │
        ┌──────────────────┼──────────────────┐
        │                  │                  │
     Processes          Synchronization     Memory
        │                  │                  │
   ┌────┼────┐         ┌───┼────┐        ┌───┼────────┐
   │    │    │         │   │    │        │   │        │
  PCB  fork  IPC      Race Mutex Sem    Paging TLB  Virtual
   │    │                │              │          Memory
 Context │             Critical         │             │
 Switch  │             Section        Page Table      │
         │                │              │          Demand
   exec/wait/exit        │           Page Fault      Paging
         │              Monitor            │            │
     Zombie/Orphan       │            Replacement      │
                         │             │  │  │      Thrashing
                  Producer-Consumer   FIFO LRU Optimal
                  Readers-Writers
                  Dining Philosophers

                 DEADLOCK
                    │
          ┌─────────┼─────────┐
          │         │         │
      Prevention Avoidance Detection
                    │            │
              Banker's       Recovery
```

---

# Ultra-Short Interview Cheat Sheet

## Process

```text
Program → Process
PCB → process information
Context switch → save/load process state
```

## Process creation

```text
fork() → creates process
exec() → replaces program image
wait() → parent waits/collects child status
exit() → terminates process
```

## Special process states

```text
Zombie → child terminated, status not collected
Orphan → parent terminated, child still running
```

## Synchronization

```text
Race condition → timing-dependent shared-state bug
Critical section → shared-state code region
Mutex → one owner / mutual exclusion
Semaphore → counter-based synchronization
Monitor → high-level synchronized abstraction
```

## Classical problems

```text
Producer-Consumer
Readers-Writers
Dining Philosophers
```

## Deadlock

```text
ME + Hold&Wait + NoPreemption + CircularWait
```

```text
Prevention → break a condition
Avoidance  → remain safe
Detection  → find deadlock
Recovery   → break deadlock
```

## Memory

```text
CPU → logical address → MMU → physical address → RAM
```

```text
Paging → pages ↔ frames
Page table → page → frame
TLB → cache of recent translations
```

```text
Page fault → required page absent from RAM
Demand paging → load page when needed
```

```text
FIFO → oldest arrival
LRU → least recently used
Optimal → farthest future use
```

```text
Temporal locality → reuse over time
Spatial locality → nearby addresses
Thrashing → excessive paging
```

```text
Internal fragmentation → waste inside allocated block
External fragmentation → scattered free holes
```

```text
Segmentation → logical variable-sized units
```

## OS architecture

```text
Monolithic → many services in kernel
Microkernel → minimal kernel + more user-space services
```

## OS evolution

```text
Batch
  ↓
Multiprogramming → keep CPU busy
  ↓
Time sharing → improve responsiveness
  ↓
Multiprocessing → multiple cores/processors
```

---

# Final Interview Habit

For almost every OS question, answer in this order:

1. **Definition**
2. **Why it exists**
3. **How it works**
4. **Simple example**
5. **Main advantage/problem**
6. **One interview-level distinction**

Example:

> **What is a page fault?**

**Definition:** A page fault occurs when a referenced virtual page is not currently in physical memory.

**Why:** Virtual memory keeps only needed pages in RAM.

**How:** The OS locates the page on secondary storage, loads it into a frame, updates the necessary mappings, and resumes execution.

**Example:** CPU requests page 10, but page 10 is not in RAM.

**Problem:** Storage access is much slower than RAM.

**Distinction:** A page fault is not automatically a programming error.

---

# Core Concepts You Should Be Able to Explain Without Notes

Before calling your OS preparation interview-ready, make sure you can explain these in your own words:

- Process vs program
- PCB
- Context switching
- Scheduling and starvation
- `fork()`, `exec()`, `wait()`, `exit()`
- Zombie vs orphan
- IPC
- Race condition
- Critical section
- Mutex vs semaphore
- Producer-consumer
- Readers-writers
- Dining philosophers
- Deadlock and its four conditions
- Prevention vs avoidance
- Safe state and Banker's Algorithm
- Detection and recovery
- Logical vs physical address
- MMU
- Paging
- Page table
- TLB
- Virtual memory
- Demand paging
- Page fault
- FIFO vs LRU vs Optimal
- Locality of reference
- Thrashing
- Segmentation
- Paging vs segmentation
- Monolithic vs microkernel
- Multiprogramming vs time sharing vs multiprocessing

---

# Suggested Linked Study Structure

This document is **Part 1** of a linked OS notes series.

Recommended next parts:

- **Part 2:** OS Interview Questions — Detailed Answers and Tricky Follow-ups
- **Part 3:** OS Numericals — Scheduling, Paging, Page Replacement, and Banker's Algorithm
- **Part 4:** Advanced OS — File Systems, Disk Scheduling, I/O, Protection, and Security
- **Part 5:** Final OS Interview Revision — One-Day Cheat Sheet

Use the headings in this file as the navigation map while studying. Each concept should be understood through its relationship to the concepts around it rather than memorized independently.
