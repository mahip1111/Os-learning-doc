# Operating Systems — Short Notes

> **Use this for quick revision.** For deep explanations, use the Connected & Interactive README.

---

## 1. OS Fundamentals

### Operating System
System software that manages hardware/resources and provides services to applications.

```text
Applications
     ↓
    OS
     ↓
 Hardware
```

### Program vs Process
- **Program:** Passive set of instructions stored on disk.
- **Process:** Program currently executing.

### Process States
```text
New → Ready → Running → Terminated
             ↓
          Waiting
             ↓
           Ready
```

- **New:** Being created.
- **Ready:** Waiting for CPU.
- **Running:** Currently using CPU.
- **Waiting/Blocked:** Waiting for I/O/event.
- **Terminated:** Finished.

### PCB — Process Control Block
Stores process information:
- PID
- Process state
- Program counter
- CPU registers
- Scheduling information
- Memory information
- I/O information

### Context Switch
Save one process's state and load another's state.

```text
Process A → Save → PCB A
Process B ← Load ← PCB B
```

Context switching is necessary but creates **overhead**.

---

# 2. CPU Scheduling

CPU scheduling decides **which ready process gets the CPU next**.

### FCFS — First Come, First Served
- Earliest arrival runs first.
- Simple.
- Long processes can delay short ones.
- Can cause convoy effect.

### SJF — Shortest Job First
- Shortest CPU burst runs first.
- Can reduce average waiting time.
- Long processes may suffer starvation.

### Priority Scheduling
- Higher-priority process runs first.
- Low-priority processes can starve.

### Aging
Gradually increase the priority of a waiting process.

```text
Long waiting → Higher priority → Gets CPU
```

### Round Robin
Each process gets a fixed **time quantum**.

```text
P1 → P2 → P3 → P1 → ...
```

- Good for interactive/time-sharing systems.
- Quantum too small → many context switches.
- Quantum too large → behaves more like FCFS.

---

# 3. Concurrency & Parallelism

### Concurrency
Multiple tasks make progress through interleaving.

```text
P1 → P2 → P1 → P2
```

### Parallelism
Multiple tasks execute simultaneously on multiple processing resources.

```text
Core 1 → P1
Core 2 → P2
```

---

# 4. Multiprogramming, Time Sharing, Multiprocessing

### Multiprogramming
Keep multiple jobs available so CPU can run another when one waits for I/O.

### Time Sharing
Use CPU time slices to improve interactive responsiveness.

### Multiprocessing
Use multiple CPUs/cores for actual parallel execution.

---

# 5. Process Creation

### `fork()`
Creates a child process.

Return values:
- Parent → child's PID
- Child → `0`
- Failure → `-1`

### `exec()`
Replaces the current process's program image.

**Does not create a new process.**

### `wait()`
Parent waits for/collects child termination status.

### `exit()`
Terminates the current process.

### Common Pattern
```text
fork()
  ↓
Child → exec()
Parent → wait()
```

---

# 6. Zombie & Orphan

### Zombie
Child terminated, but parent has not collected its termination status.

```text
Child dies first → Zombie
```

- Not executing.
- Not using CPU.
- Small process-table record remains.
- `wait()` can reap it.

### Orphan
Parent terminates while child is still running.

```text
Parent dies first → Orphan
```

The child is re-parented/adopted by a suitable system process.

---

# 7. IPC — Inter-Process Communication

Processes normally have separate address spaces, so they need IPC to communicate.

### Shared Memory
Processes communicate through a shared memory region.

- Fast.
- Requires synchronization to avoid races.

### Message Passing
Processes communicate using messages.

```text
Process A → Message → Process B
```

---

# 8. System Calls

System calls provide a controlled interface for applications to request OS services.

Examples:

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

---

# 9. User Mode vs Kernel Mode

### User Mode
Applications run with restricted privileges.

### Kernel Mode
OS kernel runs with privileged access.

```text
User Mode
   ↓ System Call
Kernel Mode
   ↓
OS / Hardware
```

Purpose: **protection and controlled access**.

---

# 10. Race Condition

A race condition occurs when concurrent access to shared state produces a result that depends on timing/interleaving.

Example:

```text
counter = 0

A reads 0
B reads 0
A writes 1
B writes 1

Expected → 2
Actual   → 1
```

