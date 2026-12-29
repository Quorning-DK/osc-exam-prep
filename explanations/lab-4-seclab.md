# Buffer overflows, injection and ROP, explained from scratch

This text is about the theory behind the fourth lab, seclab. It builds on [C, and how C becomes assembly](02-c.md) ("the second text"), above all [call and ret](02-c.md#call-and-ret-finding-the-way-back), [the stack frame](02-c.md#the-stack-frame), [a local array](02-c.md#a-local-array) and [what goes wrong](02-c.md#11-what-goes-wrong). It uses [little-endian](01-assembly.md#5-byte-order-little-endian) and [push and pop](01-assembly.md#push-and-pop) from the first text, [the page table](03-architecture.md#the-page-table) from the third, and [objdump and gdb](lab-1-syslab.md#2-one-line-of-objdump) from the first lab text. Keep those nearby; here we *use* them.

The second text already showed a first overflow: an array with no bounds check, `gets`, the saved `%rbp`, the return address, and how to count the characters that reach it. This text starts there and goes the whole way: what you can overwrite and how badly, how to read the exact filler from the assembly, what `ret` really does, then the two attacks the lab is built around — **code injection** and **return-oriented programming (ROP)** — and the defences that stop them. It ends with you tracing, on paper, how a program can be made to run instructions it never contained.

**One rule, said once.** Attacks like these are allowed **only against your own programs, or where you have clear, written permission**. Trying them on anyone else's software is a crime. The point of the lab, and of this text, is to understand *why the defences exist*, so you can answer exam questions about them. Every program below is a tiny toy of our own.

**About the examples.** Every offset, byte sequence, disassembly and trace below was compiled and run with `gcc`, `objdump` and `gdb` on 64-bit Linux (gcc 13), with the protections turned off on purpose so the mechanics are visible. Real addresses differ on every machine and, with randomization on, on every run; the stack addresses in the traces come from one run with randomization disabled. AT&T syntax throughout. Stacks are drawn the same way as the second text: **high addresses at the top**, so the stack grows **down** the page; each row is 8 bytes unless it says otherwise, and the address on the left is the address of the lowest byte in that row. Input is written **upwards**, towards the return address.

**Contents**

1. [Why it is possible](#1-why-it-is-possible)
2. [What can be overwritten](#2-what-can-be-overwritten)
3. [Counting the filler from the assembly](#3-counting-the-filler-from-the-assembly)
4. [Bytes and addresses in the input](#4-bytes-and-addresses-in-the-input)
5. [What `ret` really does](#5-what-ret-really-does)
6. [Code injection](#6-code-injection)
7. [Non-executable stack and random addresses](#7-non-executable-stack-and-random-addresses)
8. [Return-oriented programming](#8-return-oriented-programming)
9. [The canary](#9-the-canary)
10. [The defences compared](#10-the-defences-compared)
11. [Mixed exam-like questions](#11-mixed-exam-like-questions)
12. [All the rules in short](#all-the-rules-in-short)

---

## 1. Why it is possible

### Bytes are just bytes

Think of memory as a long shelf of numbered boxes, each holding one number from 0 to 255: one **byte**. Nothing on the shelf says "this box is a letter" or "this box is a machine instruction". The meaning comes only from how the program *uses* the box: the same byte `0x58` is the letter `X`, the number 88, and the instruction `pop %rax`, all at once.

This one fact is the root of the whole lab. If an attacker can put bytes where the program later reads an address, those bytes *become* the address. If the program later runs them, they *become* instructions.

### A function that does not count

Here is the mistake, the same one as in the second text:

```c
unsigned getbuf(void) {
    char buf[16];
    gets(buf);
    return 1;
}
```

`gets` is handed **one thing**: the address of `buf`, not its size. So it cannot know where `buf` ends. It copies characters from the input line into `buf`, going **up** through memory, and stops only when the line ends; then it writes one more byte, a **zero byte** (`0x00`), to mark the end of the string. A line longer than 16 characters keeps writing past the end of `buf`. Nobody checked. That is the whole bug.

### Up, not down

The direction trips everyone up, so it is worth repeating the second text's drawing:

```text
high addresses
              |  return address    8 bytes  |   <- ret jumps here     ^
   %rbp --->  |  caller's %rbp     8 bytes  |                         |  gets
              |  buf[15 .. 8]               |                         |  writes
              |  buf[7 .. 0]      16 bytes  |   <- gets starts here   |  upwards
low addresses
```

The **stack** grows *down*: each new function call puts its frame at a lower address. But an **array** is filled *up*: `buf[0]` is at the lowest address, `buf[1]` higher, the next write higher still. "Grows down" describes where the *next* frame goes; it does not reverse how an array is filled. So the overflow runs *towards* the saved `%rbp` and the return address — exactly the things `ret` will use later. This is the single most common confusion: "the stack grows down" and "the input moves up" are both true at once, about different things.

### Functions that check, and functions that do not

The real fault is the function, not the language. Know which is which by one question: *is a size among its arguments?*

| Function | Takes a size? | Stops at | Safe with `char b[16]`? |
|---|---|---|---|
| `gets(b)` | **no** | end of line | **never** — removed from C |
| `strcpy(d, s)` | **no** | a zero byte in `s` | only if `s` is known short |
| `scanf("%s", b)` | **no** | whitespace | **no** |
| `scanf("%12s", b)` | caps at 12 chars | 12 chars **+ a zero byte** | **no**: that is 13 bytes |
| `fgets(b, 16, stdin)` | yes, 16 | 15 chars + a zero byte | **yes** |
| `snprintf(b, 16, ...)` | yes, 16 | writes at most 15 + zero | **yes** |

**Watch out.** `scanf("%12s", buf)` *looks* safe, but `%12s` means "up to 12 characters", and then `scanf` still adds the zero byte. That is 13 bytes. For `char buf[12]` it writes one byte too many — a classic **off-by-one**. The correct width is `%11s`. The rule: a string of *n* characters needs **n + 1** bytes, because of the terminating zero.

**Watch out.** `gets` *adds* a zero byte but does not *stop* at one, so a `0x00` in the middle of the input is fine. `strcpy` is the opposite: it *stops* at the first zero byte, but takes no size limit. Which bytes are dangerous depends on the function (part 4).

### Self-check

1. Why can `gets` never be used safely, whatever the buffer size?
2. Is `scanf("%12s", buf)` safe for `char buf[12]`? For `char buf[13]`?
3. Which way does an overflow travel, and why does that reach the return address?

**Answers**

1. It is given only an address, never a size, so it cannot know where the buffer ends. The person typing decides how much is written.
2. For `buf[12]`: no — 12 chars + zero = 13 bytes, one too many. For `buf[13]`: yes, 13 bytes fit. The safe width for `buf[12]` is `%11s`.
3. Towards **higher** addresses. The saved `%rbp` and the return address sit just above a local buffer, so writing up reaches them.

---

## 2. What can be overwritten

An overflow need not hit the return address. It writes over whatever lies above the buffer, and the damage depends on what that is. From mild to serious:

**A neighbouring variable.** Suppose the frame has another local just above the buffer:

```c
void login(void) {
    char buf[16];
    int authorized = 0;        /* must stay 0 */
    gets(buf);
    if (authorized) puts("welcome");
}
```

Type 16 characters and a few more, and the spill lands on `authorized` and makes it non-zero. No address changed, no crash — the program just takes the wrong branch. This is the mildest case: an overflow that only flips a flag. (Whether `authorized` really sits above `buf` depends on the compiler; this is the idea, not a guarantee.)

**A function pointer.** If the variable above `buf` is a pointer to a function (see [pointers to functions](02-c.md#pointers-to-functions)), overwriting it changes *which function a later call runs*. The attacker redirects the program without ever touching the return address.

**The saved registers.** Overwriting the saved `%rbp` restores the caller's frame pointer to a wrong value after the return, so the caller reads its own locals from the wrong place.

**The return address.** The most serious. `ret` takes these 8 bytes and jumps there (part 5). Whoever controls them controls where the program goes next.

So the outcomes form a ladder:

| What you overwrite | Typical result |
|---|---|
| nothing important (padding) | no visible effect |
| a neighbouring variable / flag | wrong data, wrong decision, no crash |
| a function pointer | a later call goes to the attacker's address |
| saved `%rbp` | caller's frame is wrong after return |
| return address, with garbage | **crash** (segmentation fault) |
| return address, with a chosen value | **controlled jump** — the attack |

**Corrupting versus controlling.** This distinction is worth an exam point. One wrong byte in the return address already *corrupts* it, and the program almost always crashes — it jumped somewhere meaningless. To *control* where it goes, the attacker must overwrite the return address with a specific, valid, executable address, usually all 8 bytes. A crash is easy; a controlled jump takes care. "It only crashed, so the overflow is harmless" is the mistake: the hole is the same, only the aim was missing.

### Self-check

1. An overflow changes a variable, the program does not crash, and it prints a wrong answer. Which outcome is this?
2. What is the difference between corrupting the return address and controlling it?
3. Why is overwriting a function pointer dangerous even if the return address is untouched?

**Answers**

1. A neighbouring variable was overwritten. No address was damaged, so no crash — just wrong data or a wrong branch.
2. Corrupting means changing it to anything (usually a crash). Controlling means setting it to a chosen valid address, so the program jumps where the attacker wants.
3. The next call through that pointer jumps to whatever the attacker wrote, so control is hijacked without the return address being touched.

---

## 3. Counting the filler from the assembly

The central skill of the lab: given a function, how many bytes of input lie between the start of `buf` and the return address? That count is the **filler**. The second text gave the formula from C; here we read it straight from the assembly, because the compiler's layout can differ from the declared array size.

### The method

1. Find where the buffer starts. gcc loads its address for the input call — a `lea -0x…(%rbp),%rax` or a `mov %rsp,%rdi`.
2. Read every `push` and `sub` in the prologue to see what lies between the buffer and the return address: the saved `%rbp` (8 bytes, if there is a frame pointer) and any extra saved registers (8 bytes each).
3. Filler to the return address = (distance from the buffer's start up to the saved `%rbp`) + 8 for the saved `%rbp`. With no saved `%rbp` in the frame, there is no `+ 8`.

### A frame with a saved `%rbp`

Our first toy, compiled with `gcc -O0 -fno-stack-protector`:

```c
void demo(void) { char buf[16]; gets(buf); }
```

Real `objdump -d` output (the `endbr64` at the top is a security marker; skip it, as the first lab text notes):

```asm
<demo>:
  endbr64
  push   %rbp
  mov    %rsp,%rbp
  sub    $0x10,%rsp          # 16 bytes of locals
  lea    -0x10(%rbp),%rax    # buf starts at -0x10(%rbp)
  mov    %rax,%rdi           # the argument for gets
  call   gets@plt
```

The frame:

```text
high addresses
            |  return address   8 bytes  |   8(%rbp)      <- ret takes this
   %rbp --> |  saved %rbp       8 bytes  |   0(%rbp)
            |  buf[15 .. 8]              |  -8(%rbp)      ^ input written
            |  buf[7 .. 0]     16 bytes  | -16(%rbp)      | upwards, starts here
low addresses
```

`buf` is 16 bytes, the saved `%rbp` is 8, so the filler is 16 + 8 = **24**.

### Trust the offset, not the array size

Change the declaration to `char buf[20]` and recompile:

```asm
  sub    $0x20,%rsp          # 32 bytes reserved, not 20!
  lea    -0x20(%rbp),%rax    # buf starts at -0x20(%rbp)
```

`buf` was declared 20, but the compiler reserved **32** (`0x20`) for alignment. The filler is `0x20 + 8` = **40**, not 20 + 8 = 28. **Read the offset from the `lea`, not the number in the C source**, and convert hex first: `-0x20` is `-32`.

### No frame pointer

With a little optimisation, gcc often drops `%rbp`. This toy has `char buf[24]`:

```asm
<getline_>:
  endbr64
  sub    $0x28,%rsp          # 0x28 = 40 bytes
  mov    %rsp,%rdi           # buf starts at %rsp (offset 0)
  call   gets@plt
  add    $0x28,%rsp
  ret
```

```text
high addresses
            |  return address   8 bytes  |   <- at %rsp + 0x28
            |  (40 bytes of local space) |
   buf[0] = |  %rsp                      |   <- buf starts here
low addresses
```

`buf` sits at the very bottom, at `%rsp`; there is **no** saved `%rbp` between it and the return address. The filler is `0x28` = **40**, with no `+ 8` — the drawing, not a formula learned by heart, is what keeps you right.

### An extra saved register

If the prologue pushes a callee-saved register, that adds 8. This toy has `char buf[16]` and uses `%rbx`:

```asm
<demo_rbx>:
  endbr64
  push   %rbp
  mov    %rsp,%rbp
  push   %rbx               # saved register, 8 bytes
  sub    $0x18,%rsp
  lea    -0x20(%rbp),%rax   # buf at -0x20(%rbp)
```

The offset already fixes `buf` at `-0x20(%rbp)`: 32 below the saved `%rbp`, so the filler is 32 + 8 = **40**. The saved `%rbx` lives in that 32-byte gap; once you trust the offset you need not count the pushes separately.

### Three targets, three counts

Exam questions ask for different things. Keep them apart. Take the first frame (filler 24, `gets` appends a zero byte):

| What the question asks | Characters you must type |
|---|---|
| "to **reach** the return address" / "to **corrupt its lowest byte**" | 24 — the 25th byte written is the zero byte, which lands on the return address's lowest byte |
| "to **set its lowest byte** to a value you choose" | 25 |
| "to **replace all 8 bytes** of the return address" | 24 + 8 = 32 |

**What the terminating zero byte does.** With exactly 24 typed characters, `gets` writes your 24 bytes and then a 25th byte, `0x00`, onto the *lowest* byte of the return address. That one zero byte is already a change, and `ret` will usually jump somewhere invalid and crash. So "reach" and "first corruption" both happen at **24**, not 25: do **not** add 1 for the zero byte — the zero byte *is* the first corruption. You add bytes only when you must *choose* the value that lands there. (With `read`/`fread`, which append nothing, even the lowest byte must be a character you send, so first corruption is 25 there. Know which function reads the input.)

### How the wording changes the answer (exam 2025, Q32)

A past exam gave exactly this function and question:

> `void vulnerable() { char buf[16]; gets(buf); }` — it is vulnerable to stack smashing. Suppose the caller pushed their `%rbp` on the stack before calling `vulnerable`. What is the minimum number of input characters that will corrupt the return pointer?

Work it with the method:

1. Standard frame: `buf` 16 + saved `%rbp` 8 = 24.
2. `gets` appends a zero byte; it is byte number 25, landing on the return address's lowest byte.
3. Official answer: **24**.

Read *literally*, "the **caller** pushed `%rbp`" would put that `%rbp` *above* the return address rather than between `buf` and it, giving **16**. The official answer **24** assumes the usual layout, where the *called* function pushes `%rbp`, so it sits between `buf` and the return address. Two defensible numbers from one sentence. The lesson: **draw the frame exactly as the wording describes, then count**, and state your assumption. A canary drawn between `buf` and the return address adds 8 more; a missing saved `%rbp` is not added.

### Self-check

1. A function does only `sub $0x30,%rsp`, then `mov %rsp,%rdi; call gets`, no `push %rbp`. How many characters reach the return address?
2. The assembly passes `-0x30(%rbp)` to `gets`, with a standard frame. Same question.
3. `buf` is declared `char buf[8]` but the `lea` passes `-0x18(%rbp)`. How many characters reach the return address?
4. Filler is 24. How many characters to put a byte *you choose* on the return address's lowest byte? To replace all 8 bytes?

**Answers**

1. `0x30` = 48, no saved `%rbp`, so **48**. (Character 49, the zero byte, hits the return address.)
2. `0x30` = 48, + 8 for the saved `%rbp` = **56**.
3. `0x18` = 24, + 8 = **32**. Trust the offset (24), not the declared 8.
4. Choose the lowest byte: **25**. Replace all 8 bytes: 24 + 8 = **32**.

---

## 4. Bytes and addresses in the input

### Writing an address: little-endian

To overwrite the return address with, say, `0x401176`, you must write the **bytes** of that address, in the order memory stores them. x86 is **little-endian** (see [the first text](01-assembly.md#5-byte-order-little-endian)): the lowest byte comes first. An address is 8 bytes; the real value is small, so the top bytes are `00`. Checked with a script:

```text
0x401176  ->  76 11 40 00 00 00 00 00
0x4017c0  ->  c0 17 40 00 00 00 00 00
```

**Watch out.** Reverse whole **bytes**, not hex digits. `0x401176` becomes `76 11 40 …`, never `67 11 …`. The byte `11` stays `11`.

### Hex text versus raw bytes

Most bytes you need are not letters you can type: the two characters `"11"` at a keyboard are two bytes, `0x31 0x31`, not the one byte `0x11`. So the lab ships a small tool (`hex2raw`) that turns a line of hexadecimal *text* like `76 11 40 00` into the raw *bytes* it names. You write the attack as readable hex; the tool produces the real bytes.

### The byte that ends the input

Which byte ends the input depends on the reading function.

| Reading function | Stops at | Forbidden byte in the middle |
|---|---|---|
| `gets`, `fgets`, `scanf("%s")` | line break `0x0a` | `0x0a` |
| `strcpy`, `strlen`, most string functions | zero byte `0x00` | `0x00` |
| raw `read` / `memcpy` of a fixed count | nothing (copies exactly *n* bytes) | (none) |

For line input, `0x0a` (the newline, `\n`) ends the line, so **`0x0a` must not appear in the middle of your bytes** — the input would be cut short there. If an address you need contains `0x0a`, that path is blocked and you need another approach. By contrast, `0x00` is **fine** for `gets`: it reads by line, not by zero byte. For `strcpy` it is the reverse. So the set of "bad bytes" is not universal; it is whatever your particular function stops at.

### Self-check

1. Write `0x4018a0` as the 8 bytes of input.
2. You read 8 bytes from a dump: `c0 17 40 00 00 00 00 00`. What address is that?
3. Your target address contains the byte `0x0a`, and the input is read with `gets`. Why is this a problem?
4. True or false: typing the characters `40 1a 2c` into a text box puts the bytes `0x40 0x1a 0x2c` into memory.

**Answers**

1. `a0 18 40 00 00 00 00 00`.
2. `0x4017c0` (reverse the bytes, drop the trailing zeros).
3. `gets` stops at the line-break byte `0x0a`, so the input is cut off before the address is complete.
4. False. It puts the ASCII codes of those characters there. A tool must turn the hex text into raw bytes.

---

## 5. What `ret` really does

Everything hinges on one instruction. From the second text: `call` pushes the return address and jumps; `ret` pops it back. Step by step, `ret` is exactly two actions:

```text
ret  =  (1) read 8 bytes at %rsp into %rip     # %rip decides the next instruction
        (2) %rsp = %rsp + 8                     # pop
```

It **checks nothing**: it does not verify that `%rsp` points at a real return address, but trusts the 8 bytes there completely. (`pop` and `ret` are twins: both take 8 bytes off the stack — `pop` into a register, `ret` into `%rip`.) That is the whole vulnerability: if the overflow replaced those 8 bytes, `ret` jumps wherever they say.

### Returning into a function that already exists — a real trace

The simplest attack needs no injected code: set the return address to the entry of a function already in the program. We did this on a toy where `getbuf` reads into `char buf[32]` (filler 40) and a function `win(long)` at `0x401176` just prints its argument. Input: 40 filler bytes, then the 8 bytes of `0x401176`.

Stopping at `getbuf`'s `ret` in gdb (randomization off, so `buf` landed at `0x7fffffffb460` this run — the value differs on your machine):

```text
high addresses
   0x7fffffffb488  | 76 11 40 00 00 00 00 00 |  <- %rsp: the fake return address (win)
   0x7fffffffb460  | 41 41 41 ... (40 bytes) |  <- buf, filled with 'A' (0x41)
low addresses
```

The trace (the layout used for every trace in this text — instruction, `%rsp` after, `%rip` after, registers):

| Instruction | `%rsp` after | `%rip` after | registers |
|---|---|---|---|
| (before `ret`) | `0x7fffffffb488` | `0x4011ea` (in `getbuf`) | `%rdi` = 0x4141…41 |
| `ret` of `getbuf` | `0x7fffffffb490` | `0x401176` (`win`) | `%rdi` = 0x4141…41 |

`win` now runs through the program's own code — nothing ran on the stack, so this works even where stack code is forbidden (part 7).

### Why it can still crash: 16-byte alignment

When we let `win` actually run, it reached `printf` and died. The jump *worked*; the crash was inside the library. The reason is an alignment rule: at the moment of a `call`, `%rsp` must be a multiple of 16, and some instructions (the SSE ones inside `printf`) fault otherwise. A normal `call` leaves `%rsp` at the right offset; a hand-made overflow usually does not, so `%rsp` is off by 8 and the first aligned instruction faults.

The fix is to insert **one extra 8-byte value** before the function's address: the address of a lone `ret` instruction. That extra `ret` pops 8 bytes, nudging `%rsp` back to a multiple of 16, then falls through to the function.

**Watch out.** "My address is right but it still crashes inside a library call" is often exactly this: the stack is misaligned by 8. One extra `ret` gadget fixes it. A correct target address does not by itself guarantee a clean run.

### Self-check

1. Write out the two micro-steps of `ret`.
2. `%rsp` = `0x8040` and holds `0x401200`. After `ret`, what are `%rip` and `%rsp`?
3. Why does returning into an existing function need no executable stack?
4. Your return address is correct but the program dies inside `printf`. Likely cause, and a one-value fix?

**Answers**

1. (1) read 8 bytes at `%rsp` into `%rip`; (2) `%rsp += 8`.
2. `%rip` = `0x401200`, `%rsp` = `0x8048`.
3. The instructions run are the function's own code, which already lives in executable memory. Nothing runs on the stack.
4. The stack is misaligned to 16 bytes. Insert one extra `ret`-gadget address before the function to realign `%rsp`.

---

## 6. Code injection

The first lab program (`ctarget`) has a stack that is at a **fixed address** and **executable**. That is the old, unprotected world, and it allows the most direct attack: put your own instructions in the input.

### Data and instructions look the same

Recall part 1: the input you type lands in `buf` as data, but if you make `ret` jump *into* `buf`, the CPU reads those same bytes as **instructions**. Two things must be true:

1. **You know the address of the buffer** — so you can point the return address at it.
2. **The stack is executable** — so the CPU is allowed to run instructions there.

Remove either one and injection fails. Part 7 removes them.

### A small, harmless example — a real trace

We want the injected code to do something *visible but harmless*: put a number in `%rdi` (the first-argument register, see [arguments and result](02-c.md#arguments-and-result)), then hand control to the existing `win(long)`. No shell, nothing destructive. The injected instructions, as bytes (`objdump`-verified):

```text
bf 2a 00 00 00     mov  $0x2a, %edi      # put 42 in %rdi
68 76 11 40 00     push $0x401176        # push the address of win
c3                 ret                   # "return" into win
```

The input: those 11 code bytes, padding up to the return-address slot, then the return address set to **the address of the buffer**. On our executable-stack toy (`buf` at `0x7fffffffb460` this run), gdb shows the real steps:

```text
high addresses
   0x7fffffffb488  | 60 b4 ff ff ff 7f 00 00 |  <- return address = 0x7fffffffb460 (buf)
   0x7fffffffb460  | bf 2a 00 00 00 68 76 11 |  <- buf: injected code starts here
low addresses
```

| Instruction | `%rsp` after | `%rip` after | registers |
|---|---|---|---|
| `ret` of `getbuf` (jump into buf) | `0x7fffffffb490` | `0x7fffffffb460` | `%rdi` = 0 |
| `mov $0x2a,%edi` | `0x7fffffffb490` | `0x7fffffffb465` | `%rdi` = `0x2a` |
| `push $0x401176` | `0x7fffffffb488` | `0x7fffffffb46a` | `%rdi` = `0x2a` |
| `ret` (into win) | `0x7fffffffb490` | `0x401176` | `%rdi` = `0x2a` |

`win` runs with 42 in `%rdi`. (It then hit the alignment crash of part 5 inside `printf`, after doing its job.)

### Passing a number versus passing a pointer

Putting a **number** in `%rdi` is easy: it is an immediate in the code. Passing a **pointer to a string** is harder: the string must live somewhere still valid when the function reads it — and the obvious place, the old buffer, is a trap.

**Where a string survives, and why the old buffer is dangerous.** Once `getbuf` has returned, its frame is *free*, and the next call reuses that same stack memory, its pushes writing over whatever string you left there (the second text shows this reuse). So a pointer into the old buffer may point at bytes already overwritten by the time they are read. A string that must survive has to go where the following calls will not clobber it — not in the frame the return has just abandoned.

### Self-check

1. What two conditions must hold for stack code injection to work?
2. Why can the CPU run the bytes you typed as input?
3. You store `"hi"` in the overflowed buffer and point `%rdi` at it. Why might it be gone when the code reads it?
4. In the trace above, what is in `%rip` right after the injected `push $0x401176; ret` runs?

**Answers**

1. You must know the buffer's address, and the stack must be executable.
2. Bytes have no fixed meaning; once `ret` jumps into the buffer, the CPU reads those bytes as instructions.
3. After `getbuf` returns, its frame is free; the next calls and pushes overwrite that memory, including `"hi"`.
4. `0x401176`, the address of `win`.

---

## 7. Non-executable stack and random addresses

The second lab program (`rtarget`) turns on two defences. Each removes exactly one of injection's two conditions.

### Non-executable stack: removing "executable"

Recall the [page table](03-architecture.md#the-page-table) from the third text: every page has permission bits — read, write, execute. The system marks the stack's pages **writable but not executable** (the "NX" or "no-execute" bit). The MMU checks it on every instruction fetch, so when `ret` jumps into the stack and the CPU tries to *execute* a byte there, the MMU refuses and the program dies. We confirmed with `readelf` that our ROP toy has `GNU_STACK … RW` — read/write, **no X**. Injected code cannot run.

**What it does not stop.** The stack is still **writable**, so you can still overwrite the return address. And the code *already in the program* is still executable — the door ROP walks through (part 8). Non-exec stops *running your bytes*; it does nothing against *reusing existing code*.

### Random addresses (ASLR): removing "known address"

**Address Space Layout Randomization** places the stack, the heap and the shared libraries at a *different* base address every run. So "the buffer is at `0x7fffffffb460`" is true for one run and wrong the next; an attack that hard-codes a stack address now guesses, and almost always guesses wrong.

**What moves, and what does not.** A whole area shifts *together* by one random amount. Inside an area, the **distances are unchanged**: if `buf` is 24 bytes below some saved value this run, it is 24 bytes below it every run. Two consequences:

- A **relative** reference survives randomization. Code that computes "`%rsp` + 0x18" finds the same thing every run (part 8 uses this).
- A **leak** is devastating. If the program ever reveals *one* real address in a randomized area, the attacker adds the known fixed distances and recovers every other address in that area. ASLR then buys almost nothing.

In this lab the *stack* is randomized but the program's own **code** is at a fixed address, so the gadget addresses ROP needs are known even though stack addresses are not. (When code is randomized too, it must be **position-independent**: compiled to work at any base, reaching its own data via offsets from `%rip`. That is normal today; this lab's code is the older fixed kind.)

### How good is the guess?

ASLR's strength is how many random **bits** of entropy it has. With *b* bits there are `2^b` equally-likely places, and one blind guess succeeds with probability `1 / 2^b` (checked by script):

| Random bits | Possibilities | One blind guess |
|---|---|---|
| 8 | 256 | 1 in 256 |
| 13 | 8,192 | 1 in 8,192 |
| 28 | 268,435,456 | 1 in ~270 million |

With 8 bits, a few hundred tries would likely hit — weak. With the ~28–30 bits a real 64-bit Linux stack uses, blind guessing is hopeless, and the attacker needs a leak instead. A bug that needs *no* address (the flag overflow of part 2) is untouched by ASLR either way.

### Self-check

1. Which condition for injection does a non-executable stack remove? Which does ASLR remove?
2. Why does a non-executable stack not stop ROP?
3. ASLR is on; you learn one real address in a region. Why does that help so much? With 16 random bits, what are the odds of one blind guess?

**Answers**

1. Non-exec removes "the stack is executable"; ASLR removes "you know the address".
2. ROP runs the program's existing, executable code; nothing runs on the stack.
3. Distances within an area are fixed, so one leaked address plus the known offsets gives every other address in that area. One blind guess: `1 / 2^16` = 1 in 65,536.

---

## 8. Return-oriented programming

Now the stack is random and non-executable. Your bytes cannot run, and you do not know the stack address. But the program's **own code** is executable and at a **fixed** address. ROP reuses it.

### Gadgets and the chain

A **gadget** is a short run of existing instructions that ends in `ret` (the byte `0xc3`). Examples we verified:

```text
5f c3        pop %rdi ; ret
58 c3        pop %rax ; ret
```

Each gadget does one tiny job and then `ret`s — taking the next 8 bytes from the stack as the next address. So a stack full of gadget addresses becomes a little program, and `ret` is its engine. You still overflow the buffer, but instead of one return address you lay down a **chain**: gadget address, maybe some data, next gadget address, and so on.

### A worked chain — a real trace

Goal (harmless): load 42 into `%rdi`, then enter `win`. Our ROP toy has `pop %rdi; ret` at `0x401156` and `win` at `0x401158`; `getbuf` reads into `char buf[32]` with no frame pointer, so the filler is 40. The stack we build (the bottom row replaces the old return address; `buf` was at `0x7fffffffb460` this run):

```text
high addresses
   0x7fffffffb498  | 58 11 40 00 00 00 00 00 |  address of win          run 3rd
   0x7fffffffb490  | 2a 00 00 00 00 00 00 00 |  DATA: 42 -> %rdi         (not code)
   0x7fffffffb488  | 56 11 40 00 00 00 00 00 |  pop %rdi; ret            run 1st (was ret addr)
   0x7fffffffb460  | 41 41 41 ... (40 bytes) |  buf, filler
low addresses
```

The key idea: a `pop` gadget takes the **next stack word as data**, so the value 42 must sit *right above* the `pop %rdi` gadget's address — not another gadget address. The trace:

| Instruction | `%rsp` after | `%rip` after | registers |
|---|---|---|---|
| `ret` of `getbuf` (→ gadget) | `0x7fffffffb490` | `0x401156` | `%rdi` = 0 |
| `pop %rdi` (load 42) | `0x7fffffffb498` | `0x401157` | `%rdi` = `0x2a` |
| `ret` of the gadget (→ win) | `0x7fffffffb4a0` | `0x401158` | `%rdi` = `0x2a` |

`win` runs with 42 in `%rdi` — and it printed its line on a **non-executable** stack, because every instruction lived in the program's own code. The stack held only addresses and data, never executed. That is why non-exec does not stop ROP.

**Watch out.** A `pop` consumes the next stacked value as data. Put a gadget address where `pop` expects its data, and the `pop` swallows that address as a number, derailing the chain.

### Moving values between registers

One `pop` fills one register from the stack. To fill a register you cannot `pop` directly, you chain: `pop %rax; ret` to load `%rax`, then a `mov %rax,%rbx; ret` gadget to copy it across. Longer chains build up whatever register state the final call needs, one gadget at a time.

### Gadgets hidden in the middle of instructions

x86 instructions have **different lengths**, and the CPU decodes wherever you point it. So you can jump into the *middle* of an instruction and get a completely different one the compiler never wrote. We verified this with `objdump`. The compiler emitted one instruction:

```text
b8 5f c3 00 00     mov $0xc35f, %eax     # decoded from the first byte
```

Jump one byte later, at the `5f`:

```text
5f     pop %rdi
c3     ret
```

The bytes `5f c3` were just part of the constant `0xc35f`, but read from there they are a perfect `pop %rdi; ret` — a gadget the compiler never wrote, there for free. This is why there are far more gadgets in a binary than instructions: every byte is a possible starting point.

**Watch out.** "I never wrote a `pop %rdi` anywhere" is no defence. The gadget is in the bytes, not the source. When hunting gadgets, do not look only at the compiler's intended instructions.

### Finding things on a random stack

The stack address is random, but distances are fixed (part 7). So a gadget that needs a stack address uses no absolute value: `mov %rsp,%rax; ret` captures the current stack pointer, and `add $0x18,%rax; ret` reaches a fixed distance from it. The same code works every run.

### What limits the attacker

- It can only use gadgets that **actually exist** in the code; a missing one must be built from others.
- The code addresses must be **known and fixed** (no code randomization, or a leak).
- Forbidden bytes (like `0x0a` for line input, part 4) rule out some addresses.
- The chain lives on the stack, so a **canary** (part 9) still guards the path to it.

### Self-check

1. What is a gadget, and what byte ends it?
2. In a chain `[pop %rdi; ret] [99] [addr of f]`, what does `f` see in `%rdi`?
3. The bytes `b8 5f c3 00 00` are one `mov`. What do you get by decoding from the second byte?
4. The stack is random. How can a gadget still refer to a place on the stack?
5. Why does a non-executable stack not stop ROP?

**Answers**

1. A short sequence of existing instructions ending in `ret` (byte `0xc3`).
2. 99 — `pop %rdi` takes the next stack word, then `ret` goes to `f`.
3. `pop %rdi; ret` — a gadget the compiler never wrote.
4. Relative to `%rsp`: the base is random but distances are fixed, so `%rsp` + a known offset finds the same spot every run.
5. ROP runs the program's own executable code, not bytes on the stack.

---

## 9. The canary

The **canary** (named after the bird taken into mines to detect gas) is a compiler defence aimed squarely at the contiguous overflow.

### Where it is and when it is touched

The compiler reserves a slot between the local buffer and the saved `%rbp`/return address, and fills it with a secret random value when the function **starts**. Just before the function **returns**, it compares the slot with the secret; if an overflow ran over the slot on its way to the return address, the value changed and the program aborts with "stack smashing detected", before `ret` ever runs. The logic is simple: a contiguous overflow **must** cross the canary slot to reach the return address, so it cannot reach it without being caught.

### How it looks in assembly

We compiled a toy with the canary on. The real `objdump` output (shortened):

```asm
  mov    %fs:0x28,%rax        # read the secret (per-thread storage)
  mov    %rax,-0x8(%rbp)      # store it just below saved %rbp
  xor    %eax,%eax            # wipe the secret from the register
  lea    -0x20(%rbp),%rax     # buf, below the canary
  ...
  call   gets@plt
  mov    -0x8(%rbp),%rax      # read the slot back
  sub    %fs:0x28,%rax        # compare with the secret
  je     ok                   # equal -> continue
  call   __stack_chk_fail     # changed -> abort
ok:
  leave
  ret
```

**Recognise the canary by `%fs:0x28`.** `%fs` points at per-thread storage; `0x28` is where the secret lives. A function that reads `%fs:0x28` into a local at the start and checks it before `ret` has a canary. The frame:

```text
high addresses
            |  return address            |   8(%rbp)
   %rbp --> |  saved %rbp                |   0(%rbp)
            |  canary  (8 bytes, secret) |  -8(%rbp)
            |  padding                   | -16(%rbp)
            |  buf                       | -32(%rbp) = -0x20
low addresses
```

**Where exactly — a drawing caution.** GCC places the canary **below** the saved `%rbp` (here at `-0x8(%rbp)`), so the saved `%rbp` is protected too. Some material instead draws it *between* the saved `%rbp` and the return address. Both drawings appear; the conclusion is the same either way, because any contiguous overflow climbing to the return address must cross the canary wherever it sits. In an exam, follow the drawing you are given.

### Why it contains a zero byte

The secret's **lowest byte is always `0x00`**. We checked across runs:

```text
canary = e95f06784ee77600
canary = d572561d57557c00
canary = e5757e33cbb77900
```

The top 7 bytes are random; the lowest (first in memory) is `00`. Why on purpose? Because so many string functions stop at a zero byte, so a `strcpy`/`gets`-style copy that reads *through* the canary tends to stop right there, making the secret hard to copy or print by accident. It costs one byte of randomness — 7 random bytes, 56 bits, still `2^56` ≈ 7.2×10¹⁶ possibilities, astronomically hard to guess.

### What it stops, and what it does not

**Stops:** the classic contiguous overflow that runs from `buf` up across the canary to the return address.

**Does not stop:**

- **A write that skips the canary.** If the bug lets the attacker write at a chosen index (not a straight run from `buf`), they can jump over the canary and hit the return address without touching it.
- **Targets below the canary.** A neighbouring variable or a **function pointer** that sits between `buf` and the canary can be corrupted and *used* before the function returns — the check comes too late.
- **A leaked or guessed secret.** If the attacker learns the value, they overwrite the canary with its own correct value and sail past the check. **Fork servers** that keep the *same* canary across restarts weaken it further: a crash means a wrong byte, a survival a right one, so the attacker guesses one byte at a time. A fresh random canary per process removes this. (Named only; not required by the lab.)

**Watch out.** The canary protects only what sits *above* it. A flag or function pointer *below* it is wide open and is changed before the check ever runs.

### Would a canary have stopped the two lab attacks?

Both lab methods overwrite *everything* from the buffer up to the return address — a straight, contiguous overflow. So **yes, a canary would have caught both**, as long as the attacker does not know the secret, because both must cross the canary slot to reach the return address.

### Self-check

1. In assembly, what is the tell-tale sign of a canary?
2. Why does the canary's value contain a zero byte?
3. Name two situations a canary does **not** protect against.
4. An overflow changes a function pointer that lies *below* the canary, and the function returns normally. Did the canary help?

**Answers**

1. `%fs:0x28` read into a local in the prologue and checked (`sub %fs:0x28`; `je`/`jne`) before `ret`.
2. Its lowest byte is `0x00`, so string copies that stop at a zero byte cannot easily read or reproduce it.
3. Any two of: a non-contiguous write that skips it; corrupting data below it that is used before the return; a leaked or guessed secret.
4. No. The canary was never crossed, so the check passed — but the pointer was already corrupted and may be used.

---

## 10. The defences compared

No single defence is enough; they are layered, each removing one thing the attacker relied on. They are not a ranking — they block *different* steps.

| Defence | What it does | Stops | Does **not** stop |
|---|---|---|---|
| **Length check** (`fgets`, `snprintf`) | the overflow never happens | everything, at that one call | bugs elsewhere; logic errors |
| **Non-executable stack** | NX page-table bit: no code runs on the stack | code **injection** | ROP / return-to-existing-code; overwriting the return address |
| **ASLR** | random base for stack, heap, libraries each run | jumping to a **known** stack/library address | fixed code; address-free attacks; a **leaked** address |
| **Canary** | secret value before the return address, checked before `ret` | contiguous overflow that crosses it | writes that skip it; targets below it; a leaked/guessed secret |
| **Shadow stack / CFI** | second protected copy of return addresses; jumps limited to legal targets | a changed return address; ROP jumps to arbitrary gadgets | needs hardware/compiler support; not everything |
| **Safe language** (Rust, Java, Go, Python) | checks array bounds for you | the overflow class entirely | logic errors; side channels; bugs in `unsafe`/native code |

A **shadow stack** keeps return addresses in a separate, protected area and compares them on `ret`, so a stack overwrite cannot redirect the return; **control-flow integrity (CFI)** restricts indirect jumps and calls to a precomputed set of legal targets, so even a corrupted pointer cannot aim anywhere.

### Which defence would have stopped each lab method

| Lab method | Relies on | Stopped by |
|---|---|---|
| **Code injection** (`ctarget`) | executable stack + known buffer address | non-executable stack (removes "executable"); ASLR (removes "known address"); a canary (the overflow crosses it); a length check |
| **ROP** (`rtarget`) | known, fixed code addresses + a stack overflow to place the chain | a canary (the chain is written by a contiguous overflow crossing it); randomizing the program's own code + CFI; a shadow stack; a length check |

Note the asymmetry the lab is built to teach: the **non-executable stack stops injection but not ROP**, the entire reason the second program needs ROP. And a **length check or a canary would have stopped both** — NX and ASLR only close specific doors, while checking the length closes the bug itself.

### Self-check

1. Which defence stops injection but is useless against ROP?
2. Which single defence would have stopped *both* lab attacks, assuming the secret is not leaked, and why?
3. ASLR is on but the program leaks one library address. What is left of ASLR?
4. Why are safe languages called the "real" fix?

**Answers**

1. The non-executable stack.
2. A length check, or a canary. Both lab attacks overwrite everything from the buffer up to the return address, so a canary catches the contiguous overflow; a length check removes the overflow itself.
3. Little — fixed distances turn one leaked address into all the others in that area.
4. They check array bounds, so the overflow never happens; the other defences only make an existing bug harder to exploit.

---

## 11. Mixed exam-like questions

1. **Count.** `getbuf` does `sub $0x30,%rsp`, then `mov %rsp,%rdi; call gets`, no `push %rbp`. Fewest characters to corrupt the return address?
2. **Count with a frame.** A function pushes `%rbp`, sets the frame pointer, and `gets` is called on `-0x18(%rbp)`. Fewest characters to corrupt the return address?
3. **Wording.** `char buf[16]`, `gets`, and the drawing shows a canary between `buf` and the saved `%rbp`. Fewest characters to reach the return address?
4. **Address.** Write `0x4018a0` as input bytes. Which byte would be a problem if read with `gets`, and why?
5. **ret.** `%rsp` = `0x9000` and holds `0x4011f0`. After `ret`, what are `%rip` and `%rsp`?
6. **Injection.** Which two conditions does code injection need? Which defence removes each?
7. **ROP.** The chain is `[pop %rdi; ret] [0x2a] [pop %rsi; ret] [0x7] [addr of f]`. What are `%rdi` and `%rsi` when `f` runs?
8. **Mid-instruction.** Bytes `b8 5f c3 00 00`. What instruction from byte 0? From byte 1?
9. **Canary.** Where is `%fs:0x28` used, and what does a mismatch cause?
10. **Defences.** Would a non-executable stack have stopped the `ctarget` attack? The `rtarget` attack?
11. **Alignment.** Your return-to-function attack has the right address but dies with a fault inside a library call. What is wrong, and how do you fix it with one extra value?

**Answers**

1. `0x30` = 48; no saved `%rbp`, so **48** (character 49 is the zero byte).
2. `0x18` = 24, + 8 for the saved `%rbp` = **32**.
3. `buf` 16 + canary 8 + saved `%rbp` 8 = **32**.
4. `a0 18 40 00 00 00 00 00`. No byte here is `0x0a`, so none is a problem; if a middle byte were `0x0a`, `gets` would stop there.
5. `%rip` = `0x4011f0`, `%rsp` = `0x9008`.
6. Known buffer address and an executable stack. ASLR removes the known address; the non-executable stack removes "executable".
7. `%rdi` = `0x2a` (42), `%rsi` = `0x7`.
8. From byte 0: `mov $0xc35f,%eax`. From byte 1: `pop %rdi; ret`.
9. In the prologue (store the secret below the saved `%rbp`) and before `ret` (compare). A mismatch calls `__stack_chk_fail` and aborts ("stack smashing detected").
10. `ctarget`: **yes** — injected stack code could not run. `rtarget`: **no** — ROP runs existing executable code.
11. The stack is misaligned to 16 bytes. Insert one extra `ret`-gadget address before the function to realign `%rsp`.

---

## All the rules in short

*(For printing. Attacks only on your own programs or with permission.)*

**Why it is possible**

- Bytes have no fixed meaning: the same byte can be data, an address, or an instruction.
- `gets`, `strcpy`, `scanf("%s")` take no size and overflow; `fgets(b, n, …)` and `snprintf(b, n, …)` take a size and are safe. `scanf("%Ns", b)` writes N chars **+ a zero byte** = N+1; `%12s` into `buf[12]` is an off-by-one.
- The stack grows down, but an array fills **up**, towards the saved `%rbp` and the return address.

**Counting the filler**

- Read the offset from the assembly, not the declared array size. `lea -0x20(%rbp),%rdi` → `buf` at `-0x20(%rbp)`.
- Filler to the return address = (distance from `buf` to the saved `%rbp`) + 8. No saved `%rbp` in the frame → no +8. Each extra saved register or a canary between them adds 8.
- With `gets`, the typed count that first corrupts the return address = filler (the appended zero byte hits its lowest byte — do **not** add 1). To choose that byte: filler + 1. To replace all 8 bytes: filler + 8. With `read`/`fread` (no appended zero), the lowest byte also needs a typed character: filler + 1.
- Convert hex: `0x10`=16, `0x18`=24, `0x20`=32, `0x28`=40, `0x30`=48. Draw the frame exactly as the question's wording says. Exam Q32: `buf[16]` + saved `%rbp` = **24** (literal reading of "the caller pushed `%rbp`" gives 16 — state your assumption).

**Bytes and addresses**

- Little-endian: `0x401176` → `76 11 40 00 00 00 00 00`. Reverse whole bytes, not hex digits.
- Hex text ≠ raw bytes; a tool turns `76 11 40 …` into real bytes.
- `gets`/`fgets`/`scanf("%s")` stop at `0x0a` (forbidden mid-input); `strcpy`/`strlen` stop at `0x00`. The forbidden byte depends on the function.

**ret and injection**

- `ret` = read 8 bytes at `%rsp` into `%rip`, then `%rsp += 8`. It checks nothing. Control the 8 bytes, control the jump.
- Return-to-existing-function needs no executable stack.
- A misaligned stack (not a multiple of 16 at a `call`) crashes inside library code; one extra `ret` gadget realigns.
- Code injection needs a known buffer address **and** an executable stack. A number goes straight into `%rdi`; a string needs a surviving copy and a pointer — the old buffer is reused after the return.

**Non-exec and ASLR**

- Non-executable stack: NX page-table bit; stops running code on the stack; does not stop ROP or overwriting the return address.
- ASLR: random base each run; areas move together, so distances stay fixed and one leaked address gives the rest. Position-independent code lets the program's own code be randomized too. Blind guess odds = `1 / 2^b` for *b* random bits.
- This lab randomizes the stack but keeps the code at a fixed address, so gadget addresses are known.

**ROP**

- Gadget = existing instructions ending in `ret` (`0xc3`). A chain of addresses on the stack; each `ret` steps to the next.
- `pop %reg; ret` loads the next stack word into a register; put data between addresses.
- Gadgets exist in the middle of instructions (`b8 5f c3 00 00` → `pop %rdi; ret` from byte 1).
- Refer to stack spots relative to `%rsp` (fixed distances); non-exec is irrelevant because the code is the program's own. Limits: available gadgets, forbidden bytes, code randomization.

**Canary**

- Secret value between `buf` and the return address, written in the prologue, checked before `ret`. Sign: `%fs:0x28`. Lowest byte `0x00`; 7 random bytes. GCC puts it below the saved `%rbp` (some drawings put it above — same conclusion).
- Stops contiguous overflows that cross it. Does not stop writes that skip it, targets below it (used before the return), or a leaked/guessed secret. Would have stopped both lab methods.

**Defences together** (full table in part 10)

- **Length check** — stops the overflow; not other bugs.
- **Non-exec stack** — stops injection; not ROP or overwriting addresses.
- **ASLR** — stops known addresses; not fixed code, leaks, or address-free attacks.
- **Canary** — stops a contiguous overflow across it; not skips, targets below it, or a known secret.
- **Shadow stack / CFI** — stops a changed return address / illegal jumps; needs hardware/compiler support.
- **Safe language** — stops the overflow itself; not logic errors.

**The one rule above all:** check the length, or use a language that does. Only attack programs you own or have permission to test.
