# Hooks: running your own code inside the kernel, explained from scratch

This text builds on [Computer architecture](03-architecture.md) ("the third text") for [user and kernel mode](03-architecture.md#10-user-mode-and-kernel-mode), [interrupts](03-architecture.md#9-interrupts-and-exceptions) and [system calls](03-architecture.md#system-calls); on [The kernel](09-kernel.md) ("the ninth text") for how the kernel is built and counts references to its objects; and on [Concurrency](04-concurrency.md) ("the fourth text") for [races](04-concurrency.md#7-races) and [locks](04-concurrency.md#8-critical-sections-mutexes-and-deadlock). It also uses the [Pintos kernel-threads lab text](lab-2-oslab.md) for why [an in-kernel handler must not sleep](lab-2-oslab.md#the-handler-is-a-guest). Those are links to follow, not reading to repeat.

The question of this text is a practical one. You want the kernel to do something new — count a kind of system call, drop a kind of packet, allow or forbid an action — but you may not rewrite it and ship a new one. **eBPF** lets you write a small program, load it into the *running* kernel through a system call, and have the kernel run it at a chosen point — but only after a checker inside the kernel, the **verifier**, has proved it safe. We start with the plainest idea, a hook, and build up to that verifier. (The name once meant "extended Berkeley Packet Filter"; it no longer stands for anything.)

**Contents**

1. [What a hook is](#1-what-a-hook-is)
2. [The problem eBPF solves](#2-the-problem-ebpf-solves)
3. [The parts: program, type, helpers, maps, loader](#3-the-parts-program-type-helpers-maps-loader)
4. [The life of a program](#4-the-life-of-a-program)
5. [Where the hooks sit](#5-where-the-hooks-sit)
6. [A complete example, line by line](#6-a-complete-example-line-by-line)
7. [The verifier: the strict gate](#7-the-verifier-the-strict-gate)
8. [JIT: from bytecode to machine code](#8-jit-from-bytecode-to-machine-code)
9. [Maps and races](#9-maps-and-races)
10. [Hooks as a security mechanism](#10-hooks-as-a-security-mechanism)
11. [Three ways to change the kernel, and mixed questions](#11-three-ways-to-change-the-kernel-and-mixed-questions)
12. [All the rules in short](#all-the-rules-in-short)

---

## 1. What a hook is

A **hook** is a point in a program where *somebody else's* function can be plugged in and called. The owner of the hook does not know in advance what that function does; it only promises: "when I reach this point, I call whatever function you gave me." Like a coat hook on a wall — the wall decides *where* the hook is, you decide *what* to hang on it. You have met one already: the [interrupt table](03-architecture.md#9-interrupts-and-exceptions) is a row of hooks. In C, the smallest hook is a **function pointer** — a variable holding the address of a function, so you can call "whatever is stored here" without knowing which it will be.

```c
#include <stdio.h>

/* The hook: a place to hang a function. NULL means "nothing hung here". */
int (*on_open)(const char *name) = NULL;

/* The core code asks the hook first, then does the real work. */
void open_file(const char *name) {
    if (on_open && on_open(name) != 0) {   /* ask the hook */
        printf("open of %s refused\n", name);
        return;                            /* the hook said no */
    }
    printf("opening %s\n", name);          /* the real work */
}

/* Somebody else's function, hung on the hook later. */
int my_policy(const char *name) {
    return name[0] == '.' ? -1 : 0;        /* refuse hidden files */
}

int main(void) {
    open_file("notes.txt");     /* no hook yet -> opening notes.txt */
    on_open = my_policy;        /* hang my function on the hook */
    open_file("notes.txt");     /* -> opening notes.txt */
    open_file(".secret");       /* -> open of .secret refused */
}
```

A hook can do three kinds of thing, and every kind of hook below can do them:

- **observe before** the action: look at the input and record something, then let the work happen;
- **observe after** it: look at the result once the work is done;
- **decide**: return a value that says *yes* or *no*, and so change what happens — here `-1` means "do not do the real work".

The first two only *watch* (an **observing** hook); the third *controls* (a **deciding**, or enforcing, hook). Keep these two words apart: part 10, and the exam, turns on the difference.

### From a function pointer to the kernel

In eBPF the owner of the hook is **the kernel** and the plugged-in function is **your program** — with one extra demand the C example does not make. A wild function pointer in your process crashes only your process; one in [kernel mode](03-architecture.md#10-user-mode-and-kernel-mode) crashes the whole machine. So the kernel first **proves** your function is safe (part 7).

### Check yourself

1. Name the three things a hook can do.
2. What does `open_file(".secret")` print after `on_open = my_policy`, and is `my_policy` observing or deciding?

**Answers.** 1. Observe before, observe after, or decide (allow/deny, or change the result). 2. `open of .secret refused`; `my_policy` is a deciding hook — its return value refused the open.

---

## 2. The problem eBPF solves

### Why not just change the kernel?

Say you want the kernel to count how often each program opens a file, or to drop a kind of packet. The obvious way — edit the kernel source and build a new kernel — is slow and risky: the kernel is one big program shared by everyone (the ninth text), so a change must be reviewed, released and rolled out (**weeks or months**); a bug there can crash *every* program; and you cannot try an idea and undo it a minute later.

### Why not a kernel module?

Linux lets you load a **kernel module**: compiled code added to the running kernel without a reboot. Fast to load — but a module runs **unchecked** in kernel mode, ordinary machine code with full power. Nothing stops it dereferencing a bad pointer, looping forever, or scribbling over kernel data; it is trusted completely, so one small mistake takes the whole system down.

### Why not bypass the kernel?

A third route is **kernel bypass** (and the related **library OS**): give one application direct control of the hardware and skip the kernel. Fast, but it gives up what the kernel is *for* — sharing the machine, isolating programs, the normal services. It suits one dedicated application, not a general system.

### What eBPF offers

eBPF sits between a module (fast, unsafe) and a new kernel (safe, slow), aiming for three things at once:

1. **Safe customization.** You add behaviour in kernel mode, but the verifier (part 7) proves it cannot harm the kernel; anything it cannot prove safe is *rejected*.
2. **Fast load and unload at run time.** Load in milliseconds, detach when done — no reboot, no new kernel.
3. **Integration with kernel state.** The program reads the kernel's own live data and shares results with user space through **maps**.

Part 11 lays the three routes side by side.

### Check yourself

1. A kernel module and an eBPF program both run in kernel mode. What is the key difference?
2. Why is shipping a new kernel a poor way to try a small idea?

**Answers.** 1. A module is not checked and can crash the kernel; an eBPF program must pass the verifier first. 2. It is slow to build and roll out (weeks or months), and hard to turn off again.

---

## 3. The parts: program, type, helpers, maps, loader

Six words name the whole system; the rest of the text uses them constantly.

| Part | What it is | Where it lives |
|---|---|---|
| **program** | the bytecode you load — your plugged-in function | kernel |
| **hook** | the point where the program is attached and run | kernel |
| **program type** | the kind of program; fixes input, helpers and where it may attach | — |
| **helper** | a kernel function the program is allowed to call | kernel |
| **map** | a data structure shared between runs and with user space | kernel + user space |
| **loader** | the user-space tool that loads and attaches the program | user space |

### Who runs where

This split is the thing to keep straight:

```text
   USER SPACE                         |   KERNEL
                                      |
   loader (libbpf / BCC / bpftrace)   |   verifier  ->  JIT
        |   bpf() system call         |      |
        +------------------------------>   program (bytecode -> native)
        |                             |        |   runs at the HOOK,
   reads results  <----- map -------- + ------ +   calls HELPERS
                                      |
```

The **loader** is an ordinary user-space program, and the only part that uses the `bpf()` **system call** (libbpf, BCC, bpftrace); it loads the program, creates maps and attaches it. The **program** runs in the **kernel** at the hook, and may call only **helpers** — never arbitrary kernel functions, and **which helpers are allowed depends on the program type**. A **map** is kernel memory *both* sides reach; since the program's stack is wiped after each run, anything counted up lives in a map. Keep the two directions apart: user space → kernel is the **`bpf` system call**; program → kernel is a **helper**.

### Program type: the single most important choice

The **program type** is chosen when you write the program (through the section name — part 6). It fixes four things at once: the **input** (its *context* — a network program gets a packet, a tracing program gets function arguments); what it **may do**; which **helpers** it may call; and **where** it can attach. So "XDP", "kprobe", "tracepoint" and "LSM" programs are quite different animals. Part 5 lists the main ones.

### Registers and bytecode (background)

An eBPF program is **bytecode** for a small virtual machine with **eleven 64-bit registers, r0 to r10**. The native mapping comes in part 8, but r0 and r10 show up in the example and the verifier, so fix their roles now:

| Register | Role |
|---|---|
| **r0** | return value (of each helper call, and of the program) |
| **r1–r5** | arguments to helpers; `r1` holds the context at program start |
| **r6–r9** | callee-saved — they survive a helper call |
| **r10** | **read-only** frame pointer: points to the top of the program's stack |

Only r1–r5 pass arguments (never on the stack — five is a hard limit), and r10 being read-only means the program cannot forge a stack pointer.

### Check yourself

1. Your program needs to pass a result to a user-space tool. Where does it put it, and why not a local variable?
2. Two programs call `bpf_map_lookup_elem`; one is refused at load. How can the same helper be allowed for one and not the other?

**Answers.** 1. In a map; a local variable is on the stack, gone when the program returns, and invisible to user space. 2. The allowed helper set depends on the program type.

---

## 4. The life of a program

The whole journey, from a C file to detached, in seven steps. Step 3 is just an ordinary [system call](03-architecture.md#system-calls), because the loader is just a user program.

```text
  1. write restricted C        (a .bpf.c file, one function per hook)
  2. clang -target bpf         ->  bytecode in an ELF object file
  3. loader: bpf(BPF_PROG_LOAD)    sends the bytecode into the kernel
  4. kernel: VERIFY, then JIT      prove safe, compile to native code
       |-- fails -> rejected, nothing is loaded
       |-- ok    -> returns a file descriptor for the program
  5. loader: bpf(BPF_LINK_CREATE)  attach the program to a hook -> a LINK
  6. runs at every hit of the hook; shares data through maps
  7. close the link  -> detached;  close the program fd -> freed
```

**Restricted C** is ordinary C with the limits part 7 will spell out; the compiler turns it into bytecode.

### Lifetime by reference count

`BPF_PROG_LOAD` returns a **file descriptor** (fd) — the small integer `open` returns (the ninth text); maps are fds too. Programs, maps and links live as long as **something refers to them**, exactly like the reference count on a file: each open fd and each link is a reference. Close the **link** and the program is detached; close the program's last **fd** and it is freed. (A **link** is one object for *one attachment* of a program to a hook; the same program can be attached through several.)

The catch: the loader is a normal process, so when it exits its fds close, the counts hit zero, and the program and maps vanish — even if you wanted them to keep running. **Pinning** solves this: the loader gives the object a name in a special file system, **bpffs** (mounted at `/sys/fs/bpf`), and that name holds a reference. To really remove it you must both close it *and* remove the pin.

```text
   hook  <----  link  ---->  program  ---->  map
                  ^             ^             ^
              a reference    a reference   a reference
            (an open fd, or a pin in /sys/fs/bpf) keeps each one alive
```

**Watch out.** First, **verify once, run many**: verification and JIT happen **at load** (step 4), not on each hit. Second, **loading and attaching are separate**: a program loaded but never attached does nothing. Third, **hook ≠ program ≠ link** — the hook is the *place*, the program the *code*, the link the *attachment*. Exam questions mix these up on purpose.

### Check yourself

1. A loader attaches a program, then exits. What happens to the program, and how would you keep it running?
2. At which step is the program checked for safety?

**Answers.** 1. Its fds close, the count hits zero, and the program is detached and freed; **pin** it in bpffs to keep a reference. 2. Step 4, at load, before it ever runs.

---

## 5. Where the hooks sit

A program type attaches only to a matching kind of hook. Here is where the main families sit in the life of a request:

```text
                         user program
                              |
      (uprobe) ...............|.......... a chosen spot in a user binary
                              | system call
   ===========================|=========================== user / kernel
      (tracepoint, kprobe) ...|.......... entry of a kernel function
                              v
                         [ kernel work ]
      (kretprobe) ...........back......... return of a kernel function
                              |
   network card -> (XDP) -> (TC) -> normal network stack -> socket
                              |
      (LSM) .....before a security-relevant action: allow or deny
```

For each family, the key question is: can it only **observe**, or also **decide**?

### Tracing: watching the kernel and programs

| Hook | Where it fires | Observe or decide |
|---|---|---|
| **tracepoint** | a named, stable spot the kernel authors placed (e.g. `sys_enter_openat`) | observe |
| **kprobe** / **kretprobe** | **entry** / **return** of almost any kernel function | observe |
| **uprobe** / **uretprobe** | **entry** / **return** of a function in a user program | observe |

A **tracepoint** is a spot the kernel developers marked on purpose, fairly stable across versions (system-call entry and exit are tracepoints). A **kprobe** is a *custom* hook — point it at nearly any kernel function by name — and a **kretprobe** fires on **return**, so you can read the return value and time a function; **uprobe**/**uretprobe** do the same for a user program. These are all **observing** hooks — good for profiling and tracing, not enforcing.

### Networking: XDP and TC

Network hooks run on packets and *can* decide: drop, pass, or redirect.

- **XDP** (eXpress Data Path) runs in the **network driver**, the moment a packet arrives, **before the normal network stack** builds its packet structure — the fastest place to drop a packet (used for DDoS filtering and load balancing). An XDP program returns an action:

  | Return | Meaning |
  |---|---|
  | `XDP_PASS` | hand the packet to the normal network stack |
  | `XDP_DROP` | discard it right here (very cheap) |
  | `XDP_TX` | send it back out the same interface |
  | `XDP_REDIRECT` | send it elsewhere |
  | `XDP_ABORTED` | error; drop and raise a trace event |

- **TC** (traffic control) hooks run a little later, *inside* the stack, after the packet structure is built — more facts available, but after more work.

So XDP is earliest and cheapest, TC slightly later with more to work with. Both **decide**.

### Security: LSM

The **Linux Security Module** (LSM) framework is a set of hooks the kernel already calls just before security-sensitive actions — opening a file, changing memory protection, loading a program. An **LSM program** returns **0 to allow** or a **negative error** (`-EPERM`) to **deny**. This is the one family *built* to enforce policy rather than only watch (part 10).

### Watch out: the handler cannot sleep

An eBPF program runs *inside* the kernel event it hooks, often where the kernel [must not sleep](lab-2-oslab.md#the-handler-is-a-guest), like an interrupt handler: it must be short and **must not block or sleep**. That is one reason results go into maps, read later by user space, rather than the program doing slow I/O itself.

### Check yourself

1. You want to drop certain packets as early and cheaply as possible. Which hook?
2. You want a kernel function's return value. Which hook?
3. Which can *enforce* a policy rather than only observe: a tracepoint, or an LSM hook?

**Answers.** 1. XDP (in the driver, before the stack). 2. A kretprobe (fires on return). 3. The LSM hook; its return value allows or denies. A tracepoint only observes.

---

## 6. A complete example, line by line

Goal: **count how many times each process calls `openat`** (the system call behind `open`). We attach to the tracepoint for `openat` entry, keep a per-PID counter in a hash map, and let a user-space tool read it.

### The kernel-side program

```c
/* count_openat.bpf.c  -- build: clang -O2 -g -target bpf -c count_openat.bpf.c */
struct {
    __uint(type, BPF_MAP_TYPE_HASH);      /* a hash map: key -> value   */
    __uint(max_entries, 1024);            /* room for 1024 PIDs         */
    __type(key,   __u32);                 /* key   = process id (PID)   */
    __type(value, __u64);                 /* value = a counter          */
} counts SEC(".maps");

char LICENSE[] SEC("license") = "GPL";

SEC("tp/syscalls/sys_enter_openat")       /* the HOOK: openat entry     */
int count_openat(void *ctx)
{
    __u32 pid = bpf_get_current_pid_tgid() >> 32;   /* helper: who am I */
    __u64 *val = bpf_map_lookup_elem(&counts, &pid);
    if (val) {                                      /* NULL check!      */
        __sync_fetch_and_add(val, 1);               /* atomic +1        */
    } else {
        __u64 one = 1;
        bpf_map_update_elem(&counts, &pid, &one, BPF_ANY);  /* first time */
    }
    return 0;
}
```

Reading it line by line:

- **`SEC("...")`** puts what follows into a named ELF **section**, which the loader reads to learn what each thing is. `SEC(".maps")` declares the map; `SEC("license") = "GPL"` carries the licence string (many helpers are GPL-only); `SEC("tp/syscalls/sys_enter_openat")` picks the hook *and* program type at once — `tp/...` is a tracepoint program, here on `openat` entry.
- **`ctx`** is the program's input, its shape fixed by the type; we do not need its fields here. **`bpf_get_current_pid_tgid()`** is a **helper** returning the thread id in the low 32 bits and the PID in the high 32 bits, so `>> 32` keeps the PID.
- **`bpf_map_lookup_elem(&counts, &pid)`** returns a **pointer into the map value, or `NULL`** if there is no entry yet — a direct reference to kernel memory, so writing through it updates the map in place.
- **`if (val)`** is the **NULL check** the verifier *forces*: touching a `NULL` from the lookup is a bad kernel access (part 7).
- **`__sync_fetch_and_add(val, 1)`** adds one **atomically** — one indivisible step, because several CPUs can run this program at once for the same PID, so a plain `*val += 1` would be a [race](04-concurrency.md#7-races) (part 9). The `else` branch inserts a fresh `1` the first time; **`return 0`** is ignored for a tracepoint.

### What the compiler produced

Compiling this with `clang -O2 -g -target bpf` gives real eBPF bytecode. The key instructions of the lookup–check–add, from `llvm-objdump -d`, read:

```text
 0: call 0xe                      ; bpf_get_current_pid_tgid  (helper 14)
 1: r0 >>= 0x20                   ; >> 32, keep the PID
 2: *(u32 *)(r10 - 0x4) = r0      ; store PID on the stack (r10 = frame pointer)
 ...
 7: call 0x1                      ; bpf_map_lookup_elem        (helper 1)
 8: if r0 == 0x0 goto +0x3        ; the NULL check
 9: r1 = 0x1
10: lock *(u64 *)(r0 + 0x0) += r1 ; the atomic add (note the "lock" prefix)
 ...
21: call 0x2                      ; bpf_map_update_elem        (helper 2)
22: r0 = 0x0
23: exit
```

These are the real instructions the compiler emitted here. Notice: calls go to numbered **helpers**; `r10` is the **frame pointer**; and the atomic add is a single `lock ... +=` instruction (the `lock` prefix is what matters).

### The user-space side

The loader is an ordinary program; with libbpf and a generated "skeleton" it is roughly:

```c
skel = count_openat_bpf__open_and_load();  /* create map, verify, JIT, load */
count_openat_bpf__attach(skel);            /* create the link: now it runs  */
while (!stop) {
    sleep(1);
    /* walk the map with bpf(BPF_MAP_GET_NEXT_KEY) + BPF_MAP_LOOKUP_ELEM */
    print_counts(skel->maps.counts);
}
count_openat_bpf__destroy(skel);           /* close links and fds           */
```

The loader never sees a single `openat`: the kernel program counts at the hook, and the loader reads the shared map on its own schedule. That division — **a fast tiny program in the kernel, slow reporting in user space, a map between** — is the pattern behind almost every eBPF tool.

### Check yourself

1. What tells the loader that `count_openat` is a tracepoint program for `openat`?
2. Remove the `if (val)` test. What happens, and when?

**Answers.** 1. The section name `SEC("tp/syscalls/sys_enter_openat")`. 2. The program is **rejected at load time**, because it could dereference a `NULL` returned by the lookup.

---

## 7. The verifier: the strict gate

The **verifier** is a strict gate at the kernel door, and the heart of eBPF. Before your program is let in, it reads the code and tries to **prove** it cannot do anything bad; if it cannot, it says no and `BPF_PROG_LOAD` fails. It does this **once, at load, without running the program** — reasoning about every path instead. It must, because the program runs in [kernel mode](03-architecture.md#10-user-mode-and-kernel-mode) with no memory protection to catch a mistake.

### What the verifier guarantees

If a program passes, these hold: **memory and type safety** (every access is inside something the program may touch — a map value, its stack, the checked part of a packet — and a number is never used as a pointer); **no uninitialised reads and no leaks** (it never reads unwritten stack, and a kernel pointer never reaches user space); **termination** (no endless loops); **resource safety** (anything acquired is released before every exit, at most one lock at a time — the kernel's own [deadlock discipline](04-concurrency.md#8-critical-sections-mutexes-and-deadlock)); and **context rules** (only the input and helpers its program type allows).

### How it reasons: register ranges

The core trick is to track, for **each register**, not one value but what it *could* hold: a **type** (scalar, pointer-to-map-value, pointer-to-packet, …) and, for a number, the **range** `min..max`. Each instruction updates this; a conditional jump *splits* it. Follow an index into an 8-byte value:

| Instruction | What the verifier knows about `r1` |
|---|---|
| `r1 = bpf_get_prandom_u32()` | `0 .. 4294967295` (any 32-bit number) |
| `r1 &= 7` | `0 .. 7` (masking keeps the low 3 bits) |
| `if r1 > 5 goto out` (fall-through) | `0 .. 5` (jump not taken) |
| `r2 = map_value + r1` | `r2` points `0..5` into the value |
| `r0 = *(u8 *)(r2 + 0)` | read of byte `0..5`: inside an 8-byte value → **OK** |

The masking makes `r1` provably `0..7`; the branch narrows it to `0..5`. The verifier now *knows* the access is in bounds — proved for the whole range at once. Remove the `&= 7` and it cannot prove an upper bound, so it rejects.

### The classic rejections

The reasons a correct-looking program is thrown out, each with a tiny example and the fix:

**(a) Missing NULL check after a map lookup.** A lookup returns a pointer *or NULL*; the verifier marks the result `map_value_or_null`, and you must test it before use — the reason for the `if (val)` in part 6.

```c
__u64 *v = bpf_map_lookup_elem(&m, &k);
*v += 1;            /* REJECT: R0 invalid mem access 'map_value_or_null' */
```
Fix: `if (v) *v += 1;`.

**(b) Out-of-bounds packet access.** A packet's length is known only at run time; the program gets `data` (start) and `data_end` and must compare against `data_end` before reading.

```c
struct ethhdr *eth = data;
if ((void *)(eth + 1) > data_end)   /* the bounds check */
    return XDP_PASS;
__u16 proto = eth->h_proto;         /* OK: bytes up to eth+1 are proven present */
```
Remove the `if` and the read is rejected ("invalid access to packet"): the packet might be shorter.

**(c) Reading uninitialised stack.** Reading a stack slot you never wrote is rejected — the bytes could be leftover kernel data. Fix: initialise it first.

```c
__u64 x;                               /* never set */
bpf_map_update_elem(&m, &k, &x, 0);    /* REJECT: invalid read from stack */
```

**(d) Leaking a kernel pointer.** Storing a pointer into a map that user space can read would hand it a real kernel address. Fix: store only plain numbers.

```c
__u64 *slot = bpf_map_lookup_elem(&m, &k);
*slot = (__u64)&some_kernel_thing;     /* REJECT: leaking pointer to user space */
```

**(e) An unbounded loop.** The verifier must prove termination; a loop whose end it cannot bound is rejected. Fix: give it a constant bound, or use `bpf_loop()` (below).

```c
while (1) { ... }                      /* REJECT: cannot prove it ends */
```

**(f) A lock still held at exit (or a second lock).** Anything acquired must be released on **every** path before return, and only one lock may be held at a time. Fix: unlock on every path.

```c
bpf_spin_lock(&v->lock);
if (cond) return 0;                    /* REJECT: unreleased lock on this path */
bpf_spin_unlock(&v->lock);
```

### Loops today

Older documentation says loops are forbidden and must be unrolled. That is out of date. **Since Linux 5.3, bounded loops are allowed**: the verifier explores the loop iteration by iteration and accepts it if the end is reached within its work budget. The catch is cost — it checks every permutation, so a wide bound can blow the budget and be rejected though correct. For big ranges the **`bpf_loop()` helper** (added in Linux 5.17) runs the body as a callback without walking each iteration. An **unbounded** loop is still rejected.

### Pruning: why the analysis finishes

Following every path separately would explode: *n* branches give up to 2ⁿ paths. So the verifier **prunes**: reaching an instruction in a state already covered by one it proved before, it stops exploring that path. This is what keeps verification feasible on real programs.

```text
path 1 reaches line 20 with   r1 = 0..9,  r2 = buf + 0..8    -> proven safe
path 2 reaches line 20 with   r1 = 3,     r2 = buf + 4       -> already covered: PRUNED
```

### The limits

Numbers the kernel documentation states:

| Limit | Value |
|---|---|
| stack size | **512 bytes** (`MAX_BPF_STACK`); up to **2 KiB** where the JIT supports large stacks |
| program size / work | **4096** instructions without `CAP_BPF`; up to **1 million** with it |
| registers | 11, named **r0–r10** (part 8) |

Declare a big local array and the program is rejected for the stack limit — which is why real data lives in maps.

### A toy verifier, and accept/reject exercises

A small Python model that tracks register types and ranges — **not** the real verifier, only a teaching toy — gives these verdicts:

| Program (sketch) | Verdict | Reason |
|---|---|---|
| map lookup → `if (val)` → deref | **ACCEPT** | NULL check present |
| map lookup → deref (no check) | **REJECT** | may dereference NULL |
| `data` → bounds-check 14 → read at 12 | **ACCEPT** | 12+2 ≤ 14 checked |
| `data` → read at 12 (no check) | **REJECT** | 0 bytes checked, out of bounds |
| `idx &= 63` → `array[idx]`, array has 64 | **ACCEPT** | index proven `0..63` |
| `idx` from a map value → `array[idx]` | **REJECT** | index could be anything |
| read `r6` before writing it | **REJECT** | uninitialised register |
| use 300 + 300 bytes of stack | **REJECT** | 600 > 512 |

**Watch out.** **Rejected ≠ unsafe in fact.** The verifier is *conservative*: it may reject a program that would actually be fine, because it could not *prove* it safe — but it never accepts an unsafe one.

### Check yourself

1. Why is `*bpf_map_lookup_elem(&m,&k) += 1;` rejected, and how do you fix it?
2. A program reads `data[20]` of a packet after `if (data + 16 > data_end) return;`. Accept or reject?
3. A program takes a spin lock and returns early without unlocking. Accept or reject?

**Answers.** 1. The result may be NULL; dereferencing it is an invalid access. Fix: `if (v) *v += 1;`. 2. **Reject**: only 16 bytes are checked, byte 20 is past that. 3. **Reject**: the lock is still held on the early-return path — everything acquired must be released on every path.

---

## 8. JIT: from bytecode to machine code

### Two stages, two jobs

Loading has two stages inside the one `bpf()` call. The **verifier** decides *whether* the program may run. The **JIT** ("just-in-time") compiler then makes it *fast* by translating the verified bytecode into the **native machine code** of the real CPU. Without it the bytecode runs in a slower **interpreter** (a kernel loop reading one instruction at a time); with it, the program *is* native code.

```text
   restricted C  --clang-->  eBPF bytecode  --verify-->  (approved)  --JIT-->  native code
                              r0..r10, generic            once               x86-64 / arm64
```

### Verify once, run many

> **The verifier runs once, at load. The JIT runs once, at load. Then the native code runs on every hit of the hook, with no checks.**

This is enough because the loaded code cannot change and every path was already proven safe. Run time pays nothing for safety: a hook hit a million times a second costs only the native code. (The JIT maps the virtual machine's `r0`–`r10` onto the real CPU's registers; because the bytecode is architecture-neutral, the *same* program runs on different CPUs.)

**Watch out.** The JIT does **not** check safety — that was the verifier's job; it only translates approved code. "Just-in-time" here means "at load time", not "on each call".

### Check yourself

1. What does the verifier decide, what does the JIT do, and why is verifying only once safe?
2. Which register holds a helper's return value? Which is the frame pointer?

**Answers.** 1. The verifier decides whether it is safe; the JIT turns verified bytecode into native code (both at load). Once is enough because the loaded code cannot change. 2. r0 holds the return value; r10 is the read-only frame pointer.

---

## 9. Maps and races

### Why races appear

The fourth text showed that [unsynchronised access to shared data is a race](04-concurrency.md#7-races). A map is **shared kernel state**, and the same program runs on **several cores at once** (the `openat` tracepoint fires on every core that calls it), all touching the same entry. Our `count += 1` is really read, add, write; if two cores interleave, one increment is lost:

```text
   core A: read 5            core B: read 5
   core A: add 1 -> 6        core B: add 1 -> 6
   core A: write 6           core B: write 6      <- should be 7, one count lost
```

### Fix 1: atomic add

Do the whole read-add-write as **one indivisible operation** — in C `__sync_fetch_and_add(val, 1)`, in the bytecode the single `lock *(u64 *)(r0+0) += r1` instruction from part 6. No interleaving is possible, so no count is lost; this is the [atomic operation](04-concurrency.md#8-critical-sections-mutexes-and-deadlock) of the fourth text.

### Fix 2: per-CPU maps

Atomics still make cores contend for the same memory, slow when the hook is very hot. A **per-CPU map** keeps a *separate copy of each value for each core*, so each core updates only its own — no sharing, no race, a plain `+= 1` is fine. User space reads all the copies and **adds them up**.

| | plain `*val += 1` | atomic add | per-CPU map |
|---|---|---|---|
| race-safe? | **no** — updates lost | yes | yes |
| cost at high rate | — | cores contend for one value | no contention |
| user-space read | read the value | read the value | read all copies and add them |

Per-CPU maps are the usual choice for high-rate counters; use an atomic add when you truly need one shared value.

**Watch out.** A plain local variable has no race (nothing is shared) — but it is gone when the program returns (part 3). Data that must survive or be shared belongs in a map, and then you must handle the race with atomics or per-CPU maps, which (unlike a sleeping lock) never block.

### Check yourself

1. Why can a single eBPF program hit a race on one map entry?
2. A counter is updated extremely often and read once a second. Which map suits it, and what must the reader do?

**Answers.** 1. The hook can fire on several CPUs at once, so several copies of the program touch the same entry simultaneously. 2. A per-CPU map (no contention); the reader must sum the per-core copies.

---

## 10. Hooks as a security mechanism

### A hook is a place to decide

Part 1 showed a hook can **decide**, not just observe. Put a deciding hook *in front of* a sensitive action and you have a place to enforce a rule: a request arrives, the program inspects it, and the kernel allows or denies on its answer.

```text
   request to open /etc/shadow
        |
        v
   [ LSM hook ]  --->  your policy program  --->  return 0 (allow) or -EPERM (deny)
        |
        v
   kernel carries out, or refuses, the open
```

The **LSM** hooks (part 5) sit just before file opens, memory-protection changes and program loads. Here is a program on the `bpf` LSM hook that blocks the `bpf()` system call itself:

```c
SEC("lsm/bpf")
int BPF_PROG(lsm_bpf, int cmd, union bpf_attr *attr, unsigned int size, int ret)
{
    if (ret != 0)        /* an earlier program already decided: respect it */
        return ret;
    return -EPERM;       /* otherwise: deny */
}
```

`ret` carries any earlier program's verdict (LSM programs are **chained**). Deny is just **returning a negative error**, which the kernel turns into a failed system call: that one number is the whole enforcement.

### From a hook to a reference monitor

A hook gives you a **place** to intercept an access — but a place is not yet a complete security mechanism. The security literature calls a complete one a **reference monitor**, which must have three properties:

1. **Complete mediation.** It intercepts **every** attempt to reach the protected objects — no path around it (a gate only helps if the fence has no hole).
2. **Tamper resistance.** An attacker cannot modify or disable it.
3. **Verifiability.** It is small and simple enough to convince yourself it is correct.

A single LSM hook is one interception point; for the whole system to be a reference monitor the framework must cover *all* paths to an object, live out of reach, and be simple enough to check. eBPF supplies the interception point, the framework and your policy the rest. A later text takes monitors up in full; hold especially onto **complete mediation**, which is what the exam asks.

**Watch out — the exam trap.** Tracing, profiling and "observing how information flows" are things eBPF hooks help with, but they only *watch*; they do not **enforce**. Enforcing means being able to say **no** — which a deciding hook in a reference monitor can do.

### Who may load programs

Because an eBPF program runs in the kernel, loading one is privileged. After past exploits, **unprivileged eBPF is off by default**. Loading normally needs **`CAP_BPF`** (added in Linux 5.8), usually with a type-specific capability — `CAP_NET_ADMIN` for networking, `CAP_PERFMON` for tracing; full root also works. So you trust the verifier, but also limit who may invoke it.

### CO-RE and BTF, in short

A tracing program reads the kernel's own data structures, whose field offsets differ between kernel versions. **BTF** (BPF Type Format) is compact type information describing them, which the running kernel exposes at `/sys/kernel/btf/vmlinux`. **CO-RE** ("compile once, run everywhere") uses BTF to **adjust field offsets at load time**, so one compiled binary runs on many kernels.

### Open problems

eBPF is not finished. It is **hard to use** (the verifier's errors are famously obscure); the **verifier rejects some valid programs** and, being complex, may itself contain bugs; and **code reuse** between programs is limited.

### Check yourself

1. What is the difference between an LSM hook *observing* and *enforcing*?
2. Name the three properties of a reference monitor. Which does a hook most directly provide?

**Answers.** 1. Observing only reads/records; enforcing returns a verdict (`0` allow / `-EPERM` deny) that changes what the kernel does. 2. Complete mediation, tamper resistance, verifiability; a hook provides the *place to intercept*, not all three.

---

## 11. Three ways to change the kernel, and mixed questions

### The comparison

| | Change the kernel source | Loadable module | eBPF program |
|---|---|---|---|
| **Runs in kernel mode?** | yes | yes | yes |
| **Checked for safety?** | only by human review | **no** | **yes, by the verifier** |
| **A bug can crash the machine?** | yes | **yes** | **no** (rejected, or confined) |
| **Load/unload at run time?** | no — needs a new kernel (weeks–months) | yes, risky | yes, in milliseconds |
| **Can call any kernel function?** | yes | yes | **no — only allowed helpers** |
| **Loops, big stacks, blocking?** | yes | yes | **restricted** (bounded loops, 512 B stack) |

In one row: **eBPF is the only column that is both changeable at run time and checked for safety** — the speed of a module without its danger, bought by giving the verifier some freedom.

### The two exam questions

Both of this topic's past exam questions are about the security idea; their official answers are **C** and **D**.

**Q1 (necessary property of a reference monitor).**
A. all pointer references in user programs are tracked.
B. its implementation is kept secret from the attacker.
C. it intercepts all attempts to access objects.
D. it logs every denied request.

> **Answer: C.** Complete mediation — intercepting *every* access — is the necessary property. Secrecy (B) is "security by obscurity", not a security property; logging (D) is useful but not required; tracking user pointers (A) is not what a monitor does.

**Q2 (how kernel hooks enforce security policies).**
A. to prove a user program meets its specification.
B. they enable tracing program behaviour.
C. they enable observing how information flows.
D. they can be used to implement a reference monitor.

> **Answer: D.** Enforcing means allowing or denying; an LSM hook can be the interception point of a reference monitor. B and C only *observe*; A is not something a hook does.

Two traps to close with. "The JIT makes sure my program can't crash the kernel" is wrong — the **verifier** proves safety, the JIT only compiles for speed. And `val = bpf_map_lookup_elem(&m,&k); *val += 1;` has *two* faults: no **NULL check** (rejected), and, once fixed, a cross-CPU **race** on the `+=`.

---

## All the rules in short

**Parts.** A **hook** is a place where external code is called (before, after, or in place of an action, with a possible veto) — a function pointer, but checked. **Observing** hooks only look (tracepoint, kprobe/kretprobe, uprobe/uretprobe); **deciding** hooks change the outcome (XDP, TC, LSM). Parts: **program** (bytecode), **hook** (place), **program type** (fixes input, helpers, where it attaches), **helper** (kernel function the program may call), **map** (shared storage), **loader** (user space). User space → kernel: the `bpf` **system call**; program → kernel: **helpers**. Registers: r0 return, r1–r5 args (r1 = context), r6–r9 callee-saved, **r10 read-only frame pointer**.

**Why eBPF.** Rebuilding the kernel is slow and risky; a **module** is fast but unchecked and can crash the machine; **bypass** gives up the kernel's services. eBPF = fast load + **verified safe** + kernel-integrated.

**Life.** restricted C → `clang -target bpf` → `bpf(BPF_PROG_LOAD)` = **verify + JIT** (returns an fd) → `bpf(BPF_LINK_CREATE)` attach → runs at the hook, shares via maps → close link = detach, close fd = free. Objects live by **reference count**; **pin** in bpffs (`/sys/fs/bpf`) to outlive the loader. Loaded but not attached = nothing happens.

**Where.** tracepoint/syscall (stable); kprobe/kretprobe (any kernel function, entry/return); uprobe/uretprobe (user). **XDP**: in the driver, before the stack (`XDP_PASS/DROP/TX/REDIRECT/ABORTED`). **TC**: later, more facts. **LSM**: enforce — `0` allows, negative (`-EPERM`) denies, chained through `ret`. A program **must not sleep or block**.

**The verifier (once, at load, without running).** Guarantees memory/type safety, no uninitialised reads, no pointer leak, termination, released locks/refs (one lock at a time), type-allowed helpers only. Tracks each register's type and value **range**; a branch narrows it. Classic rejections: (a) missing **NULL check** after a map lookup; (b) **out-of-bounds packet** access (compare `data_end` first); (c) **uninitialised stack** read; (d) **leaking a kernel pointer**; (e) an **unbounded loop**; (f) a **lock held at exit**. **Bounded loops** since Linux 5.3; `bpf_loop()` since 5.17; unbounded rejected. **Pruning** skips a path already covered. Limits: stack **512 B** (2 KiB with large-stack JITs); **4096** instructions without `CAP_BPF`, **1 million** with it. Conservative: may reject a safe program, never accepts an unsafe one.

**JIT.** Verifier decides *whether* it runs; JIT translates verified bytecode to **native machine code** for speed. **Verified once, compiled once, run many times**, no run-time checks.

**Maps and races.** A map is shared kernel state; many cores run the program at once → a **race** on `count += 1`. Fix with an **atomic add** (the `lock` bytecode) or a **per-CPU map** (one copy per core, summed in user space).

**Security.** A deciding hook is a **place for a reference monitor**, which needs **complete mediation** (intercept *all* accesses), **tamper resistance** and **verifiability**; the hook supplies the place, the framework and policy the rest. Observing does **not** enforce. Loading is privileged: unprivileged eBPF off by default; **`CAP_BPF`** (Linux 5.8) grants it narrowly. **BTF** = compact kernel type info; **CO-RE** uses it to fix field offsets at load so one binary runs on many kernels.

**The two exam answers.** *Necessary property of a reference monitor?* → **intercept all attempts to access objects** (complete mediation) → **C**. *How can kernel hooks enforce security policies?* → **implement a reference monitor** → **D**.