---

# 11. Critical Section

A critical section is code that accesses shared data/resources and requires synchronization.

Three requirements:

### Mutual Exclusion
Only one process/thread enters at a time.

### Progress
If nobody is inside, unrelated processes should not prevent entry indefinitely.

### Bounded Waiting
A process should not wait forever to enter.

---

# 12. Mutex

**Mutex = Mutual Exclusion**

Think of it as one key.

```text
lock()
critical section
unlock()
```

- One owner at a time.
- Protects critical sections.
- Has ownership semantics.

---

# 13. Semaphore

A semaphore is a synchronization primitive with a counter.

### Binary Semaphore
Typically `0/1`.

### Counting Semaphore
Can represent multiple available resources.

Example:

```text
3 resources
Semaphore = 3
```

### Mutex vs Semaphore

| Mutex | Semaphore |
|---|---|
| Ownership/exclusion | Counting/signaling |
| Usually one owner | No equivalent ownership requirement |
| Protects critical sections | Synchronization/resources |

---

# 14. Monitor

A higher-level synchronization abstraction combining:
- Shared data
- Procedures
- Mutual exclusion
- Condition variables

---

# 15. Producer-Consumer

Bounded buffer:

```text
Producer → Buffer → Consumer
```

- Buffer full → Producer waits.
- Buffer empty → Consumer waits.

Typical semaphores:

```text
empty = N
full  = 0
mutex = 1
```

- `empty` → empty slots
- `full` → filled slots
- `mutex` → protects buffer

---

# 16. Readers-Writers

```text
Reader + Reader → Allowed
Reader + Writer → Not allowed
Writer + Writer → Not allowed
```

Multiple readers can read together if no writer is active.

Possible starvation:
- Reader preference → Writer starvation
- Writer preference → Reader delay

Fair policies try to avoid indefinite starvation.

---

# 17. Dining Philosophers

Each philosopher needs two forks.

If everyone:

```text
takes left fork
↓
waits for right fork
```

a circular wait can occur → **deadlock**.

---

# 18. Deadlock

Deadlock = processes are permanently blocked because each waits for resources/events that prevent others from proceeding.

Example:

```text
P1 holds R1 → waits for R2
P2 holds R2 → waits for R1
```

---

# 19. Four Deadlock Conditions

All four are necessary:

1. **Mutual Exclusion**
2. **Hold and Wait**
3. **No Preemption**
4. **Circular Wait**

If one necessary condition is prevented, deadlock cannot occur under that model.

---

# 20. Deadlock Prevention

Prevent deadlock by structurally breaking at least one necessary condition.

```text
Prevention → Break a condition
```

---

# 21. Deadlock Avoidance

Before granting a request, check whether the resulting state remains **safe**.

```text
Request
  ↓
Safe?
 ├─ Yes → Grant
 └─ No  → Delay
```

---

# 22. Safe vs Unsafe State

### Safe State
A sequence exists in which all processes can eventually finish.

### Unsafe State
No guaranteed safe sequence exists.

Important:

```text
Unsafe ≠ necessarily deadlocked
```

---

# 23. Banker's Algorithm

Classic deadlock-avoidance algorithm.

Important data:

```text
Available
Allocation
Max
Need
```

Formula:

```text
Need = Max - Allocation
```

Basic logic:

1. Find process where `Need ≤ Available`.
2. Pretend it finishes.
3. Release its allocated resources.
4. Add them to `Available`.
5. Repeat.

All processes finish → **Safe state**.

---

# 24. Deadlock Detection

Detection asks:

> "Has deadlock already occurred?"

For a resource-allocation graph with a single instance of each resource type:

```text
Cycle → Deadlock
```

With multiple instances, a cycle alone is not always sufficient.

---

# 25. Deadlock Recovery

Ways to break deadlock:
- Process termination
- Resource preemption
- Rollback

### Mental Map

```text
Prevention → Prevent
Avoidance  → Stay safe
Detection  → Find
Recovery   → Break
```

---

# 26. Memory Management

Memory management handles:
- Allocation
- Protection/isolation
- Address translation
- Efficient RAM usage
- Virtual memory

---

# 27. Logical/Virtual vs Physical Address

```text
Program
   ↓
Virtual / Logical Address
   ↓
MMU
   ↓
Physical Address
   ↓
RAM
```

