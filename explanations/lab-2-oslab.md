# Threads inside the kernel, explained from scratch

This text is about the theory behind the second lab, oslab, where you work inside the small operating system Pintos. It builds on [Concurrency](04-concurrency.md) ("the fourth text"), and on [Interrupts](03-architecture.md#9-interrupts-and-exceptions) and [User mode and kernel mode](03-architecture.md#10-user-mode-and-kernel-mode) in the third text. There you *used* threads and locks. Here you see what they are made of. It ends with you working out, on paper, which thread runs next and why.

**Contents**

1. [One thread, one page](#1-one-thread-one-page)
2. [The four states in Pintos](#2-the-four-states-in-pintos)
3. [The context switch, step by step](#3-the-context-switch-step-by-step)
4. [Interrupts, ticks and time slices](#4-interrupts-ticks-and-time-slices)
5. [Waiting for time: ask again or sleep](#5-waiting-for-time-ask-again-or-sleep)
6. [Protecting data inside the kernel](#6-protecting-data-inside-the-kernel)
7. [How the tools are built on each other](#7-how-the-tools-are-built-on-each-other)
8. [Priority scheduling](#8-priority-scheduling)
9. [Priority inversion and donation](#9-priority-inversion-and-donation)
10. [MLFQS in brief (optional)](#10-mlfqs-in-brief-optional)
11. [Mixed exam-like questions](#11-mixed-exam-like-questions)
12. [All the rules in short](#all-the-rules-in-short)

**About the code.** Everything here about how Pintos works, the code and the sizes too, was checked in the *original*, public version, before any task is solved. The course's version may differ a little. In the code, `...` marks something left out. Pintos is **32-bit**: registers are `%eax`, `%esp` and so on, a pointer has 4 bytes, and arguments are passed **on the stack**.

---

## 1. One thread, one page

### What Pintos is

**Pintos** is a small operating system for teaching. It runs on a simulated 32-bit PC with **one CPU**. The threads in this text are **kernel threads**: they run the kernel's own code, in kernel mode, and share the kernel's memory. Each has its own stack and its own registers.

A pthread on Linux must make a system call to block. These threads *are* in the kernel, so they change the thread states themselves, with ordinary functions such as `thread_block`.

### A small room for each thread

On the floor of a small room lies a card with facts about the thread: its name, its state. From the ceiling, a pile of papers hangs down: its stack. Between them is only empty space.

The room is one **page**: 4 kB = 4096 bytes (`0x1000`). The card is a `struct thread`:

```text
0xc010b000  +---------------------------+  end of the page
            | stack of this thread      |
            |        |                  |
            |        v  grows down      |
            |                           |
            |      free space           |
            |                           |
0xc010a034  +---------------------------+
            | magic                     |  last field
            | elem, allelem             |  nodes for lists
            | priority                  |
            | stack                     |  saved stack pointer
            | name, status, tid         |
0xc010a000  +---------------------------+  start of the page
```

- `tid` is the thread's number, and `status` is its state.
- `stack` is only a pointer (4 bytes), not the stack itself. It holds the stack pointer while the thread is *not* running.
- `elem` is a list node inside the struct, as in [lab 1](lab-1-syslab.md#9-the-node-inside-the-struct). One is enough for two kinds of list: a READY thread is in the ready list, and a thread that waits for a semaphore is in that semaphore's list. It is never in both.

### Why no big arrays

How much room does the stack have? Add up the fields: `tid` 4, `status` 4, `name` 16, `stack` 4, `priority` 4, two list nodes of 8 each, `magic` 4. In the original, that is **52** bytes (`0x34`). So 4096 - 52 = **4044** bytes are left. A normal Linux program has about 8 MB.

So the local variable `char buf[4096];` can never fit. Even `int a[1000];` (4000 bytes) leaves almost nothing for function calls. Get big arrays from `malloc` instead, and avoid deep recursion.

### How an overflow is found: `magic`

If the stack grows too far, it runs into the card on the floor. It comes from above, so it first hits the *highest* field, which is the **last** one: `magic`.

1. When a thread is created, `magic` gets a fixed number, `0xcd6abf4b`.
2. The thread uses too much stack, and writes over it. Nothing happens yet!
3. Later, somebody calls `thread_current`. It checks `magic`, finds a wrong number, and stops the kernel with an error message.

**Watch out.**

- The overflow is **noticed**, not prevented, like with the [canary](02-c.md#buffer-overflow) in the second text. The error can come much later, in innocent code.
- The check can miss it. If a big array reaches past `magic`, but nobody writes to the part on top of it, the number is still right.

### Who am I?

Kernel code often needs "the thread that is running now". Pintos keeps no variable for it. But the running thread uses *its own* stack, so `%esp` points into its page. And the card is always at the start of that page.

**Rule.** Round `%esp` down to a multiple of 4096. In hex: replace the **last three digits by 000**.

**Example.** `%esp` is `0xc010af84`. So the `struct thread` is at `0xc010a000`.

### Check yourself

1. `%esp` is `0xc0123e58`. Where is the running thread's `struct thread`? With a struct of 52 bytes, how many bytes are free between it and the stack?
2. A classmate adds the field `int history[500];` to `struct thread`. How much room is left for the stack?

**Answers**

1. At `0xc0123000`. The offset is `0xe58` = 3672, and 3672 - 52 = **3620** bytes are free.
2. The struct grows by 2000 bytes to 2052. 4096 - 2052 = 2044 bytes.

---

## 2. The four states in Pintos

### Who makes each change?

These match the states in the [fourth text](04-concurrency.md#2-process-states):

| State | Meaning | In which list? |
|---|---|---|
| **RUNNING** | is on the CPU: one thread | none |
| **READY** | could run at once | the **ready list** |
| **BLOCKED** | waits for something | *not* the ready list; often a waiting list |
| **DYING** | has ended; its page will soon be freed | none |

The scheduler looks only at the ready list. So a BLOCKED thread costs no CPU time. Which function makes each change?

```text
 thread_create
      |
      v        thread_unblock               schedule
   BLOCKED ---------------------> READY ----------------> RUNNING ----------> DYING
      ^                             ^                      |   |  thread_exit
      |                             +---- thread_yield ----+   |
      |                                                        |
      +--------------------- thread_block ---------------------+
```

| Change | Function | Who calls it |
|---|---|---|
| (new) → BLOCKED → READY | `thread_create`, at its end `thread_unblock` | the creating thread |
| READY → RUNNING | `schedule` picks it | the thread that is *leaving* the CPU |
| RUNNING → READY | `thread_yield` | the thread itself, or the timer interrupt on its way out |
| RUNNING → BLOCKED | `thread_block` | **only the thread itself** |
| BLOCKED → READY | `thread_unblock` | **somebody else**: another thread or an interrupt handler |
| RUNNING → DYING | `thread_exit` | the thread itself, also when its function returns |

**Rule.** A thread can only block *itself*. And it can never wake itself, because it would have to run to do that.

### Yield or block?

You stand in a queue at the baker's.

- **Yield:** "Please go first, I will go to the back." You are still in the queue. → READY
- **Block:** "I cannot buy anything before my friend brings the money." You leave the queue and sit down. Somebody must fetch you. → BLOCKED

If a thread yields and nobody else is READY, it simply goes on.

### Unblock is not run

`thread_unblock(t)` only puts t in the ready list and sets its state to READY. The thread that called it **goes on running**.

**Example.** A runs, B is BLOCKED, and C is READY. The original scheduler takes the first thread in the ready list.

| What happens | A | B | C | Ready list |
|---|---|---|---|---|
| start | RUNNING | BLOCKED | READY | C |
| A calls `thread_unblock(B)` | **RUNNING** | READY | READY | C, B |
| A calls `thread_yield()` | READY | READY | RUNNING | B, A |
| C calls `thread_block()` | READY | RUNNING | BLOCKED | A |

B was woken in the second row, and ran only in the last. This gap explains the `while` in part 7.

### The idle thread

If *no* thread is READY, Pintos runs the **idle thread**. It executes `hlt`, an instruction that lets the CPU rest until the next interrupt. It is not in the ready list itself (except once, at the very start). So even a thread with the lowest priority goes before it.

### Check yourself

1. Which state does the thread get? (a) Its time slice is over. (b) It waits for a lock that somebody holds. (c) The lock is released, and it is woken. (d) Its function returns.

**Answers**

1. (a) READY. (b) BLOCKED. (c) READY. (d) DYING.

---

## 3. The context switch, step by step

### One desk, two workers

Two workers share one desk. When A must leave, A puts the open papers on A's *own* pile, and writes on A's card where the top of the pile is. Then B looks at B's card, finds B's pile, and takes the papers from the top. The desk looks exactly as B left it.

Desk = CPU registers. Pile = stack. Card = `struct thread`.

### Who does it?

`thread_yield`, `thread_block` and `thread_exit` all set the new state of the running thread, and then call `schedule`. Its main part is:

```c
  struct thread *cur = running_thread ();
  struct thread *next = next_thread_to_run ();
  struct thread *prev = NULL;
  ...
  if (cur != next)
    prev = switch_threads (cur, next);
  thread_schedule_tail (prev);
```

The *old* thread runs the scheduler itself, as its last act. Interrupts are off, so nobody disturbs the switch.

### switch_threads

This function is written in assembly. (The comments are ours. `pushl`, `movl` and `popl` work on 4 bytes.)

```asm
	pushl %ebx                      # 1. save on the OLD stack
	pushl %ebp
	pushl %esi
	pushl %edi
	mov thread_stack_ofs, %edx      # offset of the field "stack": 24
	movl SWITCH_CUR(%esp), %eax     # 2. cur->stack = %esp
	movl %esp, (%eax,%edx,1)
	movl SWITCH_NEXT(%esp), %ecx    # 3. %esp = next->stack
	movl (%ecx,%edx,1), %esp
	popl %edi                       # 4. load from the NEW stack
	popl %esi
	popl %ebp
	popl %ebx
	ret                             # 5. return, as the new thread
```

`SWITCH_CUR` is 20 and `SWITCH_NEXT` is 24: the places of the two arguments, seen from `%esp` after the four pushes.

**Rule.** The switch happens at **one instruction**: the one that loads `%esp`. From then on, the pops and the `ret` use the other thread's stack.

So A *called* `switch_threads`, but B *returns* from it. B called it long ago, when B was switched out. A's own call returns only when some thread, not necessarily B, switches back to A.

### A trace with two threads

A's page starts at `0xc010a000`, B's at `0xc010b000`. (We ran the original `switch_threads` in a small test program with these two pages.) A has called `switch_threads(A, B)`. After the four pushes, A's stack is:

```text
0xc010af9c   next = B
0xc010af98   cur = A
0xc010af94   return address, into schedule
0xc010af90   A's %ebx
0xc010af8c   A's %ebp
0xc010af88   A's %esi
0xc010af84   A's %edi        <- %esp
```

B was switched out earlier in the same way, and its card says `0xc010bf84`.

| Step | `%esp` | Page of | `stack` on A's card | `stack` on B's card |
|---|---|---|---|---|
| A enters `switch_threads` | `0xc010af94` | A | old value | `0xc010bf84` |
| after 4 pushes (16 bytes) | `0xc010af84` | A | old value | `0xc010bf84` |
| `%esp` saved on A's card | `0xc010af84` | A | **`0xc010af84`** | `0xc010bf84` |
| `%esp` loaded from B's card | **`0xc010bf84`** | **B** | `0xc010af84` | `0xc010bf84` |
| after 4 pops and `ret` (20 bytes) | `0xc010bf98` | B | `0xc010af84` | `0xc010bf84` |

Now `%esp` rounded down is `0xc010b000`: B is running.

**Watch out.** While a thread *runs*, the field `stack` on its card is old and has no meaning. The true value is in `%esp`.

### Why only four registers?

`switch_threads` is an ordinary function call. So the usual rules hold (see [Who saves the registers?](02-c.md#who-saves-the-registers)):

| Register (32-bit) | Where is it saved? |
|---|---|
| `%eax`, `%ecx`, `%edx` | caller-saved: the calling code has put them on its stack, if it still needs them |
| `%ebx`, `%ebp`, `%esi`, `%edi` | callee-saved: `switch_threads` pushes them on the thread's own stack |
| `%eip` (the PC) | on the stack: the return address of the `call` |
| `%esp` | on the card, in `struct thread` |

**Watch out.** What if the timer interrupts a calculation, when `%eax` is in use? Then the *interrupt entry code* first saves **all** the registers on the same stack. Only later comes the ordinary call of `switch_threads`. So the stack holds two layers.

### After the switch

`thread_schedule_tail(prev)` runs as the new thread. It sets the state to RUNNING and starts a new time slice. If the *old* thread is DYING, it frees the old thread's page.

The dying thread cannot do that itself: it needs its stack, in that page, until the last moment. It would saw off the branch it sits on.

### A brand-new thread

B has never run, so nothing is on its stack. But step 4 will pop four registers, and step 5 will `ret`. So `thread_create` prepares the stack **as if** B had been switched out before. That takes 11 × 4 = 44 bytes (`0x2c`):

```text
0xc010bffc   aux: the argument for your function
0xc010bff8   function: what the thread shall do
0xc010bff4   0  (a return address that is not used)
0xc010bff0   address of kernel_thread
0xc010bfec   0  (place of next, not used)
0xc010bfe8   0  (place of cur, not used)
0xc010bfe4   address of switch_entry
0xc010bfe0   %ebx = 0
0xc010bfdc   %ebp = 0
0xc010bfd8   %esi = 0
0xc010bfd4   %edi = 0        <- "stack" on B's card
```

The first switch to B goes like this:

1. `switch_threads` loads `%esp` = `0xc010bfd4`, pops four zeros, and "returns" to `switch_entry`.
2. `switch_entry` skips `cur` and `next`, calls `thread_schedule_tail`, and "returns" to `kernel_thread`.
3. `kernel_thread` turns interrupts on and calls `function(aux)`. When that returns, it calls `thread_exit`.

**Rule.** The scheduler can only "return into" a thread. So a new thread gets a faked past.

### Check yourself

1. Just before A pushes the two arguments for `switch_threads`, `%esp` is `0xc0205f00`. Which value is saved on A's card?

**Answers**

1. Arguments 8, return address 4, registers 16: together 28 = `0x1c` bytes less. `0xc0205ee4`.

---

## 4. Interrupts, ticks and time slices

### Your own mistake or the doorbell

You burn your hand on the pan: *you* did that, at exactly this moment. The doorbell rings: that comes from outside, at any time. Pintos has the same two kinds of interrupt:

| | Internal interrupt | External interrupt |
|---|---|---|
| Cause | the current instruction | a device |
| Examples | system call, page fault, division by zero | timer, keyboard, disk |
| Timing | **synchronous**: at that instruction | **asynchronous**: between any two instructions |
| Can `intr_disable` hold it back? | **no** | yes |
| May its handler sleep? | normally yes | **no** |

(The third text calls the internal ones *exceptions*.) `intr_disable` turns interrupts off on the CPU. You can postpone answering the door, but not the burn.

### Ticks and slices

The timer interrupts 100 times a second, like the stroke of a clock. A **tick** is one such stroke, and also the time between two of them.

- 1 tick = 1 s / 100 = **10 ms**
- 1 **time slice** = 4 ticks = **40 ms**. The count starts again at every switch.

**Example.** 6 equal threads always want to run. A has just ended its slice. The 5 others go first, so it is A's turn again after 5 × 40 = 200 ms = 20 ticks.

### The first tick has already begun

You walk past a church clock and decide to wait for 3 strokes. The last stroke was 4 ms ago, and they come every 10 ms:

```text
stroke        you start      stroke 1    stroke 2    stroke 3
0 ms          4 ms           10 ms       20 ms       30 ms
```

You wait 30 - 4 = 26 ms, not 30.

**Rule.** Pintos counts **strokes**, not milliseconds. n ticks last n × 10 ms if you start exactly at a stroke. If you start between two strokes, it is **up to one tick (10 ms) less**, because the first tick has already begun.

This holds for slices (30 to 40 ms) and for sleeping (part 5). In exam calculations, use 10 ms per tick, and mention this.

### How a tick becomes a thread switch

A runs, and B is READY with the same priority. The fourth tick of A's slice arrives:

| Step | What happens | On whose stack? |
|---|---|---|
| 1 | The CPU stops A between two instructions. It pushes A's PC and flags, and turns interrupts off | A |
| 2 | The entry code pushes A's other registers | A |
| 3 | The timer's handler counts the tick, and sees: 4 ticks used. It calls `intr_yield_on_return`, which only **sets a flag** | A |
| 4 | The handler returns. Pintos tells the interrupt controller "done", and then looks at the flag | A |
| 5 | The flag is set, so Pintos calls `thread_yield`. A becomes READY, and `switch_threads` goes to B | A → B |
| 6 | Later, somebody switches back to A. Its `thread_yield` returns, the registers are loaded, and `iret` continues A at its next instruction | A |

**Rule.** The handler does not switch threads. It *asks* for a switch, and the switch happens **on the way out**.

In the middle of the handler, the controller would still wait for its "done", and send no more timer interrupts. B could then run for ever.

### The handler is a guest

An external interrupt handler is **not a thread**. It borrows the thread that happened to be running: its stack, and its place on the CPU. What if the handler slept?

1. `thread_block` blocks "the running thread". That is innocent A, which waits for nothing.
2. Worse: say A holds lock K, and the handler wants K. The handler waits for A, but A cannot run before the handler is finished: a **deadlock**.

**Rule.** An external interrupt handler must never do anything that *can* wait. So `lock_acquire` is forbidden even if the lock is almost always free. And the handler must be quick, because all other devices wait for it.

| Function | In a handler? | Why |
|---|---|---|
| `lock_acquire`, `sema_down`, `cond_wait` | **no** | may sleep |
| `thread_block`, `thread_yield` | **no** | leave the CPU in the middle of the handler |
| `sema_up`, `thread_unblock` | yes | never wait |
| `sema_try_down` | yes | gives up instead of waiting |
| `intr_yield_on_return` | yes, and only there | only sets a flag |

**The usual team.** A thread asks the disk for data, and sleeps in `sema_down`. When the disk is ready, its handler calls `sema_up`.

### Check yourself

1. Interrupts are off. Can a page fault happen? Can a timer interrupt be handled?
2. Three equal threads always want to run. How long does one wait between two slices? Which share of the CPU does it get?

**Answers**

1. A page fault, yes. A timer interrupt has to wait until interrupts are on again.
2. 2 × 40 ms = 80 ms. One third.

---

## 5. Waiting for time: ask again or sleep

### How to read the timelines

All timelines in this text look like this, and follow the same assumptions:

```text
tick   0  1  2  3  4
runs   A  A  B  A  A
```

The box at tick 2 means the time from 2 to 3. B's last box is 2, so B is finished **at 3**. A small letter (`a`) means that the thread holds a lock.

**Assumptions.**

1. There is **one CPU**. Threads arrive, call `timer_sleep` and wake exactly at a stroke.
2. If a thread with a **strictly higher** priority becomes READY, it takes over **at once** (preemption).
3. Among **equals**, the one that has waited longest in the ready list goes first. A slice is 4 ticks.
4. A thread that loses the CPU, because it was preempted or its slice is over, goes to the **back** of its equals. It gets a new slice when it runs again. (The original `thread_yield` works this way.)
5. Checking, printing, locking and switching take no time.

Assumption 4 is a *choice*. Another system could let a preempted thread keep its place in front. We say so where an answer depends on it. **In an exam, write down your assumptions.**

### Two ways to wait for a train

Your train leaves in 10 minutes. You can walk to the clock again and again. Or you can sit down, and ask the station officer to wake you: the officer looks at the clock anyway.

The original `timer_sleep` walks to the clock:

```c
  int64_t start = timer_ticks ();

  ASSERT (intr_get_level () == INTR_ON);
  while (timer_elapsed (start) < ticks) 
    thread_yield ();
```

The result is right. But this is **busy-waiting**: the thread uses the CPU to find out that it has nothing to do. It yields, but it is never BLOCKED. It stays READY, and is picked again and again.

### What it costs

**Case 1: a worker W with the same priority.** At tick 0, S wants to sleep 10 ticks. W always has work.

```text
tick    0  1  2  3  4  5  6  7  8  9  10 11 12
runs    W  W  W  W  W  W  W  W  W  W  W  W  S
S asks  ?           ?           ?           yes
```

S gets the CPU at 0, 4 and 8 for nothing. Each useless visit costs two context switches: to S, and back. With real sleeping, the timeline is the same, but without the questions: S is READY at 10, and waits until W's slice is over at 12.

**Case 2: nobody else has work.** S is picked again *immediately*. If one round takes 1 microsecond (a rough guess, it depends on the machine), S asks a million times per second. With real sleeping, the idle thread lets the CPU rest.

**Case 3: strict priorities.** Now the READY thread with the highest priority must run. S has 40, W has 31. S sleeps 10 ticks and then works for 1:

```text
tick          0  1  2  3  4  5  6  7  8  9  10
runs (busy)   S  S  S  S  S  S  S  S  S  S  S     W gets 0 ticks
runs (sleep)  W  W  W  W  W  W  W  W  W  W  S     W gets 10 ticks
```

S yields, but it is still the best READY thread. So it is picked again.

**Rule.** With strict priorities, `thread_yield` gives the CPU away only if somebody *equal* is READY. (Somebody better would run already.)

### What real sleeping needs

| Question | Answer |
|---|---|
| Who wakes the thread? | not itself, but somebody who comes by regularly and knows the time: the **timer interrupt handler** |
| When? | at the first tick when its time has come |
| What must be remembered? | *which* threads sleep, and *until when* |

"Until when" is best stored as a point in time. At tick 1000, `timer_sleep(30)` means "wake me at tick 1030". That number never changes, but a count "30 left" would change at every tick.

The thread blocks **itself**. The handler wakes those whose time has come. That is allowed, because unblocking never waits.

**Watch out.** Noting "wake me at 1030" and blocking belong together. If the tick comes *between* them, the wake-up can be lost. Part 6 shows why.

### At least n ticks

**Rule.** After n ticks the thread is READY, not RUNNING. So `timer_sleep(n)` waits **at least n ticks**: n strokes, and then until the CPU is free for it.

**Example.** `timer_sleep(30)` is at least 30 ticks, so about 300 ms. As in part 4, up to 10 ms can be missing, if the first tick has already begun: more than 290 ms on a stopwatch. And it can be much more, if better threads are in the way.

**Example with two sleepers.** W (31) computes. At tick 0, S1 (40) and S2 (35) both call `timer_sleep(6)`. After waking, each computes for 2 ticks.

```text
tick   0  1  2  3  4  5  6  7  8  9  10 11
runs   W  W  W  W  W  W  S1 S1 S2 S2 W  W
```

At tick 6, *one* call of the handler makes **both** READY. S1 has the higher priority, so S2 gets the CPU two ticks later than it asked for.

**Watch out.** One tick can wake several threads, so all whose time has come must be woken. If two of them had the *same* priority, their order would depend on which the handler wakes first. State that as an assumption.

### Check yourself

1. The clock is at 200. X calls `timer_sleep(6)`, and one tick later Y calls `timer_sleep(5)`. When do they wake?
2. D has priority 20. The first thing it will do is `timer_sleep(3)`. W (31) starts at the same time and computes for 12 ticks. When does D wake up?

**Answers**

1. X at 206, Y at 201 + 5 = 206. The same tick.
2. Not at tick 3. D cannot even *call* `timer_sleep` before W ends at tick 12. So it wakes at tick 15.

---

## 6. Protecting data inside the kernel

### No interrupts, no surprise

A puts a thread into the ready list. Halfway through, a tick comes, and the switch goes to B. B also changes the ready list, but the arrows are only half connected. This is an ordinary [race](04-concurrency.md#7-races), inside the kernel itself.

A lock is itself built on the scheduler and its lists, so it cannot help here. We need something simpler.

On one CPU, a running thread can lose the CPU in only two ways:

1. An **interrupt** comes, and leads to a switch.
2. The thread gives it up **itself**: it yields, blocks or ends.

Turn interrupts off, and way 1 is closed.

**Rule.** On **one** CPU, code that runs with interrupts off, and does not block or yield, is **atomic**. (Code that calls `sema_down` is not atomic, because it may block there.)

### Put it back as you found it

You work for a moment in a dark room. When you leave, do you switch the light on? Not if it was dark when you came: somebody may still need the dark.

This is how Pintos reads the clock:

```c
  enum intr_level old_level = intr_disable ();
  int64_t t = ticks;
  intr_set_level (old_level);
```

`intr_disable` returns how it was before, and `intr_set_level` goes back to that. (Why protect a single read? `ticks` has 64 bits, but the CPU has 32. So it is read in **two** halves, and a tick could come between them.)

**What goes wrong with "just turn them on"?** `outer` turns interrupts off, and calls `inner`, which does the same:

| Step | If `inner` ends with `intr_enable` | If `inner` restores the old level |
|---|---|---|
| `outer` turns off | off | off |
| `inner` turns off | off | off; notes "was off" |
| `inner` ends | **on** | off |
| the rest of `outer` | **not protected** | protected |
| `outer` ends | on | on |

This nesting is real: `sema_up` calls `thread_unblock`, and both turn interrupts off.

### Why it must be short

While interrupts are off, no key, no disk and no tick gets through. The interrupt controller remembers only **one** waiting tick. If interrupts are off for 35 ms, 3 or 4 strokes fall in that time, but only one is counted afterwards. The clock is now wrong.

### Lock or interrupts off?

| | Interrupts off | Lock |
|---|---|---|
| Stops | **everybody**, also those who do not use the data | only those who want the same lock |
| Only threads share the data | works, but is a heavy tool | **the normal choice** |
| A thread and a handler share it | **the right choice** | no: the handler may not wait |

**Data shared by a thread and a handler.** The *thread* turns interrupts off while it uses the data. The handler does nothing special: external interrupts are already off while it runs.

### "Check, then sleep" must be one step

A thread wants to sleep until a handler reports an event:

| Step | Thread, with interrupts **on** (wrong!) | Handler |
|---|---|---|
| 1 | checks: has it happened? No | |
| 2 | | the event happens. Is anybody asleep? No, so nobody to wake |
| 3 | goes to sleep, **for ever** | |

This is a **lost wake-up**. With interrupts off from the check until the thread is asleep, step 2 cannot come in between. It comes afterwards, and finds the sleeper. That is why `thread_block` insists on `ASSERT (intr_get_level () == INTR_OFF);`.

**Watch out.** "If a thread sleeps with interrupts off, are they off for ever?" No. The next thread restores *its own* old level when it returns from the scheduler, and that is normally "on". A brand-new thread turns interrupts on in `kernel_thread`.

### With several CPUs

`intr_disable` stops interrupts on *this* CPU only. A thread on another CPU just goes on, and touches the same data. There you need an atomic instruction, as in a [spinlock](04-concurrency.md#the-spinlock).

### Two kinds of barrier

The handler changes the variable `ticks`. This code from Pintos waits for the next tick:

```c
  int64_t start = ticks;
  while (ticks == start)
    barrier ();
```

Without the `barrier ()`, the compiler reasons: "Nothing in this loop changes `ticks`. So I need to read it only once." We tried a loop like this with `gcc -O2`. Without the barrier, it became one jump to itself, for ever.

- `barrier()` is an **optimization barrier** (or compiler barrier). It tells the *compiler*: "All memory may have changed here. Read it again, and do not move reads and writes across this line."
- The [memory barrier](04-concurrency.md#memory-barrier) in the fourth text holds back the compiler **and the CPU**. You need it with several CPUs. With *one* CPU, `barrier()` is enough here, because a CPU sees its own memory operations in the right order.

**Watch out.** A barrier only keeps the order. It does **not** make anything atomic.

### Check yourself

1. A thread and the keyboard handler share a buffer. A student protects it with a lock. What can go wrong, if only the thread takes the lock? And if both do?

**Answers**

1. Only the thread: the handler can change the buffer in the middle of the thread's work. Both: the handler might have to wait. That puts the interrupted thread to sleep. If that thread holds the lock itself, it is a deadlock. Right: the thread turns interrupts off for a short time.

---

## 7. How the tools are built on each other

You know how to use these tools from the [fourth text](04-concurrency.md#10-other-tools-for-working-together). Now we look inside. Each floor stands on the one below:

```text
condition variable      a list of waiters, each with its own semaphore (0)
lock                    a semaphore that starts at 1, plus the holder
semaphore               a number, plus a list of waiting threads
interrupts off, thread_block, thread_unblock
```

### The semaphore

In Pintos, `sem_wait` is called `sema_down`, and `sem_post` is called `sema_up`. This is the inside of the original version, without the checks at the start (the two comments are ours):

```c
  old_level = intr_disable ();                  /* sema_down */
  while (sema->value == 0) 
    {
      list_push_back (&sema->waiters, &thread_current ()->elem);
      thread_block ();
    }
  sema->value--;
  intr_set_level (old_level);
```

```c
  old_level = intr_disable ();                  /* sema_up */
  if (!list_empty (&sema->waiters)) 
    thread_unblock (list_entry (list_pop_front (&sema->waiters),
                                struct thread, elem));
  sema->value++;
  intr_set_level (old_level);
```

The check, joining the list and going to sleep are one step, as in part 6. So no wake-up is lost.

**A trace.** The value is 0. A calls `sema_down`, and later B calls `sema_up`. Both have the same priority.

| Step | What happens | value | waiters | A |
|---|---|---|---|---|
| 1 | A sees 0, joins the list, blocks | 0 | A | BLOCKED |
| 2 | B takes A from the list and unblocks it | 0 | empty | READY |
| 3 | B adds 1, and goes on | 1 | empty | READY |
| 4 | A is picked. `thread_block` returns, *inside the loop* | 1 | empty | RUNNING |
| 5 | A checks again: 1. It leaves the loop and subtracts | 0 | empty | RUNNING |

**Watch out.** In step 2, A is woken *before* the 1 is there. That works, because `thread_unblock` does not switch at once. If A ran between steps 2 and 3, it would see 0 and go back to sleep. Then the 1 would arrive, and nobody would be woken for it.

### while, not if

Now a third thread C calls `sema_down` before A gets the CPU:

| Step | What happens | value |
|---|---|---|
| 1 | A sees 0, blocks | 0 |
| 2 | B: `sema_up`. A is READY | 1 |
| 3 | C runs first: `sema_down` sees 1, takes it | 0 |
| 4 | A is picked at last. `thread_block` returns | 0 |
| 5 with `while` | A checks again: 0. Back to sleep. **Right** | 0 |
| 5 with `if` | A does not check, and subtracts. **Wrong** | 0 - 1 |

With `if`, both A and C are past the semaphore, with only one place. And the value is `unsigned`, so 0 - 1 is not -1 but 4294967295.

**Rule.** `sema_up` does not *hand over* the 1 to the woken thread. It leaves it on the table. Whoever comes first takes it, so the woken thread must check again.

### The lock

A lock is a semaphore that starts at 1, plus the field `holder`:

- `lock_acquire`: `sema_down`, then holder = me.
- `lock_release`: holder = nobody, then `sema_up`.

| | Lock | Semaphore with 1 |
|---|---|---|
| Knows who has it? | yes: `holder` | no |
| Who may give it back? | only the holder; Pintos checks it | any thread, and handlers too |
| Can it be above 1? | no | yes, after an extra `sema_up` |
| If a thread takes it twice | Pintos stops with an error message | it waits for itself, for ever |
| Priority donation (part 9) | possible: we know whom to help | not possible |

**Method: which one?** The same thread takes it and gives it back: lock. One thread waits, and *another* thread or a handler reports: semaphore that starts at 0. (A handler cannot use a condition variable, because `cond_signal` needs the lock.)

### The condition variable

In the [fourth text](04-concurrency.md#condition-variable), an eater waits for a cake. How is `cond_wait` built? Its core:

```c
  sema_init (&waiter.semaphore, 0);
  list_push_back (&cond->waiters, &waiter.elem);
  lock_release (lock);
  sema_down (&waiter.semaphore);
  lock_acquire (lock);
```

Each waiting thread makes its **own** semaphore, starting at 0, like a waiting room where everybody has their own little bell. `cond_signal` takes *one* bell from the list and rings it, with `sema_up`. `cond_broadcast` rings all of them.

With one common bell, a thread that comes *later* could take the signal. With its own bell, exactly the chosen thread is woken.

**Can a wake-up get lost** between `lock_release` and `sema_down`? A signaller can come at exactly this moment:

| Step | Waiter | Signaller | bell |
|---|---|---|---|
| 1 | joins the list, releases the lock | | 0 |
| 2 | | takes the lock, bakes, signals: `sema_up` | 1 |
| 3 | `sema_down`: sees 1, goes straight on | | 0 |

Nothing is lost: the semaphore **remembers**. And before step 1, no signaller can come in, because the waiter still holds the lock.

**Watch out.** If *nobody* is in the list, a signal does nothing and is forgotten. A `sema_up` is remembered.

### Mesa style

**Mesa style** means: a signal is only a hint. The signaller keeps the lock and goes on. The woken thread becomes READY, and must first get the lock back. By then, things may have changed. So always:

```c
while (!condition)
    cond_wait (&cond, &lock);
```

In *Hoare style*, the woken thread gets the lock and runs at once, so `if` would be enough. Pintos and pthreads are Mesa style.

### Check yourself

1. A semaphore has value 0, and A and B wait. C calls `sema_up` three times, and neither A nor B runs in between. What are the value and the list then? And after A and B have run?
2. In `cond_wait`, what would go wrong if the thread went to sleep *without* releasing the lock?

**Answers**

1. Value 3, empty list. After both: 3 - 2 = 1.
2. The signaller needs the same lock. It could never come in, so nobody would ever signal.

---

## 8. Priority scheduling

### The emergency room

In an emergency room, the worst case goes first, not the first to arrive. Each Pintos thread has a priority from **0** (lowest) to **63** (highest). The default is **31**. The original version stores the number but ignores it. From here on, we describe how the scheduler *should* behave when the lab is done:

**Rules.**

1. The READY thread with the **highest** priority is picked.
2. If somebody with a **strictly higher** priority than the running thread becomes READY, it takes over **at once**. It does not wait for the next tick.
3. **Equal** priorities take turns: round robin, one slice each.
4. When a semaphore, lock or condition variable wakes one thread, it wakes the waiter with the **highest** priority, not the one that came first.

### When must the kernel compare?

The answer to "who is the best?" changes only at certain moments:

| Event | What must be compared |
|---|---|
| a thread is created | the new thread with the running one |
| a thread is unblocked, for example by `sema_up` or `lock_release` | the woken one with the running one |
| the running thread **lowers its own** priority | the running one with the best READY one |
| the running thread releases a lock, and a donation ends (part 9) | the same |

If the running thread blocks, yields or ends, the scheduler picks the best anyway.

**From an interrupt handler.** A handler wakes H (50) while a thread with 31 runs. The handler may not yield itself. So it only *asks*, and the switch comes on its way out (part 4). That is still "at once": the interrupted thread does not run one more instruction before it.

### Example 1: in which order is it printed?

`main` has priority 31. The new threads print one word and end.

```text
main:  print m1
       create A, priority 35       A: print a
       print m2
       create B, priority 25       B: print b
       print m3
       set own priority to 20
       print m4
```

**Method.** After every line that creates, wakes or changes a priority, stop and ask: *who is the best READY thread now?*

| Line | Best | Output |
|---|---|---|
| print m1 | main | m1 |
| create A (35) | A: 35 > 31, takes over at once | a |
| A ends | main | m2 |
| create B (25) | main: 25 < 31, B stays READY | m3 |
| set own to 20 | B: 25 > 20 | b |
| B ends | main | m4 |

Output: **m1 a m2 m3 b m4**.

### Example 2: a timeline

| Thread | Priority | Arrives | Needs |
|---|---|---|---|
| A | 20 | 0 | 4 ticks |
| B | 30 | 1 | 3 ticks |
| C | 25 | 2 | 2 ticks |

**Method.** Go from event to event: an arrival, an end, the end of a slice. At each event, choose the highest priority. Among equals, take the one that has waited longest.

```text
tick   0  1  2  3  4  5  6  7  8
runs   A  B  B  B  C  C  A  A  A
```

B interrupts A at 1. C arrives at 2, but 25 < 30, so it waits. B ends at 4, C at 6 and A at 9.

### Example 3: equals

X and Y both have 31, are READY at tick 0 in this order, and need 6 ticks each:

```text
tick   0  1  2  3  4  5  6  7  8  9  10 11
runs   X  X  X  X  Y  Y  Y  Y  X  X  Y  Y
```

Now Z (40) arrives at tick 2 and needs 1 tick:

```text
tick   0  1  2  3  4  5  6  7  8  9  10 11 12
runs   X  X  Z  Y  Y  Y  Y  X  X  X  X  Y  Y
```

**This answer depends on assumption 4.** X was preempted, so it goes behind Y, although it had 2 ticks left in its slice. If a preempted thread kept its place and the rest of its slice, it would be `X X Z X X Y Y Y Y X X Y Y`.

### Example 4: who is woken?

X (40), Y (50) and Z (45) wait for a semaphore with value 0. They came in this order. T (42) calls `sema_up` three times, and prints u1, u2, u3 after each. Each waiter prints its name and ends.

| Call | Best waiter | Then | Output |
|---|---|---|---|
| 1st | Y (50) | 50 > 42: Y takes over at once | Y u1 |
| 2nd | Z (45) | 45 > 42: Z takes over at once | Z u2 |
| 3rd | X (40) | 40 < 42: X is only READY, T goes on | u3 |
| T ends | | X runs | X |

Output: **Y u1 Z u2 u3 X**. The order of arrival does not matter.

With a condition variable it is the same: `cond_signal` must ring the bell of the waiter with the highest priority. That thread then also needs the lock before it can go on.

**Watch out.** A priority can change *while* a thread waits. What counts is its value at the moment of waking.

### The price: starvation

If a thread with 40 always has work, a thread with 31 **never** runs. This is [starvation](04-concurrency.md#livelock-and-starvation). Strict priorities do not prevent it, they cause it. Time slices do not help, because they only share between *equals*.

### Check yourself

1. `main` (31) does: print a, create X (31), print b, create Y (50), print c, end. X prints x, and Y prints y. What is printed? Does it depend on an assumption?
2. Draw the timeline. When does each thread finish?

| Thread | Priority | Arrives | Needs |
|---|---|---|---|
| P | 10 | 0 | 5 ticks |
| Q | 40 | 1 | 3 ticks |
| R | 25 | 2 | 6 ticks |
| U | 25 | 3 | 5 ticks |

**Answers**

1. **a b y x c**. X is only equal, so it waits. Y preempts `main`, and `main` goes to the back, *behind* X. Yes: if a preempted thread kept its place in front, it would be a b y c x.
2. Q ends at 4, R at 14, U at 15 and P at 19:

```text
tick   0  1  2  3  4  5  6  7  8  9  10 11 12 13 14 15 16 17 18
runs   P  Q  Q  Q  R  R  R  R  U  U  U  U  R  R  U  P  P  P  P
```

---

## 9. Priority inversion and donation

### The van in the narrow street

An ambulance (H) is behind a slow van (L) in a narrow street. H must wait until L has driven out. But now L stops at a crossing, and lets a hundred ordinary cars (M) go first. The ambulance waits for cars that are not even in its street.

**Priority inversion:** a thread with high priority has to wait for one with lower priority. It gets bad when a *third* thread keeps the lower one from running.

### The timeline

There is one lock, K.

| Thread | Priority | Arrives | Does |
|---|---|---|---|
| L | 10 | 0 | 1 tick, takes K, 3 ticks with K, releases K, 1 tick |
| H | 30 | 2 | 1 tick, takes K, 1 tick with K, releases K, ends |
| M | 20 | 3 | 5 ticks, never uses K |

**Without donation** (small letter: the thread holds K):

```text
tick   0  1  2  3  4  5  6  7  8  9  10 11
runs   L  l  H  M  M  M  M  M  l  l  h  L
                |                    |
                H wants K: blocks    L releases K
```

At tick 3, H blocks. L (10) and M (20) are READY, so M runs. L gets no CPU, so it cannot release K, so H cannot go on. H ends at **11**.

And if M needs 100 ticks instead of 5? Then H ends at **106**. There is no limit, although M does not use the lock.

### Donation

The ambulance *lends* its siren to the van. Now everybody lets the van pass. It leaves the street, and gives the siren back.

**Priority donation:** while H waits for a lock, the **holder** of that lock runs with H's priority.

**With donation:**

```text
tick   0  1  2  3  4  5  6  7  8  9  10 11
runs   L  l  H  l  l  h  M  M  M  M  M  L
                |     |
                |     L releases K, back to 10; H takes over at once
                H blocks and donates: L has 30
```

H ends at **6** instead of 11. And it is 6 however long M is.

**Watch out.** Donation does not remove the wait. H still waits 2 ticks, for the rest of L's work with the lock.

### Base and effective

Each thread now has two numbers:

- **Base priority:** its own, set when it was created or with `thread_set_priority`.
- **Effective priority:** what the scheduler uses.

**Rule.** Effective priority = the **maximum** of the base, and the *effective* priorities of all threads that wait for a lock which this thread holds.

It is a maximum, **not a sum**. Base 3, donated 5: effective 5, not 8. The donor keeps its own priority.

**Method.** Make a table: base, holds, waits for, effective. Fill in "effective" first for the threads that hold no lock: there it is just the base. Then follow "waits for" to the holder, and take the maximum. If things change over time, a first column says when.

### Example A: several locks

T holds three locks, and somebody waits for each.

| Thread | Base | Holds | Waits for | Effective |
|---|---|---|---|---|
| P | 22 | - | A | 22 |
| Q | 40 | - | B | 40 |
| R | 33 | - | C | 33 |
| **T** | 15 | A, B, C | - | max(15, 22, 40, 33) = **40** |

T releases B, then A, then C. Each lock takes only **its own** waiters along:

| When | Thread | Base | Holds | Waits for | Effective |
|---|---|---|---|---|---|
| after B | T | 15 | A, C | - | max(15, 22, 33) = **33** |
| after A | T | 15 | C | - | max(15, 33) = **33** |
| after C | T | 15 | - | - | **15** |

In the order A, B, C it would be 40, then 33, then 15.

**Watch out.** "Release" does not mean "back to base". Work out the maximum again, with the locks that are *left*.

### Example B: two waiters for one lock

| When | Thread | Base | Holds | Waits for | Effective |
|---|---|---|---|---|---|
| before | L | 10 | K | - | max(10, 30, 50) = **50** |
| | H1 | 30 | - | K | 30 |
| | H2 | 50 | - | K | 50 |
| L has released K, H2 has it | L | 10 | - | - | **10** |
| | H1 | 30 | - | K | 30 |
| | H2 | 50 | K | - | max(50, 30) = 50 |

Both donations to L end at once, because both were for K. H2 is woken, because 50 > 30. H1 now waits for H2.

### Example C: a chain

**Nested donation:** the holder is itself waiting. The ambulance is behind a car, and the car is behind the van. Lending the siren only to the car does not help.

```text
H ---waits for B---> M ---waits for A---> L
```

| When | Thread | Base | Holds | Waits for | Effective |
|---|---|---|---|---|---|
| H wants B | L | 10 | A | - | max(10, 40) = **40** |
| | M | 20 | B | A | max(20, 40) = **40** |
| | H | 40 | - | B | 40 |
| L has released A, M has it | L | 10 | - | - | **10** |
| | M | 20 | A, B | - | max(20, 40) = 40 |
| | H | 40 | - | B | 40 |
| M has released A and B, H has B | L | 10 | - | - | 10 |
| | M | 20 | - | - | **20** |
| | H | 40 | B | - | 40 |

Why must L get 40? With only 20 (from M), a thread with 30 could keep all three waiting.

**Watch out.** M is BLOCKED, and still its priority rises. The donation passes *through* it to the one who can run.

### Changing the priority during a donation

**Rule.** `thread_set_priority` changes the **base**. The effective priority is still the maximum.

L has base 10 and holds K. H (30) waits for K. Now L calls `thread_set_priority`:

| When | Thread | Base | Holds | Waits for | Effective |
|---|---|---|---|---|---|
| before | L | 10 | K | - | max(10, 30) = 30 |
| L sets 5 | L | 5 | K | - | max(5, 30) = 30 |
| or: L sets 20 | L | 20 | K | - | max(20, 30) = 30 |
| or: L sets 40 | L | 40 | K | - | max(40, 30) = 40 |

After the release, L has its new base: 5, 20 or 40. With 40, L keeps the CPU even then, because 40 > 30.

### Why only locks?

To donate, you must know **who** can end your waiting. A lock has a `holder`. For a semaphore, *any* thread or handler may call `sema_up`. And nobody knows who will signal a condition variable.

But a thread that waits for a *semaphore* can still **receive** a donation, if it holds a lock:

| Thread | Base | Holds | Waits for | Effective |
|---|---|---|---|---|
| L | 10 | K | semaphore S | max(10, 30) = **30** |
| M | 20 | - | semaphore S | 20 |
| H | 30 | - | K | 30 |

The donation does not wake L: it changes the priority, not the state. Now somebody calls `sema_up` on S once. Who is woken? **L**, because 30 > 20. It releases K, and H can run. Without donation, M would be woken, and H would go on waiting.

### What donation does not solve

- H still waits until L is finished with the lock. **Keep critical sections short.**
- A **deadlock** stays a deadlock. If each waits for the other, a higher priority helps nobody.
- **Starvation** is still possible.

### Check yourself

1. P (10) holds X. Q (20) holds Y and waits for X. S (30) waits for X. R (40) waits for Y. (a) Make the table. (b) P releases X. Who gets it: Q or S?
2. The chain from example C, as a program. L (10) acquires A and creates M (20). M acquires B, and then wants A. When L runs again, it creates H (40), which wants B. Then L creates X (30), which only prints. L then releases A. When M has A, it releases A, then B. H releases B. Each thread prints its name as the last thing it does. In which order are the names printed?

**Answers**

1. (a) See the table. (b) **Q**: 40 > 30, although its base is only 20. That is right, because R (40) is waiting behind it.

| Thread | Base | Holds | Waits for | Effective |
|---|---|---|---|---|
| R | 40 | - | Y | 40 |
| S | 30 | - | X | 30 |
| Q | 20 | Y | X | max(20, 40) = 40 |
| P | 10 | X | - | max(10, 40, 30) = 40 |

2. **H, X, M, L**. After L releases A, M runs with 40, from H. It gets A, releases both, and falls to 20. H (40) gets B, and prints. Then X (30), M (20), L (10).

---

## 10. MLFQS in brief (optional)

**The idea** of the *multi-level feedback queue scheduler* (MLFQS), the optional task: with fixed priorities, a greedy thread can starve the others. MLFQS lets the *kernel* compute the priorities, again and again, from two things:

- `recent_cpu`: how much CPU time the thread has used lately. More used, lower priority.
- `nice`: from -20 to 20, set by the thread. Higher means "nicer to the others", so lower priority.

```text
priority = 63 - recent_cpu / 4 - nice × 2        (kept between 0 and 63)
```

For example, `recent_cpu` 40 and `nice` 5 give 63 - 10 - 10 = 43. This is computed again every 4 ticks. Once per second, `recent_cpu` shrinks, so old use is slowly forgotten.

**Why this works against starvation.** A thread that does not get the CPU uses nothing. Its `recent_cpu` falls, its priority rises, and in the end it normally gets its turn.

**No donation.** Here, threads do not choose their priorities, and there is no donation.

**Fixed-point numbers.** The formulas need fractions, such as 1/60. But the Pintos kernel does not support [floating point](01-assembly.md#4-fractions-floating-point), because it would make the kernel slower and more complicated. So you store the number × 16384 (2 to the power of 14) in an ordinary `int`. Then 1/60 becomes 16384 / 60 = 273, instead of 0.

---

## 11. Mixed exam-like questions

Unless stated otherwise: the assumptions from [part 5](#how-to-read-the-timelines), donation for locks, 100 ticks per second.

1. **True or false?** (a) A thread that is woken by the timer handler runs immediately. (b) `sema_up` can cause a context switch when the lab is done. (c) With interrupts off, a thread can never lose the CPU. (d) A thread with effective priority 63 is never BLOCKED.
2. **Printing.** `main` (31) does: take lock K, create H (40), print m1, create M (35), print m2, release K, print m3. H does: print h1, take K, print h2, release K. M does: print x. What is printed? And without donation?
3. **Timeline.** All three arrive at 0. L (5) takes K, computes 5 ticks, releases K, computes 2. H (60) sleeps 2 ticks, takes K, computes 1, releases K, computes 1. M (30) sleeps 3 ticks, then computes 4. Draw the timeline with donation and without.
4. **Ticks.** (a) The original `timer_msleep(25)` computes `25 * 100 / 1000` ticks, as integers. How many? How many for 5 ms? (b) At tick 500, S calls `timer_sleep(8)`. Then C (31) computes for 15 ticks. When does S wake, and when does it run, if S has priority 20? And 40?
5. **Stack.** At a switch from A to B, `%esp` is `0xc0205e40` just before it is stored. Where is A's `struct thread`? To which address is the value written, if the field `stack` has offset 24?
6. **Compare.** Pintos has a list of waiting threads, as a Linux mutex has. But it needs no compare-and-swap, and no system call to block a thread. Why?

**Answers**

1. (a) False. It becomes READY. It runs only after the handler, and only if it is the best. (b) True. If the woken thread has a higher priority, it takes over at once. (c) False. It can block or yield. (d) False. Priority only decides among READY threads.
2. **h1 m1 m2 h2 x m3.** H prints h1, blocks on K, and donates 40. So M (35) cannot preempt `main`. At the release, `main` drops to 31. H runs, then M, then `main`. Without donation: **h1 m1 x m2 h2 m3**. M preempts `main` as soon as it is created.
3. H wants K at 2. With donation, H ends at 7, M at 11, L at 13. Without: M ends at 7, H at 11, L at 13. That is priority inversion.

```text
tick            0  1  2  3  4  5  6  7  8  9  10 11 12
runs (with)     l  l  l  l  l  h  H  M  M  M  M  L  L
runs (without)  l  l  l  M  M  M  M  l  l  h  H  L  L
```

4. (a) 2500 / 1000 = 2.5, cut off to **2** ticks. For 5 ms: 0 ticks. (The original then uses a short busy-wait loop, because ticks are too coarse.) (b) It wakes at 508 in both cases. With 20, it runs at 515, when C is finished. With 40, it takes over at 508.
5. At `0xc0205000`. The field is at `0xc0205000` + 24 = `0xc0205018`. (24 = `0x18`.)
6. These threads run in the kernel already, so they can change states and lists directly. And there is one CPU, so turning interrupts off makes a few lines atomic. That replaces compare-and-swap.

---

## All the rules in short

**A thread and its page**

- One page of 4 kB (`0x1000`) per thread: `struct thread` at the bottom (52 bytes in the original), the stack from the top down. No big local arrays.
- Running thread = `%esp` rounded down: last three hex digits → 000.
- `magic` is the last field, so an overflow normally hits it first. It is noticed later, not prevented.

**States**

- `thread_yield`: RUNNING → READY, by itself, or by the timer interrupt on its way out.
- `thread_block`: RUNNING → BLOCKED, only by itself, with interrupts off.
- `thread_unblock`: BLOCKED → READY, by somebody else.
- `schedule`: READY → RUNNING. `thread_exit`: RUNNING → DYING; the *next* thread frees the page.
- Unblock is not run.
- A new thread is first BLOCKED, then READY. The idle thread runs only if nobody is READY.

**Context switch**

- Push `%ebx %ebp %esi %edi` → save `%esp` in the old `struct thread` → load `%esp` from the new one → pop → `ret`, as the new thread.
- Only callee-saved registers: it is a function call. At an interrupt, the entry code saves all.
- A new thread gets a prepared stack that looks as if it had been switched out.

**Interrupts and time**

- Internal: from the instruction, synchronous, cannot be held back. External: from a device, asynchronous, can be held back.
- 100 ticks per second. 1 tick = 10 ms. Slice = 4 ticks = 40 ms.
- Pintos counts strokes: n ticks can be up to 10 ms shorter than n × 10 ms, because the first tick has already begun.
- A handler borrows the running thread. It only asks for a switch, which comes on its way out. Never `lock_acquire`, `sema_down`, `cond_wait`, `thread_yield`. Allowed: `sema_up`, `thread_unblock`, `sema_try_down`.

**Sleeping**

- Busy-waiting: RUNNING or READY, never BLOCKED. With strict priorities, yield does not help threads below.
- Sleeping: remember who and until when (now + n), block, and the timer handler wakes *all* whose time has come.
- `timer_sleep(n)`: at least n ticks, then only READY.

**Protecting data**

- One CPU + interrupts off + no blocking = atomic. (Several CPUs: atomic instructions.) Restore the **old** level. Keep it short: ticks get lost.
- Thread and handler share data: the thread turns interrupts off. Threads only: use a lock.
- Check and go to sleep in one step, or the wake-up can be lost.
- `barrier()` holds back only the compiler. A memory barrier also holds back the CPU. Neither makes anything atomic.

**The tools**

- Semaphore = value + waiting list + interrupts off. Down: `while` the value is 0, wait; then -1. Up: wake one, +1, never wait.
- `while`, not `if`: another thread may take it between waking and running.
- Lock = semaphore with 1 + holder. Only the holder releases. Not twice by the same thread.
- Condition variable: one semaphore (0) per waiter. Join the list, release the lock, sleep, take the lock again. Mesa style: a signal is a hint, check again. A signal to nobody is lost.

**Priorities**

- 0 lowest, 31 default, 63 highest. The highest READY thread runs. Strictly higher takes over at once, equal does not. Equals: round robin.
- Compare after: create, unblock, lowering your own priority, release. In a handler: at its end.
- Waking: the waiter with the highest *effective* priority *now*. Starvation is possible.
- Write your assumptions: one CPU, preemption at once, longest-waiting equal first, a preempted thread goes to the back.

**Donation**

- Inversion: H waits for L's lock, and M keeps L from running.
- Effective = max(base, effective priorities of all who wait for a lock I hold). Never a sum. The donor keeps its own.
- Release: only the donations for *that* lock end. Work out the maximum again.
- Chain: pass it on to the end, also through BLOCKED threads.
- `thread_set_priority` changes the base.
- Only locks, because only they have a holder. It does not remove the waiting, deadlock or starvation.

**MLFQS** (optional)

- priority = 63 - recent_cpu / 4 - nice × 2. Using the CPU lowers it, waiting raises it. No donation. Fixed-point instead of floating point.
