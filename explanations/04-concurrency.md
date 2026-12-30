# Concurrency, explained from scratch

This text builds on [From bits to assembly](01-assembly.md), [C, and how C becomes assembly](02-c.md) ("the second text") and [Computer architecture](03-architecture.md) ("the third text"). It starts with one cook and two pots. It ends with threads that share memory without destroying each other's work.

**Contents**

1. [Taking turns](#1-taking-turns)
2. [Process states](#2-process-states)
3. [Schedulers](#3-schedulers)
4. [fork: making a process](#4-fork-making-a-process)
5. [exec, exit, wait and signals](#5-exec-exit-wait-and-signals)
6. [Threads](#6-threads)
7. [Races](#7-races)
8. [Critical sections, mutexes and deadlock](#8-critical-sections-mutexes-and-deadlock)
9. [How locks are built](#9-how-locks-are-built)
10. [Other tools for working together](#10-other-tools-for-working-together)
11. [Thread safety and reentrancy](#11-thread-safety-and-reentrancy)
12. [All the rules in short](#all-the-rules-in-short)

Parts 1 to 5 are about processes, which share no memory. Parts 6 to 11 are about threads, which share almost all of it.

**About the programs.** Compile them on Linux with `gcc -Wall -pthread file.c`. Where the order of events is not fixed, a program can print something else the next time. One run shows one possible result. It never proves that the others are impossible.

---

## 1. Taking turns

### Concurrent or parallel?

One cook makes soup and sauce. They stir the soup, then the sauce, then the soup again. Both dishes are *in progress*, but at any moment the cook touches only one pot. Two cooks could stir both pots at the same instant.

```text
one core                          two cores
core 1:  A B A B A B              core 1:  A A A
                                  core 2:  B B B
         ------> time                      ------> time
concurrent                        concurrent AND parallel
```

- **Concurrent**: the tasks overlap in time. One starts before the other has ended.
- **Parallel**: the tasks run at the same instant. This needs at least two cores.
- **Sequential**: one ends before the other starts.

**Watch out.** Compare whole lifetimes, from first start to last end. On one core, A and B never run at the same instant, but they are concurrent.

### Timesharing

Most programs mostly *wait*: for a key, the disk or the network. It would be a waste to let the core wait with them. With **timesharing**, the OS gives each process a short turn, called a **time slice**, for example 10 ms (milliseconds). That is 100 turns per second, so all programs seem to run at once.

The change from one process to the next is the **context switch** from the third text: the timer interrupts, the kernel saves the registers of process P, chooses process Q, and loads the registers of Q. What it saves is the **context** of P: everything needed to continue P later, such as the PC, the other registers, the flags and the page table base register.

**Rule.** The hardware must at least save the **PC** at the interrupt, because the jump to the handler overwrites it. Software can save the rest.

A switch costs time and does no useful work. So very short slices are wasteful.

### Check yourself

1. Can two processes be parallel on one core? Concurrent?
2. A runs from time 0 to 4, B from 3 to 6, C from 5 to 8. Which pairs are concurrent?

**Answers**

1. Not parallel. Concurrent, yes: they take turns.
2. A and B, and B and C. A and C are sequential.

---

## 2. Process states

### The four states

A core is free. Which process should get it? Not one that waits for a key: it could do nothing. So the kernel notes a **state** for each process:

| State | Meaning |
|---|---|
| **running** | is on a core now |
| **ready** | could run, but has no core |
| **blocked** | waits for an event, and could not use a core |
| **exited** | has ended |

```text
                 the scheduler picks it              ends
new ---> READY -------------------------> RUNNING ----------> EXITED
         ^   ^                             |   |
         |   +----- time slice is over ----+   |
         |                                     | must wait: input, a child, a lock
         |                                     v
         +--------- the event happens ----- BLOCKED
```

**Rule.** Ask: *could the process do something useful if it got a core right now?* Yes: **ready**. No: **blocked**.

**Example.** One core, an editor and a long calculation:

| What happens | Editor | Calculation |
|---|---|---|
| start | running | ready |
| the editor asks for a key, and none is there | **blocked** | running |
| you press a key (an interrupt) | **ready** | running |
| timer interrupt, the scheduler picks the editor | running | **ready** |

**Watch out.**

- Time slice over means **ready**, not blocked. The process waits for nothing except a core.
- Blocked never goes straight to running. After the event the process is only *ready*, and waits for its turn.

### Who ends the turn?

- **Preemptive**: the *OS* takes the core away, with the timer interrupt. Ordinary computers do this.
- **Cooperative**: the process must *give up* the core itself. Then one program with `while (1) {}` stops everybody.

### Check yourself

1. Which state? (a) A process calls `read`, and the data is still on the disk. (b) The data has just arrived. (c) A time slice has just ended.
2. Can the timer interrupt make a running process blocked?

**Answers**

1. (a) Blocked. (b) Ready. (c) Ready.
2. No. It makes it ready.

---

## 3. Schedulers

### Two numbers to measure

The **scheduler** is the part of the kernel that chooses which ready process runs next. In exercises, a piece of work is called a **job**. Two numbers measure how well it chooses:

- **Turnaround time** = time finished - time arrived. (When am I done?)
- **Response time** = time first run - time arrived. (When does somebody start with me?)

### Four schedulers, one set of jobs

| Name | Which job runs next? | Can a running job be stopped? |
|---|---|---|
| **FIFO** (first in, first out) | the one that arrived first | no |
| **SJF** (shortest job first) | the shortest one that has arrived | no |
| **STCF** (shortest time to completion first) | the one with the least time **left** | yes, when a job arrives |
| **RR** (round robin) | the next in the queue, for one slice | yes, after every slice |

Our jobs: A arrives at 0 and needs 5. B arrives at 1 and needs 5. C arrives at 2 and needs 2.

**Method.** Draw one box per time unit (here 5 + 5 + 2 = 12), and fill in who runs. Use only jobs that have *arrived*.

```text
time   0 1 2 3 4 5 6 7 8 9 10 11
FIFO   A A A A A B B B B B C  C
SJF    A A A A A C C B B B B  B
STCF   A A C C A A A B B B B  B
RR     A B A C B A C B A B A  B       (slice = 1)
```

- **FIFO.** C needs only 2, but finishes at 12. A long job in front delays everybody.
- **SJF.** At time 0 only A is there, so A starts, and it is not stopped. At time 5, C is shorter than B.
- **STCF.** Time 1: A has 4 left, B needs 5, so A goes on. Time 2: A has 3 left, C needs 2, so C takes over. Time 4: C is done. A has 3 left, B 5, so A goes on.
- **RR.** After its slice, a job goes to the back of the queue. If a job arrives exactly when a slice ends, we put the *new* job in the queue first. (Always state this choice.) The queue, front on the left: at time 1: B A. At time 2: A C B. At time 3: C B A. At time 4: B A C. And so on.

### Computing the averages

Read from each line where a job first runs, and where it ends. A box labelled *time t* covers the interval from *t* to *t + 1*, so **first run** is the number above a job's first box, and **finished** is the number above its last box **plus 1** (the last unit runs until the next tick). That "+ 1" is why A, whose last box is at time 6, finishes at 7, and B, whose last box is at time 11, finishes at 12. For STCF:

| Job | Arrived | First run | Finished | Turnaround | Response |
|---|---|---|---|---|---|
| A | 0 | 0 | 7 | 7 - 0 = 7 | 0 - 0 = 0 |
| B | 1 | 7 | 12 | 12 - 1 = 11 | 7 - 1 = 6 |
| C | 2 | 2 | 4 | 4 - 2 = 2 | 2 - 2 = 0 |
| average | | | | 20 / 3 = **6.7** | 6 / 3 = **2** |

All four, in the order A, B, C:

| Scheduler | Turnaround | Average | Response | Average |
|---|---|---|---|---|
| FIFO | 5, 9, 10 | 8 | 0, 4, 8 | 4 |
| SJF | 5, 11, 5 | 7 | 0, 6, 3 | 3 |
| STCF | 7, 11, 2 | **6.7** | 0, 6, 0 | 2 |
| RR | 11, 11, 5 | 9 | 0, 0, 1 | **0.3** |

**Rule.** STCF is good for turnaround, but a long job may wait long for its first turn. RR is good for response, but most jobs finish late, because they share the core all the way.

**Watch out.** The box at time 6 means from 6 to 7. A job whose last box is 6 finishes at **7**.

SJF and STCF must know how long a job takes. A real OS can only guess.

### Several cores

**Rule.** No boss hands out the work. **Each core runs the kernel.** When a core needs new work, the kernel code on that core picks a task from a pool that all cores share.

### Check yourself

1. A (needs 6) and B (needs 2) both arrive at time 0. Find the average turnaround for FIFO with A first, and for SJF.
2. The same jobs with RR, slice 1, A first. When does each finish? What is the average response?

**Answers**

1. FIFO: A finishes at 6 and B at 8, average 7. SJF: B at 2 and A at 8, average 5.
2. The order is A B A B A A A A. B finishes at 4 and A at 8. Response: 0 and 1, average 0.5.

---

## 4. fork: making a process

### Called once, returns twice

On Linux, a process makes a new one by *copying itself*, with the function `fork`. The original is the **parent**, and the copy is the **child**. Each process has a number, its **PID** (process ID).

Both run the same code, so each must find out who it is. That is why `fork` gives them different answers:

| Who | `fork()` returns |
|---|---|
| the child | **0** |
| the parent | the **child's PID**, a positive number |
| the parent, if it failed | **-1**, and there is no child |

```c
#include <stdio.h>
#include <unistd.h>
#include <sys/wait.h>

int main(void) {
    int x = 10;
    pid_t pid = fork();             /* from here on there are two processes */
    if (pid == 0) {                 /* the child */
        x = x + 1;
        printf("child:  x = %d\n", x);
    } else if (pid > 0) {           /* the parent */
        wait(NULL);                 /* wait until the child has ended (part 5) */
        printf("parent: x = %d\n", x);
    }
    return 0;
}
```

It prints `child:  x = 11`, and then `parent: x = 10`.

**Watch out.** 0 counts as false. So in `if (fork()) P else Q`, the **parent** does P and the **child** does Q. With `if (fork() == 0)` or `if (!fork())`, it is the opposite.

### The memory is copied

Why does the parent still see 10? The child got a copy of the whole memory: code, data, heap and stack. It also got a copy of the registers, the PC too. So it does not start at the top of `main`, but **where `fork` returns**.

Both have an x at the *same virtual address*. But each process has its own page table, which leads to a different place in RAM. So a pointer from one process is useless in another. There, the same number leads to that process's own memory, or to a segmentation fault.

**Rule.** By default, processes share **none** of their memory. (In fact the kernel copies a page only when one of them writes to it. The program sees no difference.)

### Counting processes and prints

Start small: `fork(); fork(); puts("H");`. (`puts` prints a string and a new line.) How many H?

```text
start:            P                       1 process
1st fork:         P ------ C1             2 processes
2nd fork:         P - C2   C1 - C3        4 processes, so 4 H
```

The second `fork` is executed by **both** processes. That is the point people miss.

**Method.** At each line, ask: *how many processes arrive here?*

1. Start with 1.
2. A plain `fork();` **doubles** the number.
3. At `if (fork())`, each process becomes two: the parent goes into the `if`, the child into the `else`. So as many as came in take **each** side.
4. Inside a branch, count only the processes in that branch.
5. After the `if`/`else`, **add** both sides. Leave out processes that have ended.
6. A print is done once by each process that arrives at it.

**Example.**

```c
if (fork()) {
    fork();
    puts("X");
} else {
    puts("Y");
}
fork();
puts("Z");
```

| Line | Processes that arrive | Then |
|---|---|---|
| `if (fork())` | 1 | 1 goes into each side |
| `fork();` in the `if` | 1 | becomes 2 |
| `puts("X")` | **2** | |
| `puts("Y")` | **1** | |
| the last `fork();` | 2 + 1 = 3 | becomes 6 |
| `puts("Z")` | **6** | |

So X 2 times, Y once, and Z 6 times.

**Rule.** k plain forks in a row give **2^k** processes. 2^k - 1 of them are new.

**In a loop**, write out every round:

```c
for (int i = 0; i < 3; i++) {
    fork();
    puts("*");
}
```

Round 1: 2 processes, 2 prints. Round 2: 4 and 4. Round 3: 8 and 8. Total: 2 + 4 + 8 = **14** stars.

Now replace the two lines in the loop by `if (fork() == 0) { puts("*"); exit(0); }`. `exit` ends the child at once, so only the parent goes round again. It makes 3 children: **3** stars.

**In a condition:** `if (fork() && fork())`. With `&&`, C skips the right side if the left side is 0. The child got 0, so only the parent does the second `fork`. In total 3 processes, not 4.

**Watch out.**

- A child runs the *rest of the code*, including the rest of a loop, unless it ends.
- On a real machine, a print without a newline can appear more often, because `printf` keeps text in memory for a while, and `fork` copies it. Exam questions count the prints that are *executed*.

### Which output orders are possible?

```c
int x = 10;
printf("S%d\n", x);
if (fork() == 0) {
    x += 5;
    printf("C%d\n", x);
} else {
    x--;
    printf("P%d\n", x);
    wait(NULL);
}
printf("E%d\n", x);
```

Draw one line per process:

```text
parent   S10 --+-- P9 ----------- wait ---- E9
               |                   ^
             fork                  | the child has ended
               |                   |
child          +---- C15 --- E15 --+
```

**Method.** For each proposed output, check:

1. **Values.** Each process has its own x.
2. **Inside one process** the order is fixed. So C15 comes before E15.
3. **`fork`:** what the parent printed before it comes first, and only once. So S10 is first.
4. **`wait`:** what stands after it comes after **everything** of the child that was waited for. So E9 is last.
5. Everything else can mix freely. Here only P9 is free.

| Output | Possible? | Why |
|---|---|---|
| S10 P9 C15 E15 E9 | yes | |
| S10 C15 P9 E15 E9 | yes | |
| S10 C15 E15 P9 E9 | yes | |
| S10 P9 E9 C15 E15 | no | E9 comes before the child has ended |
| S10 C15 E14 P9 E9 | no | the parent's `x--` does not reach the child |

The three "yes" lines are all the possible outputs.

**Watch out.** One `wait` waits for **one direct child**, not for grandchildren, and not for all children.

### Check yourself

1. How often is A printed by `fork(); if (fork() == 0) { fork(); puts("A"); }`? How many processes are there in all?
2. `if (fork() == 0) { if (fork() == 0) puts("G"); else puts("C"); } else { wait(NULL); puts("P"); }`. Which orders are possible?

**Answers**

1. 2 processes arrive at the `if`, so 2 children go in. They become 4: A is printed 4 times. The 2 parents skip the `if`. In all 4 + 2 = 6 processes.
2. C comes before P, because the parent waits for the child. Nobody waits for the grandchild, so G can be anywhere: G C P, C G P or C P G.

---

## 5. exec, exit, wait and signals

### exec: become another program

After `fork`, the child runs the same program as the parent. To start another one, the child calls **exec**: "throw away my program, and load this one instead".

```c
char *args[] = { "echo", "hello", NULL };
execvp("echo", args);
puts("failed");                 /* reached only if exec failed */
```

`exec` is a family of functions. `execvp` takes the name of the program, and an array of strings. The array starts with the name again, and must end with NULL.

**Rule.** `exec` replaces code, data, heap and stack. The process stays the **same**: same PID, same parent, same open files. If `exec` works, it **never returns**, because the code after it is gone.

**Watch out.** `exec` does not make a process. Only `fork` does.

### exit, zombies and wait

`exit(n)` ends the process. So does `return n` from `main`. The number n, from 0 to 255, is a message to the parent. 0 means "all went well".

The parent may ask for this message later. So the kernel keeps a small record: the PID, and why the process ended. A process that has ended, but whose record is still there, is a **zombie**.

The parent collects the record with `pid_t who = wait(&status);` (status is an `int`):

1. `wait` **blocks** the parent until a child has ended. If one is a zombie already, it returns at once.
2. It removes the record. This is called **reaping** the child.
3. It stores in `status` why the child ended. `wait(NULL)` means "I do not care why".
4. It returns the child's PID, or -1 if there are no children.

`status` holds several things packed together, so read it with macros:

| Test | If true, then |
|---|---|
| `WIFEXITED(status)` | it ended with `exit` or `return`; `WEXITSTATUS(status)` is the number n |
| `WIFSIGNALED(status)` | a signal ended it, such as a crash; `WTERMSIG(status)` says which one |

`waitpid(pid, &status, 0)` waits for one particular child.

### A tiny shell

A **shell** is the program that reads your commands and starts them. This is its heart:

```c
#include <stdio.h>
#include <stdlib.h>
#include <unistd.h>
#include <sys/wait.h>

void run(char *args[]) {
    pid_t pid = fork();
    if (pid == -1) { perror("fork"); return; }
    if (pid == 0) {                         /* child: become the command */
        execvp(args[0], args);
        perror(args[0]);                    /* only if exec failed */
        exit(127);
    }
    int status;                             /* parent: wait for the command */
    waitpid(pid, &status, 0);
    if (WIFEXITED(status))
        printf("%s ended with %d\n", args[0], WEXITSTATUS(status));
}

int main(void) {
    char *a[] = { "false", NULL };          /* a program that only returns 1 */
    char *b[] = { "nosuchprogram", NULL };
    setbuf(stdout, NULL);                   /* print everything at once */
    run(a);
    run(b);
    return 0;
}
```

```text
false ended with 1
nosuchprogram: No such file or directory
nosuchprogram ended with 127
```

(`perror` prints the reason for the last error.) A real shell does this in a loop: read a line, `fork`, `exec`, `wait`.

**Why two calls?** The shell itself must survive. If it called `exec` without `fork`, the shell would be *replaced* by the command.

**Watch out.** Do not forget the `exit` after `exec`. If `exec` fails, the child would go on as a second copy of your shell.

### Zombies and orphans

| Child | Parent | The child is |
|---|---|---|
| has ended | runs, and has not called `wait` | a **zombie** |
| runs | has ended | an **orphan**; **init** becomes its new parent |
| has ended | has ended | gone: init reaps it |

**init** is the first process, PID 1 (on most Linux systems it is systemd). It never ends, and it reaps all its children. So zombies in a short program do no harm. A server or a shell runs for months, so it *must* reap.

**Example: an endless loop, on paper.**

```c
while (1) {
    if (fork() == 0) exit(0);
}
```

1. Does the child go on with the loop? No, it ends at once. Only the parent loops.
2. Does the parent end? No. Does it call `wait`? No.
3. So every child stays a zombie, and there are more and more of them. When the kernel's table is full, `fork` returns -1, and the parent just goes on.

Compare `while (1) fork();`. Here the children loop too, and nobody ends. The number of *running* processes doubles again and again. This is a **fork bomb**.

**Watch out.** **Never run either of these.** They can freeze the computer. Reason on paper, with the questions above.

### Double fork

You want to start a process that lives on by itself, without waiting for it and without a zombie. The trick is to make an orphan on purpose:

```c
if (fork() == 0) {              /* the child */
    if (fork() == 0) {          /* the grandchild */
        do_long_work();
        exit(0);
    }
    exit(0);                    /* the child ends at once */
}
wait(NULL);                     /* a very short wait: reaps the child */
```

The grandchild has lost its parent. So init adopts it, and reaps it later.

### Signals

A **signal** is a small message to a process: "this happened". It is like an interrupt, but for a process. Each signal has a default action. For most signals, a program can set its own function instead, a **signal handler**.

| Signal | Sent when | Default |
|---|---|---|
| `SIGINT` | you press Ctrl+C | end |
| `SIGSEGV` | forbidden memory access | end |
| `SIGFPE` | whole-number division by zero | end |
| `SIGTERM` | someone runs `kill 1234` | end |
| `SIGKILL` | someone runs `kill -9 1234` | end; this **cannot** be changed |
| `SIGCHLD` | a child has ended | ignored |

**Watch out.** `SIGCHLD` only tells the parent. The parent must still call `wait` to remove the zombie.

### Check yourself

1. A child does `exit(3)`. How does the parent get the 3?
2. `for (int i = 0; i < 4; i++) if (!fork()) break;` Each child ends after the loop, and the parent then sleeps for a minute. How many zombies are there?

**Answers**

1. `wait(&status)`. Then `WIFEXITED(status)` is true, and `WEXITSTATUS(status)` is 3.
2. 4. Each child leaves the loop, so only the parent forks.

---

## 6. Threads

### Why

A web server must answer 100 users at once. It could `fork` for each of them. But processes share no memory, so working on the same data is hard.

A **thread** is one flow of execution *inside* a process. Each process starts with one, the **main thread**, and can create more. All of them work in the **same memory**. Think of a kitchen: the process is the kitchen, and the threads are cooks in it. They share the fridge, but each has their own hands (the registers), and their own place in the recipe (the PC).

| Private to each thread | Shared by all threads of the process |
|---|---|
| thread ID | code |
| registers, with PC, flags and stack pointer | data (globals and `static` variables) |
| stack | heap |
| thread-local storage (below) | open files, signal handlers, page table |

The scheduler gives cores to *threads*. So each thread is ready, running or blocked, and two threads of one process can run in parallel on two cores.

**Watch out.** The stacks lie in the same address space and are not protected. A thread that gets a *pointer* to another thread's local variable can use it.

### Create and join

In C, threads come from the library **pthreads**:

```c
#include <stdio.h>
#include <pthread.h>

void *work(void *arg) {                     /* the new thread runs this */
    printf("hello from the new thread\n");
    return NULL;                            /* ends this thread only */
}

int main(void) {
    pthread_t t;                            /* will hold the thread's ID */
    pthread_create(&t, NULL, work, NULL);   /* start it */
    pthread_join(t, NULL);                  /* wait until it has ended */
    printf("the new thread is done\n");
    return 0;
}
```

- `pthread_create` takes four things: where to store the ID, options (normally NULL), the function to run, and the argument for that function.
- `pthread_join` is for threads what `wait` is for processes. Its second argument is the address where the thread's return value is stored, or NULL if you do not want it.
- A thread function takes one `void *` and returns a `void *`.

| Call | Ends |
|---|---|
| `return` from the thread function, or `pthread_exit(NULL)` | this thread |
| `exit(0)` in **any** thread | the whole process |
| `return` from `main` | the whole process |

### Passing arguments

One `void *` is enough for everything, because it can point to a struct. Here each of two threads adds up half of an array:

```c
#include <stdio.h>
#include <pthread.h>

struct job { int from, to, sum; };
int a[6] = { 1, 2, 3, 4, 5, 6 };

void *add(void *arg) {
    struct job *j = arg;                    /* void * back to the real type */
    for (int i = j->from; i < j->to; i++)
        j->sum += a[i];
    return NULL;
}

int main(void) {
    struct job jobs[2] = { { 0, 3, 0 }, { 3, 6, 0 } };
    pthread_t t[2];
    for (int i = 0; i < 2; i++)
        pthread_create(&t[i], NULL, add, &jobs[i]);
    for (int i = 0; i < 2; i++)
        pthread_join(t[i], NULL);
    printf("%d\n", jobs[0].sum + jobs[1].sum);      /* 6 + 15 = 21 */
    return 0;
}
```

It always prints 21. Nobody writes to `a`, and each thread writes only to its **own** struct. `main` reads the results after the join.

**Watch out.** Create all threads in one loop, and join them in a *second* loop. In a single loop, each thread would end before the next one starts.

### Three classic mistakes

**1. Passing `&i`.**

```c
for (int i = 0; i < 2; i++)
    pthread_create(&t[i], NULL, work, &i);      /* wrong */
```

There is only *one* i, and `main` keeps changing it. Both threads may read 1. **Fix:** give each thread its own place in memory: `int id[2];`, then `id[i] = i;`, and pass `&id[i]`.

**2. Returning the address of a local variable.**

```c
void *work(void *arg) { int r = 42; return &r; }    /* wrong */
```

When the thread has ended, its stack is no longer valid. **Fix:** write the result into the struct you were given, or into memory from `malloc`.

**3. Forgetting `join`.** `main` returns, and the whole process ends, perhaps before the threads have done anything.

### Which variables are shared?

Count the **instances**, the separate copies in memory:

| Kind | Instances |
|---|---|
| global, or `static` local | 1 |
| ordinary local | one per call, on the stack of the thread that calls |
| `malloc` block | one per call of `malloc` |

**Rule.** A variable is **shared** if more than one thread uses the **same instance**.

```c
#include <stdio.h>
#include <pthread.h>

int total = 0;

void *work(void *arg) {
    static int calls = 0;
    int *slot = arg;
    int k = *slot + 1;
    calls++;                                /* a race, see part 7 */
    total += k;                             /* a race */
    *slot = k;
    return NULL;
}

int main(void) {
    int a[2] = { 10, 20 };
    pthread_t t[2];
    for (int i = 0; i < 2; i++)
        pthread_create(&t[i], NULL, work, &a[i]);
    for (int i = 0; i < 2; i++)
        pthread_join(t[i], NULL);
    printf("%d %d\n", a[0], a[1]);          /* 11 21 */
    return 0;
}
```

**Method.** One row per instance. Two or more users: shared.

| Instance | Used by | Shared? |
|---|---|---|
| `total` | both threads | **yes** |
| `calls` | both threads, because `static` means one instance | **yes** |
| `slot`, `k` (one of each per thread) | only their own thread | no |
| `a[0]` | main, and the first thread through its pointer | **yes** |
| `a[1]` | main, and the second thread through its pointer | **yes** |
| `i`, `t` in main | only main | no |

**Watch out.** *Shared* does not always mean *dangerous*. `main` uses `a[0]` before the create and after the join, never at the same time as the thread. But both threads change `total` and `calls`, in any order. That is the next part.

**Thread-local storage.** Sometimes you want a global name, but one copy for each thread. Put `__thread` in front: `__thread int count = 0;`. If thread 1 does `count++`, thread 2 still sees 0.

### Check yourself

1. Which are private to a thread: heap, PC, globals, stack pointer, open files, `__thread` variables?
2. The global x is 1. A child made with `fork` sets x = 2. What does the parent see after `wait`? And if a *thread* sets x = 2, what does `main` see after the join?

**Answers**

1. The PC, the stack pointer and `__thread` variables.
2. After `fork`: 1, because the child changed its own copy. After the thread: 2.

---

## 7. Races

### 1 + 1 = 1

A global `int x = 0;`. Two threads each do `x++` once. You expect 2. But you can get 1.

The reason is that `x++` is not one step. The value must go into a register, be changed there, and go back:

```asm
mov  x(%rip), %eax      # load
add  $1, %eax           # compute
mov  %eax, x(%rip)      # store
```

This is a **read-modify-write**. A thread can be stopped between any two of these steps, or a thread on another core can act in between. Each thread has its *own* `%eax`:

| Step | Thread 1 | Thread 2 | x |
|---|---|---|---|
| 1 | loads 0 | | 0 |
| 2 | | loads 0 | 0 |
| 3 | computes 0 + 1 | | 0 |
| 4 | | computes 0 + 1 | 0 |
| 5 | stores 1 | | **1** |
| 6 | | stores 1 | **1** |

Thread 2 loaded x *before* thread 1 had stored. So it worked with an old value, and wrote over the new one. This is a **lost update**.

- An **interleaving** is one way to mix the steps of the threads. The order inside each thread stays the same.
- A **race**: the result depends on the order in which the threads happen to run.
- **Atomic** ("indivisible") means that nobody can get in between. `x++` is not atomic.

**Rule.** A race needs three things: the variable is **shared**, at least one thread **writes** it, and **nothing forces an order**. If everybody only reads, there is no race.

**Watch out.** The compiler can also write `x++` as one instruction, `addl $1, x(%rip)`. The hardware still loads, adds and stores, and another core can get in between.

### Finding all possible results

x = 4. Thread 1 (T1) does `x = x + 1;`. Thread 2 (T2) does `x = x * 2;`. What can x be at the end?

**Method.**

1. For each thread, write its **loads** and **stores**. Computing happens in a private register, so nobody can disturb it.
2. Do the simple orders: one thread completely before the other.
3. Then look for old values: which loads can happen *before* the other thread's store?
4. The **last store wins**.

| Order | x |
|---|---|
| T1 completely, then T2 | (4 + 1) × 2 = **10** |
| T2 completely, then T1 | 4 × 2 + 1 = **9** |
| both load 4; T1 stores 5, then T2 stores 8 | **8** |
| both load 4; T2 stores 8, then T1 stores 5 | **5** |

There is nothing else: each thread loads either 4 or the other one's result.

**Three threads.** s = 0, and three threads add 5, 10 and 20, once each. Any update can be lost, except the one that is stored last. So s is the sum of *one or more* of the numbers: 5, 10, 15, 20, 25, 30 or 35. Not 0, and never more than 35.

**Two statements in one thread.** x = 1, y = 0. T1: `x = 5; y = x + 1;`. T2: `x = x + 2;`.

T1 does: store x, load x, store y. T2 does: load x, store x. Keep T1 fixed, and ask *where T2's load and store fall*:

| T2 loads | T2 stores | x | y |
|---|---|---|---|
| before `x = 5` (gets 1) | before `x = 5` | 5 | 6 |
| before `x = 5` (gets 1) | between `x = 5` and T1's load | 3 | 4 |
| before `x = 5` (gets 1) | after T1's load | 3 | 6 |
| after `x = 5` (gets 5) | before T1's load | 7 | 8 |
| after `x = 5` (gets 5) | after T1's load | 7 | 6 |

In row 2, T2 stores 1 + 2 = 3 over the 5, and then T1 loads this 3.

### When a decision is involved

An account holds 10. Two threads want to take money, and each checks first:

```c
int balance = 10;                   /* shared */

/* thread 1 */                      /* thread 2 */
int got1 = 0;                       int got2 = 0;
if (balance >= 8) {                 if (balance >= 5) {
    balance = balance - 8;              balance = balance - 5;
    got1 = 8;                           got2 = 5;
}                                   }
```

One after the other, only one of them gets money. But look:

| Step | Thread 1 | Thread 2 | balance |
|---|---|---|---|
| 1 | tests 10 >= 8: yes | | 10 |
| 2 | | tests 10 >= 5: yes | 10 |
| 3 | loads 10, stores 2 | | 2 |
| 4 | | loads 2, stores -3 | **-3** |

No update was lost, but the *decision* of thread 2 was too old when it was used. This error is called "check, then act". Note that each thread loads `balance` **twice**: once for the test, and once for the subtraction.

### Which state is impossible?

Which final state is **not** possible in this example?

| | balance | got1 | got2 |
|---|---|---|---|
| A | 2 | 8 | 0 |
| B | -3 | 8 | 5 |
| C | 5 | 8 | 5 |
| D | 2 | 0 | 5 |

**Method: go backwards.** For each option:

1. Look at the *private* variables. Which branch did each thread take?
2. What do those branches write to the shared variable? Can its final value come from that?
3. Which value must each test have seen? Did the variable ever hold it?
4. If all fits, find an order that gives the state: **possible**. If something can never be true: **impossible**.

- **A.** Only T1 took money. Order: T1 completely, 10 - 8 = 2. Then T2 tests 2 >= 5: no. **Possible.**
- **B.** Both took money. The table above is such an order. **Possible.**
- **C.** Both took money. Both test 10, and both load 10. T1 stores 2, then T2 stores 5. **Possible.**
- **D.** Only T2 took money, so only T2 wrote `balance`: 10 - 5 = 5. But D says 2. **Impossible.**

**Watch out.** "Strange" is not "impossible". B and C may happen only once in a million runs. So reason, do not test.

### Check yourself

1. x = 0. Two threads each do `x++` **twice**. Which final values are possible?
2. `int x = 2;` is shared. T1: `int p = 0; if (x < 3) x = x + 4; else p = x;`. T2: `int q = 1; if (x > 5) q = x; else x = x * 2;`. Which state is impossible? (a) x = 6, p = 0, q = 6. (b) x = 4, p = 4, q = 1. (c) x = 12, p = 0, q = 6. (d) x = 8, p = 0, q = 1.

**Answers**

1. 2, 3 and 4. For 2: T1 loads 0. T2 does both rounds, x = 2. T1 stores 1, and then does its second round: 2. And why not 1? The thread that stores last loaded *after* its own first store, so it loaded at least 1.
2. (c). q = 6 means that T2 took the branch that does not write x. Then only T1 wrote x: 2 + 4 = 6, not 12. (a) T1 first, then T2. (b) T2 first, then T1. (d) Both test 2. Then T2 stores 2 × 2 = 4, and T1 loads the 4 and stores 8.

---

## 8. Critical sections, mutexes and deadlock

### The mutex

A toilet with one key. Whoever has the key goes in and locks the door. The others wait.

- A **critical section** is code that uses shared data, and that only one thread at a time may execute.
- A **mutex** (from "mutual exclusion"), or **lock**, is the key.

```c
#include <stdio.h>
#include <pthread.h>

int x = 0;
pthread_mutex_t m = PTHREAD_MUTEX_INITIALIZER;

void *work(void *arg) {
    for (int i = 0; i < 100000; i++) {
        pthread_mutex_lock(&m);         /* take the key, or wait for it */
        x++;
        pthread_mutex_unlock(&m);       /* give it back */
    }
    return NULL;
}

int main(void) {
    pthread_t a, b;
    pthread_create(&a, NULL, work, NULL);
    pthread_create(&b, NULL, work, NULL);
    pthread_join(a, NULL);
    pthread_join(b, NULL);
    printf("%d\n", x);                  /* always 200000 */
    return 0;
}
```

Without the two lock lines, updates can get lost, and the result varies.

**Rule.** If the mutex is free, `pthread_mutex_lock` takes it. If not, the thread is **blocked** until it is free. The thread that locked it must unlock it. (`pthread_mutex_trylock` never waits: it returns 0 if it got the mutex, and an error number if not.)

### Choosing the right section

Back to the account. Is this enough?

```c
if (balance >= 8) {
    pthread_mutex_lock(&m);
    balance = balance - 8;              /* the section is too small */
    pthread_mutex_unlock(&m);
    got1 = 8;
}
```

No. Both threads can still do their *test* while balance is 10, and we get -3 as before. The test and the change belong together:

```c
pthread_mutex_lock(&m);
if (balance >= 8) {
    balance = balance - 8;
    got1 = 8;
}
pthread_mutex_unlock(&m);
```

Thread 2 does the same around *its* whole `if`. Now only the orders "one after the other" remain.

**Method.**

1. Mark the variables that are **shared** *and* **written** after the threads have started. Only these need protection.
2. The section starts at the first **read** that a decision or a new value depends on. **Include the `if` test.**
3. It ends after the last write that belongs to the same operation.
4. Do this in *every* thread that uses the variable, also where it only reads, with the **same lock**.
5. Leave private work outside, such as `int got1 = 0;`.

**Watch out.**

- **The same lock for all.** If T1 locks m1 and T2 locks m2, nobody waits for anybody. A lock does not guard the *variable*. It only stops threads that ask for the same lock.
- **Unlock on every path.** With `lock; if (error) return; unlock;`, the `return` leaves the door locked for ever.

### What a lock costs

Inside a critical section, threads run one after the other, and each lock and unlock takes time too. **First correct, then short.** In the program above, each thread could count in a private variable `mine`, and then lock *once* for `x += mine;`. That is one lock instead of 100000.

### Deadlock

Now each account has its own lock. T1 moves money from account A to B, and T2 from B to A. Each needs both locks:

| Step | Thread 1 | Thread 2 |
|---|---|---|
| 1 | locks A | |
| 2 | | locks B |
| 3 | wants B: blocked | |
| 4 | | wants A: blocked |

**Rule.** A **deadlock** is a circle of threads in which each waits for something that the next one holds. None of them can ever go on.

**Method: can this code deadlock?**

1. For each thread, write the order in which it takes locks *while it still holds others*. Draw arrows. T1: A → B. T2: B → A.
2. Do arrows of different threads form a circle? Then a deadlock is possible. No circle: these locks cannot cause one.

**How to avoid it:**

1. **Always lock in the same order.** Here: first the account with the smaller number, whichever way the money goes.
2. Or never hold two locks at once.
3. Or do not wait while holding: use `trylock` for the second lock. If it fails, free the first one and try again.

**Watch out.**

- A deadlock depends on the timing. If T1 finishes before T2 starts, all is well.
- One thread is enough: if it locks a normal mutex that it already holds, it waits for itself.

### Livelock and starvation

| | What happens | Picture |
|---|---|---|
| **deadlock** | all are blocked, and nothing moves | you have the pan, I have the spoon, and both wait |
| **livelock** | all are busy, but nobody gets further | two people in a corridor step aside, both to the same side, again and again |
| **starvation** | the others get on, but one never gets its turn | people keep jumping the queue in front of you |

Livelock can happen with way 3 above, if both threads give up and try again in step. Waiting a *random* time helps. Starvation can happen with STCF, if new short jobs keep arriving. A fair queue helps.

### Check yourself

1. What belongs in the critical section? `int n = read_input(); if (used + n <= max) used += n; puts("done");` (`used` is shared and changes. `max` never changes.)
2. T1 locks A, then B, then C. T2 locks B, then C. Can they deadlock? What if T2 locks C, then B?

**Answers**

1. The whole `if`, with the test. The input and the `puts` stay outside.
2. No: all arrows go the same way, A → B → C. With C before B, yes: T1 holds B and wants C, while T2 holds C and wants B.

---

## 9. How locks are built

### A plain flag does not work

Can we make a lock from an ordinary variable? 1 = open, 0 = taken:

```c
int is_open = 1;
void lock(void)   { while (is_open == 0) { }  is_open = 0; }    /* wrong */
void unlock(void) { is_open = 1; }
```

| Step | Thread 1 | Thread 2 | is_open |
|---|---|---|---|
| 1 | sees 1, leaves the loop | | 1 |
| 2 | | sees 1, leaves the loop | 1 |
| 3 | sets 0, goes in | | 0 |
| 4 | | sets 0, goes in | 0 |

Both are inside. It is "check, then act" again: the lock itself has a race. We cannot repair it with another lock, because we are just building one. The hardware must help.

### Atomic instructions

An **atomic read-modify-write instruction** loads, computes and stores in **one step**. No other core can get in between. Here are three common ones, described as C functions. Imagine that each happens in a single step:

```c
int test_and_set(int *p)         { int old = *p; *p = 1;       return old; }

int fetch_and_add(int *p, int n) { int old = *p; *p = old + n; return old; }

int cas(int *p, int old, int new) {             /* compare-and-swap */
    if (*p == old) { *p = new; return 1; }          /* it worked */
    return 0;                                       /* *p was not old: nothing changed */
}
```

In words, `cas(&v, old, new)` says: "if v is still old, make it new, and tell me if it worked". With v = 5:

| Call | Returns | v afterwards |
|---|---|---|
| `fetch_and_add(&v, 3)` | 5 | 8 |
| then `cas(&v, 8, 20)` | 1 | 20 |
| then `cas(&v, 8, 30)` | 0 | 20, not changed |
| then `test_and_set(&v)` | 20 | 1 |

**In gcc**, the real ones are `__sync_lock_test_and_set(p, 1)`, `__sync_fetch_and_add(p, n)` and `__sync_bool_compare_and_swap(p, old, new)`.

**On x86**, the prefix **`lock`** in front of some instructions makes them atomic: `lock addl $1, x(%rip)` is an `x++` that never loses an update. Compare-and-swap is `lock cmpxchg`. You can imagine that the core locks the memory bus, the way to memory, during the instruction.

**Any update, with compare-and-swap.** There is no atomic "times 2". But we can check that nobody has changed x since we read it:

```c
int old;
do {
    old = x;
} while (!cas(&x, old, old * 2));       /* x has changed? Try again */
```

Say x = 4, and T2 adds 1 in the middle:

| Step | Thread 1 | Thread 2 | x |
|---|---|---|---|
| 1 | old = 4 | | 4 |
| 2 | | adds 1, atomically | 5 |
| 3 | `cas(&x, 4, 8)`: x is not 4, returns 0 | | 5 |
| 4 | old = 5 | | 5 |
| 5 | `cas(&x, 5, 10)`: returns 1 | | **10** |

**Rule.** Atomic read-modify-write instructions stop races in two ways. Fetch-and-add **prevents** an update in the middle. Compare-and-swap **detects** it, and you try again.

**Watch out.** Two atomic instructions after each other are not *together* atomic. `if (x > 0) fetch_and_add(&x, -1);` is still "check, then act".

### The spinlock

Now the lock is easy. "If it is open, take it" becomes one step:

```c
void lock(void)   { while (!cas(&is_open, 1, 0)) { } }
void unlock(void) { is_open = 1; }      /* real code: a memory barrier first, see below */
```

If two threads try at the same moment, the hardware lets one go first. It finds 1, sets 0, and goes in. The other finds 0, and tries again until the first one unlocks. This is a **spinlock**: the thread runs round and round while it waits, and uses up its core.

**Watch out.** Check which value means *open*. Some code uses 0 = free and 1 = taken. Then taking the lock is `cas(&taken, 0, 1)`.

### Let the OS block the thread

A spinning thread wastes its core. On a single core it is worst: the owner cannot even run and unlock while you spin. But the kernel has a state for waiting: **blocked**. So a real mutex works like this:

- **Lock:** try an atomic instruction once. If it works, done, without the kernel. If not, make a system call. The kernel marks the thread as **blocked**, puts it on a waiting list for this lock, and runs another thread.
- **Unlock:** open the lock. If somebody waits, make a system call. The kernel makes a waiting thread **ready** (not running!). When it runs, it tries again.

On Linux, this system call is called **futex** ("fast userspace mutex"). `pthread_mutex_lock` uses it.

**Rule.** Spin only if the wait is very short and the owner runs on another core. Otherwise, block.

### Memory barrier

T1 does `data = 42; ready = 1;`. T2 waits until `ready` is 1, and then reads `data`. Must it see 42? Not always! The compiler and the CPU may change the order of memory operations, if *one* thread alone would notice no difference.

A **memory barrier** (or **fence**) forbids this: the memory operations before it take effect before those after it. In gcc it is `__sync_synchronize()`. Here both threads need one between their two operations. The pthread locks have barriers built in, so with a mutex you need not think about this.

### Check yourself

1. v = 7. What do `cas(&v, 7, 9)` and then `cas(&v, 7, 1)` return, and what is v?
2. Which state has a thread that waits for a spinlock? For a mutex?

**Answers**

1. 1, then 0. v is 9.
2. Spinlock: running, or ready when its slice is over. Mutex: blocked.

---

## 10. Other tools for working together

A mutex says "one at a time". Sometimes you need something else: "at most three", "wait until something is true", or "wait for everybody".

### Semaphore

A car park with 2 spaces has a counter at the gate. Driving in takes 1 away. At 0 you wait. Driving out adds 1. A **semaphore** is such a counter:

| Call | What it does |
|---|---|
| `sem_init(&s, 0, start)` | sets the counter to `start`. The 0 means "for the threads of one process" |
| `sem_wait(&s)` | if the counter is above 0: subtracts 1 and goes on. If it is 0: **blocks** |
| `sem_post(&s)` | adds 1, and wakes a waiting thread, if there is one |

With `sem_init(&s, 0, 2);`, and three threads that each do `sem_wait(&s); use_a_space(); sem_post(&s);`:

| Step | What happens | Counter |
|---|---|---|
| 0 | start | 2 |
| 1 | T1 waits: goes in | 1 |
| 2 | T2 waits: goes in | 0 |
| 3 | T3 waits: **blocked** | 0 |
| 4 | T1 posts | 1 |
| 5 | T3 wakes up and takes the 1: goes in | 0 |

**Method: choose the starting value.** How many threads may pass before anybody has posted? Like a mutex: **1**. A pool of N things: **N**. Wait for a sign: **0**.

The last one fixes an *order*. Here B is never printed before A:

```c
sem_init(&done, 0, 0);                          /* starts at 0 */

/* thread 1 */                                  /* thread 2 */
puts("A");                                      sem_wait(&done);
sem_post(&done);                                puts("B");
```

If thread 2 comes first, it blocks at 0. If the post comes first, the counter is 1, and `sem_wait` goes straight on.

**Watch out.**

- *Any* thread may post, not only the one that waited. A mutex must be unlocked by the thread that locked it.
- `sem_init(&s, 1, 0)` does **not** mean "one free". It means: shared between processes, starting at **0**.

### Condition variable

One thread bakes, another eats. The eater must wait *until there is a cake*. Asking again and again wastes the core. A **condition variable** lets a thread sleep until another says "look again now":

```c
#include <stdio.h>
#include <pthread.h>

int cakes = 0;                                  /* shared, protected by m */
pthread_mutex_t m = PTHREAD_MUTEX_INITIALIZER;
pthread_cond_t  c = PTHREAD_COND_INITIALIZER;

void *eat(void *arg) {
    pthread_mutex_lock(&m);
    while (cakes == 0)                          /* while, not if */
        pthread_cond_wait(&c, &m);
    cakes--;
    printf("ate one, %d left\n", cakes);
    pthread_mutex_unlock(&m);
    return NULL;
}

int main(void) {
    pthread_t t;
    pthread_create(&t, NULL, eat, NULL);
    pthread_mutex_lock(&m);
    cakes++;                                    /* change the condition */
    pthread_cond_signal(&c);                    /* wake a waiting thread */
    pthread_mutex_unlock(&m);
    pthread_join(t, NULL);
    return 0;
}
```

It prints `ate one, 0 left`.

**Rule.** `pthread_cond_wait(&c, &m)` unlocks m **and** goes to sleep, in one step. When it is woken, it locks m again, and then returns. It must unlock m, because otherwise the baker could never get in.

`pthread_cond_signal` wakes at least one waiting thread, if there is one. `pthread_cond_broadcast` wakes **all** of them.

**Why `while` and not `if`?** Being woken only means "look again". It does not promise a cake. Take two eaters:

| Step | Eater 1 | Eater 2 | Baker | cakes |
|---|---|---|---|---|
| 1 | locks m, sees 0, sleeps (this unlocks m) | | | 0 |
| 2 | | | locks m, bakes, signals, unlocks | 1 |
| 3 | is awake, but needs m | is faster: locks m, sees 1, eats, unlocks | | 0 |
| 4 | gets m, `wait` returns | | | 0 |

With `if`, eater 1 would now eat a cake that does not exist: cakes = -1. With `while`, it looks again, and goes back to sleep. (Also, `pthread_cond_wait` is allowed to wake up without any signal.)

**Watch out.** A condition variable has **no memory**. If nobody waits, a signal is lost. That is why you need the ordinary variable `cakes`, and test it *before* you sleep. (A semaphore does remember: its counter goes up.)

### Barrier

A group walks in stages. Nobody starts stage 2 before all have finished stage 1. A **barrier** is the meeting point:

```c
pthread_barrier_init(&b, NULL, 3);      /* in main: 3 threads must arrive */

stage1();                               /* in each of the 3 threads */
pthread_barrier_wait(&b);               /* blocks until all 3 are here */
stage2();
```

**Watch out.** If only 2 of the 3 threads come, they wait for ever. And this has nothing to do with the *memory barrier* of part 9, except the name.

### Read-write lock

Readers do not disturb each other, so why should they wait for each other?

| Someone inside is | You want to read: `pthread_rwlock_rdlock(&rw)` | You want to write: `pthread_rwlock_wrlock(&rw)` |
|---|---|---|
| nobody | go in | go in |
| reading | go in | **wait** |
| writing | **wait** | **wait** |

`pthread_rwlock_unlock(&rw)` ends both kinds.

**Rule.** Many readers **or** one writer. It pays off if there is much reading and little writing. But if new readers keep coming, a writer may starve.

### Monitor

With a mutex, everybody must *remember* to lock. A **monitor** puts the data, the lock and the functions in one box. The data can only be reached through the functions, and each function takes the lock itself. C has no monitors, but you can copy the idea:

```c
struct account { pthread_mutex_t m; int balance; };

int withdraw(struct account *a, int amount) {
    int ok = 0;
    pthread_mutex_lock(&a->m);
    if (a->balance >= amount) { a->balance -= amount; ok = 1; }
    pthread_mutex_unlock(&a->m);
    return ok;
}
```

**Rule.** At most one thread at a time is active inside a monitor.

### Check yourself

1. Which tool? (a) At most 3 network connections at a time. (b) All 4 threads must finish loading before any of them starts to compute.
2. A semaphore starts at 3. Five threads call `sem_wait`, and nobody posts. How many are blocked, and what is the counter?

**Answers**

1. (a) A semaphore that starts at 3. (b) A barrier for 4.
2. 2 are blocked. The counter is 0.

---

## 11. Thread safety and reentrancy

### Four kinds of unsafe function

**Rule.** A function is **thread-safe** if it always gives correct results, even when several threads call it at the same time.

| Kind | What is wrong | Example | How to fix it |
|---|---|---|---|
| 1 | uses shared data without protection | `void hit(void) { hits++; }` | a mutex, or an atomic instruction |
| 2 | remembers something between calls | `int next(void) { static int n = 0; n++; return n; }` | the **caller** keeps it and passes a pointer: `next_r(&my_n)` |
| 3 | returns a pointer to a `static` variable | `char *name(int id)`, below | the **caller** provides the memory: `name_r(id, buf, size)` |
| 4 | calls an unsafe function | `void f(void) { hit(); }` | make the inner function safe, or put a lock around every call of it |

**A closer look at kind 3.**

```c
char *name(int id) {                            /* unsafe */
    static char buf[20];                        /* one instance for everybody */
    snprintf(buf, sizeof(buf), "user%d", id);   /* like printf, but into buf */
    return buf;
}

void name_r(int id, char *buf, int size) {      /* safe */
    snprintf(buf, size, "user%d", id);
}
```

1. T1 calls `name(1)`, and gets the address of `buf`, which holds "user1".
2. T2 calls `name(2)`. The *same* `buf` now holds "user2".
3. T1 prints its string: `user2`. Wrong.

**Watch out.** A lock *inside* `name` does not help. The damage happens after the function has returned.

**A closer look at kind 2.** With a lock inside `next`, all threads still share *one* series of numbers. If each needs its own 1, 2, 3, then each needs its own n: `int next_r(int *n) { (*n)++; return *n; }`.

In the C library, the safe versions often end in `_r`: `rand_r` instead of `rand`.

### Reentrant functions

The safest function shares nothing at all: `int square(int x) { return x * x; }`. Everything it uses is in registers, or on its own stack.

**Rule.** In this course, a function is **reentrant** if it touches **no shared data** when several threads call it. So a reentrant function is *always* thread-safe, and needs no locks. (Other texts define "reentrant" differently.)

The opposite is not true: a function can be thread-safe because it *protects* its shared data:

```text
+------------------- all functions --------------------+
|  +------- thread-safe -------+                       |
|  |  +-- reentrant --+        |     not thread-safe   |
|  |  |    square     |        |     hit, next, name   |
|  |  +---------------+        |                       |
|  |  x++ under a mutex        |                       |
|  +---------------------------+                       |
+------------------------------------------------------+
```

**Method.** Does the function, or a function that it calls, use shared data: globals, `static` variables, or shared memory behind a pointer? No: **reentrant**. Yes, but every use is correctly protected: **thread-safe**, not reentrant. Otherwise: **unsafe**.

**Watch out.** `next_r` and `name_r` are reentrant only if each thread passes its *own* memory. If two threads pass the same address, they share it.

**Why a compiler likes them.** Look at this loop:

```c
for (int i = 0; i < n; i++)
    a[i] = i + square(k);
```

`square(k)` gives the same answer every time, and changes nothing else. So it can be computed **once**, before the loop. With `next()` in its place, that would be wrong: each call returns something new.

**Rule.** A call that does not depend on the loop may be moved out of it if the function is reentrant.

### Check yourself

1. Which are reentrant, and which are thread-safe? (a) `int max(int a, int b) { return a > b ? a : b; }` (b) A function that adds to a global under a mutex. (c) One that adds to a global without a mutex.
2. A function returns a pointer to its `static` buffer, with a mutex around the whole body. Is it thread-safe?

**Answers**

1. (a) Both. (b) Thread-safe, not reentrant. (c) Neither.
2. No. The caller reads the buffer after the mutex is unlocked, and another call may have changed it.

---

## All the rules in short

**Taking turns**

- Concurrent = overlap in time. Parallel = at the same instant, needs several cores.
- Minimum hardware for a context switch: save the PC at the interrupt.
- Several cores: each runs the kernel, and picks from a shared pool.

**States**

- Ready → running: the scheduler picks it. Running → ready: time slice over. Running → blocked: must wait (input, a child, a lock). Blocked → **ready**: the event has happened. Running → exited.
- Preemptive: the timer ends the turn. Cooperative: the process gives it up.

**Schedulers**

- Turnaround = finished - arrived. Response = first run - arrived.
- FIFO: order of arrival. SJF: shortest one that has arrived, never stopped. STCF: least time left, checked at each arrival. RR: one slice each, then to the back.
- STCF: good turnaround. RR: good response. FIFO and SJF: a long job that runs delays the others.

**fork**

- Returns 0 in the child, the child's PID in the parent, -1 on failure. `if (fork())` = the parent's branch.
- All memory is copied, none is shared.
- Count the processes that arrive at each line: start with 1; `fork()` doubles; at `if (fork())` as many as came in take each side, and add up after it. Leave out those that ended. k plain forks: 2^k processes.
- Order: check the values. Fixed inside a process. Before `fork` comes first. After `wait` comes after that child's end. The rest mixes.

**exec, exit, wait, signals**

- `exec`: new program, same PID, returns only if it fails.
- `wait(&status)`: blocks until a child ends, reaps **one** child, returns its PID. `WIFEXITED`, then `WEXITSTATUS`.
- Zombie: child ended, not reaped. Orphan: parent ended, init adopts and reaps. Double fork: an orphan on purpose.
- Endless loop of `fork`, child exits, no `wait`: ever more zombies. If the child stays in the loop: ever more running processes.
- `SIGKILL` cannot be handled. `SIGCHLD`: child ended, but you must still `wait`.

**Threads**

- Private: ID, registers, PC, stack, `__thread` variables. Shared: code, globals, `static`, heap, open files.
- `pthread_create(&t, NULL, f, arg)`, `pthread_join(t, NULL)`, `void *f(void *arg)`.
- One struct per thread as argument. Do not pass `&i`. Do not return the address of a local. Do not forget `join`.
- `return` ends the thread. `exit()`, or `return` from `main`, ends the process.
- Shared = more than one thread uses the same **instance**. A local is shared if another thread has its address.

**Races**

- `x++` = load, compute, store. Shared + a write + no forced order = race.
- All results of two updates: T1 first; T2 first; both load the old value and T1 stores last; or T2 stores last. The last store wins.
- Impossible state, backwards: private values → branch taken → what that branch writes and what its test must have seen → does it fit?

**Locks**

- Critical section: from the first read that matters, **with the `if` test**, to the last write. The same lock in all threads. Unlock on every path. First correct, then short.
- Deadlock: a circle of waiting. Avoid it with one fixed order for taking locks. Livelock: busy, no progress. Starvation: one never gets a turn.

**Building locks**

- A plain flag fails: test and set are two steps.
- `cas(&v, old, new)`: if v == old, store new and return 1; otherwise return 0. Fetch-and-add and test-and-set return the old value. x86: the `lock` prefix.
- They **prevent** or **detect** an update in the middle.
- Spinlock, 1 = open: `while (!cas(&is_open, 1, 0)) { }`. Mutex with futex: the waiter is **blocked**, and unlock makes it **ready**.
- Memory barrier: operations before it take effect before those after it.

**Other tools**

| Tool | Rule |
|---|---|
| semaphore | `sem_wait`: subtract 1, or block at 0. `sem_post`: add 1, any thread may. `sem_init(&s, 0, start)`: 1 = like a mutex, N = pool, 0 = wait for a sign |
| condition variable | lock; `while (!condition) pthread_cond_wait(&c, &m);` use; unlock. Other side: lock, change, signal, unlock. Signals are not remembered |
| barrier | all wait until N have arrived |
| read-write lock | many readers or one writer |
| monitor | data + lock + functions, one thread active inside |

**Thread safety**

- Unsafe: (1) unprotected shared data, (2) state kept between calls, (3) returns a pointer to a `static`, (4) calls an unsafe function.
- Fix: (1) lock or atomic, (2) and (3) the caller provides the memory, (4) fix the inner function or lock around it.
- Reentrant = touches no shared data. Always thread-safe, needs no lock, may be moved out of a loop. Thread-safe does not imply reentrant.