---

# 28. MMU

**MMU = Memory Management Unit**

Main role:

> Translate virtual/logical addresses into physical addresses.

---

# 29. Paging

Virtual memory → fixed-size **pages**.

Physical memory → fixed-size **frames**.

```text
Virtual Memory → Pages
Physical Memory → Frames
```

Example:

```text
Page 0 → Frame 5
Page 1 → Frame 2
Page 2 → Frame 8
```

Pages can occupy non-contiguous frames.

**Benefit:** Reduces external fragmentation.  
**Cost:** Can cause internal fragmentation.

---

# 30. Page vs Frame

```text
PAGE  → Virtual memory
FRAME → Physical memory
```

Both have the same fixed size in paging.

---

# 31. Page Table

Stores:

```text
Page Number → Frame Number
```

Virtual address:

```text
Page Number + Offset
```

Physical address:

```text
Frame Number + Same Offset
```

---

# 32. TLB

**TLB = Translation Lookaside Buffer**

A small, fast cache of recent page-to-frame translations.

- **TLB hit** → translation found quickly.
- **TLB miss** → consult page table.

```text
Page Table → Mapping structure
TLB        → Cache of recent mappings
```

---

# 33. Internal Fragmentation

Unused space **inside** an allocated fixed-size block.

Example:

```text
Page = 8 KB
Process = 33 KB

Pages = 5
Allocated = 40 KB
Unused = 7 KB
```

Formula:

```text
Pages = ceil(Process Size / Page Size)

Internal Fragmentation
= Allocated Space - Actual Size
```

---

# 34. External Fragmentation

Free memory exists but is scattered into small non-contiguous holes.

```text
[Used][Free][Used][Free][Used][Free]
```

Total free memory may be enough, but no sufficiently large contiguous block exists.

```text
Internal → waste INSIDE allocation
External → free space scattered OUTSIDE
```

---

# 35. Virtual Memory

Allows a process to have a large virtual address space even when all pages cannot be kept in physical RAM simultaneously.

```text
Virtual Memory
├── Some pages → RAM
└── Other pages → Storage
```

---

# 36. Demand Paging

Load a page into RAM **only when it is actually needed**.

```text
Need page → Load page
```

---

# 37. Page Fault

Occurs when the CPU references a virtual page that is not currently in RAM.

```text
Page requested
     ↓
Not in RAM
     ↓
Page Fault
     ↓
Find page on storage
     ↓
Get a frame
     ↓
Load page
     ↓
Update mapping
     ↓
Resume execution
```

A page fault is not automatically a programming error.

---

# 38. Page Replacement

If a page fault occurs and RAM has no free frame:

```text
Page Fault
    ↓
RAM full
    ↓
Choose victim
    ↓
Replace it
    ↓
Load required page
```

---

# 39. FIFO Page Replacement

**First In, First Out**

Replace the page that entered memory earliest.

- Simple.
- May remove an important page.
- Can show **Belady's anomaly**.

---

# 40. LRU Page Replacement

**Least Recently Used**

Replace the page that has not been used for the longest time.

```text
Recently used → Keep
Least recently used → Replace
```

Based on temporal locality.

Perfect LRU tracking can be expensive, so practical systems use approximations.

---

# 41. Optimal Page Replacement

Replace the page whose next use is farthest in the future.

- Theoretical minimum for a given reference string.
- Requires future knowledge.
- Mainly used as a benchmark.

---

# 42. Locality of Reference

### Temporal Locality
Recently used data/instructions are likely to be used again soon.

### Spatial Locality
Nearby addresses are likely to be accessed soon.

Locality explains why:
- Caches work well.
- TLBs work well.
- LRU-like strategies work well.
- Virtual memory can work effectively.

---

# 43. Thrashing

When page faults become extremely frequent:

```text
Page faults ↑
Paging activity ↑
Useful CPU work ↓
```

The system spends too much time moving pages instead of executing useful work.

---

# 44. Segmentation

Memory is divided according to logical program units:

```text
Code
Data
Heap
Stack
```

Segments are **variable-sized**.

Address:

```text
Segment Number + Offset
```

Can suffer from **external fragmentation**.

---

# 45. Paging vs Segmentation

