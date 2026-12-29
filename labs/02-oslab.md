# oslab - threads in Pintos

Worth up to **15** theory points at the exam, more than any other lab. Lab pages: [Pintos threads](https://github.itu.dk/pages/elpo/Pintos_OS/book/lab2/oslab/threads/) (ITU login). All labs: [overview](README.md).

**Full explanation from scratch:** [Threads inside the kernel](../explanations/lab-2-oslab.md). This page is the short version.

**Contents:** [What the lab is about](#what-the-lab-is-about) | [The theory in simple words](#the-theory-in-simple-words) | [Where to find it](#where-to-find-it) | [Likely theory questions (guesses)](#likely-theory-questions-guesses) | [Easy to mix up](#easy-to-mix-up)

## What the lab is about

**Pintos** is a small operating system for teaching. It runs on a simulated 32-bit PC with one CPU. In this lab you change its *kernel*, not a normal program.

- **Task 1, alarm clock.** `timer_sleep(ticks)` lets a thread sleep. The version you get checks the clock again and again. Replace this with real sleeping.
- **Task 2, priority scheduling.** The thread with the highest priority must run. This includes waiting for locks, semaphores and condition variables, and **priority donation** for locks.
- Task 3, a more advanced scheduler (MLFQS), is optional.

To pass, 18 tests must succeed: 6 for the alarm clock and 12 for priorities.

*What it teaches:* thread states, context switches, interrupts, synchronisation and scheduling, seen from the inside.

## The theory in simple words

### Threads and their states

A thread in Pintos is in one of four states:

```text
            chosen by the scheduler
   READY  -------------------------->  RUNNING  ------>  DYING
     ^    <--------------------------     |
     |      time is up, or it yields      |
     |                                    |
     +-----------  BLOCKED  <-------------+
       somebody            it waits for
       unblocks it         something
```

- **READY** threads are in the *ready list*. The scheduler picks one from it.
- **BLOCKED** threads are not in the ready list, so they cost no CPU time. They cannot wake themselves. Somebody else must call `thread_unblock`.
- After waking up, a thread is READY, **not** RUNNING. It must wait for its turn.

### Busy-waiting or sleeping

**Busy-waiting** means asking "is it time yet?" again and again. Even if the thread gives up the CPU after each question, it stays READY. So it is chosen again and again, only to find that it is too early. Each time costs a context switch.

Sleeping properly means: note when to wake up, and **block**. The timer interrupt comes 100 times a second, so it can wake the threads whose time has come. Until then they use nothing.

- One tick = 1/100 second = **10 ms**. A time slice is 4 ticks = **40 ms**.
- `timer_sleep(25)` means *at least* 25 ticks, so about 250 ms. (It can be up to 10 ms less, because the first tick has already begun.) After that the thread is only READY. When it runs depends on the other threads.

### Interrupts

| | Internal | External |
|---|---|---|
| Comes from | the instruction that is running: a system call, a page fault, division by zero | a device: timer, keyboard, disk |
| When | synchronous: at that instruction | asynchronous: at any moment |
| Can `intr_disable` stop it? | no | yes, until interrupts are on again |

**An external interrupt handler must not sleep.** It is not a thread of its own. It borrows the thread that happened to be running. If it slept, that innocent thread would be stopped. And if it waited for a lock that this very thread holds, nobody could ever release it.

So a handler cannot take a lock. How do you then protect data that both a thread and a handler use? The *thread* turns interrupts off while it uses the data. Keep this time short, because no timer tick is handled meanwhile.

### Why turning interrupts off is enough here

With one CPU, a running thread loses the CPU in only two ways: an interrupt comes, or it gives up the CPU itself. With interrupts off, the first cannot happen. So a few lines with interrupts off are **atomic**. Pintos builds its semaphores this way, and builds locks on top of them.

With several CPUs this is not enough. Turning interrupts off on one CPU does not stop the others. Then you need atomic instructions, such as compare-and-swap.

### Semaphores, locks and condition variables

- **Semaphore:** a number that never goes below 0. *Down*: wait while it is 0, then subtract 1. *Up*: add 1, and wake one waiting thread.
- **Lock:** a semaphore that starts at 1, plus the name of its **holder**. Only the holder may release it. A thread that takes a lock it already holds would wait for itself, so that is an error in Pintos.
- **Condition variable:** waiting until something is true. *Wait* releases the lock and sleeps, as one step, and takes the lock again before it returns. *Signal* wakes one, *broadcast* wakes all.

**Why `while` and not `if`?** Between "you are woken" and "you run", another thread may run first and take the thing you waited for. So you must check again. For condition variables this is called **Mesa style**.

### Priorities

Priorities go from 0 (lowest) to 63 (highest). 31 is the default. The rules:

1. The READY thread with the highest priority runs.
2. If a thread with a higher priority becomes READY, it takes over **at once** (preemption).
3. Threads with the same priority take turns (round robin).
4. When a lock, semaphore or condition variable wakes one thread, it wakes the one with the highest priority.

**The weakness:** if a thread with high priority is always READY, threads with lower priority never run. This is **starvation**. Strict priorities allow it.

### Priority inversion

Three threads: L (low, 10), M (medium, 20), H (high, 30). There is one lock.

| Step | What happens | Who runs |
|---|---|---|
| 1 | L takes the lock | L |
| 2 | H arrives, wants the lock, and blocks | L |
| 3 | M arrives. 20 > 10, so M takes the CPU | M |
| 4 | L cannot run, so it cannot release the lock. H waits for as long as M wants to run | M |

M delays H, although H is more important and M does not even use the lock. This is **priority inversion**.

### Priority donation

The solution: while H waits, it *lends* its priority to L. Then L has 30, runs before M, finishes and releases the lock. L goes back to 10, and H runs.

**Rule.** Effective priority = the **largest** of the thread's own (base) priority and all the priorities donated to it. It is a maximum, **not a sum**: 5 donated to a thread with 3 gives 5, not 8. The donor keeps its own priority.

- **Several donations.** L (10) holds locks A and B. A thread with 30 waits for A, and one with 20 waits for B. L runs with 30. When it releases A, it goes to **20**, not 10, because the donation for B is still there. After B it is back at 10.
- **Nested donation.** H (30) waits for a lock held by M (20). M waits for a lock held by L (10). Then L must also get 30, or H still has to wait.
- **Changing the priority during a donation.** `thread_set_priority` changes the *base*. The effective priority is still the maximum.

Donation is only for locks. A semaphore has no holder, so nobody knows whom to help.

### Context switch and the thread's stack

Each thread has one page of 4 kB:

```text
4 kB  +---------------------------+
      | kernel stack              |
      |   grows down              |
      |        |                  |
      |        v                  |
      |                           |
      | magic (a fixed number)    |  the last field of struct thread
      | struct thread             |
0 kB  +---------------------------+
```

If the stack grows too far, it runs into `struct thread`. It hits `magic` first. Pintos checks this number, and finds the overflow because it has changed. So do not use big local arrays in the kernel.

At a switch, `switch_threads` pushes the registers of the old thread on its own stack, and stores its stack pointer in its `struct thread`. Then it loads the stack pointer of the new thread, pops its registers, and returns. It returns **as the new thread**. A brand-new thread has never been switched out, so Pintos builds stack frames for it that look as if it had been.

### Optimization barrier

The compiler does not know about interrupts. It may keep a variable in a register, so that a loop waiting for a change by the handler never sees it. It may also change the order of writes. `barrier()` tells the compiler to assume that all memory may have changed, and not to move memory operations across it.

## Where to find it

Slide numbers are PDF page numbers.

| Topic | Our explanation | Slides | Book section |
|---|---|---|---|
| Thread states | [4 Concurrency: The four states](../explanations/04-concurrency.md#the-four-states) | [04](../slides/04-concurrency.pdf) p8 | [13.2.2. Process State](https://diveintosystems.org/singlepage/#_process_state) |
| Timesharing and time slices | [4 Concurrency: Timesharing](../explanations/04-concurrency.md#timesharing) | [04](../slides/04-concurrency.pdf) p5, 7 | [13.2.1. Multiprogramming and Context Switching](https://diveintosystems.org/singlepage/#_multiprogramming_and_context_switching) |
| Context switch | [Lab 2: The context switch, step by step](../explanations/lab-2-oslab.md#3-the-context-switch-step-by-step), [4 Concurrency: Timesharing](../explanations/04-concurrency.md#timesharing), [3 Architecture: Switching between processes: the minimum](../explanations/03-architecture.md#switching-between-processes-the-minimum) | [04](../slides/04-concurrency.pdf) p6, [09 text](../slides/09-kernel-os-organization.txt) lines 419-433 (xv6) | [Context Switching](https://diveintosystems.org/singlepage/#_context_switching) |
| Who ends the turn: preemption, yield | [4 Concurrency: Who ends the turn?](../explanations/04-concurrency.md#who-ends-the-turn) | [04](../slides/04-concurrency.pdf) p7 | [Data Races](https://diveintosystems.org/singlepage/#_data_races) (a thread can be preempted at any time) |
| Round robin and other schedulers | [4 Concurrency: Schedulers](../explanations/04-concurrency.md#3-schedulers) | [04](../slides/04-concurrency.pdf) p7 | [Context Switching](https://diveintosystems.org/singlepage/#_context_switching) (says that scheduling is left to OS books) |
| Threads, private and shared data | [4 Concurrency: Threads](../explanations/04-concurrency.md#6-threads), [4 Concurrency: Which variables are shared?](../explanations/04-concurrency.md#which-variables-are-shared) | [04](../slides/04-concurrency.pdf) p52, 57-62 | [14.1.2. Expediting Process Execution with Threads](https://diveintosystems.org/singlepage/#_expediting_process_execution_with_threads) |
| Interrupts and the timer | [3 Architecture: From the device to the handler](../explanations/03-architecture.md#from-the-device-to-the-handler) | [03](../slides/03-architecture.pdf) p95-97, 102-103 | [13.1.2. Getting the OS to Do Something: Interrupts and Traps](https://diveintosystems.org/singlepage/#_getting_the_os_to_do_something_interrupts_and_traps) |
| Internal and external interrupts | [3 Architecture: Exceptions: when the program itself causes it](../explanations/03-architecture.md#exceptions-when-the-program-itself-causes-it) | [03](../slides/03-architecture.pdf) p101, 104-108 | [13.1.2. Getting the OS to Do Something: Interrupts and Traps](https://diveintosystems.org/singlepage/#_getting_the_os_to_do_something_interrupts_and_traps) |
| Turning interrupts off | [Lab 2: Protecting data inside the kernel](../explanations/lab-2-oslab.md#6-protecting-data-inside-the-kernel), [3 Architecture: Two modes](../explanations/03-architecture.md#two-modes) (one line: it is privileged) | not on the slides | not in the book; see the lab's reference guide |
| Busy-waiting against blocking | [4 Concurrency: The spinlock](../explanations/04-concurrency.md#the-spinlock), [4 Concurrency: Let the OS block the thread](../explanations/04-concurrency.md#let-the-os-block-the-thread) | [04](../slides/04-concurrency.pdf) p75-76 | [Condition Variables](https://diveintosystems.org/singlepage/#_condition_variables) (first paragraph) |
| Races and critical sections | [4 Concurrency: Races](../explanations/04-concurrency.md#7-races), [4 Concurrency: Critical sections, mutexes and deadlock](../explanations/04-concurrency.md#8-critical-sections-mutexes-and-deadlock) | [04](../slides/04-concurrency.pdf) p68-71 | [Data Races](https://diveintosystems.org/singlepage/#_data_races), [14.3.1. Mutual Exclusion](https://diveintosystems.org/singlepage/#_mutual_exclusion) |
| Atomic operations | [4 Concurrency: Atomic instructions](../explanations/04-concurrency.md#atomic-instructions) | [04](../slides/04-concurrency.pdf) p74-75, 82, [06](../slides/06-parallelism.pdf) p90-91 | [Data Races](https://diveintosystems.org/singlepage/#_data_races) (what "atomic" means; not the instructions) |
| Mutex, and how Pintos differs | [4 Concurrency: Let the OS block the thread](../explanations/04-concurrency.md#let-the-os-block-the-thread) | [04](../slides/04-concurrency.pdf) p76 (names Pintos) | [14.3.1. Mutual Exclusion](https://diveintosystems.org/singlepage/#_mutual_exclusion) |
| Semaphore | [4 Concurrency: Semaphore](../explanations/04-concurrency.md#semaphore) | [04](../slides/04-concurrency.pdf) p77 | [14.3.2. Semaphores](https://diveintosystems.org/singlepage/#_semaphores) |
| Condition variable, check again | [4 Concurrency: Condition variable](../explanations/04-concurrency.md#condition-variable) | [04](../slides/04-concurrency.pdf) p78 | [Condition Variables](https://diveintosystems.org/singlepage/#_condition_variables) |
| Deadlock, starvation | [4 Concurrency: Deadlock](../explanations/04-concurrency.md#deadlock), [4 Concurrency: Livelock and starvation](../explanations/04-concurrency.md#livelock-and-starvation) | [04](../slides/04-concurrency.pdf) p67 | [14.3. Synchronizing Threads](https://diveintosystems.org/singlepage/#_synchronizing_threads) |
| Priority scheduling | [Lab 2: Priority scheduling](../explanations/lab-2-oslab.md#8-priority-scheduling) | not on the slides | not in the book; see the lab pages |
| Priority inversion and donation | [Lab 2: Priority inversion and donation](../explanations/lab-2-oslab.md#9-priority-inversion-and-donation) | not on the slides | not in the book; see the lab pages |
| Barriers, `volatile` | [4 Concurrency: Memory barrier](../explanations/04-concurrency.md#memory-barrier), [2 C: volatile](../explanations/02-c.md#volatile) | [04](../slides/04-concurrency.pdf) p82, [02](../slides/02-c.pdf) p39 | not in the book |
| Stack growing down | [2 C: The stack frame](../explanations/02-c.md#the-stack-frame) | [02](../slides/02-c.pdf) p58-60 | [7.5. Functions in Assembly](https://diveintosystems.org/singlepage/#_functions_in_assembly) |
| Lists with the node inside | [syslab](01-syslab.md#the-list-node-inside-the-struct) | [02](../slides/02-c.pdf) p27 (plain linked list) | [2.7.5. Self-Referential Structs](https://diveintosystems.org/singlepage/#_self_referential_structs) |

## Likely theory questions (guesses)

> **These are guesses.** The course has not published questions about the labs. The questions follow the lab text and the style of the past exams. The answers are ours, not official ones.

**1. What is wrong with busy-waiting in `timer_sleep`, if the result is correct?**
It wastes CPU time. The thread stays READY and is chosen again and again, only to see that it is too early. A blocked thread uses no CPU.

**2. The original loop calls `thread_yield()`. Does a yield block the thread?**
No. It goes from RUNNING to READY, and can be chosen again at once. If it has the highest priority alone, strict priority scheduling chooses it every time, and the others never run.

**3. A sleeping thread's time is up. Which state does it go to?**
From BLOCKED to READY. It runs when the scheduler chooses it.

**4. The timer runs at 100 Hz. A thread calls `timer_sleep(30)`. How long does it sleep?**
30 × 10 ms = 300 ms. It can take longer before it runs. (Strictly, it is at least 30 *ticks*, and the first one has already begun, so it can be up to 10 ms less.)

**5. Why must the timer interrupt handler not take a lock?**
Taking a lock can mean sleeping, and a handler must not sleep. It borrows the interrupted thread. If that thread holds the lock, it can never release it: deadlock.

**6. May a handler call `sema_up`?**
Yes. *Up* never waits. *Down* may wait, so it is not allowed.

**7. A thread and an interrupt handler use the same list. How do you protect it?**
The thread turns interrupts off while it uses the list, for as short a time as possible. A lock does not work, because the handler cannot wait for it.

**8. Slide 76 of lecture 4 says that Pintos has a list of waiting threads, but no `cas` and no kernel/user distinction. Why does it not need them?**
The lab's threads already run in the kernel. They can change thread states directly, so no system call is needed to block. There is one CPU, so turning interrupts off makes a few lines atomic. That does the job of `cas`. (The slide only asks "why?". This is our answer.)

**9. Would turning interrupts off still protect the data on a computer with two CPUs?**
No. It stops interrupts on one CPU only. A thread on the other CPU can use the data at the same time. You need an atomic instruction, for example in a spinlock.

**10. Why does the code for `sema_down` wait with `while` and not with `if`?**
Waking up only makes the thread READY. Before it runs, another thread may bring the value back to 0. So it must check again.

**11. What is the difference between a lock and a semaphore that starts at 1?**
A lock has a holder, and only the holder may release it. Any thread may call *up* on a semaphore. Because of the holder, donation is possible for locks.

**12. What is priority inversion?**
A thread with high priority has to wait for one with lower priority. The usual case: L holds the lock that H needs, and M keeps L from running.

**13. A thread has base priority 12 and holds two locks. Threads with priority 40 and 25 wait, one for each lock. What is its effective priority? And after it has released the lock that the 40 waits for?**
First 40, the maximum. Then 25. After the second lock is released: 12.

**14. A thread has base 10, and 30 is donated to it. It calls `thread_set_priority(20)`. What happens?**
The base becomes 20. The effective priority stays max(20, 30) = 30. After the lock is released it is 20.

**15. Same situation, but it calls `thread_set_priority(50)`.**
The effective priority is max(50, 30) = 50 at once.

**16. H (50) waits for a lock held by M (30). M waits for a lock held by L (5). What are the effective priorities?**
All 50. The donation must follow the chain: H gives to M, and M gives to L.

**17. Does donation remove the waiting?**
No. H must still wait until L is finished with the lock. But threads like M can no longer make the wait longer.

**18. Does priority scheduling prevent starvation?**
No, it can cause it. A thread with low priority never runs if a higher one is always READY.

**19. A thread with priority 31 creates one with priority 40. What happens?**
The new thread takes over at once, because the highest priority must run.

**20. How does Pintos find a stack overflow in a thread?**
`struct thread` lies at the bottom of the same 4 kB page, and its last field is the number `magic`. A stack that grows too far overwrites it first. Pintos checks whether the number is still right.

**21. Where are the registers of a thread that is not running?**
On its own kernel stack. Its `struct thread` stores the stack pointer.

**22. Is a page fault stopped by turning interrupts off?**
No. It is an internal interrupt, caused by the instruction itself. Only external interrupts can be held back.

## Easy to mix up

- **Yield and block.** Yield: "I could go on, but others may go first" (READY). Block: "I cannot go on" (BLOCKED).
- **Unblock and run.** Unblocking puts a thread in the ready list. In the version you get, `thread_unblock` does not change who is running.
- **Maximum and sum.** Donations are never added together.
- **Base and effective priority.** You set the base. The scheduler uses the effective one.
- **Compiler barrier and memory barrier.** `barrier()` in Pintos only holds back the *compiler*. The memory barrier in lecture 4 also holds back the *CPU*.
- **Turning interrupts off and holding a lock.** The first stops everybody from running. The second only stops those who want the same lock. So use a lock when you can.
- **Pintos and your own PC.** Pintos is 32-bit with one CPU. The registers are `%eax`, `%esp` and so on, and a pointer is 4 bytes.
