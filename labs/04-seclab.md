# seclab - buffer overflow attacks

Worth up to **7.5** theory points at the exam. Lab pages: [Security lab](https://github.itu.dk/pages/elpo/Pintos_OS/book/lab4/seclab/) (ITU login). All labs: [overview](README.md).

**Full explanation from scratch:** [Buffer overflows, injection and ROP](../explanations/lab-4-seclab.md). This page is the short version.

**Contents:** [What the lab is about](#what-the-lab-is-about) | [The theory in simple words](#the-theory-in-simple-words) | [Where to find it](#where-to-find-it) | [Likely theory questions (guesses)](#likely-theory-questions-guesses) | [Easy to mix up](#easy-to-mix-up)

## What the lab is about

You get two programs made for this exercise. Both read a line of text without checking its length. You write input that makes them do something they were not meant to do. The purpose is to understand why the defences exist.

| Program | Phases | Method | Protection | Points |
|---|---|---|---|---|
| `ctarget` | 1-3 | **code injection**: put your own instructions in the input | none: the stack is at a fixed address and executable | 10, 25, 25 |
| `rtarget` | 4-5 | **ROP**: reuse instructions that are already in the program | the stack is at a random address, and not executable | 35, 5 |

To pass you need 70 points (bachelor) or 75 (master). Wrong attempts cost nothing.

The lab rules allow such attacks only against your own programs, or with permission. The course also says that you must find the solutions yourself. This page explains the ideas, not the answers.

## The theory in simple words

### The mistake

```c
unsigned getbuf(void) {
    char buf[BUFFER_SIZE];
    Gets(buf);
    return 1;
}
```

`Gets` gets only an address. It does not know how large buf is. It stores characters until the line ends, and then a zero byte. A long line goes on writing past the end of buf.

### What lies after the buffer

```text
high addresses
      |  frame of the caller            |
      |  return address (8 bytes)       |  <- ret takes this
      |  saved registers, unused space  |     (may be empty)
      |  buf                            |  <- the input starts here
low addresses                                 and is written upwards
```

The stack grows **down**, but an array is filled **upwards**. So the input moves *towards* the return address.

`ret` pops 8 bytes from the stack and jumps there. It does not check anything. Whoever controls these 8 bytes decides where the program goes.

**How many bytes of filler?** The distance from the start of buf to the return address. Read it from the assembly. If the function only does `sub $0x18, %rsp` and then calls `Gets` with `%rsp`, buf starts 0x18 = 24 bytes below the return address. If the function also pushed registers, add 8 for each.

### Writing the address: little-endian

The lowest byte comes first in memory. The address `0x401a2c` as 8 bytes is:

```text
2c 1a 40 00 00 00 00 00
```

These bytes are not letters that you can type. So the lab has a small tool, `hex2raw`, which turns hexadecimal text into raw bytes. One byte is not allowed: `0a` is the line break, and `Gets` stops there.

### Code injection

1. The input contains *machine code*: the bytes of a few instructions.
2. The return address is replaced by the address **of the buffer**.
3. `ret` jumps into the buffer. The CPU runs your bytes. To the CPU, data and instructions look the same.

This needs two things: you must **know the address** of the buffer, and the stack must be **executable**.

With injected code you can also prepare an argument. The first one goes in `%rdi`. If it is a *pointer* to a string, the string must be somewhere in memory where it survives. The old buffer is a dangerous place: after `getbuf` has returned, that memory is free, and the next function calls write over it.

### Return-oriented programming (ROP)

Now the stack is random and not executable. Your bytes cannot be run. But the program itself has executable code, and in this lab its addresses are fixed. So you reuse it.

A **gadget** is a small piece of existing code that ends with `ret`. The trick is a stack full of addresses:

```text
      |  address of gadget 3      |
      |  data for gadget 2        |
      |  address of gadget 2      |
      |  address of gadget 1      |  <- replaces the return address
```

The first `ret` jumps to gadget 1. It does its small job, and *its* `ret` takes the next address from the stack. And so on. The stack has become the program, and `ret` is what moves it forward.

**Data between the addresses:** a gadget with `pop %rax; ret` takes the next 8 bytes from the stack as a *value*. So the attacker can load any number in a register.

**Gadgets in the middle of instructions.** x86 instructions have different lengths, and the CPU starts reading wherever you jump. Example:

```text
b8 58 c3 00 00     mov  $0xc358, %eax     read from the first byte
   58              pop  %rax              read from the second byte
      c3           ret
```

The compiler never wrote a `pop` there. But it is there.

**With a random stack you do not know any absolute stack address.** But distances stay the same. Code can start from the current `%rsp` and add a fixed distance.

### The defences

| Defence | Idea | What it stops | What it does not stop |
|---|---|---|---|
| Checking the length (`fgets`) | the overflow never happens | all of it, at this place | mistakes in other places |
| Non-executable stack | the page table marks the stack as "no code here" | code injection | ROP, because it runs real program code |
| Random addresses (ASLR) | stack, heap and libraries lie somewhere else in each run | jumping to a known stack address | code that is not moved; addresses that leak |
| Canary | a secret value between buf and the return address, checked before `ret` | overflows that run over it | an attacker who learns the value; writes that jump over it |

No defence is enough alone. They are used together. The real solution is to check the length, or to use a language that does it for you.

## Where to find it

Slide numbers are PDF page numbers. The full theory is in [the seclab explanation](../explanations/lab-4-seclab.md); [2 C](../explanations/02-c.md#11-what-goes-wrong) covers the overflow itself. No book section is assigned for lecture 8, so the book links here are extra reading.

| Topic | Our explanation | Slides | Book section |
|---|---|---|---|
| Overflow with `gets` | [2 C: Buffer overflow](../explanations/02-c.md#buffer-overflow) | [08](../slides/08-optimism.pdf) p9-18 | [7.10. Real World: Buffer Overflow](https://diveintosystems.org/singlepage/#_real_world_buffer_overflow) |
| No bounds check in C | [2 C: Nobody checks the bounds](../explanations/02-c.md#nobody-checks-the-bounds) | [08](../slides/08-optimism.pdf) p9, 18 | [7.10. Real World: Buffer Overflow](https://diveintosystems.org/singlepage/#_real_world_buffer_overflow) |
| The zero byte at the end | [2 C: Buffer overflow](../explanations/02-c.md#buffer-overflow), [2 C: Strings](../explanations/02-c.md#strings) | [08](../slides/08-optimism.pdf) p16, 18 | [1.5.4. Introduction to Strings and the C String Library](https://diveintosystems.org/singlepage/#_introduction_to_strings_and_the_c_string_library) |
| Changing a neighbouring variable | [seclab text](../explanations/lab-4-seclab.md#2-what-can-be-overwritten) | [08](../slides/08-optimism.pdf) p19-22 | not in the book |
| Changing a function pointer | [2 C: Pointers to functions](../explanations/02-c.md#pointers-to-functions) (what it is) | [08](../slides/08-optimism.pdf) p23-27 | not in the book |
| Stack frame | [2 C: The stack frame](../explanations/02-c.md#the-stack-frame) | [02](../slides/02-c.pdf) p81-82, [08](../slides/08-optimism.pdf) p30-43 | [7.5. Functions in Assembly](https://diveintosystems.org/singlepage/#_functions_in_assembly) |
| `call` and `ret` | [2 C: call and ret: finding the way back](../explanations/02-c.md#call-and-ret-finding-the-way-back) | [02](../slides/02-c.pdf) p76-79 | [7.5. Functions in Assembly](https://diveintosystems.org/singlepage/#_functions_in_assembly) |
| Changing the return address | [2 C: Buffer overflow](../explanations/02-c.md#buffer-overflow) | [08](../slides/08-optimism.pdf) p42-46 | [7.10.4. Buffer Overflow: First Attempt](https://diveintosystems.org/singlepage/#_buffer_overflow_first_attempt), [7.10.5. A Smarter Buffer Overflow: Second Attempt](https://diveintosystems.org/singlepage/#_a_smarter_buffer_overflow_second_attempt) |
| Counting the bytes | [2 C: Buffer overflow](../explanations/02-c.md#buffer-overflow) | [08](../slides/08-optimism.pdf) p39-46 | [7.10.3. Taking a Closer Look (Under the C)](https://diveintosystems.org/singlepage/#_taking_a_closer_look_under_the_c) |
| Little-endian | [1 Assembly: Byte order: little-endian](../explanations/01-assembly.md#5-byte-order-little-endian) | [08](../slides/08-optimism.pdf) p22, 45, [02](../slides/02-c.pdf) p2 | [4.7. Integer Byte Order](https://diveintosystems.org/singlepage/#_integer_byte_order) |
| Arguments in registers | [2 C: Arguments and result](../explanations/02-c.md#arguments-and-result) | [02](../slides/02-c.pdf) p57, 80 | [7.5.1. Function Parameters](https://diveintosystems.org/singlepage/#_function_parameters) |
| `push` and `pop` | [1 Assembly: push and pop](../explanations/01-assembly.md#push-and-pop) | [02](../slides/02-c.pdf) p59-62 | [7.2. Common Instructions](https://diveintosystems.org/singlepage/#_common_instructions) |
| Finding addresses with `gdb` | none | [08](../slides/08-optimism.pdf) p26, 48 | [3.5.1. Using GDB to Examine Binary Code](https://diveintosystems.org/singlepage/#_using_gdb_to_examine_binary_code) |
| Code injection | [seclab text](../explanations/lab-4-seclab.md#6-code-injection) | [08](../slides/08-optimism.pdf) p47-64 | [7.10.6. Protecting Against Buffer Overflow](https://diveintosystems.org/singlepage/#_protecting_against_buffer_overflow) (first paragraph) |
| Consequences | [seclab text](../explanations/lab-4-seclab.md#1-why-it-is-possible) | [08](../slides/08-optimism.pdf) p65 | [7.10. Real World: Buffer Overflow](https://diveintosystems.org/singlepage/#_real_world_buffer_overflow) |
| Non-executable pages | [seclab text](../explanations/lab-4-seclab.md#7-non-executable-stack-and-random-addresses) | [08](../slides/08-optimism.pdf) p99 | [7.10.6. Protecting Against Buffer Overflow](https://diveintosystems.org/singlepage/#_protecting_against_buffer_overflow) |
| ROP and gadgets | [seclab text](../explanations/lab-4-seclab.md#8-return-oriented-programming) | [08](../slides/08-optimism.pdf) p99 (only the name) | [7.10.6. Protecting Against Buffer Overflow](https://diveintosystems.org/singlepage/#_protecting_against_buffer_overflow) (a few lines); see the lab pages |
| Canary | [seclab text: The canary](../explanations/lab-4-seclab.md#9-the-canary) | [08](../slides/08-optimism.pdf) p100 | [7.10.6. Protecting Against Buffer Overflow](https://diveintosystems.org/singlepage/#_protecting_against_buffer_overflow) |
| Random addresses (ASLR) | [seclab text: non-exec and ASLR](../explanations/lab-4-seclab.md#7-non-executable-stack-and-random-addresses) | [08](../slides/08-optimism.pdf) p101 | [7.10.6. Protecting Against Buffer Overflow](https://diveintosystems.org/singlepage/#_protecting_against_buffer_overflow) |
| Safe functions and languages | [seclab text: defences compared](../explanations/lab-4-seclab.md#10-the-defences-compared) | [08](../slides/08-optimism.pdf) p98 | [7.10.6. Protecting Against Buffer Overflow](https://diveintosystems.org/singlepage/#_protecting_against_buffer_overflow) |
| Pages and page table bits | [3 Architecture: The page table](../explanations/03-architecture.md#the-page-table) | [03](../slides/03-architecture.pdf) p110, [08](../slides/08-optimism.pdf) p99 | [Page Tables for Virtual-to-Physical Page Mapping](https://diveintosystems.org/singlepage/#_page_tables_for_virtual_to_physical_page_mapping) (no permission bits) |

## Likely theory questions (guesses)

> **These are guesses.** The course has not published questions about the labs. One hint exists: the 2025 exam had a question about how many characters are needed to reach the return address ([question 32](../exams/README.md#2025-exam-by-lecture)). The answers are ours, not official ones.

**1. Why can `gets` never be used safely?**
It gets no size, so it cannot stop at the end of the buffer. The person who writes the input decides how much is written. Use `fgets` with the size.

**2. `getbuf` runs `sub $0x28, %rsp`, and buf starts at `%rsp`. Nothing else is pushed. How many bytes come before the return address?**
0x28 = **40**. Bytes 41 to 48 then replace the return address. Because of the zero byte, 40 characters already damage its lowest byte.

**3. The same, but the function first runs `push %rbx`.**
40 + 8 = **48**. The saved `%rbx` lies between the buffer and the return address.

**4. The stack grows down. Why does the overflow go up?**
"Grows down" says where *new frames* are placed. Inside an array, index 1 always has a higher address than index 0.

**5. How do you write the address 0x4017c0 in the input?**
`c0 17 40 00 00 00 00 00`. The lowest byte first, 8 bytes in all.

**6. Why is the byte 0a not allowed in the input? Is 00 allowed?**
0a is the line break, and `Gets` stops there. 00 is allowed, because `Gets` does not look for it. For `strcpy` it is the other way round: it stops at 00.

**7. Which two conditions does code injection on the stack need?**
The stack must be executable, and you must know (or guess) the address of the code.

**8. The attack worked on `ctarget`. Why does it not work on `rtarget`?**
The address of the buffer changes in each run. And even with the right address, the CPU would refuse to run code there. The program gets a segmentation fault.

**9. What is a gadget?**
A few bytes in the program's own executable code that form useful instructions and end with `ret` (the byte `c3`).

**10. Why does a non-executable stack not stop ROP?**
The stack holds only addresses and data. The instructions that run lie in the program's code, which must be executable.

**11. What holds the gadgets together?**
Each one ends with `ret`, which takes the next address from the stack.

**12. What does `pop %rdi; ret` do in a chain?**
It puts the next 8 bytes from the stack in `%rdi`, the first argument, and goes on to the next address after that.

**13. The bytes are `b8 58 c3 00 00`. What happens if you jump to the second byte?**
58 is `pop %rax`, and c3 is `ret`. From the first byte it is one `mov` instruction.

**14. Why should you not leave a string in the old buffer, if a later function needs it?**
After `getbuf` has returned, its frame is free. The next calls and pushes use the same memory and write over the string.

**15. The stack is random. How can a ROP attack still find its string on the stack?**
Relative to `%rsp`. The start is random, but the distance between two things on the stack is the same in each run.

**16. How does a canary work, and where is it?**
When the function starts, a secret value is stored between the buffer and the saved registers and return address. Before `ret` it is compared. If it has changed, the program stops. An overflow cannot reach the return address without going over it.

**17. Would a canary have stopped both programs' attacks?**
Yes, as long as the attacker does not know the value. Both attacks overwrite everything from the buffer up to the return address.

**18. Does ASLR help if the attacker can read one address from the running program?**
Much less. Distances inside one area stay the same, so one leaked address gives the others in that area.

**19. Is `scanf("%12s", buf)` safe for `char buf[12]`?**
No. It stores up to 12 characters **and** a zero byte: 13 bytes. It must be `%11s`. (The book uses `%12s` here in section 7.10.6. That is one too many.)

**20. Which of these can an overflow lead to: a crash, changed data, other code being run?**
All three. It depends on what is overwritten, and with what.

## Easy to mix up

- **Code injection and ROP.** Injection brings *new* instructions. ROP brings only *addresses* and data, and uses old instructions.
- **Non-executable and random.** The first says "you may not run code here". The second says "you do not know where it is".
- **Address and value.** The return address must be the *address* of the code, not the code itself.
- **`pop` and `ret`.** Both take 8 bytes from the stack. `pop` puts them in a register, `ret` in `%rip`.
- **Where the canary is.** Slide 100 of lecture 8 draws it between the saved `%rbp` and the return address. GCC normally puts it *below* the saved `%rbp`, so that this is protected too. In an exam question, follow the drawing.
- **Hexadecimal and decimal.** 0x28 is 40, not 28.
- **Characters and bytes.** n characters write n + 1 bytes.