| Paging | Segmentation |
|---|---|
| Fixed-size | Variable-size |
| Page + Offset | Segment + Offset |
| Physical-memory oriented | Logical/program oriented |
| Internal fragmentation possible | External fragmentation possible |

Memory trick:

```text
Paging → equal pieces
Segmentation → meaningful pieces
```

---

# 46. OS Architecture

## Monolithic Kernel
Many major OS services run in kernel space.

- Direct communication can be efficient.
- Larger privileged code base.

## Microkernel
Keeps kernel core small; more services can run in user space.

- Better isolation/fault containment.
- More IPC/communication overhead can occur.

---

# 47. OS Evolution

### Batch Processing
Jobs are collected and executed with little interaction.

### Multiprogramming
Keep multiple jobs available so CPU can switch when one waits for I/O.

### Time Sharing
Use time slices for interactive responsiveness.

### Multiprocessing
Use multiple processing resources for parallel execution.

---

# 48. High-Value Comparisons

| Topic | Difference |
|---|---|
| Program vs Process | Passive instructions vs executing instance |
| Ready vs Waiting | Waiting for CPU vs waiting for event/I/O |
| Zombie vs Orphan | Child dies first vs parent dies first |
| Concurrency vs Parallelism | Interleaved progress vs simultaneous execution |
| Mutex vs Semaphore | Ownership/exclusion vs counting/signaling |
| Prevention vs Avoidance | Break condition vs preserve safe state |
| Safe vs Unsafe | Safe sequence exists vs no guaranteed safe sequence |
| Page vs Frame | Virtual vs physical |
| Page Table vs TLB | Mapping structure vs translation cache |
| Internal vs External Fragmentation | Waste inside allocation vs scattered free space |
| FIFO vs LRU | Oldest arrival vs least recently used |
| Paging vs Segmentation | Fixed-size vs variable-size logical units |
| Monolithic vs Microkernel | Larger kernel vs smaller kernel core |

---

# 49. One-Minute Interview Revision

### Processes
```text
Program
 ↓
Process
 ↓
PCB
 ↓
Scheduling
 ↓
Context Switch
```

### Communication & Synchronization
```text
IPC
 ↓
Shared Memory / Message Passing
 ↓
Race Condition
 ↓
Critical Section
 ↓
Mutex / Semaphore / Monitor
 ↓
Producer-Consumer
Readers-Writers
Dining Philosophers
 ↓
Deadlock
```

### Deadlock
```text
4 Conditions
 ↓
Prevention / Avoidance / Detection / Recovery
```

### Memory
```text
Virtual Address
 ↓
MMU
 ↓
Paging
 ↓
Page Table
 ↓
TLB
 ↓
Virtual Memory
 ↓
Demand Paging
 ↓
Page Fault
 ↓
Page Replacement
 ↓
Thrashing
```

---

# 50. Final Memory Tricks

```text
READY   = waiting for CPU
WAITING = waiting for event/I/O

ZOMBIE  = child died first
ORPHAN  = parent died first

PAGE    = virtual
FRAME   = physical

TLB     = translation cache

FIFO    = oldest enters first → leaves first
LRU     = least recently used leaves

INTERNAL = waste inside
EXTERNAL = scattered outside

PREVENTION = break condition
AVOIDANCE  = stay safe

CONCURRENCY = interleaving
PARALLELISM = simultaneous execution
```

---

# 🎯 Final Mental Model

```text
OS manages resources
        ↓
Programs become processes
        ↓
Processes need CPU
        ↓
Scheduling decides who runs
        ↓
Context switching changes the running process
        ↓
Processes communicate using IPC
        ↓
Shared data creates race conditions
        ↓
Synchronization protects shared data
        ↓
Bad resource waiting can create deadlock
        ↓
Deadlock needs prevention/avoidance/detection/recovery
        ↓
Processes need memory
        ↓
MMU translates addresses
        ↓
Paging maps pages to frames
        ↓
Page table stores mappings
        ↓
TLB speeds translations
        ↓
Virtual memory keeps only needed pages in RAM
        ↓
Demand paging loads pages when needed
        ↓
Missing page → Page Fault
        ↓
RAM full → Page Replacement
        ↓
Too many faults → Thrashing
```

> **Deep learning:** Connected & Interactive README  
> **Fast revision:** This Short Notes README
