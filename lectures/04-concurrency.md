# 04 - Concurrency

18 September 2026 · Slides: [04-concurrency.pdf](../slides/04-concurrency.pdf) (83 pages) · [Course page](https://github.itu.dk/pages/OSC/web26/concurrency.html)

## Assigned reading

DiS = Dive into Systems.

| Reading | Sections | Required or background |
|---|---|---|
| Concurrent execution: DiS 13.2 | [13.2 Processes](https://diveintosystems.org/singlepage/#_processes)<br>[13.2.1 Multiprogramming and Context Switching](https://diveintosystems.org/singlepage/#_multiprogramming_and_context_switching)<br>[13.2.2 Process State](https://diveintosystems.org/singlepage/#_process_state)<br>[13.2.3 Creating (and Destroying) Processes](https://diveintosystems.org/singlepage/#_creating_and_destroying_processes)<br>[13.2.4 exec](https://diveintosystems.org/singlepage/#_exec)<br>[13.2.5 exit and wait](https://diveintosystems.org/singlepage/#_exit_and_wait) | Required |
| Concurrent execution: DiS 14.1-14.2 | [14.1 Programming Multicore Systems](https://diveintosystems.org/singlepage/#_programming_multicore_systems)<br>[14.1.1 The Impact of Multicore Systems on Process Execution](https://diveintosystems.org/singlepage/#_the_impact_of_multicore_systems_on_process_execution)<br>[14.1.2 Expediting Process Execution with Threads](https://diveintosystems.org/singlepage/#_expediting_process_execution_with_threads)<br>[14.2 Hello Threading! Writing Your First Multithreaded Program](https://diveintosystems.org/singlepage/#_hello_threading_writing_your_first_multithreaded_program)<br>[14.2.1 Creating and Joining Threads](https://diveintosystems.org/singlepage/#_creating_and_joining_threads)<br>[14.2.2 The Thread Function](https://diveintosystems.org/singlepage/#_the_thread_function)<br>[14.2.3 Running the Code](https://diveintosystems.org/singlepage/#_running_the_code)<br>[14.2.4 Revisiting Scalar Multiplication](https://diveintosystems.org/singlepage/#_revisiting_scalar_multiplication)<br>[14.2.5 Improving Scalar Multiplication: Multiple Arguments](https://diveintosystems.org/singlepage/#_improving_scalar_multiplication_multiple_arguments) | Required |
| Concurrency control: DiS 14.3-14.3.2 (stop before 14.3.3) | [14.3 Synchronizing Threads](https://diveintosystems.org/singlepage/#_synchronizing_threads)<br>[14.3.1 Mutual Exclusion](https://diveintosystems.org/singlepage/#_mutual_exclusion)<br>[14.3.2 Semaphores](https://diveintosystems.org/singlepage/#_semaphores) | Required |
| Concurrency control: DiS 14.6 | [14.6 Thread Safety](https://diveintosystems.org/singlepage/#_thread_safety)<br>[14.6.1 Fixing Issues of Thread Safety](https://diveintosystems.org/singlepage/#_fixing_issues_of_thread_safety) | Required |
| DiS 14.3.3 | [14.3.3 Other Synchronization Constructs](https://diveintosystems.org/singlepage/#_other_synchronization_constructs) | Background (lecture source, non-syllabus) |

The course page also has a long optional "More" list (lock-free programming, memory barriers, OpenMP, Intel manuals and others); none of it is syllabus.

Exercises named on the course page: [13.2.1 processes](https://diveintosystems.org/practice/exercises-11.html), [13.2.5 fork timeline](https://diveintosystems.org/exercises/early-access-processes-question.html#fork-timeline-default), [14.1.1 thread race](https://diveintosystems.org/exercises/early-access-threading-question.html#threading_race), [14.1.2 mutex](https://diveintosystems.org/exercises/early-access-threading-question.html#threading_mutex).

## Where to find it

| Concept | Slides (page numbers) | Book section(s) | In short |
|---|---|---|---|
| Concurrency vs. parallelism | 3, 53 | [14.1.1 The Impact of Multicore Systems on Process Execution](https://diveintosystems.org/singlepage/#_the_impact_of_multicore_systems_on_process_execution), [13.2.1 Multiprogramming and Context Switching](https://diveintosystems.org/singlepage/#_multiprogramming_and_context_switching) | Concurrent: lifetimes overlap, possibly by taking turns on one core. Parallel: running at the same instant. |
| Timesharing, time slice | 5 | [13.2.1 Multiprogramming and Context Switching](https://diveintosystems.org/singlepage/#_multiprogramming_and_context_switching) | The OS gives each process short turns, e.g. 10 ms, so all seem to run at once. |
| Context switch | 6 | [13.2.1, Context Switching](https://diveintosystems.org/singlepage/#_context_switching) | Save the running process's registers and state, restore another's. Hardware must save at least the PC. |
| Schedulers: FIFO, SJF, STCF, RR | 7 | slides only | FIFO and SJF let a long first job block others; STCF has good turnaround; RR has good response. |
| Preemptive vs. cooperative multitasking | 7 | [13.2.1 Multiprogramming and Context Switching](https://diveintosystems.org/singlepage/#_multiprogramming_and_context_switching) (time slices only) | Preemptive: a timer interrupt ends the slice. Cooperative: the process must give up the CPU itself. |
| Process states | 8, 14, 24, 41, 45 | [13.2.2 Process State](https://diveintosystems.org/singlepage/#_process_state) | Ready ↔ Running → Blocked → Ready; Running → Exited. Blocked never goes straight to Running. |
| Process and its context | 10 | [13.2 Processes](https://diveintosystems.org/singlepage/#_processes), [13.2.2 Process State](https://diveintosystems.org/singlepage/#_process_state) | Program text + data + kernel-side context: registers, PTBR, open files, state, signal handlers. |
| `fork` | 11-13 | [13.2.3, fork](https://diveintosystems.org/singlepage/#_fork) | Called once, returns twice: 0 in the child, child's PID in the parent, -1 on failure. |
| Output order after `fork` | 14-16 | [13.2.3, fork](https://diveintosystems.org/singlepage/#_fork) | Order is fixed inside each process, but the two processes interleave freely. |
| `exec` | 17-21 | [13.2.4 exec](https://diveintosystems.org/singlepage/#_exec) | Replaces the calling process's text, data and stack; returns only if it fails. PID stays the same. |
| `exit`, zombie | 22-27 | [13.2.5 exit and wait](https://diveintosystems.org/singlepage/#_exit_and_wait) | An exited process stays as a zombie in OS tables until its parent reaps it. |
| Orphan, `init`, double fork | 28-33 | [13.2.5 exit and wait](https://diveintosystems.org/singlepage/#_exit_and_wait), [13.2.3 Creating (and Destroying) Processes](https://diveintosystems.org/singlepage/#_creating_and_destroying_processes) | If the parent exits first, `init` (top of the hierarchy) inherits and reaps the child. |
| `wait`, reaping | 34-49 | [13.2.5 exit and wait](https://diveintosystems.org/singlepage/#_exit_and_wait) | Blocks until a child exits, reaps it, returns its PID, and stores why it ended in `status`. |
| Signals | 50 | [13.2.5 exit and wait](https://diveintosystems.org/singlepage/#_exit_and_wait), [13.4.1 Signals](https://diveintosystems.org/singlepage/#_signals) (extra) | Interrupt-like notices to a process: SIGFPE, SIGSEGV, SIGKILL, SIGINT, SIGCHLD. Most handlers can be replaced. |
| Thread: private vs. shared | 52, 58-59 | [14.1.2 Expediting Process Execution with Threads](https://diveintosystems.org/singlepage/#_expediting_process_execution_with_threads) | Private: ID, registers, PC, SP, stack. Shared: code, data, heap, open files, handlers. |
| Logical concurrency | 53 | [14.1.1 The Impact of Multicore Systems on Process Execution](https://diveintosystems.org/singlepage/#_the_impact_of_multicore_systems_on_process_execution) | Two flows are concurrent if they overlap in time, otherwise sequential. |
| Pthreads: create, join, exit | 54-56 | [14.2.1 Creating and Joining Threads](https://diveintosystems.org/singlepage/#_creating_and_joining_threads), [14.2.2 The Thread Function](https://diveintosystems.org/singlepage/#_the_thread_function) | `pthread_create` starts a function; `pthread_join` waits for it; `exit()` ends every thread. |
| Passing arguments to threads | 55, 61 | [14.2.5 Improving Scalar Multiplication: Multiple Arguments](https://diveintosystems.org/singlepage/#_improving_scalar_multiplication_multiple_arguments), [14.2.2 The Thread Function](https://diveintosystems.org/singlepage/#_the_thread_function) | Thread function takes and returns `void *`; use a struct for several values. |
| Which variables are shared? | 57, 61-62 | [14.1.2 Expediting Process Execution with Threads](https://diveintosystems.org/singlepage/#_expediting_process_execution_with_threads) (partly) | Shared if and only if more than one thread references the same instance; also stack data reached through a pointer. |
| Globals, static locals, locals | 60 | [14.1.2 Expediting Process Execution with Threads](https://diveintosystems.org/singlepage/#_expediting_process_execution_with_threads) (partly) | Global and static local: one instance in total. Ordinary local: one per thread stack. |
| Thread-local storage | 63 | slides only | `__thread` gives every thread its own copy of the variable. |
| Thread safety, four unsafe classes | 64 | [14.6 Thread Safety](https://diveintosystems.org/singlepage/#_thread_safety), [14.6.1 Fixing Issues of Thread Safety](https://diveintosystems.org/singlepage/#_fixing_issues_of_thread_safety) | Unsafe: unprotected shared data; state kept between calls; returns pointer to static; calls unsafe functions. |
| Reentrant function | 65 | [14.6 Thread Safety](https://diveintosystems.org/singlepage/#_thread_safety) (defined differently) | Course definition: touches no shared variables, so it is always thread-safe and needs no locks. |
| Race, deadlock, livelock, starvation | 67 | [14.3 Synchronizing Threads](https://diveintosystems.org/singlepage/#_synchronizing_threads), [14.3.1 Mutual Exclusion](https://diveintosystems.org/singlepage/#_mutual_exclusion) (races, deadlock); rest slides only | Race: result depends on scheduling. Deadlock: all wait on each other. Livelock: busy but no progress. |
| Data race, read-modify-write | 68-69 | [14.3 Synchronizing Threads](https://diveintosystems.org/singlepage/#_synchronizing_threads) | `x++` is read, add, write; another thread can act in between and an update is lost. |
| Critical section, mutual exclusion | 70-71 | [14.3 Synchronizing Threads](https://diveintosystems.org/singlepage/#_synchronizing_threads), [14.3.1 Mutual Exclusion](https://diveintosystems.org/singlepage/#_mutual_exclusion) | Code using the shared resource; every thread must hold the *same* lock around it. |
| Mutex in C | 72 | [14.3.1 Mutual Exclusion](https://diveintosystems.org/singlepage/#_mutual_exclusion) | `pthread_mutex_lock`, `pthread_mutex_unlock`; `trylock` returns instead of blocking. |
| Why a plain flag is not a lock | 73-74 | slides only | Testing and setting are two steps, so two threads can both see it open. |
| Compare-and-swap, spinlock | 75 | slides only | `cas(&v, old, new)` atomically: if `v==old`, set `new` and return true. Looping on it is a spinlock. |
| Mutex in the OS (futex) | 76 | slides only | Failed attempt: system call, thread becomes blocked. Unlock: wakes a waiter to ready. No spinning. |
| Semaphore | 77 | [14.3.2 Semaphores](https://diveintosystems.org/singlepage/#_semaphores) | Counter: `sem_wait` takes one or blocks at 0, `sem_post` adds one; any thread may post. |
| Condition variable | 78 | [14.3.3, Condition Variables](https://diveintosystems.org/singlepage/#_condition_variables) (extra) | `pthread_cond_wait` releases the mutex, sleeps, retakes it. Always re-check in a `while`. |
| Signal vs. broadcast | 78 | [14.3.3, Broadcasting](https://diveintosystems.org/singlepage/#_broadcasting) (extra) | `signal` wakes at least one waiter, `broadcast` wakes all. |
| Barrier (thread synchronisation) | 79 | [14.3.3, Barriers](https://diveintosystems.org/singlepage/#_barriers) (extra) | Threads wait until `count` of them have arrived, then all go on. |
| Read-write lock | 80 | slides only | Many readers or one writer. A reader blocks only on a writer; a writer blocks on anyone. |
| Monitor | 81 | slides only | Object whose methods take its lock, so only one thread is active inside. |
| Atomic instructions, memory barrier | 82 | [14.3 Synchronizing Threads](https://diveintosystems.org/singlepage/#_synchronizing_threads) (atomicity only) | Fetch-and-add, compare-and-swap, test-and-set; a fence keeps earlier operations before later ones. |
| Summary | 83 | [14.8 Summary](https://diveintosystems.org/singlepage/#_summary_7) (extra) | Threads share memory, sharing causes races, locks prevent them, atomic hardware makes locks possible. |

## Formulas and procedures

**Count processes and prints with `fork`**

- k unconditional `fork()` calls in a row give 2^k processes.
- `if (fork())` is taken by the parent; the `else` branch by the child. So each `if (fork()) P else Q` prints P once and Q once *per process that reaches it*.
- Method: write how many processes reach each line; double after every `fork`; halve for each branch of `if (fork())`.

2025 Q23, worked: `fork()` gives 2 processes. `if (fork())` has 2 parents, so A × 2, and 4 processes go on. The next `if (fork())` gives B × 4 and C × 4, and 8 processes go on, so D × 8.

**Is this output order possible?**

1. Draw one line per process, with prints in program order. Draw an arrow down at `fork` and an arrow back from the child's exit to the parent's `wait`.
2. Nothing in a child comes before the parent's prints from before the `fork`.
3. Nothing after `wait` comes before all of the reaped child's prints.
4. Everything else may interleave.
5. Check values too: after `fork` each process has its own copy of the variables.

**Find possible results of a race**

1. Split each statement into load, compute, store.
2. Keep the order inside each thread; interleave freely between threads.
3. Look for a store based on an old load: that is the lost update.
4. For "which state is *not* possible": run each option backwards and find the branch that would be needed.

Slides 68-69 example (x=6, y=0; foo: `x++; y=x;` bar: `y++; x+=3;`), final values:

| Order (f = foo step, b = bar step) | x | y |
|---|---|---|
| ffbb | 10 | 8 |
| bbff, fbbf, bfbf | 10 | 10 |
| bffb, fbfb | 10 | 7 |
| only with non-atomic statements, e.g. | 7 | 7 |
| | 10 | 1 |
| | 9 | 7 |

**Locks**

- Critical section = from the first read of the shared variable that a decision or update depends on, to the last write. Include the `if` test, not only the assignment.
- Deadlock from two locks: thread 1 holds A and wants B while thread 2 holds B and wants A. Avoid by always taking locks in the same order, or by not holding two at once.

**Spinlock with compare-and-swap** (1 = open, 0 = taken)

```c
void lock(void)   { while (!cas(&open, 1, 0)) {} }
void unlock(void) { open = 1; }
```

**Condition variable pattern**

```c
/* waiting thread */                      /* signalling thread */
pthread_mutex_lock(&m);                   pthread_mutex_lock(&m);
while (!ready)                            ready = 1;
    pthread_cond_wait(&c, &m);            pthread_cond_signal(&c);
/* use the data */                        pthread_mutex_unlock(&m);
pthread_mutex_unlock(&m);
```

**Semaphore initial value.** The POSIX signature is `sem_init(sem_t *s, int pshared, unsigned value)`.

| Goal | Call |
|---|---|
| Works like a mutex, threads of one process | `sem_init(&s, 0, 1)` |
| Starts locked | `sem_init(&s, 0, 0)` |
| Pool of 47 | `sem_init(&s, 0, 47)` |

**Shared or private?**

| Where it lives | Instances | Shared? |
|---|---|---|
| Global | 1 | if more than one thread uses it |
| `static` local | 1 | if more than one thread runs the function |
| Local | 1 per thread | only if another thread gets a pointer to it |
| `__thread` | 1 per thread | no, unless a pointer is passed on |
| `malloc`ed block | 1 per call | if more than one thread has the pointer |

## Exam questions on this

Files: [2025 exam](../exams/osc25-exam.pdf), [2025 solution](../exams/osc25-exam-solution.pdf), [2024 mock](../exams/osc24-mock.pdf), [2024 mock solution](../exams/osc24-mock-solution.pdf), [2025 re-exam](../exams/osc25-re-exam.pdf).

| Exam | Question | Asks | Concept | Official answer |
|---|---|---|---|---|
| 2025 | Q3 | Minimum hardware support for context switching | Context switch (slide 6) | D, save the PC on interrupt |
| 2025 | Q4 | State of the running process after a timer interrupt | Process states (slide 8) | B, ready |
| 2025 | Q5 | Which memory do processes share by default? | Processes vs. threads | D, none of it |
| 2025 | Q6 | What is private to each thread? | Thread-local storage (slides 58-63) | A, thread-local storage |
| 2025 | Q7 | How does an atomic read-modify-write help against races? | Atomic instructions (slides 75, 82) | D, it prevents or detects a concurrent update |
| 2025 | Q9 | How are several cores used? | Scheduling on multicore (more in lecture 06) | C, each core runs the kernel, which picks from a shared pool |
| 2025 | Q10 | When may a call be moved out of a loop? | Reentrant functions (slide 65; optimization in lecture 07) | B, the function is reentrant |
| 2025 | Q23 | How often are A, B, C, D printed after several forks? | `fork` | A 2, B 4, C 4, D 8 |
| 2025 | Q24 | Behaviour of `while(1) { if (!fork()) break; }` | Zombies: children exit, parent never waits | B, endlessly many zombies |
| 2025 | Q25 | Which final state of two racing threads is impossible? | Race analysis | D (x=5, y=5, y=-3) |
| 2025 | Q26 | What are the critical sections in Q25? | Critical section | C, the whole `if` in both threads |
| 2024 mock | threads (a) | Possible outputs of three unsynchronised threads adding to `s` | Lost updates | 15, 3, 9, 12 (not 30) |
| 2024 mock | threads (b) | Which variables need a mutex? | Shared and written | `k` and `s` |
| 2024 mock | processes | Which of four outputs are possible? | `fork`, `wait` | Options 1 and 4 |
| 2024 mock | miscellaneous (b) | P2 reads an address where P1 stored data | Private address spaces | Reads its own mapped page, or gets a segmentation fault |
| 2024 mock | miscellaneous (c) | How do other processes get to run? | Preemption | An interrupt at regular intervals switches to the kernel |
| 2024 mock | miscellaneous (d) | How to make an instruction atomic? | LOCK prefix (not in this deck; see lecture 06, p91) | A special instruction modifier that locks the memory bus |
| 2025 re-exam (oral) | Topic 3, Concurrency | Context switch, schedulers, states, threads, races, critical sections, LOCK prefix, CAS, mutex, semaphore, condition variable | All of the above | No written solution |

Reasoning behind two answers (not from the solution sheets):

- Q25 D: y = -3 needs thread 2 to compute 2 - 5, but that branch runs only if x ≤ 2 was read, and x is never below 5.
- Mock threads (a): the threads add at most 3, 6 and 9, so 18 is the maximum and any lost update lowers it. 30 cannot happen.

## Easy to mix up

- **Reentrant: course vs. book.** Slide 65 uses "accesses no shared variables", which makes reentrant a *subset* of thread-safe. Book 14.6 says the opposite direction: all thread-safe code is re-entrant, but not the reverse. Use the slide definition at the exam (2025 Q10).
- **`sem_init(&s, 1, 0)`.** Slide 77 and book 14.3.2 read this as "one resource, shared within the process". In POSIX the second argument is the process-shared flag and the third is the value, so this call means *shared between processes, starts at 0*. Usual call: `sem_init(&s, 0, 1)`.
- **Zombie vs. orphan.** Zombie: the child has exited, the parent has not reaped it. Orphan: the parent has exited, the child is inherited by `init`.
- **`fork` returns 0 to the child, not to the parent.** `if (fork())` is therefore the parent's branch.
- **Ready vs. blocked.** Time slice over: ready. Waiting for I/O, `wait` or a mutex: blocked.
- **`exit()` vs. `return` in a thread.** `exit()` ends the whole process; `return` or `pthread_exit()` ends only that thread (but `return` from `main` ends the process).
- **Barrier vs. memory barrier.** Slide 79 is a meeting point for threads; slide 82 is an instruction that orders memory operations.

Slide errors and typos:

- 39-49: "parent never returns to here" should say *child*; the child's code was replaced by `exec`.
- 50: `kill 12345` sends SIGTERM by default; SIGKILL needs `kill -9`. The default action for SIGCHLD is to ignore it; the parent must call `wait` to reap.
- 51: "fork, exec, exit, wait" is the process API; threads use the Pthreads functions on 54.
- 55: `*thread(void)(void *vargp)` should be `*thread(void *vargp)`, and the last `pthread_create("...")` should be `printf`.
- 75: `$rcx` and `$rax` should be `%rcx` and `%rax`.
- 80: `pthread_rwlock_unlock` is labelled "destroy", but it releases the lock.
