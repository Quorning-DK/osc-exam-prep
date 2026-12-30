# The kernel, explained from scratch

This text builds on [Computer architecture](03-architecture.md) ("the third text"), [Concurrency](04-concurrency.md) ("the fourth text"), [Locality and caches](05-locality.md) ("the fifth text") and the [Pintos kernel-threads lab text](lab-2-oslab.md). Those showed you virtual memory, page faults, the TLB, the two CPU modes, interrupts, `fork`, process states and the context switch. Here we open the kernel itself and answer two plain questions the earlier texts left hanging: *how, exactly, does a kernel manage memory*, and *how, exactly, does it manage files*. It starts with why a kernel has to exist at all, and ends with the layers that turn a path name like `/home/notes.txt` into bytes on a disk.

**Two machines appear below, and must be kept apart.** The small teaching kernel **xv6** — small enough to read in full — comes in two versions. The assigned one is **32-bit x86**: two-level page tables, the register `%cr3`, the instruction `int`. A second set of notes uses **64-bit RISC-V** in its **Sv39** mode: three-level page tables, the register `satp`, the instruction `ecall`. The *ideas* are the same; the bit widths and names are not. Every claim about xv6 code below was checked against the real 32-bit x86 source. Where RISC-V differs, it says so, and there is a side-by-side table in [part 4](#4-page-tables-deeper). Assembly is AT&T syntax, as in the first text.

**Contents**

1. [What a kernel is for](#1-what-a-kernel-is-for)
2. [File descriptors, fork, dup and pipes](#2-file-descriptors-fork-dup-and-pipes)
3. [A process inside xv6](#3-a-process-inside-xv6)
4. [Page tables, deeper](#4-page-tables-deeper)
5. [File systems in layers](#5-file-systems-in-layers)
6. [Open files inside the kernel](#6-open-files-inside-the-kernel)
7. [open, read and write](#7-open-read-and-write)
8. [The buffer cache and logging](#8-the-buffer-cache-and-logging)
9. [VFS, /proc and FUSE](#9-vfs-proc-and-fuse)
10. [Mixed exam-like questions](#10-mixed-exam-like-questions)
11. [All the rules in short](#all-the-rules-in-short)

---

## 1. What a kernel is for

### Three jobs

Put several programs on one computer, and three needs appear at once:

- **Multiplexing** (sharing): one CPU and one RAM must be split among many programs, so that each seems to have its own.
- **Isolation**: one program's mistake must not wreck another, nor the system. A crash should take down one program only.
- **Interaction**: programs that *want* to work together must have safe, controlled ways to do so — for example a **pipe** between two programs.

(Speed matters too, but it is not one of the three defining jobs.) The **kernel** is the central part of the operating system that provides all three: a special program, running with full hardware privilege, that hands out services to the ordinary programs, called **processes**. A process is one running program — its own memory (code, data, stack, heap) plus private kernel bookkeeping — and it is the unit that gets all three jobs, through its own address space, the user/kernel mode flag, and time-slicing.

### Why not just a library?

If a program could talk to the hardware directly through a library, why have a kernel in between? Because direct access only works if *every* program behaves. Picture cooperative sharing of the CPU: each program promises to give the CPU back often. One program with `while (1) {}` then freezes the whole machine. And nothing stops one program from reading or overwriting another's memory, or scribbling on the disk sectors of another's files.

**Rule.** Strong isolation needs a referee that the programs cannot overrule. That referee is the kernel, helped by hardware: the two CPU modes and the MMU from the third text ([user and kernel mode](03-architecture.md#10-user-mode-and-kernel-mode), [virtual memory](03-architecture.md#7-virtual-memory)).

Quick reminder of the hardware boundary. The CPU is in **user mode** or **kernel mode** (the mode lives in the CPU, not in memory); privileged instructions — change the page-table register, disable interrupts, raw device I/O — work only in kernel mode, and an attempt in user mode traps into the kernel. The **MMU** checks every access against the page table, so a user program cannot even name kernel memory.

### The system-call interface

A process cannot do privileged work itself, so it *asks* the kernel. A **system call** is such a request. It is a **trap** (third text, [system calls](03-architecture.md#9-interrupts-and-exceptions)): a deliberate, hardware-assisted jump into the kernel at a fixed entry point the kernel chose. The kernel checks that the request is allowed, does the work, and returns.

| | 32-bit x86 (xv6 book) | 64-bit RISC-V |
|---|---|---|
| Enter the kernel | `int $64` | `ecall` |
| Call number in | `%eax` | `a7` |

**Rule.** The set of system calls a kernel offers *is* the interface that user programs see. Everything a program does to the outside world — files, memory, other processes — goes through this narrow door. A process therefore spends its life alternating between **user space** (its own code) and **kernel space** (the kernel's code, run on its behalf).

### Monolithic kernel versus microkernel

Where should the operating system's code run?

| | Monolithic kernel | Microkernel |
|---|---|---|
| Idea | *all* OS services run in kernel mode, in one big program | keep kernel mode tiny; run services (file server, drivers) as ordinary user processes |
| Services run in | kernel mode | user processes |
| Talking between parts | ordinary function calls, shared memory | **message passing** between processes |
| A bug in a driver | can crash the whole kernel | crashes only that service |
| Cost | complex internal interfaces; a bug anywhere can be fatal | message-passing overhead; more moving parts |

**xv6 is monolithic**, like classic Unix and like Linux. (It is still smaller than many microkernels.) The trade-off is the classic one: speed and easy cooperation against fault containment.

### Self-check

1. A program loops forever with no system call. On a cooperative system, what happens to the others? What saves a preemptive system?
2. Which hardware stops a user program from reading another process's memory? Which stores whether we are in kernel mode?
3. One true difference between monolithic and microkernel, in one line.

**Answers**

1. Cooperative: nobody else runs; the machine freezes. Preemptive: the timer interrupt forces a trap into the kernel at regular intervals, and the scheduler can switch (third text, [modes](03-architecture.md#10-user-mode-and-kernel-mode)).
2. The **MMU** checks each access against the page table. The **CPU** holds the current mode (on x86, two bits of `%cs`).
3. Monolithic: all services run in kernel mode. Microkernel: services are user processes that talk by messages.

---

## 2. File descriptors, fork, dup and pipes

### A small number that stands for an open thing

A **file descriptor** (fd) is a small non-negative integer that a process uses to name something it can read from or write to — a file, a pipe, a terminal, a network socket. The process does not hold the object; it holds a *number*, which the kernel uses as an index into a per-process table (details in [part 6](#6-open-files-inside-the-kernel)).

Three descriptors are open when a program starts, by convention:

| fd | Name | Usually |
|---|---|---|
| 0 | standard input (`stdin`) | the keyboard |
| 1 | standard output (`stdout`) | the screen |
| 2 | standard error (`stderr`) | the screen |

**Rule.** A new descriptor is always the **lowest-numbered unused** one in the current process; `close(fd)` frees that number. This one rule drives almost everything below — redirection especially. A tiny program shows it (compiled and run on Linux):

```c
int a = open("f.txt", O_CREAT|O_WRONLY|O_TRUNC, 0644);  /* -> 3 */
int b = open("f.txt", O_RDONLY);                        /* -> 4 */
close(a);                                               /* frees 3 */
int c = open("f.txt", O_RDONLY);                        /* -> 3 again */
```

```text
first open -> 3, second open -> 4
after closing 3, next open -> 3
```

0, 1, 2 are taken, so the first fresh open gets 3, the next 4. Close 3, and the next open reuses it, because it is now the lowest free number.

### The offset, and what fork and dup do to it

Each descriptor that refers to a file has an **offset** (also called the **cursor**): the position where the next read or write happens. `read` and `write` advance it automatically. Two system calls make a *second* descriptor refer to the **same** open object (`fork` and `exec` themselves are in the fourth text, [fork](04-concurrency.md#4-fork-making-a-process) and [exec](04-concurrency.md#5-exec-exit-wait-and-signals)):

- **`fork`** copies the whole descriptor table into the child, so the child starts with the same open files as the parent.
- **`dup(fd)`** returns a new descriptor (the lowest free one) for the same open object as `fd`.

The exam-critical word is **share**. What `fork` does to each thing:

| Thing | After `fork` |
|---|---|
| Memory (code, data, heap, stack) | **copied** — private per process ([the memory is copied](04-concurrency.md#the-memory-is-copied)) |
| The descriptor **table** (the fd → object map) | **copied** — each process has its own array of numbers |
| The **open-file objects** the descriptors point to | **shared** — same objects, so the **offset is shared** |

So `fork` or `dup` give a second descriptor onto the *same* open-file object — one **shared offset** — while two *separate* `open`s on the same file get *separate* offsets. Two experiments prove it.

**Two separate opens do not share** (run on Linux; `data.txt` holds `ABCDEFGHIJ`):

```c
int fd1 = open("data.txt", O_RDONLY);
int fd2 = open("data.txt", O_RDONLY);   /* a second, separate open */
char a,b;  read(fd1,&a,1);  read(fd2,&b,1);
char a2,b2; read(fd1,&a2,1); read(fd2,&b2,1);
```

```text
fd1=3 fd2=4  read1 fd1='A' fd2='A'  read2 fd1='B' fd2='B'
offset fd1=2 offset fd2=2
```

Both descriptors read `A`, then both read `B`. Two separate opens have two independent cursors; advancing one does not move the other.

**One open, then fork, shares one offset:**

```c
int fd = open("data.txt", O_RDONLY);
char c; read(fd,&c,1);               /* parent reads 'A' */
if (fork()==0){ char d; read(fd,&d,1); /* child reads next */ return 0; }
wait(NULL);
char e; read(fd,&e,1);               /* parent reads next */
```

```text
parent reads 'A', shared offset now 1
child  reads 'B', shared offset now 2
parent reads 'C', shared offset now 3
```

The child did **not** restart at `A`, and the parent did **not** re-read `B`. All three reads marched through one shared cursor. `dup` shares the same way, within one process:

```c
int fd  = open("dup.txt", O_CREAT|O_WRONLY|O_TRUNC, 0644);  /* fd = 3 */
int fd2 = dup(fd);                                          /* fd2 = 4 */
write(fd,  "12", 2);                /* offset 2 */
write(fd2, "34", 2);                /* continues at 2, not 0 */
```

```text
file contents = "1234"
```

### Redirection, as the shell does it

When you type `cmd > out.txt`, the shell makes `cmd` write to a file without `cmd` knowing. The trick is the lowest-free rule plus `fork`. In the child, before `exec`:

1. **`close(1)`** — now fd 1 (stdout) is free.
2. **`open("out.txt", …)`** or **`dup`** — the kernel hands back the lowest free fd, which is now **1**. So fd 1 is the file.
3. **`exec("cmd")`** — `cmd` prints to fd 1 as always, but fd 1 is the file.

A minimal version with `dup` (the `fprintf`s go to `stderr`, because fd 1 is now the file):

```c
int f = open("redir.txt", O_CREAT|O_WRONLY|O_TRUNC, 0644);  /* fd 3 */
close(1);                 /* free fd 1 */
int d = dup(f);           /* dup -> lowest free = 1 */
write(d, "this went to the file via fd 1\n", 31);
```

```text
opened fd=3
after close(1)+dup, got fd=1
redir.txt holds:  this went to the file via fd 1
```

This is why `exec` keeps the descriptor table: the child sets up fd 0, 1, 2 first, and the new program inherits them. (In xv6 the create flag is spelled `O_CREATE`; Linux spells it `O_CREAT`.)

### Pipes, and why unused ends must be closed

A **pipe** is a small kernel buffer with two descriptors: `p[0]` to read, `p[1]` to write. Bytes written at the write end come out the read end, in order. It is how `a | b` passes `a`'s output into `b`'s input. Two rules make pipes behave:

- A `read` on a pipe **blocks** until data arrives **or** *every* write-end descriptor is closed; only in that second case does `read` return **0**, exactly like end of file.
- Because `fork` **copies descriptors**, after `fork` there are *two* copies of each pipe end. **Every process must close the ends it does not use** — otherwise a write end stays open somewhere and the reader waits for ever.

```c
int p[2]; pipe(p);
if (fork()==0){                 /* child: reader */
    close(p[1]);                /* close unused write end! */
    char buf[64]; int n;
    while ((n=read(p[0],buf,sizeof buf))>0)
        printf("child read %d bytes: %.*s\n", n, n, buf);
    printf("child: read returned 0 (all write ends closed)\n");
    return 0;
}
close(p[0]);                    /* parent closes unused read end */
write(p[1], "ping", 4);
close(p[1]);                    /* last write end closed -> reader sees EOF */
wait(NULL);
```

```text
child read 4 bytes: ping
child: read returned 0 (all write ends closed)
```

If the child had skipped `close(p[1])`, its `read` would block for ever: a write end — its own copy — would still be open.

### Everything is a file, and its limits

Unix uses the same small interface — `open`, `read`, `write`, `close` — for files, pipes, terminals and devices. A device such as a disk or the console appears as a special file; reading or writing it reaches the device. The gain: **one API for every kind of I/O**, and one namespace for everything, so a program that copies bytes works on a disk file, the keyboard or a network connection unchanged.

But it is not free:

- The file API fits **complex devices badly**. "Set the screen to 1920×1080" becomes writing a magic string to a special file — doable, but a hack. Modern GPUs do not go through it.
- Forcing *all* I/O through the file system **hurts performance** (no zero-copy, no direct binary interfaces).
- Mapping rich, dynamic security policies onto a static file hierarchy gets complex and hard to audit.

A note on scope: the Unix call interface is standardised as **POSIX**, and Linux is (mostly) POSIX-compliant. **xv6 is not** — it lacks `lseek`, for example, so in xv6 the offset only moves as you read and write; you cannot jump it around. (The Linux programs above use `lseek` only to *observe* it.)

### Self-check

1. A process has 0, 1, 2 open. It calls `open` twice, then `close(1)`, then `open` once more. Which three numbers come back?
2. You `open` a file once and `fork`. Does the child's first `read` start at the beginning of the file? Why or why not?
3. You `open` the same file twice (no fork). Does advancing one cursor move the other?
4. A pipe reader hangs for ever even though the writer has finished. Name the most likely bug.

**Answers**

1. 3, then 4, then 1 (closing 1 made it the lowest free number).
2. No. The child shares the parent's open-file object and its offset, so it continues from where the parent left off.
3. No. Two opens are two independent objects with two offsets.
4. A write-end descriptor is still open somewhere — most often the reader never closed its own copy of `p[1]`.

---

## 3. A process inside xv6

This part is **32-bit x86 xv6** (the assigned source). It fills in what the fourth text and the Pintos lab text began.

### struct proc: the kernel's record of a process

The kernel keeps a fixed array of process records, `ptable.proc[NPROC]` (`NPROC` = 64). Each slot is a `struct proc`. The fields that matter here:

```c
struct proc {
  uint sz;                     // size of process memory (bytes)
  pde_t* pgdir;                // page table (the process's address space)
  char *kstack;                // bottom of this process's kernel stack
  enum procstate state;        // UNUSED, EMBRYO, SLEEPING, RUNNABLE, RUNNING, ZOMBIE
  int pid;                     // process id
  struct proc *parent;
  struct trapframe *tf;        // user registers, saved on kernel entry
  struct context *context;     // kernel registers, saved by swtch()
  void *chan;                  // what it is asleep on, if sleeping
  int killed;
  struct file *ofile[NOFILE];  // the descriptor table (NOFILE = 16)
  struct inode *cwd;           // current directory
  char name[16];
};
```

The states map onto the four from the fourth text ([process states](04-concurrency.md#2-process-states)):

| xv6 state | Familiar name |
|---|---|
| `RUNNING` | running (on a CPU now) |
| `RUNNABLE` | ready (could run, waiting its turn) |
| `SLEEPING` | blocked (waiting for I/O or an event) |
| `ZOMBIE` | exited but not yet reaped by its parent |
| `EMBRYO` / `UNUSED` | a slot being born / a free slot |

### Two stacks per process

**Rule.** A process has **two** stacks: a **user stack** (in its own address space) and a **kernel stack** (`p->kstack`, one page, private to the process even though the rest of kernel data is shared). While the process runs user code, the kernel stack is **empty**; it is used only while the kernel is acting on this process's behalf.

Why a private kernel stack per process? Because a process can **block inside the kernel** — for example, waiting for the disk. Its half-finished kernel work must be kept somewhere private while another process runs. (This is the same per-thread stack idea as in the Pintos lab text, [one thread, one page](lab-2-oslab.md#1-one-thread-one-page).)

### Trap frame versus context: the classic mix-up

Two different sets of saved registers live on the kernel stack. Keep them apart:

| | `p->tf` (trap frame) | `p->context` |
|---|---|---|
| Holds | the **user** registers | a few **kernel** registers |
| Saved when | entering the kernel (trap / interrupt / syscall) | switching kernel threads, by `swtch` |
| By what | the hardware + the trap entry code (`pusha`) | the function `swtch` |
| Fields (x86) | all general regs, segment regs, `trapno`, `err`, `eip`, `cs`, `eflags`, and `esp`/`ss` when crossing from user mode | `edi, esi, ebx, ebp, eip` only |

One sentence to remember: **the trap frame is how you get back to *user* code; the context is how you get back to *kernel* code.**

The context holds **only** the callee-saved registers plus the saved instruction pointer, because `swtch` is an ordinary function call, and the C calling convention already made the caller save `eax, ecx, edx` (same reasoning as the Pintos switch, [why only four registers](lab-2-oslab.md#3-the-context-switch-step-by-step)):

```asm
swtch:                      # void swtch(struct context **old, struct context *new)
  movl 4(%esp), %eax        # old
  movl 8(%esp), %edx        # new
  pushl %ebp                # save old callee-saved registers on the OLD stack
  pushl %ebx
  pushl %esi
  pushl %edi
  movl %esp, (%eax)         # *old = %esp   (remember where the old context is)
  movl %edx, %esp           # %esp = new    <-- the switch happens here
  popl %edi                 # restore from the NEW stack
  popl %esi
  popl %ebx
  popl %ebp
  ret                       # "return" as the new thread
```

**Rule.** The switch is one instruction: loading `%esp`. Everything after it runs on the other stack. Whoever called `swtch` leaves; whoever's context is loaded returns.

### A system call, step by step (x86)

Take a user program calling `write`. In xv6 the library stub puts the call number in `%eax` and traps (`SYS_write` = 16, `T_SYSCALL` = 64):

```asm
    movl $SYS_write, %eax    # system-call number in %eax
    int  $64                 # T_SYSCALL = 64: trap into the kernel
```

Then, in order:

1. **Hardware.** The `int` instruction switches the CPU to **kernel mode**, switches to this process's **kernel stack**, and pushes `ss, esp, eflags, cs, eip`. It jumps through the interrupt table (IDT) entry 64.
2. **Trap entry code.** The per-vector stub pushes a trap number (and a dummy error-code slot, since a system call has no hardware error code); then `alltraps` pushes the segment registers and all general registers (`pusha`). Together these pushes form the **trap frame** — a complete snapshot of the user's registers; `p->tf` is set to point at it.
3. It calls the C function `trap()`, which sees `tf->trapno == T_SYSCALL` and calls `syscall()`.
4. **`syscall()`** reads the number from `tf->eax`, looks up the handler (here `sys_write`), runs it, and stores the handler's return value **back into `tf->eax`**.
5. **Return.** The entry code pops all the saved registers (restoring the user state), and `iret` restores `eip, cs, eflags, esp, ss`, lowers privilege back to **user mode**, and switches back to the user stack.
6. The user program continues at the instruction after `int`, with the result sitting in `%eax`.

Steps 1 and 5 are symmetric: entry **raises** privilege and switches to the kernel stack; return **lowers** it and switches back. The result travels home in one register.

### How the first process starts (short)

`fork` makes new processes by copying an existing one, so *the first* must be built by hand. After booting (third text, [booting](03-architecture.md#11-booting)) — the boot loader copies the kernel to physical `0x100000` (1 MB; low memory is reserved for the BIOS and devices), the kernel turns on paging and jumps to `main` — `main` calls `userinit`. `allocproc` (checked against the source) prepares a fresh slot:

1. Scan `ptable` for an `UNUSED` slot; mark it `EMBRYO`; give it a `pid`.
2. `kalloc` one page for the kernel stack.
3. Lay the kernel stack out so an ordinary kernel return will drop into user space:

```text
  high address
  +-----------------------+   top of the kernel stack page
  | trap frame (p->tf)    |   <- user registers to restore
  +-----------------------+
  | address of trapret    |   <- return address
  +-----------------------+
  | context (p->context)  |   <- eip = forkret, other regs = 0
  +-----------------------+
  low address  <- p->context points here
```

`userinit` then builds the page table (`setupkvm`), loads a tiny program `initcode` at user virtual address 0, fills the trap frame so the process will start there, sets `name` and state `RUNNABLE`.

### How a switch goes through the scheduler

Each CPU runs its own copy of `scheduler()`. Recall from the fourth text ([several cores](04-concurrency.md#3-schedulers)) that on several cores there is no boss: **each core runs the kernel and picks from the shared table**. The loop (checked against the source):

1. Scan `ptable` for a `RUNNABLE` process.
2. `switchuvm(p)` — load this process's page table into `%cr3`.
3. Set its state to `RUNNING`.
4. `swtch(&c->scheduler, p->context)` — save the scheduler's own context, load the process's context.

Because the fresh process was rigged to "return" to `forkret` and then `trapret`, control flows `swtch` → `forkret` (first-time setup, then returns) → `trapret` (pop the trap frame) → `iret` → **user space** at virtual address 0. There `initcode` runs the first system call:

```asm
    movl $SYS_exec, %eax
    int  $64                 # exec("/init", argv)
```

and from then on the system is alive: `/init` sets up the console and starts a shell. When a process later yields on a timer tick or blocks, it `swtch`es back into the scheduler, which picks the next `RUNNABLE` process.

### Self-check

1. Which field holds the user registers, `p->tf` or `p->context`? When is each saved?
2. While a process runs its own code, what is on its kernel stack?
3. A user program's `write` returns 20. Where did that number travel through the hardware?
4. On a 4-core machine, who decides which process a core runs next?

**Answers**

1. `p->tf` holds the **user** registers, saved on kernel entry by hardware plus the trap entry code. `p->context` holds a few **kernel** registers (`edi, esi, ebx, ebp, eip`), saved by `swtch` when switching kernel threads.
2. Nothing — it is empty until the process enters the kernel.
3. `sys_write` returned 20; `syscall()` stored it in `tf->eax`; the entry code restored it into `%eax`; after `iret` the user program reads `%eax`.
4. That core's own kernel, choosing a `RUNNABLE` process from the shared `ptable`.

---

## 4. Page tables, deeper

The third text explained [virtual memory](03-architecture.md#7-virtual-memory): every address a program uses is virtual, the MMU turns it into a physical address using a per-process table, the low bits (the offset) pass through unchanged, and valid/permission bits protect pages. It even hinted that real tables are trees. This part is that tree, and the two xv6 machines side by side.

### Split a virtual address

Memory is handed out in fixed **pages** (4 KB = 4096 bytes on both machines here). A virtual address splits into two parts:

```text
|<----- virtual page number (VPN) ----->|<-- offset -->|
```

The **offset** is the low `log2(page size)` bits — for 4 KB pages, **12 bits** — and is copied **unchanged** into the physical address. The **VPN** is everything above it; the page table maps it to a **physical page number**, which is then followed by the same offset.

### Why not one flat table

A flat table has one entry per possible page, indexed straight by the VPN. Count the cost:

- **x86 (32-bit)**: 20 VPN bits, so 2²⁰ ≈ 1 million entries × 4 bytes = **4 MB per process**.
- **RISC-V Sv39**: 39-bit addresses, 12 offset bits, so 27 VPN bits; 2²⁷ ≈ 134 million entries × 8 bytes = **1 GB per process** — nearly all of it for pages the program never uses.

A flat table pays for every empty gap between a program's few scattered regions (code low, stack high, a little heap).

### A page table is a tree

**The key idea.** Split the VPN into several index fields, and use each to step down one level of a tree of small tables, most-significant field first. The top field indexes the top-level table; its entry points to a second-level table; the next field indexes that; and so on, until the last entry holds the physical page number. A whole subtree for an *unmapped* range is simply **never created**. You pay only for the branches you use — kilobytes, not gigabytes.

**Why the magic index width?** A table should fit in exactly one page, so the kernel can allocate table pages with the ordinary page allocator. The width is `log2(page size / entry size)`:

- RISC-V: a PTE is 8 bytes, so `log2(4096/8) = log2(512) =` **9 bits** → 512 entries per table.
- x86: a PTE is 4 bytes, so `log2(4096/4) = log2(1024) =` **10 bits** → 1024 entries per table.

### Walking a tiny tree by hand

Forget the real sizes for a moment. Take a toy machine: 8-bit virtual addresses, 16-byte pages (4 offset bits), and the remaining 4 bits split as **2 + 2** — a 2-bit level-1 index (into a directory) and a 2-bit level-2 index (into a page table). Translate `0xB3` = `1011 0011`:

1. Cut the bits: `10 | 11 | 0011`. Level-1 index = `10` = **2**, level-2 index = `11` = **3**, offset = `0011` = **0x3**.
2. Follow the tree: say directory entry 2 points to a page table, and entry 3 of that table says frame = `0x6`.
3. Join frame and offset: frame `0x6` = `0110`, offset `0011`, giving `0110 0011` = **`0x63`**.

```text
VA 0xB3 = 1011 0011
          └┬┘ └┬┘ └─┬─┘
          L1=2 L2=3 off=3
 directory[2] ─► table ─► table[3] = frame 0x6
 phys = (0x6 << 4) | 0x3 = 0x63
```

If directory entry 2 had been empty, the access would be a **page fault**. The point of the tree: entries 0, 1, 3 of the directory can stay empty and cost almost nothing.

### The two real machines, side by side

Same idea, different numbers.

| | x86 (assigned book) | RISC-V Sv39 (page-table notes) |
|---|---|---|
| Virtual address split | 10 + 10 + 12 | 9 + 9 + 9 + 12 |
| Levels | 2 | 3 |
| Entries per table page | 1024 × 4 bytes | 512 × 8 bytes |
| PTE contents | 20-bit frame number + 12 flag bits | 44-bit frame number + 10 flag bits |
| Page-table register | `%cr3` | `satp` |
| Enter the kernel | `int` | `ecall` |
| Kernel mapping | in **every** process, above `0x80000000` | its own, mostly direct-mapped page table |
| Flush translations | reload `%cr3` | `sfence.vma` |

**x86 split.** directory index = `va >> 22`; table index = `(va >> 12) & 0x3FF`; offset = `va & 0xFFF`. Example, the address where the kernel is linked, `0x80100000`: directory = `0x200` (512), table = `0x100` (256), offset = `0`. To read that byte: index the page directory at 512, follow it to a page table, index that at 256, read the frame number, and tack on offset 0.

**Sv39 split.** offset = `va & 0xFFF`; then three 9-bit fields from bit 12 upward. For `0x10000000`: offset = 0; lowest index `(va>>12)&0x1FF` = 0; middle `(va>>21)&0x1FF` = `0x80`; top `(va>>30)&0x1FF` = 0. Turning a last-level RISC-V PTE into a physical address: `(pte >> 10) << 12` — strip the 10 flag bits, shift the frame number up past the 12 offset bits.

### The entry and its flags

A page-table entry (PTE) is a frame number plus flag bits. The flags are the protection you met in the third text, now named (x86 values shown):

| Flag | Meaning | What it protects against |
|---|---|---|
| **V** / **P** (x86: present, `0x1`) | this entry is usable | following a dangling or empty entry — else a page fault; catches stray pointers |
| **W** (writable, `0x2`) | writes are allowed | writing read-only memory (code, string constants) |
| **U** (user, `0x4`) | user mode may use this page | a user program touching kernel-only memory |
| **R / X** (RISC-V: read / execute) | reads / instruction fetch allowed | running data as code, or reading non-readable pages |

**The U bit is the memory half of the two-mode boundary.** User code may use only pages with U set. Kernel pages have U clear, so even though they are *mapped* in the process's address space, a user access to them faults. The hardware that enforces all of this, on every access, is the **MMU**.

### The address space: kernel high, user low

In **x86 xv6**, each process's page table maps (high addresses on top):

```text
  0xFFFFFFFF  +------------------+
              |  devices         |
              |  kernel text,    |  mapped in EVERY process, U bit off
              |  kernel data,    |  (so a syscall needs no page-table switch)
              |  all of RAM      |
  0x80000000  +------------------+  KERNBASE
              |                  |
              |  (gap)           |
              |  heap  (grows up)|
              |  guard page      |  <- no user access: catches stack overflow
              |  user stack      |  (grows down)
              |  data, bss       |
  0x00000000  |  text (code)     |  user memory starts at 0
              +------------------+
```

- **Kernel mapped high, in every process (U off).** A system call can then run without switching page tables, and the kernel can easily reach the calling process's memory.
- **User part low, starting at 0, contiguous.** Easy for the compiler, lots of room to grow — even though the physical frames behind it are scattered, so there is no external fragmentation.
- **Guard page.** An invalid page just below the user stack. A stack overflow faults at once instead of silently corrupting the heap.

**RISC-V differs here**: the kernel has its **own** page table (not mapped into each user table). To switch between them while code keeps running, both tables map a tiny **trampoline** page at the *same* virtual address, with U off; the kernel runs on the trampoline while it changes `satp`.

### Kernel and physical addresses: KERNBASE

Because x86 xv6 maps all of RAM at a fixed high offset, converting a kernel virtual address to a physical one is pure arithmetic:

**Rule.** `physical = virtual − KERNBASE`, with `KERNBASE = 0x80000000` (the source's `V2P`/`P2V`). So the kernel, linked at virtual `0x80100000`, lives at physical `0x00100000` = 1 MB — right where the boot loader put it. This direct mapping lets the kernel treat a physical address as a pointer by adding `KERNBASE`.

### The TLB must be kept honest

Walking a multi-level tree means several memory reads per translation, so the MMU caches recent translations in the **TLB** (third text, [the TLB](03-architecture.md#8-page-faults-replacement-and-the-tlb)).

**Rule.** When the kernel changes a mapping (switches process, or edits a PTE), stale TLB entries must be thrown away. On x86, reloading `%cr3` flushes the TLB; on RISC-V, the instruction is `sfence.vma`. Forget it, and the CPU keeps using an old, wrong translation.

**Watch out: a TLB miss is not a page fault.** A TLB miss just means "it was not cached, so walk the page table" — the hardware fixes it. A **page fault** means the page table itself has no usable mapping, and it traps into the kernel.

### Allocating pages: kalloc and a free list

The kernel needs physical pages (for page tables, kernel stacks, user memory). xv6's allocator `kalloc` is deliberately simple:

- All free pages sit on a **free list**; each free page *is* its own list node — the first word of a free page holds the pointer to the next free page.
- `kalloc()` pops the head and returns one whole page; `kfree(p)` pushes a page back on the front.

```text
freelist ─► [page] ─► [page] ─► [page] ─► 0
             ^ each page's first word points to the next free page
kalloc(): take the front    kfree(p): put p on the front
```

**Rule.** `kalloc` deals in **whole 4 KB pages only** — there is no "give me 100 bytes" here. (Smaller allocations are a layer built on top: user-space `malloc` carves up pages it gets from the kernel.)

**Lazy allocation, in one line.** On the RISC-V course version, newly requested heap memory need not get a frame until it is first touched: the first access **page-faults**, the kernel calls `kalloc`, installs the PTE, and re-runs the instruction. (xv6 as shipped does not do this; it is a lab exercise. xv6 also never pages to disk — every running process is entirely in RAM.)

### Self-check

1. A flat 32-bit page table, 4 KB pages, 4-byte entries: how big per process? Show the arithmetic. Why is a tree so much smaller?
2. x86: split the virtual address `0x00401234` into directory, table and offset.
3. x86 kernel: what physical address is virtual `0x80100000`? What constant did you use?
4. A user program reads a kernel page that is mapped in its address space. What stops it? After the kernel switches page tables, what must it do?

**Answers**

1. 2²⁰ ≈ 1 M entries × 4 B = **4 MB**, one entry per possible page whether used or not. A tree never creates the subtrees for unmapped ranges, so a program with a few small regions pays for only a few small tables.
2. directory = `0x401234 >> 22` = **1**; table = `(0x401234 >> 12) & 0x3FF` = **1**; offset = `0x401234 & 0xFFF` = **0x234** (564).
3. `0x80100000 − 0x80000000 = 0x00100000` = 1 MB, using `KERNBASE = 0x80000000`.
4. The **U bit** is clear on kernel pages; a user-mode access to a non-user page faults, even though the page is mapped. After a page-table switch the kernel must **flush the TLB** (reload `%cr3`; RISC-V `sfence.vma`), or stale translations would be used.

---

## 5. File systems in layers

A **file** is, to a program, just an array of bytes behind a tiny interface: create/delete, open/close, read/write. The file system implements that interface over a disk. The clean way to understand it is as a stack of layers, each adding one idea. (All numbers below are xv6's, checked against the source.)

### The layers, from the bottom up

| Layer | Idea |
|---|---|
| **Block** | the disk is an array of numbered, fixed-size **blocks** (xv6: `BSIZE` = 512 bytes; modern disks 4 KB). The block is the unit of transfer — you read or write a whole block, never one byte, from the device. |
| **Bitmap** | a **free-block bitmap**: one bit per data block, 1 = in use, 0 = free. To grow a file, find a 0 bit, set it, use that block. |
| **Inode** | an **inode** ("index node") describes **one file**: its type, size, and the **list of block numbers** that hold its data. The blocks need not be consecutive. An inode does **not** hold the file's name. |
| **Inode number** | files are identified by **inode number**; an on-disk inode table maps number → inode, so we never carry whole inodes around. |
| **Directory** | a **directory** is itself a file (an inode of type directory) whose data is a list of **(name, inode number)** pairs. Looking up a name means scanning those pairs. |
| **Path** | a path like `/a/b` is resolved one component at a time, starting at the root inode. |

In xv6 each directory entry is a `struct dirent`: a 2-byte inode number plus a 14-character name (`DIRSIZ` = 14). Looking up a name scans those pairs until it matches; the number beside it is the answer. A directory is nothing magic — a file whose contents happen to be this little table.

### Path names

A path like `a/b/c` is resolved **one component at a time**: read the current directory's inode, scan its data for `a` to get `a`'s inode number, read that inode, scan for `b`, and so on; the inode after the last component is the file (worked below, with reads counted). **Where do you start?** If the path begins with `/`, at the **root** inode (inode **1** in xv6, `ROOTINO`); otherwise at the process's working directory (`p->cwd`). That is the whole difference between absolute and relative paths.

### Finding byte *n* of a file

Given a byte offset *n*, which block holds it?

1. **Index into the block list** = `n / BSIZE` (integer division).
2. **Position inside that block** = `n mod BSIZE`.
3. **Disk block** = `addrs[index]`.

Example, `n = 5000`, `BSIZE = 512`: index = `5000 / 512` = 9, position = `5000 − 9·512` = **392**. So byte 5000 is at position 392 of the 10th block in the list.

### Direct and indirect blocks, and the largest file

If the inode held, say, 12 block numbers and nothing else, no file could exceed 12 blocks. xv6 solves this exactly as the page table solved address space — with indirection. The inode has `addrs[NDIRECT+1]`, i.e. 13 slots:

- **12 direct** block numbers (`NDIRECT = 12`): these point straight at the first 12 data blocks.
- **1 indirect** block number: it points at a whole *block* that is itself full of block numbers. One 512-byte block holds `512 / 4` = **128** block numbers (`NINDIRECT`).

```text
inode
 addrs[0..11]  ─────────────► 12 data blocks           (direct)
 addrs[12]  ─► [ indirect block ]
                 128 numbers ───► up to 128 data blocks (indirect)
```

So the block-list index works in two regions: index < 12 is a direct block; otherwise look at entry `index − 12` of the indirect block (this is exactly what `bmap` in the source does).

**Largest file** = (12 + 128) blocks × 512 bytes = **140 × 512 = 71 680 bytes** (`MAXFILE`). The first 12 blocks (bytes 0–6143) are reached in one step; byte 6144 onward needs **two** reads (the indirect block, then the data block). Example, byte 70 000: index = `70000 / 512` = 136, which is ≥ 12, so entry `136 − 12 = 124` of the indirect block; position = `70000 − 136·512` = 368.

> **Watch out.** The "12 direct + 1 indirect" layout and the 71 680-byte limit are *xv6's specific* numbers. The general rule (index = offset / block size) is universal; the exact slot count is not.

### Disk layout

xv6 lays the whole disk out as (checked against `fs.h`):

```text
[ boot block | super block | log | inode blocks | free-bitmap | data blocks ]
```

- **boot block**: start-up code. **super block**: describes the layout (sizes, where each region starts).
- **log**: for crash recovery ([part 8](#8-the-buffer-cache-and-logging)).
- **inode blocks**: the inodes, packed several per block. **free bitmap**: one bit per data block. **data blocks**: file and directory contents.

The bitmap and inode table live at fixed, persistent locations, so after a reboot the system still knows which blocks and files exist. In xv6 the inodes come **before** the bitmap — learn that order.

### Resolving a path, with block reads counted

Reading a file by path costs several block reads. Trace `/a/b/c`, assuming each directory fits in one data block:

| Step | Read | Why |
|---|---|---|
| 1 | inode 1 (root) | start, path begins with `/` |
| 2 | root's data block | scan for `a` → inode number of `a` |
| 3 | inode of `a` | it must be a directory |
| 4 | `a`'s data block | scan for `b` → inode number of `b` |
| 5 | inode of `b` | |
| 6 | `b`'s data block | scan for `c` → inode number of `c` |
| 7 | inode of `c` | the file; now its data blocks can be read |

That is **4 inode reads + 3 directory-data reads = 7 block reads** before touching the file's own data. Deep paths are not free: each component adds an inode read and a directory read. (The buffer cache, [part 8](#8-the-buffer-cache-and-logging), keeps hot blocks like the root directory in RAM so repeated lookups are cheap.)

### Hard links, symbolic links and the reference count

Several names can point to **one** inode. A **hard link** is just another directory entry — another (name, inode number) pair — for the same inode. The inode keeps a **link count** (`nlink`): how many names point to it.

- `link(old, new)` adds a directory entry and **increments** `nlink`.
- `unlink(name)` removes a directory entry and **decrements** `nlink`.

Two names for one file are equal partners; there is no "original".

| | Hard link | Symbolic (soft) link |
|---|---|---|
| What it is | another directory entry for the same inode | a small file whose *contents* are a path string |
| Raises `nlink`? | yes | no (it points by name) |
| Can cross file systems / dangle? | no | yes — it may point at a gone or missing name |
| If the target is removed | the file survives until the last link is unlinked | the link dangles |

> **Watch out.** Hard link versus symbolic link is a favourite trap (see the table): a hard link is another name for the *same inode* and raises `nlink`; a symbolic link is a separate file holding a *path*. (xv6 as shipped has hard links but not symbolic links.)

**Unlink of an open file.** What if you `unlink` a file while a process still has it open? The directory entry goes and `nlink` may hit 0 — but the file is not reclaimed yet, because the *open* still counts as a user (an in-memory reference count guards it). Only when the last descriptor is closed *and* `nlink` is 0 does the inode and its data blocks go away. This is why a running program can delete its own temp file and keep using it.

### Mounting

A **mount** makes the root of another file system appear at a chosen directory, the **mount point**. After mounting a disk at `/mnt`, a path under `/mnt` is resolved on the second file system. It is how new disks and USB sticks join the single tree.

### Self-check

1. In xv6, what does an inode contain, and what does it *not*?
2. Largest xv6 file in bytes — and the arithmetic.
3. Byte 3000 of a file: which block-list index and position? Direct or indirect?
4. You `unlink` a file whose `nlink` becomes 0, but a process still has it open. Is the data gone?

**Answers**

1. It holds the file's block numbers and its size (plus type, link count, etc.). It does **not** hold the file's name — names live in directories.
2. (12 direct + 128 indirect) × 512 = 140 × 512 = **71 680 bytes**.
3. index = `3000 / 512` = 5, position = `3000 − 5·512` = 440. 5 < 12, so **direct**.
4. No. The open counts as a user; the inode and its blocks are freed only when the last descriptor is also closed.

---

## 6. Open files inside the kernel

Now we can see where a file descriptor really points, and *why* the sharing rules of [part 2](#2-file-descriptors-fork-dup-and-pipes) come out as they do. There are **three** layers of bookkeeping, and knowing which holds the offset explains everything.

```text
  process A                      system-wide                 on disk / in RAM
  ┌───────────────┐          ┌──────────────────────┐       ┌───────────┐
  │ fd table      │          │ open-file table       │       │  inode    │
  │ (per process) │          │ (the open-file        │       │  table    │
  │ 0 ─► ─────────┼────────► │  objects)             ├─────► │  inode 12 │
  │ 1 ─► ─────────┼──────┐   │ {inode*, offset, ref} ├──┐    │  inode 10 │
  │ 2 ─► ...      │      └─► │ {inode*, offset, ref} │  └──► │  ...      │
  └───────────────┘          └──────────────────────┘       └───────────┘
```

1. **The descriptor table** (`fd_table`): per process, maps a small fd to an open-file object. In xv6 it is `p->ofile[NOFILE]`, `NOFILE` = 16 open files per process.
2. **The open-file table** (`file_table`): system-wide list of open-file objects. Each object (xv6's `struct file`) holds the **offset** (`off`), a **reference count** (`ref`), read/write permission, and a pointer to the inode. In xv6 it is one array `ftable.file[NFILE]`, `NFILE` = 100 open files for the whole system.
3. **The inode**: one in-memory copy per file, shared by all open-file objects for that file.

**The offset lives in the open-file object, not in the descriptor table.** That single fact decides what is shared:

- **`fork` (or `dup`)**: the descriptor-table *slot* is copied, but it points at the **same** open-file object, and the reference count goes up. So the two descriptors **share one offset**. (In the source, `fork` copies `ofile` with `filedup`, which does `f->ref++`.)
- **Two separate `open`s of the same file**: two **different** open-file objects, each with its **own** offset — they meet only down at the shared inode.

This is exactly what the two experiments in part 2 showed — now you can see *where* the shared cursor lives. The reference count is why closing a descriptor does not always close the file: `close` and process exit decrement `ref`; the open-file object is torn down only when `ref` reaches 0.

> **Watch out.** A common wrong belief is that `fork` *shares* the descriptor table. It does not — it **copies** it. What is shared is the open-file object *behind* the table, and therefore the offset.

### Self-check

1. Which of the three layers holds the offset?
2. After `fork`, how many open-file-table entries exist for a file the parent had open once? How many fd-table slots point at it?
3. Two processes each `open` the same file independently and read. Do they interfere?

**Answers**

1. The system-wide **open-file table** entry (xv6's `struct file`), not the per-process descriptor table.
2. One open-file entry (reference count 2); two fd-table slots (one per process) point at it.
3. No. Each has its own open-file object and offset, so each reads from its own position; they share only the inode, which has no offset.

---

## 7. open, read and write

### open

`open(path, flags)` does, in order: **resolve** the path to an inode (part 5); **check** permission and flags; create the file if it is missing *and* `O_CREATE` was given; make a new open-file-table entry (offset starting at 0); and return the **lowest unused descriptor**. On failure it returns **−1**.

> **Watch out.** The careful condition is: fail only when the lookup failed *and* `O_CREATE` was not given. "The file already exists" is a normal success, not an error — opening an existing file is the common case.

### read and write: return values and short counts

`read(fd, buf, n)` copies **at most** `n` bytes into `buf`, starting at the offset, then advances the offset by the number copied. It returns:

- the **number of bytes actually read** (may be fewer than `n`),
- **0** at end of file (or when a pipe's write ends are all closed),
- **−1** on error.

`write(fd, buf, n)` writes up to `n` bytes from `buf`, advances the offset, and returns the number actually written, or −1.

**Short reads and writes are normal**, especially on pipes and terminals: `read` may return 5 when you asked for 100, and `write` may accept fewer than you offered. A positive-but-small return is **not** end of file. So you must **loop**:

```c
/* write all of buf, however many calls it takes */
int off = 0;
while (off < n) {
    int w = write(fd, buf + off, n - off);
    if (w < 0) { /* error */ break; }
    off += w;
}
```

```c
/* read until end of file */
int m;
while ((m = read(fd, buf, sizeof buf)) > 0) {
    /* use the first m bytes */
}
/* m == 0: end of file; m < 0: error */
```

> **Watch out.** Treating `read`/`write` as all-or-nothing is a classic bug. Always loop, and always check the return value. Note also that `read` starts at the *offset* and advances it; it does not read from a fixed position.

### Library calls buffer; system calls do not

Each `read`/`write` is a **system call** — a full trip into the kernel, which costs a trap. A library built on `stdio.h` — `fopen`, `fread`, `fwrite`, `fputc`, using a `FILE *` — keeps a **buffer in user space** and makes a system call only when the buffer fills or the file is closed. So it makes **far fewer** system calls.

Measured on Linux with `strace -e write`, printing 1000 single characters:

| Program | 1000 characters by | `write` system calls |
|---|---|---|
| raw | `write(1,"x",1)` 1000 times | **1000** |
| buffered | `fputc('x', stdout)` 1000 times | **1** |

The buffered version collected all 1000 bytes in user space and flushed them in a single `write(1, "xxxx…", 1000)` at exit. Same output, a thousandth of the kernel crossings.

The catch: the buffer lives in the process's memory, so `fork` **copies it**. If a `printf` is still sitting in a full buffer (output going to a pipe, not a terminal) when you `fork`, that pending text is duplicated — the letter-counting program of the fourth text ([counting](04-concurrency.md#counting-processes-and-prints)) can *appear* to print extra letters for this reason. (The offset demos in part 2 flush before forking to avoid it.)

### Self-check

1. `read` returns 30 when you asked for 100, from a regular file not at its end. What do you do?
2. Why does `fwrite` of 1000 small records cause far fewer system calls than 1000 `write`s?
3. `open` is called on a file that already exists, without `O_CREATE`. Success or failure?

**Answers**

1. Call `read` again for the rest — a short count is not end of file. Only a return of 0 means EOF.
2. `fwrite` buffers in user space and makes a `write` system call only when the buffer fills or on close, so one trap covers many records.
3. Success — opening an existing file is normal. `O_CREATE` matters only when the file is *missing*.

---

## 8. The buffer cache and logging

These two kernel layers are short but exam-worthy.

### The buffer cache

The **buffer cache** keeps recently used disk blocks in RAM. It does two jobs:

1. **Speed.** A block read once (the root directory, a hot inode) stays in RAM, so the next read avoids the slow disk — exactly the cache idea from the fifth text ([paging is the same idea](05-locality.md#11-paging-is-the-same-idea)), with disk as the slow store and RAM as the cache.
2. **One copy, used by one at a time.** There is at most **one** cached copy of each block, and a kernel thread must lock it to use it. So two threads cannot each edit their own stale copy of the same block — the cache also synchronises access.

### Logging for crash recovery

A single file operation may change several blocks: a data block, the inode, the free bitmap. If the power fails **between** those writes, the disk is left half-updated — a block marked used but not linked, or linked but not marked used. That is corruption.

xv6 avoids it with **write-ahead logging** (a journal):

1. Collect all the blocks an operation will change, and write them first to the **log** region.
2. Write a small **commit** record saying "the log is complete".
3. Only then copy the blocks from the log to their real homes, and clear the log.

**A tiny crash story.** You append to a file; the kernel logs the new data block, the updated inode and the updated bitmap, then commits.

- If the crash came **before** the commit record, reboot sees an **uncommitted** transaction and **throws it away** — the file simply did not grow, but nothing is corrupted.
- If the crash came **after** commit but before the blocks reached their homes, reboot **replays** the log — re-copying every logged block to its home — and the operation completes.

**Rule.** The commit record is the single point that decides. Either an operation's changes all take effect, or none do — so a crash never leaves a half-done operation.

### Self-check

1. Two kernel threads want the same disk block. How does the buffer cache stop them corrupting it?
2. A crash happens after the commit record is written but before the blocks reach their homes. What does reboot do?

**Answers**

1. There is only one cached copy of the block, and a thread must lock it to use it, so edits are serialised.
2. It replays the log, copying every logged block to its home; the operation completes.

---

## 9. VFS, /proc and FUSE

### The virtual file system (VFS)

A kernel often supports many file-system *types* at once (one disk is ext4, another FAT, a USB stick something else). The **virtual file system** is the layer that gives user programs **one** file interface over all of them, routing each call to the right file system's code. A read travels:

```text
program ─► system call ─► VFS ─► (the specific file system) ─► block layer ─► driver ─► device
```

So `read` works the same whatever the file lives on. The VFS is also where pseudo file systems plug in.

### Pseudo (synthetic) file systems

Not every "file" is on a disk. A **pseudo file system** presents kernel data as files:

- **`/proc`** exposes kernel and per-process information as files — e.g. `/proc/self/status`. Reading the "file" asks the kernel for live data; nothing is stored on a disk.
- **`/dev`** presents devices as files (the "everything is a file" idea).
- **tmpfs** is a file system that lives in RAM — fast, but its contents are lost at reboot.

### FUSE: file systems in user space

Normally a file system is kernel code. **FUSE** ("file system in user space") lets an ordinary user program be a file system: a kernel driver forwards each file request through the special file `/dev/fuse` to a user-space **daemon** that answers it.

```text
program ─► VFS ─► FUSE kernel driver ─► /dev/fuse ─► user-space daemon (your code)
```

This is how people mount all sorts of things as file systems (archives, cloud storage, even a game world) without writing kernel code — a microkernel-flavoured idea inside a monolithic kernel, at the cost of extra trips between kernel and user space.

### Self-check

1. What problem does the VFS solve?
2. Is `/proc/self/status` stored on a disk? What produces its contents?

**Answers**

1. It gives one uniform file interface over many different file-system types, so user programs need not care which one a file lives on.
2. No — it is a pseudo file; the kernel produces the contents live when the "file" is read.

---

## 10. Mixed exam-like questions

These follow the style and the official answers of past exams. Answers are visible; state any assumption you make.

**1. Minimum hardware for a context switch.** When the timer interrupts a running process, what is the *least* the hardware must do so the process can run again later?
> Save its **program counter**. The jump to the handler overwrites the PC, so no software could save the old one in time; the other registers still hold the old values and can be saved by software (third text, [the minimum](03-architecture.md#10-user-mode-and-kernel-mode)).

**2. State after a timer interrupt.** A running process is interrupted by the timer and the scheduler picks another. What state is the first process in now?
> **Ready** (xv6: `RUNNABLE`). Its time slice ended; it waits for nothing but a CPU, so it is not blocked.

**3. Shared memory by default.** Two processes run the same program. How much of their memory (besides the kernel's) is shared by default?
> **None.** Each has its own page table; the same virtual address maps to different physical frames. Sharing must be set up explicitly.

**4. Using several cores.** How does a system use multiple CPU cores?
> **Each core runs the kernel and picks a task from the shared pool.** Cores are not handed work from outside; every core runs the scheduler loop over the same `ptable` (part 3).

**5. Where is the mode?** Where does the CPU keep whether it is in user or kernel mode?
> **In the CPU itself** (on x86, two bits of `%cs`) — not in RAM, not in the page table, not on the stack.

**6. What keeps user code out of kernel memory?**
> The **MMU**, checking each access against the page table's flags — the **U** bit must be set for user access. Kernel pages are mapped but have U off.

**7. Count the letters.** How many times is each letter printed (all `fork`s succeed)?
```c
fork();
if (fork()) { printf("A"); }
if (fork()) { printf("B"); } else { printf("C"); }
printf("D");
```
> Count processes. After the first `fork`: 2. At `if (fork())` each of the 2 forks → 4; the 2 parents print **A** → **A = 2**. At the next `fork` each of the 4 forks → 8; the 4 parents print **B**, the 4 children print **C** → **B = 4, C = 4**. All 8 print **D** → **D = 8**. Confirmed by running it (with raw `write`, so stdio buffering does not inflate the counts): **A 2, B 4, C 4, D 8**.

**8. A fork loop.** What does `while (1) { if (!fork()) break; }` do, with no `wait`?
> **Infinitely many zombies.** Each turn the parent (`fork` ≠ 0) loops and forks again; the child (`fork` == 0) breaks and returns from `main`, exiting. Nobody reaps them, so every exited child becomes a **zombie** (fourth text, [zombies](04-concurrency.md#5-exec-exit-wait-and-signals)).

**9. Two processes, same virtual address.** P1 writes data at `0x20`; then P2 reads `0x20`. What does P2 get?
> Its **own** page's contents at that address, or a **segmentation fault** if it has nothing mapped there — **never** P1's data. (One page table per process.)

**10. Hard link or symbolic link?** You make a second name for a file and the inode's link count rises. Which is it? What if the count did not change?
> Link count rises → **hard link** (another directory entry for the same inode). No change → **symbolic link** (a small file holding a path).

**11. Largest file / find a byte (xv6).** With 512-byte blocks, 12 direct + 1 indirect: largest file? Which block holds byte 65 000?
> Largest = (12 + 128) × 512 = **71 680 bytes**. Byte 65 000: index = `65000 / 512` = 126 (≥ 12, so indirect, entry `126 − 12 = 114`); position = `65000 − 126·512` = 488.

**12. Translate an x86 address.** Split virtual `0x80100000` into directory index, table index and offset, and give its physical address in the kernel mapping.
> directory = `0x80100000 >> 22` = `0x200`; table = `(… >> 12) & 0x3FF` = `0x100`; offset = `0`. Physical = `0x80100000 − 0x80000000` = `0x00100000` (1 MB).

**13. Page hit or fault, LRU replacement.** 8-bit virtual addresses, 16-byte pages (so the page number is the **high 4 bits**), 4 frames, least-recently-used eviction. Pages `{3, 7, 9, B}` are resident; the LRU order (next to evict first) is `7, 3, B, 9`. Process these accesses:

| # | address | page | resident before? | result |
|---|---|---|---|---|
| A | `0111 0011` W | **7** | yes | **H** |
| B | `0010 1100` R | **2** | no | **M** (evict LRU victim 3) |
| C | `0100 1100` R | **4** | no | **M** (evict B) |
| D | `0010 1100` W | **2** | yes (loaded in B) | **H** |
| E | `1001 0000` R | **9** | yes | **H** |
| F | `1001 0000` W | **9** | yes | **H** |
| G | `1011 0000` R | **B** | no (evicted in C) | **M** |
| H | `0010 1101` R | **2** | yes | **H** |
| I | `0100 1101` R | **4** | yes | **H** |

> **H M M H H H M H H.** The traps: B and C evict the least-recently-used residents (3, then B); by G, page `B` is gone (C evicted it), so it misses; the low 4 bits are only the offset and never change which page is used.

**14. Translate with a TLB.** 256-byte pages, 14-bit virtual / 12-bit physical addresses, a TLB of 4 sets. Translate `0x11f2`, given that the TLB's set 1 holds tag 4 → frame 6 (valid).
> offset = `0x11f2 & 0xFF` = `0xf2`; VPN = `0x11f2 >> 8` = `0x11`. (So VPO = PPO = 8 bits, VPN = 6 bits, PPN = 4 bits.) TLB index = VPN mod 4 = **1**; TLB tag = VPN >> 2 = **4**. Set 1 has tag 4, valid → **hit, no page fault**, frame **6**. Physical = `(6 << 8) | 0xf2` = **`0x6f2`**.

**15. Reading a file from disk.** Name what happens in hardware when a program reads a file.
> A trap (`int`/`SYSCALL`) enters the kernel; the kernel issues the disk request and the process blocks (a context switch runs someone else); the **disk interrupts the CPU** when the transfer is done, and the kernel wakes the process.

**16. Why close file descriptors?**
> Leaving them open leaks kernel resources (memory): each open descriptor holds bookkeeping, and there is a hard per-process limit.

---

## All the rules in short

**What a kernel is for**

- Three jobs: multiplex (share), isolate, let processes interact. A library cannot isolate; a privileged referee can.
- A **system call** is a trap into the kernel (`int $64` / `%eax` on x86, `ecall` / `a7` on RISC-V); the set of system calls *is* the interface.
- Monolithic: all services in kernel mode (xv6, Linux) — fast, but a bug can crash all. Microkernel: services are user processes talking by messages — contained, but slower.

**File descriptors, fork, dup, pipes**

- Small integers; 0 stdin, 1 stdout, 2 stderr; a new one is the **lowest free** number; `close` frees it.
- `fork` **copies** memory and the descriptor table, but the descriptors point at the **same** open-file objects, so the **offset is shared**; `dup` shares the same way within one process. Two separate `open`s → **separate** offsets.
- Redirection: `close(1)` then `open`/`dup` gives the file fd 1; `exec` keeps the descriptor table.
- Pipe: a kernel buffer, a read end and a write end. `read` returns 0 only when **all** write ends are closed — so close unused ends.
- "Everything is a file": one API and namespace; but fits complex devices badly and costs performance. xv6 is not POSIX (no `lseek`).

**A process inside xv6 (32-bit x86)**

- `struct proc`: `pgdir`, `kstack`, `state` (`RUNNABLE`/`RUNNING`/`SLEEPING`/`ZOMBIE`, + `EMBRYO`/`UNUSED`), `tf`, `context`, `ofile[16]`, `cwd`.
- Two stacks: user and kernel. The kernel stack is empty while user code runs; it is private so a process can block inside the kernel.
- `p->tf` = **user** registers, saved on kernel entry → back to user code. `p->context` = a few **kernel** registers (`edi, esi, ebx, ebp, eip`), saved by `swtch` → back to kernel code. Don't mix them up.
- System call: number in `%eax`, `int $64`; hardware raises privilege, switches to the kernel stack; `trap` → `syscall` dispatches on `tf->eax`; result into `tf->eax`; `iret` back to user mode.
- First process: `allocproc` fakes a kernel stack (context → `forkret` → `trapret` → trap frame) so an ordinary return drops into user space at virtual 0; `initcode` calls `exec("/init")`.
- Scheduler: each core runs it over the shared `ptable`, picks a `RUNNABLE` process, loads `%cr3`, `swtch`es to it.

**Page tables, deeper**

- Flat table is huge (x86: 2²⁰ × 4 B = 4 MB; Sv39: 2²⁷ × 8 B = 1 GB). A **tree** skips unmapped subtrees, so you pay only for what you use.
- Index width makes one table fill one page: 10 bits on x86 (1024 × 4 B), 9 bits on RISC-V (512 × 8 B).
- Splits: **x86** 10 + 10 + 12, 2 levels, `%cr3`, `int`. **Sv39** 9 + 9 + 9 + 12, 3 levels, `satp`, `ecall`.
- PTE = frame number + flags. V/P (usable), W (writable), **U** (user allowed; off on kernel pages = the memory half of the mode boundary), R/X (RISC-V). The **MMU** enforces them.
- x86: kernel mapped **high** in every process (above `KERNBASE = 0x80000000`, U off); user part **low** from 0; guard page below the stack. `physical = virtual − KERNBASE`.
- RISC-V: separate kernel page table; a **trampoline** page at the same VA in both, U off, for switching.
- Changing a mapping needs a **TLB flush** (reload `%cr3`; RISC-V `sfence.vma`). A TLB miss ≠ a page fault.
- `kalloc`: a free list of **whole 4 KB pages**; each free page stores the next pointer. Lazy allocation fills a page on first fault. xv6 never pages to disk.

**File systems in layers**

- Block device = numbered fixed blocks (LBA); xv6 block = 512 B.
- Inode = list of the file's block numbers + size; blocks need not be consecutive; the inode has **no name**.
- Directory = an inode whose data is (name, inode number) pairs (`dirent`: 2-byte inum + 14-char name); lookup scans. Path: resolve a component at a time; start at root inode 1 for `/…`, else at `cwd`.
- Byte *n*: index = `n / BSIZE`, position = `n mod BSIZE`, block = `addrs[index]`.
- 12 direct + 1 indirect (128 numbers) → largest file 140 × 512 = **71 680 bytes**.
- Disk layout: boot, super, log, **inodes, bitmap**, data (bitmap after inodes).
- Resolving `/a/b/c` ≈ 4 inode reads + 3 directory-data reads = 7 block reads.
- Hard link = another directory entry, raises `nlink`; `unlink` lowers it; at 0 (and no open) the inode is reclaimed. Symbolic link = a file holding a path, does not raise `nlink`.
- Mount: another file system's root appears at a mount point.

**Open files inside the kernel**

- Three layers: per-process **descriptor table** (`ofile[16]`) → system-wide **open-file table** (`struct file`: offset, ref count, perms, inode ptr; `NFILE` = 100) → **inode**.
- The offset is in the open-file object. `fork`/`dup` share the object (ref count ↑) → shared offset. Two opens → two objects. The object is freed when its ref count hits 0.

**open, read, write**

- `open`: resolve, check, create only if missing and `O_CREATE`, return the lowest fd, or −1.
- `read`: ≤ n bytes from the offset, advance the offset; returns the count, 0 at EOF, −1 on error. `write`: returns the count written, or −1.
- Short reads and writes are normal — **loop** until done. A positive-but-small return is not EOF.
- Library (`FILE *`) buffers in user space → far fewer system calls than raw `read`/`write` (measured: 1000 `fputc` → 1 `write`; 1000 `write` → 1000). `fork` copies that buffer.

**Buffer cache and logging**

- Buffer cache: keeps hot disk blocks in RAM (speed); one locked copy per block (no stale duplicates).
- Logging (write-ahead): log the changed blocks, write a **commit**, then copy to homes. On reboot: commit present → **replay**; absent → **ignore**. All-or-nothing.

**VFS, /proc, FUSE**

- VFS: one file interface over many file-system types. Pseudo file systems: `/proc` (live kernel data), `/dev`, tmpfs (RAM, lost at reboot). FUSE: a user-space daemon serves a file system via `/dev/fuse`.
