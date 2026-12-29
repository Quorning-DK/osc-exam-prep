# Optimism: security and undefined behaviour, explained from scratch

This text is about why programs written in C are so often unsafe, and how systems are defended. One whole family of bugs — the stack buffer overflow, code injection, return-oriented programming, and the defences canary, non-executable stack and ASLR — already has its own text, [buffer overflows, injection and ROP](lab-4-seclab.md). **We do not repeat it:** a few lines of reminder and a link, then the words go on what that text does not cover — format strings, integer bugs, off-by-one and use-after-free, the full stack of defences, side channels, Meltdown, Spectre, Rowhammer, the trusted computing base and the Thompson compiler hack.

It also *uses* earlier texts rather than re-explaining them: [what goes wrong in C](02-c.md#11-what-goes-wrong), [a negative length](02-c.md#a-negative-length), [the signed/unsigned trap](02-c.md#the-signedunsigned-trap) and [conversions](02-c.md#conversions); [two's complement](01-assembly.md#3-negative-numbers-twos-complement), [little-endian](01-assembly.md#5-byte-order-little-endian) and [narrowing](01-assembly.md#making-a-number-narrower); [user mode and kernel mode](03-architecture.md#10-user-mode-and-kernel-mode); [set-associative caches](05-locality.md#9-set-associative-caches) and [why a block misses](05-locality.md#8-why-did-it-miss); and [out-of-order execution](06-parallelism.md#out-of-order-whoever-is-ready-goes-first) and [branch predictors](06-parallelism.md#7-branch-predictors). Keep them nearby.

**One rule, said once.** Everything below is for *understanding* why systems are unsafe and how they are defended. Every program here is a tiny toy of our own; none is a working attack on real software. Do not try any of this against software you do not own or have written permission to test — that is a crime. Every value, conversion and trace was compiled and run with `gcc` on 64-bit Linux and checked. AT&T syntax; where memory is drawn, **high addresses are at the top**, as in the C text and the overflow text.

**Contents**

1. [Why "optimism"](#1-why-optimism)
2. [A map of memory errors](#2-a-map-of-memory-errors)
3. [Format strings](#3-format-strings)
4. [Integer bugs](#4-integer-bugs)
5. [Off-by-one and use-after-free](#5-off-by-one-and-use-after-free)
6. [Defences on every level](#6-defences-on-every-level)
7. [Side channels](#7-side-channels)
8. [Meltdown, Spectre and Rowhammer](#8-meltdown-spectre-and-rowhammer)
9. [Other channels and constant time](#9-other-channels-and-constant-time)
10. [Trusted computing base and the Thompson hack](#10-trusted-computing-base-and-the-thompson-hack)
11. [Mixed exam-like questions](#11-mixed-exam-like-questions)
12. [All the rules in short](#all-the-rules-in-short)

---

## 1. Why "optimism"

### C trusts the programmer

When you write `a[i] = x` in C, the compiler emits a store to `a + i*size` with **no** check that `i` is inside the array; `memcpy(d, s, n)` copies `n` bytes with no check that `d` is big enough; `gets(buf)` reads a whole line with no check that it fits. C leaves the checks out **on purpose** — they cost time, and C was built to be fast and close to the machine. So C is *optimistic*: it assumes you already made every access valid. The price is that a single slip becomes a security hole.

### Undefined behaviour

The C text defined **undefined behaviour (UB)** ([what goes wrong](02-c.md#11-what-goes-wrong)): when you break a rule — read past an array, follow a freed pointer, let a signed number overflow, read an uninitialised variable — the standard says *nothing* about what must happen. The program may crash, give a wrong answer, or *seem to work* until something unrelated changes. Worse, the compiler is allowed to assume UB *never happens* and optimise on that basis, so the result can be stranger than any random value.

**Rule.** "It worked when I tried it" never proves a C program correct.

### Memory safety

A program is **memory safe** if it only touches memory the way its own rules allow: inside each object's bounds, only while that object is alive, and only as its real type. A **violation** is a read or write outside those limits, and in C every violation is undefined behaviour — which is why this topic sits under that heading. Languages like Rust, Java, Go and Python are memory safe: they check bounds and manage lifetimes for you, so the whole bug family of parts 2–5 cannot happen in ordinary code.

### What we protect: the CIA goals

Security is usually stated as three goals, remembered as **CIA**:

| Goal | Plain meaning | Broken when… |
|---|---|---|
| **Confidentiality** | secrets stay secret | an attacker reads data they should not (a leaked password) |
| **Integrity** | data is not changed without right | an attacker alters data or code (an edited balance) |
| **Availability** | the service keeps running | an attacker makes it crash or hang |

### What the attacker wants

The attacker's goals line up against those three, roughly easy to hard:

- **Crash the program** — breaks *availability*; one wrong byte in a return address usually does it.
- **Corrupt data** — breaks *integrity*: flip a flag, change a number.
- **Read secrets** — breaks *confidentiality*: leak memory that should be private.
- **Bypass a check** — become "admin" without the password.
- **Run code of their choosing** — the worst: make the program execute instructions it never contained, *with its privileges*. If the program is the kernel, they own the machine.

One buffer overflow can climb that whole ladder, as the overflow text shows.

**Watch out — UB and memory safety are not the same thing.** *Undefined behaviour* is the language rule ("the standard promises nothing here"). *Memory safety* is the property we want ("the program only touches memory as intended"). A memory-safety bug is one *kind* of UB — the kind attackers love. Others (signed overflow, divide-by-zero) are UB but need not touch memory. And the side channels of parts 7–9 break **no** memory rule at all, which is exactly why a memory-safe language does not stop them.

### Self-check

1. Why does C not check array bounds, and what is the cost of that choice?
2. Which security goal does each break: (a) crashing a server, (b) reading another user's file, (c) changing a bank balance?
3. Is every undefined behaviour a memory-safety bug? Is every memory-safety bug undefined behaviour?

**Answers**

1. On purpose, for speed and closeness to the hardware; it trusts the programmer. The cost is that a single mistake becomes UB and often a security hole.
2. (a) availability, (b) confidentiality, (c) integrity.
3. No — signed overflow and divide-by-zero are UB but need not touch memory. Yes — a memory-safety violation is always UB.

---

## 2. A map of memory errors

Every memory bug is a read or write that lands where it should not. Here is the whole family on one page; the rest of the text takes them one at a time.

| Error | One-line picture | Tiny example |
|---|---|---|
| **Buffer overflow** | write past the end of an array | `char b[16]; gets(b);` |
| **Over-read** | read past the end | `printf("%s", b)` with no zero byte in `b` |
| **Format string** | let the *user* choose `printf`'s specifiers | `printf(user);` (part 3) |
| **Integer bug** | a number wraps or changes sign, then sizes a copy | `malloc(count * size)` (part 4) |
| **Off-by-one** | write exactly one byte too many | `char b[8]; strcpy(b,"ABCDEFGH");` (part 5) |
| **Use-after-free** | use a block after handing it back | `free(p); … *p;` (part 5) |
| **Double free** | hand the same block back twice | `free(p); free(p);` |
| **Uninitialised read** | read a box before you set it | `int x; use(x);` |

### A reminder of the overflow, and where it lives

The classic is the **stack buffer overflow**: a function's local array is filled with no size limit, writing past its end *upwards* over the saved frame pointer and the **return address** that `ret` will later jump to. Whoever controls those bytes controls where the program goes next. That whole story — counting the bytes, little-endian addresses, [what `ret` does](lab-4-seclab.md#5-what-ret-really-does), code injection, ROP, and the defences [canary](lab-4-seclab.md#9-the-canary), [non-executable stack and ASLR](lab-4-seclab.md#7-non-executable-stack-and-random-addresses) — is [the overflow text](lab-4-seclab.md#1-why-it-is-possible). We build on it; part 6 only places those defences in a wider table.

### The counting question, in five lines

A favourite exam question: `void vulnerable(){ char buf[16]; gets(buf); }`, the caller having pushed `%rbp`. Fewest input characters to corrupt the return pointer? Draw it, high addresses on top:

```text
   higher addresses
   +---------------------+   return address (8 bytes)   <- ret jumps here
   +---------------------+   saved %rbp     (8 bytes)
   |      buf[8..15]     |
   |      buf[0..7]      |   buf starts here (16 bytes)
   lower addresses            gets fills upward ^
```

So `16 + 8 = 24` bytes lie between the start of `buf` and the return address. `gets` appends a zero byte: with 24 typed characters, that zero byte is character 25 and lands on the lowest byte of the return address — the first corruption. **The answer is 24; do not add one for the zero byte.** Full method and the wording traps are in [counting the filler](lab-4-seclab.md#3-counting-the-filler-from-the-assembly).

### Self-check

1. Which error is "read a box before you set it"?
2. In the counting question, why is the answer 24 and not 25?

**Answers**

1. Uninitialised read.
2. The filler to the return address is 16 + 8 = 24; `gets` writes a zero byte as the 25th byte, which already corrupts the return address's lowest byte. The typed count that first corrupts it is therefore 24.

---

## 3. Format strings

### How `printf` finds its arguments

`printf` prints its first argument, the **format string**, copying ordinary characters straight out. Each `%` code is a hole (see [the first C program](02-c.md#1-a-first-c-program)): `%d` an `int`, `%u` an `unsigned`, `%x` hex, `%c` a character, `%s` a string (a *pointer* to characters), `%p` an address.

The security-critical fact is *how* it finds the values: **`printf` reads one argument per specifier, in order, and the format string alone decides how many and of what type.** It cannot know how many you really passed — the count is stored nowhere. On x86-64 Linux the first arguments arrive in registers (`%rdi` holds the format, then `%rsi`, `%rdx`, `%rcx`, `%r8`, `%r9`), then the stack; `printf` just walks that sequence, taking the next slot per specifier. A toy confirms `%d %d %d` with arguments 11, 22, 33 prints `11 22 33`. That trust is the bug.

### Too few arguments

If the format has more specifiers than you passed, `printf` keeps walking, reading whatever leftover value sits in the next slot and printing it as yours:

```c
long a = 11;
printf("%ld %ld %ld\n", a);   /* three specifiers, ONE argument */
```

It prints `11` then two unrelated machine words — already an **over-read**, a confidentiality problem, since those slots can hold another function's data. With `%s` it is worse: `printf` treats the leftover word as a *pointer* and follows it, usually reading other memory or crashing.

### When the user chooses the format

The real danger is making the format string itself come from **user input**. Compare:

```c
printf("%s", input);   /* safe: input is DATA, printed literally */
printf(input);         /* dangerous: input is the FORMAT */
```

With `printf(input)`, the user's text becomes the format. Plain words do nothing; specifiers are obeyed. Our toy, where `user` stands in for input, run three times as separate processes:

```c
char user[] = "val=%x";   /* pretend this came from a user */
printf(user); printf("\n");
```

```text
run 1:  val=bb92a7e8
run 2:  val=9559c2d8
run 3:  val=d90eb9d8
```

The `%x` leaked a value, and it **changed between runs** — proof it is reading live memory, not a constant. A row of `%p` would walk further and print real addresses: a **`%p` leak** that defeats ASLR (one leaked address gives away a whole region, as the overflow text explains).

### `%n` writes

One specifier does not print at all: **`%n`**. It takes a *pointer* argument and *writes* to it the number of characters printed so far in this call. In a format-string bug this turns a read into a **write**: by choosing the format, the user can make `printf` store a count of their choosing at an address of their choosing — enough, in principle, to overwrite a return address or a flag. That is how a format-string bug becomes as powerful as an overflow. Shown harmlessly, writing only into our own variable:

```c
int cnt = -1;
printf("ABCDE%n", &cnt);   /* 5 characters printed before %n */
```

Output confirms `cnt` became `5`. The count is **per call**: a separate later `printf` starts again at 0.

### The fix

Make the user text **data, never the format** — pass it to a constant format string:

```c
printf("%s", input);     /* right */
fputs(input, stdout);    /* also fine */
```

With `"%s"`, any `%` inside `input` is printed literally and consumes no slot (our toy printed `val=%x` verbatim). The compiler will warn about a non-constant format (`-Wformat-security`); heed it.

**Watch out.** A safe *read* does not fix a format-string *bug*. After a perfectly bounded `fgets(buf, sizeof buf, stdin)`, the line `printf(buf)` is still wrong — the danger is not the length of `buf` but that its contents are used as the format. Reading safely and printing safely are two separate jobs.

### Self-check

1. How does `printf` decide how many arguments to read?
2. Why does the leaked `%x` value change from run to run?
3. What makes `%n` worse than `%x` or `%p`?
4. A program does `fgets(buf, sizeof buf, stdin); printf(buf);`. Which bug remains?

**Answers**

1. One argument slot per specifier, in order; it never checks how many were really passed.
2. It is printing live memory (registers/stack) whose contents differ each run; a constant would not change.
3. `%n` *writes* to a pointer argument instead of reading, so the bug becomes an arbitrary write, not only a leak.
4. The format-string bug: `printf(buf)` lets the user's `%` codes act as specifiers. Fix: `printf("%s", buf)`.

---

## 4. Integer bugs

Numbers in C have a fixed width and a sign, and converting between them silently changes the value — which an attacker uses to slip a dangerous size past a check. The groundwork is in the earlier texts ([a negative length](02-c.md#a-negative-length), [the signed/unsigned trap](02-c.md#the-signedunsigned-trap), [two's complement](01-assembly.md#3-negative-numbers-twos-complement)); here we aim it at security and nail down the exact numbers.

### A negative length that passes the check

The nastiest pattern: code that *does* check a length, but checks it as a **signed** number, then uses it as an **unsigned** size. Lengths and sizes in C are `size_t`, which is **unsigned and 64 bits** wide. A toy modelled on a "copy at most `KSIZE` bytes" routine:

```c
int KSIZE  = 1024;
int maxlen = -528;                            /* attacker-chosen, negative */
int len = (KSIZE < maxlen) ? KSIZE : maxlen;  /* "the smaller of the two" */
/* ... then: memcpy(dest, src, len); */
```

1. **The check.** Is `1024 < -528`? As **signed** numbers, no. So `len = maxlen = -528` — the guard meant to cap the size let a negative value through. (Verified: the comparison is `false`.)
2. **The conversion.** `memcpy`'s third argument is `size_t`, so `-528` is sign-extended to 64 bits and *read* as unsigned — the bits do not change, they are read differently.
3. **The result.** As unsigned, a `w`-bit value `n < 0` is **`2^w − |n|`**, which for `-528` is enormous.

Verified output:

```text
(unsigned)(-528)  [32-bit] = 4294966768
(size_t)(-528)    [64-bit] = 18446744073709551088
```

| `int` value | as `unsigned` (32-bit) | as `size_t` (64-bit) |
|---|---|---|
| `-1` | 4294967295 | 18446744073709551615 |
| `-16` | 4294967280 | 18446744073709551600 |
| `-528` | **4294966768** | **18446744073709551088** |

On a 64-bit system `memcpy` sees the 64-bit figure — about 18 quintillion bytes. The copy runs far past both buffers: undefined behaviour, usually a crash, and in kernel code possibly a leak of private memory.

### Truncation: a wide value in a narrow type

The reverse conversion also bites: storing a value in a **narrower** type keeps only the low bits ([narrowing](01-assembly.md#making-a-number-narrower)). Verified:

```text
(char)300                 = 44        /* 300 - 256, within signed range */
(unsigned char)298        = 42        /* 298 - 256 */
(unsigned short)0x12345678 = 0x5678   /* only the low 16 bits survive */
```

Why it bites: code checks a length as a wide type, then stores it in a narrow one. A length of 300 checked as `int` (fine) but stored in an `unsigned char` becomes 44 — a later loop runs 44 times while the data is 300 long. The check and the use disagree.

### Overflow in a size calculation

A very common bug: computing a size by **multiplying** untrusted numbers, where the product wraps. Unsigned arithmetic wraps silently — modular, *not* undefined — but still wrong if you expected the true product. "Room for `count` items of 16 bytes each," at 32 bits:

```c
unsigned count = 0x20000000u;   /* ~536 million, attacker-chosen */
unsigned total = count * 16;    /* 32-bit multiply */
/* buf = malloc(total); then write count*16 bytes into buf */
```

`0x20000000 * 16 = 0x200000000` needs 34 bits; in 32 bits the top bits fall off and the low 32 are **zero**. Verified:

```text
0x20000000 * 16  as 32-bit = 0           (wrapped)
0x20000000 * 16  as 64-bit = 8589934592  (true)
```

So `malloc(0)` returns an empty block, and the code then writes 8.5 GB of items into it — a huge overflow born from one multiply. The same happens with `65536u * 65536u`, whose true value `2^32` wraps to `0` at 32 bits.

### The right checks

- **Reject negatives first,** or use `size_t` for lengths everywhere: then a stray `-1` is already huge *before* the comparison, and the cap is picked correctly.
- **Check the arithmetic, not the result:** before `count * size`, test `if (size != 0 && count > SIZE_MAX / size) fail;`, or use `calloc(count, size)`, which detects the overflow and returns `NULL`.
- **Compare and store in the same width** you will use for the access. Signed and unsigned of one width make *both* unsigned — our toy confirms `(1024 < -528)` and `(-1 < 0u)` are both **false**.

**Watch out.** "I checked the length, so I'm safe" is the trap. The bug is not in the check and not in the copy — it is in the *gap between them*, where a signed value becomes unsigned, or a wide value becomes narrow.

### Self-check

1. `int n = -1;` is passed to `memcpy(d, s, n)` on a 64-bit system. How many bytes does it try to copy? Why did `if (n < 1024)` not stop it?
2. `(unsigned char)300` = ? Why?
3. `unsigned a = 100000, b = 100000; a*b` at 32 bits = ? Is that undefined behaviour?
4. Why can `malloc(count * size)` be dangerous even when both inputs look reasonable?

**Answers**

1. `2^64 − 1 = 18446744073709551615` — essentially the whole address space. The check is *signed*, so `-1 < 1024` is true; the value turns huge only on the later unsigned conversion.
2. 44 — truncation to 8 bits keeps `300 − 256`.
3. `10^10 mod 2^32 = 1410065408`. Unsigned overflow is defined (modular), not UB — but still a bug if you expected the true product.
4. The product can overflow and wrap to a small number; `malloc` returns a small block, but the later writes use the true, large size.

---

## 5. Off-by-one and use-after-free

### One byte, the terminator

A string of *n* characters needs **n + 1** bytes, because of the terminating zero (`\0`). Forgetting the `+1` is the **off-by-one** bug: a copy that fits the characters but not the terminator writes one byte past the end. One byte is enough — it lands on the low byte of a neighbour, a length field, or (on the stack) the low byte of the saved `%rbp`, quietly moving the caller's frame. A deterministic toy, using a struct so the layout is fixed (members are laid out in address order; two `char` fields have no padding between them):

```c
struct S { char buf[8]; unsigned char next; };   /* next right after buf */
struct S s; s.next = 0xFF;
strcpy(s.buf, "ABCDEFGH");   /* 8 characters + zero = 9 bytes */
```

High addresses on top, `next` sits just above `buf`:

```text
   higher addresses
   +-----------+   next  (1 byte)   <- the 9th byte lands here
   | buf[0..7] |   buf   (8 bytes)
   lower addresses
```

Eight letters fill `buf[0..7]`; the ninth byte, the zero terminator, lands on `next`. Verified:

```text
offsetof(buf)=0  offsetof(next)=8  sizeof=9
after strcpy of 8 chars: next = 0x00  (was 0xff)
```

One zero byte, written by a copy that "only just" overflowed, changed a neighbour from `0xFF` to `0`. If `next` were a flag, a length, or the low byte of a pointer, that one byte could flip a decision or bend a pointer.

**Watch out.** `scanf("%8s", buf)` into `char buf[8]` *looks* safe but is an off-by-one: `%8s` reads up to 8 characters and *then* adds the zero byte — 9 bytes. The safe width for `buf[8]` is `%7s`. Counting characters and counting bytes are different jobs whenever a terminator is added.

### Use-after-free: the block is handed out again

`malloc` gives you a block; `free` gives it back to the allocator (see [the usual errors](02-c.md#the-usual-errors)). After `free(p)`, the block is no longer yours — but `p` still holds its address. Such a pointer is **dangling**. Using it is **use-after-free**, dangerous because the allocator will hand the *same* block to the next `malloc` of a fitting size. Now two owners point at one block. A trace, compiled and run:

```c
char *p = malloc(16); strcpy(p, "secret-owner");
free(p);                 /* block returns to the allocator; p dangles */
char *q = malloc(16);    /* same-size request */
strcpy(q, "new-owner");  /* q's owner writes */
puts(p);                 /* stale read via p now sees q's bytes */
```

```text
p = 0x55b336f422a0 holds "secret-owner"
q = 0x55b336f422a0  (same block? YES)
stale read via p: "new-owner"
```

`q` got the exact address `p` had, so a write through `q` is seen through `p`, and the reverse. Whoever still holds the stale pointer can read, or overwrite, data that now belongs to a different part of the program. If the reused block holds a function pointer or a length, controlling its contents can redirect the program — the same end as an overflow, reached a different way. The root cause is a **lifetime** mistake: using an object after it has died.

**Watch out.** A **double free** (`free(p); free(p);`) is the same family: the second `free` corrupts the allocator's own bookkeeping, which later hands out overlapping blocks. The cheap habit that turns a silent use-after-free into a loud crash: **set the pointer to `NULL` right after `free`**, and never free twice. A memory-safe language enforces this for you (ownership in Rust, garbage collection elsewhere).

### Self-check

1. Why does an 8-character name not fit in `char buf[8]` when copied with `strcpy`?
2. `scanf("%8s", buf)` with `char buf[8]`: safe? What is the right width?
3. In the trace, why does writing through `q` change what `p` sees?
4. One cheap habit that turns a silent use-after-free into a loud crash?

**Answers**

1. `strcpy` also writes a terminating zero byte, so 8 characters take 9 bytes — one past the end.
2. No — 8 chars + zero = 9 bytes. Use `%7s`.
3. `q` was handed the same block `p` had, so they are the same memory.
4. Set the pointer to `NULL` immediately after `free`; a later use then dereferences `NULL` and crashes at once.

---

## 6. Defences on every level

No single defence removes every bug. They are **layered**, each taking away one thing an attack relied on, at a different level of the system. The overflow text details the stack-specific ones ([defences compared](lab-4-seclab.md#10-the-defences-compared)); here is the whole stack of levels.

| Level | Defence | What it does | Does **not** stop |
|---|---|---|---|
| **Code** | bounds checks; `fgets`/`snprintf`; `printf("%s",x)`; reject negatives; check multiplies | the bug never happens | bugs elsewhere; logic errors |
| **Code** | a **safe language** (Rust, Java, Go, Python) | checks bounds and lifetimes for you, removing the whole memory-error class | logic errors; side channels; bugs in native/`unsafe` parts |
| **Compiler** | [stack canary](lab-4-seclab.md#9-the-canary); `-D_FORTIFY_SOURCE`; `-Wformat-security` | catches a contiguous overflow before `ret`; warns at build time | writes that skip the canary; a leaked secret |
| **OS** | [non-executable stack (NX)](lab-4-seclab.md#7-non-executable-stack-and-random-addresses); [ASLR](lab-4-seclab.md#7-non-executable-stack-and-random-addresses) | no code runs on the stack; random addresses each run | code reuse (ROP); a *leaked* address; address-free bugs |
| **Hardware** | NX bit (page table); shadow stack / CFI | enforce NX cheaply; protect return addresses / legal jump targets | needs support; side channels; physical attacks |
| **Tools** | AddressSanitizer; fuzzing | find bugs *at run time* during testing | only paths the test exercises; not shipped in production |

### AddressSanitizer checks at run time

**AddressSanitizer** (ASan, `gcc -fsanitize=address`) deserves a line, because students mix it up with static analysis. It is **not** static analysis — it does not read your source and reason about it. It **instruments the program** so that at *run time* every access is checked against a map of which bytes are valid, with "poisoned" red zones around each buffer and freed block. An overflow or use-after-free is caught the moment it happens. Pointing it at the heap off-by-one from part 5 reports:

```text
ERROR: AddressSanitizer: heap-buffer-overflow
WRITE of size 9 at 0x... (region of size 8)
```

The cost is roughly 2× slower, so it is a testing tool, not a shipping shield. It only catches bugs on paths you actually run — which is why it is paired with **fuzzing** (feeding masses of random inputs to exercise more paths).

### Why no single one is enough

Each defence is a specific door, and attacks walk through the ones left open: NX stops *injected* code but not *reused* code (ROP); ASLR stops *fixed* addresses but falls to one *leaked* address; a canary stops a *contiguous* overflow but not a write that *skips* it; none touch the side channels of parts 7–9. Only *checking the length* (or a safe language) removes the bug itself; the rest raise the cost. So real systems **layer** them.

### Self-check

1. Which defence removes the bug itself, and which only make exploiting it harder?
2. Does AddressSanitizer read your source to find bugs? When does it check?
3. Why do a non-executable stack and ASLR not make a canary unnecessary?

**Answers**

1. A length check or a safe language removes the bug. Canary, NX, ASLR, shadow stack/CFI only raise the cost of exploiting an existing one.
2. No — it instruments the program and checks each access at *run time*, during a test; it is dynamic, not static, and not shipped.
3. They close different doors: NX stops stack injection, ASLR stops known addresses, but a contiguous overwrite of the return address can still happen — the canary is what catches that.

---

## 7. Side channels

### The idea, in an everyday picture

Every bug so far broke a memory rule. A **side channel** breaks none. It learns a secret by watching a *side effect* of the computation — how long it took, how warm the chip got, which cache lines are now full — instead of reading the secret directly. An everyday picture: to tell whether a neighbour is home without going in, you feel whether the car's hood is warm or the mailbox is full. You never entered; you read **shared, observable effects**.

### Sharing is the root cause

The one principle: **if A and B share a resource E, then A can observe or affect B through E.** Perfect isolation would share *nothing* — but sharing is how computers are fast: one cache, one set of cores, one memory. **Isolation and sharing pull in opposite directions,** and side channels live in the gap. Virtual memory isolates each process's *addresses* ([user and kernel mode](03-architecture.md#10-user-mode-and-kernel-mode)) — A cannot name B's memory — but A and B still share the *hardware underneath*: the same physical cache sets, branch predictor and DRAM. The names are separated; the machine is not. Two broad kinds:

- **Storage channel** — the secret shows up in some stored *amount* both sides can read: free disk space, a flag, CPU load. "Disk almost full = 1."
- **Timing channel** — the secret shows up in *how long* something takes. The richest source in a CPU, because so much is shared for speed: the cache, the branch predictor, execution units.

### The shared cache

Each core has small private L1/L2 caches, but the big **last-level cache (LLC) is shared** between cores. An address maps to a **set**; a new block **evicts** an old one from that set ([set-associative caches](05-locality.md#9-set-associative-caches), [why a block misses](05-locality.md#8-why-did-it-miss)). The key fact for attacks: **a hit is fast, a miss is slow**, measurably so. Two processes that share no byte of memory still share the cache, and a line's presence is a side effect each feels through timing.

### Prime+Probe on a toy cache

**Prime+Probe** uses eviction and needs **no shared memory** — only the shared cache. The receiver (R) *primes* by filling the cache with its own data, lets the other process run, then *probes* by timing its own accesses: a slow one means its line was **evicted**, so the other process touched that set.

A toy direct-mapped cache with 4 sets, one line each. The sender (S) encodes a 4-bit message by choosing **which sets to touch** (touch = 1, leave = 0); here it touches sets 0 and 2. Sets as rows, as caches are drawn in the locality text:

| Set | t1 — R primes (fills all) | t2 — S touches 0 and 2 | t3 — R probes (times its line) | Bit R reads |
|---|---|---|---|---|
| 0 | R | **S evicts R** | **slow** (miss) | **1** |
| 1 | R | — | fast (hit) | 0 |
| 2 | R | **S evicts R** | **slow** (miss) | **1** |
| 3 | R | — | fast (hit) | 0 |

Sets 0 and 2 are slow (S pushed R's lines out); sets 1 and 3 are still fast. R reads off `1 0 1 0` — the message, carried by *where* S touched memory. No byte was ever shared; the cache carried it. (A toy illustration of the principle; nothing belonging to another process was measured.)

### Prime+Probe versus Flush+Reload

Two moving parts: how you dislodge the victim's line, and how you read the result.

| | Prime+Probe | Flush+Reload |
|---|---|---|
| Needs shared memory? | **No** — only the shared cache | **Yes** — a shared read-only line (e.g. a shared library) |
| How it reads a bit | fill a set, let the victim run, time your *own* access; **slow = the victim evicted you** | flush a shared line, let the victim run, **reload** it; **fast = the victim loaded it** |
| Resolution | per set (coarser) | per line (finer) |

Either way the reading step is a **timing** measurement — hit fast, miss slow.

### Why memory-safe code does not help

This is the exam point. A side channel reads a shared resource; it does **not** read the victim's memory or write past any buffer. Rewriting the victim in Rust, turning on the canary, NX and ASLR — none of it changes how long a cache hit takes or which set a line maps to. Memory safety and side channels are **orthogonal**; the defences are different (part 9).

### Self-check

1. In one sentence, what is the root cause of every side channel?
2. Why does Prime+Probe not need shared memory, while Flush+Reload does?
3. In the toy table, why are sets 0 and 2 slow when R probes?
4. Why is a memory-safe language no defence against a cache timing channel?

**Answers**

1. Sharing: if two parties share a resource, one can observe or affect the other through it.
2. Prime+Probe reads eviction from the shared cache (no shared bytes needed); Flush+Reload reads the presence of a specific *shared* line, so it needs that line to be shared.
3. S touched sets 0 and 2, evicting R's lines there, so R's later access to them misses and is slow.
4. The leak is in shared hardware and timing, not in any memory access the language could check; the victim breaks no memory rule.

---

## 8. Meltdown, Spectre and Rowhammer

### The shared idea: speculation is undone, but the cache remembers

Modern CPUs run ahead to go fast. With [out-of-order execution](06-parallelism.md#out-of-order-whoever-is-ready-goes-first) they start instructions whose inputs are ready without waiting for earlier ones; with [branch prediction](06-parallelism.md#7-branch-predictors) they **guess** a branch's direction and race down the guessed path. This guessed-ahead work is **speculative**: if the guess was wrong, or the work turns out not to be allowed, the CPU **throws the results away** and rolls registers and memory back, so the program's *logical* state is as if nothing ran.

Here is the crack: the rollback undoes **registers and memory** but **not the cache**. Whatever the speculative work pulled into the cache *stays* cached. So a side channel (part 7) can read, by cache timing, a trace of work the CPU pretended it never did. Both attacks do forbidden or wrong-path work speculatively, let it touch the cache in a secret-dependent way, roll back, then read the secret out of the cache by timing. They differ only in the feature they abuse to touch forbidden memory in the first place.

| | Meltdown | Spectre |
|---|---|---|
| Hardware feature abused | **out-of-order execution** | **branch prediction** |
| Boundary crossed | a user process reads kernel memory | within a process / sandbox |
| Leaks through | the cache, read by timing | the cache, read by timing |
| Main fix | separate kernel and user page tables (KPTI) | barriers, retpolines; hard to fully fix |

**Meltdown** rides out-of-order execution. A user program reads a kernel address — forbidden; the MMU will fault. But the fault is only *delivered* in program order; meanwhile the engine has already run the next instructions speculatively, using the secret byte to index an array and pull one secret-dependent line into the cache. The fault cancels the architectural effect — the cached line survives, and timing recovers the byte. Fixed largely by unmapping the kernel from user-mode page tables.

**Spectre** rides branch prediction. The attacker *trains* a predictor to guess one way, then gives input that makes the real branch go the other. Following the stale guess, the CPU speculatively runs code it should not — e.g. past a bounds check that would have failed — touching the cache based on data it should not have used, before the misprediction is caught. It tricks a program into leaking *its own* memory across an in-process boundary, and riding on prediction itself makes it far harder to fix.

The shared lesson: **a performance feature became a security hole** — the CPU guesses, runs ahead and cleans up, but the clean-up forgot the cache.

### Rowhammer: an integrity attack on DRAM

Meltdown and Spectre *read* secrets. **Rowhammer** *changes* data — an **integrity** attack. DRAM stores each bit as a tiny charge in a cell, and the cells are packed in **rows** physically side by side. Accessing one row over and over ("hammering") disturbs its neighbours electrically faster than they are refreshed, and a bit in a **neighbouring** row can flip — without that row ever being written. A single well-placed flip in a page-table entry or a key can be devastating. Defences are in hardware: error-correcting memory (ECC), target-row refresh, and refreshing more often.

**Watch out.** The flips happen in the rows **next to** the hammered row, not in the hammered row itself. And Rowhammer needs no bug in the victim's software at all — it is a physical property of dense memory.

### Self-check

1. Speculative results are discarded. What is *not* discarded, and why does that matter?
2. Which CPU feature does Meltdown abuse? Which does Spectre abuse?
3. Both leak through what?
4. Why is Rowhammer an integrity attack, and which rows get the bit flips?

**Answers**

1. The cache state: lines loaded during speculation stay cached. That footprint, read by a timing channel, leaks the secret even though the register result was rolled back.
2. Meltdown: out-of-order execution. Spectre: branch prediction.
3. The cache, read by timing.
4. It *changes* bits rather than reading them; the flips land in the rows neighbouring the hammered one.

---

## 9. Other channels and constant time

### More channels, in short

Timing is only the most famous side channel. Any shared, observable effect works:

- **Network / remote timing.** How long a server takes to reply leaks which code path ran. Measured over the network (studied for SSH, Tor, TLS); noisy, but averaging over many trials pulls the signal out, and the attacker need not be on the machine.
- **Sound.** The faint noise of a chip, capacitors, or a 3D printer's motors can reveal what is computed or printed.
- **Power.** The current a chip draws tracks what it computes; a smartcard's power trace can reveal a key's bits.
- **Electromagnetic.** Chips and cables radiate; a nearby antenna can pick up a screen's image (the classic "Van Eck" reading) or a key in use.

Some reach even an **air-gapped** machine (no network), which is why high-security hardware is shielded and sometimes made noisy. And none of it matters against **physical access**: software cannot defend a machine someone can open.

### Constant-time comparison, worked

The most common timing leak in ordinary software is a comparison that **stops at the first difference**. Checking a secret byte by byte and returning early seems efficient — but the *time it takes* reveals **how many leading bytes matched**, so an attacker who can measure it guesses the secret one byte at a time, turning an impossible 2^n search into a cheap n-step one. We measured it, counting steps (a stand-in for time) as a 12-character secret is compared two ways:

```c
/* early-exit: stops as soon as a byte differs */
for (i = 0; i < n; i++) { steps++; if (a[i] != b[i]) break; }

/* constant-time: always scans all n bytes, OR-ing differences */
for (i = 0; i < n; i++) { steps++; diff |= a[i] ^ b[i]; }
/* equal iff diff == 0 */
```

```text
guess          | fast steps | ct steps | match
XXXXXXXXXXXX   |     1      |   12     | no
SXXXXXXXXXXX   |     2      |   12     | no
SECRXXXXXXXX   |     5      |   12     | no
SECRET-TOKEN   |    12      |   12     | yes
```

The **fast** column is the length of the matching prefix — 1 when nothing matches, 2 when one letter does, 5 when four do — a direct leak. The **constant-time** column is always 12: it folds every byte's difference together with OR, so a mismatch anywhere is remembered without changing the path or the time. It gives away nothing but the final yes/no.

**Watch out.** "Faster is better" is wrong for secret comparisons: the early return *is* the leak. `==`, `strcmp` and `memcmp` all stop at the first difference, so for a secret they are a bug even though the result is correct. Compare secrets with a routine that takes the same time regardless of the data (a password or MAC check).

### Defences against sharing leaks

They follow straight from "sharing is the root cause":

- **Remove the sharing / prove there is none.** Give each party its own resource, or use information-flow control to prove no secret can reach an output. Strong, but costly.
- **Partition in space.** Give each tenant its own cache region, core or memory: no shared set, no Prime+Probe.
- **Partition in time.** Do not interleave secret and attacker work on one unit; flush shared state between them.
- **Add noise / make it constant.** Constant-time code removes the timing signal; random jitter buries it (weaker — averaging can still win); masked power and EM shielding do the same for physical channels.

All of them cost the very performance that sharing bought, so they are applied only to the code that touches secrets.

### Self-check

1. Why is an air-gapped computer still not perfectly safe?
2. What does the time of an early-exit secret check reveal?
3. How does the constant-time compare avoid the leak?
4. Give two different families of defence against cache side channels.

**Answers**

1. Non-network side channels — sound, power, electromagnetic emissions — can still carry data off it, and physical access defeats software entirely.
2. The number of leading bytes that matched, letting the attacker guess the secret one byte at a time.
3. It always scans all bytes and ORs the differences, so the path and time are the same regardless of where (or whether) a mismatch occurs.
4. Any two of: partition space (separate caches/cores); partition time (flush between uses); remove the sharing / prove no flow; add noise or constant-time code.

---

## 10. Trusted computing base and the Thompson hack

### The trusted computing base

The **trusted computing base (TCB)** is *everything whose correctness the system's security depends on* — all hardware and software that, if it failed or were malicious, could break security no matter what else you did right. You do not *choose* to trust it; everything rests on it. It is bigger than people expect: the CPU and its microcode, firmware, the kernel, the **MMU** that keeps a user process out of kernel memory (process isolation rests on that hardware — see [user and kernel mode](03-architecture.md#10-user-mode-and-kernel-mode)), the libraries — and crucially the **compiler** that built the program. The lesson is **humility**, in practical form: keep the TCB **small**, so there is less to trust and fewer places for an attacker to hide.

### Why the compiler is in the TCB: bootstrapping

A C compiler is itself usually written in C. To build it you compile its source with an *older* compiler **binary** you already have, built the same way from a still older one — a chain called **bootstrapping**. So you trust a compiler *binary* you cannot easily inspect, not just its source.

### The Thompson hack, step by step

Ken Thompson's famous argument shows how a malicious compiler binary can hide a back door that **survives even when every line of source is clean**. Follow it in three stages.

**Stage 1 — a visible back door.** Edit the compiler's source so that whenever it compiles the login program it inserts a back door (say, a master password that always works). Anyone reading the compiler source sees the evil code. Too obvious.

**Stage 2 — make it self-reproducing.** Add a *second* rule: whenever the compiler compiles *its own source*, it re-inserts **both** rules into the output binary. Compile once with this evil compiler, then **delete the evil source and restore the clean source**.

**Stage 3 — clean source, poisoned binary.** From now on the source is clean, but the *binary* carries the two rules:

| Compiling… | Source on disk | What the compiler *binary* does | Result |
|---|---|---|---|
| `login` | clean | silently inserts the back door | `login` has the back door |
| the compiler | clean | silently re-inserts both rules | the new compiler binary is poisoned again |

So the attack regenerates itself. The login source is clean; the compiler source is clean; recompiling the compiler from clean source still yields a poisoned binary, because the poisoned binary that built it put the rules back. **Reading the source proves nothing** — the source is not what you run; the binary is, and it launders itself.

### What it teaches

Trust must bottom out *somewhere* — a binary, a chip, a person — and source review alone cannot verify a system; you are trusting the whole chain that produced the binary. The practical responses: shrink the TCB; use **reproducible builds** (independent parties build the same source and compare the binaries); and **diverse double-compiling** (rebuild the compiler with a *different*, independent compiler — a hidden rule in one will not match the other, exposing the tamper).

### Self-check

1. What is the trusted computing base? Name three things in it.
2. Why is the compiler part of the TCB?
3. In the Thompson hack, why does reading the clean compiler source fail to reveal the attack?
4. Name one modern defence against it.

**Answers**

1. Everything whose failure could break the system's security. Any three of: CPU/microcode, firmware, kernel, MMU, compiler, linker, libraries.
2. It decides what the binary does; a malicious compiler defeats any amount of careful source review.
3. The malice lives in the compiler *binary*, which re-inserts the back door — and the re-insertion rule — whenever it compiles the clean compiler source, so the source stays clean while the binary stays poisoned.
4. Reproducible builds, or diverse double-compiling (build with an independent compiler and compare).

---

## 11. Mixed exam-like questions

1. **(Multiple choice)** Which single piece of hardware prevents a user-space process from reading or writing kernel-space memory?
   A. the CPU  B. the MMU  C. the interrupt handler  D. the bus controller
2. **(Multiple choice)** Which statement about side channels is **true**?
   A. a memory-safe language removes them  B. they require a buffer overflow  C. they exploit a shared resource and break no memory rule  D. they only work with physical access
3. **(Multiple choice)** Meltdown and Spectre both leak data through which resource?
   A. the network card  B. the page table  C. the cache  D. the stack canary
4. **(Little-endian)** Memory from `0xF004` upward holds the bytes `04 05 06 07`. After `mov $0xF004,%rdi; mov (%rdi),%eax`, what is `%eax`? Then, with `%rsp = 0xF008`, after `mov $0x0011223344556677,%rdi; push %rdi; mov (%rsp),%eax`, what is `%eax`?
5. **(Count)** `void vulnerable(){ char buf[16]; gets(buf); }`, caller pushed `%rbp`. Fewest input characters to corrupt the return pointer?
6. **(Format string)** What does `%n` do, and why is `printf(input)` dangerous even after a bounded `fgets`?
7. **(Integer)** `int n = -4;` is used as `memcpy`'s `size_t` length on a 64-bit system — what value, and why did `if (n < 1000)` not catch it?
8. **(Truncation)** `unsigned char c = (unsigned char)(256 + 9);` — what is `c`?
9. **(Off-by-one)** `char name[8]; scanf("%8s", name);` — why is this still wrong, and what is the correct width?
10. **(Use-after-free)** Put in order and name the dangerous step: (i) `free(p)`; (ii) `p->f()`; (iii) `q = malloc(same size)`; (iv) `p = malloc(...)`.
11. **(Side channel toy)** A 4-set cache: the receiver primes all sets; after the sender runs, the probes are *fast, slow, slow, fast*. Which sets did the sender touch, and what 4-bit message is that?
12. **(Rowhammer)** Which rows get the bit flips, and is it a confidentiality or an integrity attack?
13. **(Constant time)** Why is `memcmp` wrong for comparing a secret?
14. **(Thompson)** True or false: if a compiler's full source is clean and public, the binary it produces cannot contain a back door. Explain.

**Answers**

1. **B, the MMU** — it checks page-table permissions against the current mode and faults a user access to a kernel page. (The CPU holds the *mode*; the MMU does the *enforcing*.)
2. **C** — a side channel observes a shared resource and breaks no memory rule, which is exactly why a memory-safe language does not stop it.
3. **C, the cache** — the speculative work is undone but its cache footprint remains and is read by timing.
4. `%eax = 0x07060504` — a 4-byte load reads `04 05 06 07` low-to-high, so `04` is least significant. Then `%eax = 0x44556677` — `push` stores the 8 bytes little-endian, so the low 4 bytes at `%rsp` are `77 66 55 44`, read back as `0x44556677`.
5. **24.** 16 (`buf`) + 8 (saved `%rbp`); `gets`'s appended zero byte is itself the first corruption, so do not add one.
6. `%n` writes the characters-printed count into a pointer argument. `fgets` bounds the *length*, but the text is still the *format*, so `%p` leaks and `%n` writes. Fix: `printf("%s", input)`.
7. `2^64 − 4 = 18446744073709551612`. `n < 1000` is a *signed* comparison, true for `-4`; the damage is the cast to unsigned after the check.
8. `256 + 9 = 265`; low 8 bits (`265 − 256`), so `c == 9`.
9. `%8s` reads up to 8 characters and *then* writes the zero byte — 9 bytes into an 8-byte buffer. Correct width `%7s`.
10. (iv) allocate, (i) free, (iii) reallocate the same block to `q`, (ii) use `p`. The danger is **(ii)**: `p->f()` runs on a block now owned by `q`.
11. Slow probes are the evicted sets, so the sender touched sets **1 and 2**; touch = 1 gives the message `0 1 1 0`.
12. The **neighbouring** rows (not the hammered one). It changes data: an **integrity** attack.
13. `memcmp` stops at the first differing byte, so its time reveals how many leading bytes matched — the secret leaks one byte at a time. Use a constant-time compare.
14. **False.** The *compiler binary* is trusted too and can insert a back door the source never mentions, re-inserting it when the clean compiler source is recompiled (Thompson). Clean source is not enough.

---

## All the rules in short

*(For printing. Toy programs only; attack nothing you do not own.)*

- **Optimism.** C omits checks for speed and trusts the programmer. UB = the standard promises nothing (compiler may assume it never happens); memory safety = touch memory only as intended, while alive. A memory-safety bug is one kind of UB; side channels break no memory rule. CIA = confidentiality, integrity, availability; attacker goals: crash, corrupt, read, bypass, run code.
- **Memory errors** (overflow/ROP/canary/ASLR: see [the overflow text](lab-4-seclab.md)). Count to the return address = (`buf` → saved `%rbp`) + 8; `gets` appends a zero byte, so the typed count that first corrupts it = that distance, do **not** add 1. `char buf[16]` = 16 + 8 = **24**.
- **Format strings.** One argument slot per specifier, count never checked; too few ⇒ prints unrelated memory. `printf(input)` lets the user pick specifiers: `%p`/`%x` leak (and beat ASLR), `%n` *writes* the count to a pointer. Fix: `printf("%s", input)`; `fgets` does not fix it.
- **Integers.** Negative `w`-bit read as unsigned = `2^w − |n|`: `(size_t)(-528)` = `18446744073709551088`, 32-bit `4294966768`; `(size_t)(-1)` = `2^64 − 1`. Signed vs unsigned ⇒ both unsigned, so `1024 < -528` and `-1 < 0u` are false — a signed check lets a negative through, huge only after the cast. Truncation keeps low bits: `(unsigned char)300 = 44`, `298 = 42`. Multiplies wrap: `0x20000000 * 16` and `65536 * 65536` = `0` at 32 bits. Fix: reject negatives, use `size_t`, check before multiplying (`calloc`).
- **Off-by-one / use-after-free.** *n* chars need *n + 1* bytes; `%Ns` into `buf[N]` is off-by-one (use `%(N-1)s`). One zero byte can change a neighbour or the low byte of saved `%rbp`. Use-after-free: `free` then reuse — the allocator hands the same block out again, so the stale pointer touches someone else's data. Set pointers to `NULL` after `free`; double free corrupts the allocator.
- **Defences.** code (safe functions, safe language), compiler (canary, FORTIFY, format warnings), OS (NX, ASLR), hardware (NX bit, shadow stack/CFI), tools (AddressSanitizer at **run time**, fuzzing). Each closes one door; only a length check or a safe language removes the bug. Layer them.
- **Side channels.** Root cause **sharing**: if A and B share E, A can observe/affect B through E; breaks no memory rule, so memory-safe code does not help. Storage channels (load, disk) and timing channels (cache, predictor); shared LLC: hit fast, miss slow. Prime+Probe (no shared memory): fill the cache, run the victim, time your lines — slow = evicted = victim used that set. Flush+Reload needs a shared line.
- **Meltdown / Spectre / Rowhammer.** Speculation is undone **but the cache keeps the footprint**, read by timing. Meltdown = **out-of-order execution** (user reads kernel; fix KPTI); Spectre = **branch prediction** (within a process; hard to fix); both leak through the cache. Rowhammer: hammering a DRAM row flips bits in **neighbouring** rows — an **integrity** attack.
- **Other channels / constant time.** Network timing, sound, power, electromagnetic (Van Eck); air-gapped is still not safe, physical access defeats software. Compare secrets in **constant time**: scan all bytes, OR the differences, never return early. `==`/`strcmp`/`memcmp` are unsafe for secrets. Defences: remove sharing, partition space, partition time, add noise — all cost performance.
- **TCB / Thompson.** The TCB is everything whose failure breaks security: CPU, firmware, kernel, MMU, libraries, **the compiler/toolchain**. Keep it small. Thompson: an evil compiler *binary* backdoors `login` and re-inserts itself when compiling clean compiler source — clean source is not enough; defend with reproducible builds / diverse double-compiling.

**The one rule above all:** check lengths and sizes, treat user input as data not format, use a safe language where you can — and remember that even perfect memory safety leaves side channels, because the leak is in what you *share*, not in what you *write*.
