# From bits to assembly, explained from scratch

This text starts with a single 0 or 1. It ends with you reading a small assembly program by hand, on paper.

**Contents**

1. [Bits, bytes and hexadecimal](#1-bits-bytes-and-hexadecimal)
2. [Working on bits](#2-working-on-bits)
3. [Negative numbers: two's complement](#3-negative-numbers-twos-complement)
4. [Fractions: floating point](#4-fractions-floating-point)
5. [Byte order: little-endian](#5-byte-order-little-endian)
6. [Assembly: registers and instructions](#6-assembly-registers-and-instructions)
7. [Memory operands](#7-memory-operands)
8. [Decisions: flags, compare and jump](#8-decisions-flags-compare-and-jump)
9. [Tracing assembly by hand](#9-tracing-assembly-by-hand)
10. [Bit tricks](#10-bit-tricks)
11. [What an operating system is](#11-what-an-operating-system-is)
12. [All the rules on one page](#all-the-rules-on-one-page)

---

## 1. Bits, bytes and hexadecimal

### Bits and place value

A **bit** is one binary digit: 0 or 1. Computers use bits because a circuit can easily tell two states apart, such as low and high voltage.

How do we write 13 with only 0s and 1s? In decimal, each place is worth 10 times the place to its right. In binary, each place is worth **2** times the place to its right:

```text
weight      128  64  32  16   8   4   2   1
bit           0   0   0   0   1   1   0   1
bit number    7   6   5   4   3   2   1   0
```

So `1101` = 8 + 4 + 1 = 13.

**Rule.** To read a binary number, add the weights of the places that hold a 1. Bits are numbered from the right, starting at 0. Bit number i has weight 2^i, which means "2 to the power i".

The leftmost bit is the **most significant** bit. The rightmost is the **least significant** bit.

### Decimal to binary

Divide by 2 until you reach 0, and write down each remainder:

```text
13 / 2 = 6  remainder 1
 6 / 2 = 3  remainder 0
 3 / 2 = 1  remainder 1
 1 / 2 = 0  remainder 1
```

Read the remainders **from bottom to top**: `1101`. It works because the first remainder tells you whether the number is odd, and that is what the last bit says.

### How many values fit?

Each extra bit doubles the number of patterns. Three bits give 8: 000, 001, 010, 011, 100, 101, 110, 111. Read as numbers, they are 0 to 7.

**Rule.** k bits give 2^k patterns. Read as plain numbers, they cover **0 to 2^k - 1**. The top is one less than 2^k because 0 uses one pattern.

Numbers read this way are called **unsigned**: there is no minus sign. So 4 bits cover 0 to 15, 8 bits cover 0 to 255, and 32 bits cover 0 to about 4 billion.

### Bytes and memory

- A **byte** is 8 bits.
- **Memory** is a long row of bytes. Each byte has its own number, called its **address**, like house numbers in a street. Memory is *byte-addressable*: every byte has an address, but a single bit does not.
- A **word** is the amount a processor normally handles at once: today 64 bits, or 8 bytes. (In x86 instruction names, "word" means 2 bytes. See part 6.)

### Hexadecimal

Long rows of bits are hard to read. **Hexadecimal** ("hex", base 16) is a short way to write them. It has 16 digits: 0 to 9, then A to F for 10 to 15. Four bits also have 16 patterns. So **one hex digit is exactly 4 bits**:

```text
0 0000    4 0100    8 1000         C (12) 1100
1 0001    5 0101    9 1001         D (13) 1101
2 0010    6 0110    A (10) 1010    E (14) 1110
3 0011    7 0111    B (11) 1011    F (15) 1111
```

We write `0x` in front of hex numbers. `0x10` is sixteen, not ten.

- **Binary to hex.** Make groups of 4 *from the right*, and fill the left group with zeros. `101101` → `0010 1101` → `0x2D`. For hex to binary, go the other way.
- **Hex to decimal.** The places are worth 1, 16, 256, and so on. `0x2D` = 2 × 16 + 13 = 45.
- **Decimal to hex.** Divide by 16 instead of 2. 45 / 16 = 2 remainder 13 (D), then 2 / 16 = 0 remainder 2. So `0x2D`.

Two hex digits are exactly one byte. That is why memory contents and addresses are written in hex.

**Adding in hex.** You carry at 16, not at 10. `0x1008 + 8`: the last digit is 8 + 8 = 16, so write 0 and carry 1. The answer is `0x1010`.

**Subtracting in hex.** The number just before `0x1000` is `0xFFF`, as 999 comes just before 1000. So `0x1000 - 4` = `0xFFF - 3` = `0xFFC`.

### Bits have no meaning of their own

The byte `01000001` could be the number 65, the letter `A`, or how much red there is in one dot of a picture. Nothing in the byte tells you. The program that uses it decides.

An agreed way of reading bits is called an **encoding**:

- **Text:** each character has a number. In the code called **ASCII**, `A` is 65 and `B` is 66. The *character* `5` is 53, not 5.
- **Images:** a grid of dots called pixels. Each pixel is often three numbers: red, green and blue.
- **Sound:** the height of the sound wave, measured many thousands of times per second.

### Check yourself

1. What is `10110` in decimal?
2. Write 25 in binary and in hex.
3. Write `0xB4` in binary and in decimal.
4. What is `0xF00C + 4`?

**Answers**

1. 16 + 4 + 2 = 22.
2. `11001`. Grouped it is `0001 1001`, so `0x19`.
3. `1011 0100`, and 11 × 16 + 4 = 180.
4. C + 4 = 12 + 4 = 16. Write 0, carry 1: `0xF010`.

---

## 2. Working on bits

### Bitwise operators

A **bitwise operator** treats each column of bits on its own. Take a = `1100` and b = `1010`. Their columns show all four combinations:

| Operator | Name | A result bit is 1 when... | Example |
|---|---|---|---|
| `a & b` | AND | both bits are 1 | `1100 & 1010` = `1000` |
| `a \| b` | OR | at least one bit is 1 | `1100 \| 1010` = `1110` |
| `a ^ b` | XOR | the bits are different | `1100 ^ 1010` = `0110` |
| `~a` | NOT | the bit was 0 (every bit flips) | `~1100` = `0011` |

You often choose b yourself, to pick out certain bits. Such a pattern is called a **mask**:

- AND **keeps** the bits where the mask is 1 and clears the rest.
- OR **switches on** the bits where the mask is 1.
- XOR **flips** the bits where the mask is 1.

(In code, `^` is always XOR. In a sentence, 2^k means a power.)

### Logical operators

A **logical operator** (`&&`, `||`, `!`) looks at each whole value as one yes/no answer. Zero is **false**. Anything else is **true**. The result is always 0 or 1.

Compare the two kinds, with 4 = `0100` and 2 = `0010`:

- `4 & 2` = 0, because no column has two 1s. But `4 && 2` = 1, because both are non-zero.
- `4 | 2` = `0110` = 6. But `4 || 2` = 1.
- `~4` in 4 bits = `1011`. But `!4` = 0.

### Shifts

A **shift** slides all bits sideways. Bits pushed off the end are lost.

**Left shift, `x << k`:** slide k places left. Zeros come in on the right.

- `00000101 << 2` = `00010100`. That is 5 → 20.
- **Rule.** This multiplies by 2^k, as long as no important bits fall off. (In decimal, writing a 0 at the end multiplies by 10. Same idea.)

**Right shift, `x >> k`:** slide k places right.

- `00010111 >> 1` = `00001011`. That is 23 → 11: the half is dropped.
- **Rule.** For unsigned numbers, this divides by 2^k and drops the fraction.

But what comes in on the *left*? There are two kinds of right shift:

- **Logical:** zeros come in. Used for unsigned numbers.
- **Arithmetic:** copies of the old leftmost bit come in. Used for numbers that can be negative. Part 3 shows why.

For `10010000`, shifted by 2:

- Logical: `00100100`.
- Arithmetic: `11100100`, because the leftmost bit was 1.

In C, `>>` on an unsigned number is logical. On a signed number it is normally arithmetic.

### Adding

Add column by column from the right, as in school. But you carry at 2 instead of at 10:

- 0 + 1 = 1
- 1 + 1 = 2, which is `10`: write 0, **carry** 1
- 1 + 1 + 1 = 3, which is `11`: write 1, carry 1

Example, 6 + 7:

```text
carry   1 1
        0 1 1 0      6
      + 0 1 1 1      7
      ---------
        1 1 0 1     13
```

### Wrap-around

What if the answer needs more bits than we have? Try 11 + 7 = 18 in 4 bits:

```text
carry 1 1 1 1
        1 0 1 1     11
      + 0 1 1 1      7
      ---------
      1 0 0 1 0     18, but there is room for only 4 bits
        0 0 1 0      2
```

The fifth bit has nowhere to go. It is dropped, and 2 remains. We say the number **wraps around**. An old car's distance counter does the same: after 9999 comes 0000.

**Rule.** With k bits, you keep only the remainder after dividing by 2^k. Here 18 - 16 = 2. This is called arithmetic **modulo** 2^k.

### Multiplying and dividing, briefly

**Multiplying.** For every 1 in the second number, write a copy of the first number, shifted to that place. Then add the copies. For 6 × 3:

```text
        0110      6
      × 0011      3
      ------
        0110      copy for bit 0
     + 01100      copy for bit 1, shifted one place
      ------
       10010     18
```

In 4 bits only `0010` = 2 is kept, because 18 - 16 = 2. A product of two k-bit numbers can need up to 2k bits.

**Dividing.** Long division works as in school. For whole numbers you get a **quotient** and a **remainder**, and the fraction is dropped. 13 / 3 is `1101` / `11`: the quotient is `0100` = 4 and the remainder is 1. Check: 4 × 3 + 1 = 13.

### Check yourself

1. Compute `1011 & 0110`, `1011 | 0110` and `1011 ^ 0110`.
2. What are `8 & 7` and `8 && 7`?
3. Shift the 8-bit value `11110000` right by 3, logically and arithmetically.
4. Compute 13 + 6 in 4 bits.

**Answers**

1. `0010`, `1111`, `1101`.
2. `1000 & 0111` = 0. But `8 && 7` = 1, because both are non-zero.
3. Logical `00011110`, arithmetic `11111110`.
4. 19 - 16 = 3, which is `0011`.

---

## 3. Negative numbers: two's complement

### The idea

We need negative numbers, but there is no minus sign among the 0s and 1s.

Wrap-around gives us a way. Start at `0000` in 4 bits and go **one step back**. Like a car counter turning backwards from 0000, we land on the highest pattern: `1111`. So let us simply *say* that `1111` means -1. One more step back: `1110` means -2.

Check with normal addition: `1111` + `0001` = `1 0000`. Drop the fifth bit and you get `0000`. And indeed -1 + 1 = 0.

This encoding is called **two's complement**. Numbers read this way are called **signed**:

```text
bits  unsigned  signed      bits  unsigned  signed
0000      0        0        1000      8       -8
0001      1        1        1001      9       -7
0010      2        2        1010     10       -6
0011      3        3        1011     11       -5
0100      4        4        1100     12       -4
0101      5        5        1101     13       -3
0110      6        6        1110     14       -2
0111      7        7        1111     15       -1
```

On the left, both readings are the same. On the right, signed is always unsigned minus 16.

### Finding the value

Look at `1000` = -8. The leftmost bit counts as -8 instead of +8. All other weights stay positive.

**Rule.** With k bits, the leftmost bit weighs **-2^(k-1)**. It is called the **sign bit**: if it is 1, the number is negative.

- 4 bits, weights -8, 4, 2, 1: `1011` = -8 + 2 + 1 = -5.
- 8 bits, leftmost weight -128: `10010000` = -128 + 16 = -112.

**Shortcut for hex.** If the sign bit is 1 (the first hex digit is 8 or more), read the number as unsigned and subtract 2^k. In 8 bits, `0xF3` = 243, and 243 - 256 = -13.

### Range

**Rule.** k bits, signed: **-2^(k-1) to 2^(k-1) - 1**.

- 4 bits: -8 to 7.
- 8 bits: -128 to 127.
- 32 bits: about -2 billion (`0x80000000`) to 2 billion (`0x7FFFFFFF`).

There is one more negative number than positive ones, because 0 uses a pattern that starts with 0.

Remember three patterns, for every width. All ones is **-1**. A 1 followed by zeros is the **smallest** number. A 0 followed by ones is the **largest**.

### Negating

Take 5 = `0101` and flip every bit: `1010`. Add the two: `0101` + `1010` = `1111`. You always get all ones, because each column has exactly one 1. And all ones is -1. So x + ~x = -1, which gives:

**Rule.** **-x = ~x + 1**. Flip all bits, then add 1.

- -5 in 4 bits: `0101` → flip `1010` → add 1 → `1011`.
- Back again: `1011` → flip `0100` → add 1 → `0101` = 5.
- -13 in 8 bits: `00001101` → flip `11110010` → add 1 → `11110011` = `0xF3`.

Write the number at full width *before* you flip.

One exception: the smallest number gives itself. `1000` → `0111` → `1000`. The correct answer, +8, does not fit in 4 signed bits.

### Subtracting

a - b is the same as a + (-b). So the processor can use its adder for both jobs.

**Rule.** **a - b = a + ~b + 1**. If you forget the + 1, the answer is one too small.

- 6 - 2 in 4 bits: ~`0010` = `1101`. Then `0110` + `1101` + 1 = `1 0100`. Drop the fifth bit: `0100` = 4.
- 2 - 6 in 4 bits: ~`0110` = `1001`. Then `0010` + `1001` + 1 = `1100`. Signed, that is -4. Unsigned, it is 12: the answer -4 wrapped around (-4 + 16).

**One adder for both.** Adding, subtracting and multiplying (when you keep k bits) give the *same bits* for signed and unsigned. For example, `1110` + `0001` = `1111` is 14 + 1 = 15, and also -2 + 1 = -1. But comparing, widening, shifting right and dividing need two versions. Is `1111` larger than `0001`? As unsigned yes (15 > 1), as signed no (-1 < 1).

### Making a number wider

You have 4 bits and want 8. What goes into the four new places on the left?

- Unsigned 13 is `1101`. Fill with zeros: `00001101` = 13. This is **zero extension**.
- Signed -3 is also `1101`. Zeros would turn it into 13. Copy the sign bit instead: `11111101` = 253 - 256 = -3. This is **sign extension**.

**Rule.** Unsigned: fill with 0s. Signed: fill with copies of the sign bit. Both keep the value.

In hex, a negative number gets `F`s in front: the byte `0xF3` becomes `0xFFFFFFF3` in 32 bits. Both are -13.

### Making a number narrower

**Truncation** means keeping only the low bits.

- 300 is `1 00101100`. Cut to 8 bits: `00101100` = 44. That is 300 - 256.
- 200 is `11001000`. It fits in 8 bits as unsigned. Read as *signed*, the same 8 bits are 200 - 256 = -56.

**Rule.** Keeping k bits gives the value modulo 2^k. The value survives only if it fits in the smaller size.

### Overflow

**Overflow** means that the true answer does not fit. The ranges for signed and unsigned are different. So one addition can overflow in one reading and be correct in the other:

| 4-bit addition | Result | As unsigned | As signed |
|---|---|---|---|
| `0111` + `0001` | `1000` | 7 + 1 = 8, correct | 7 + 1 = -8, **overflow** |
| `1111` + `0001` | `0000`, carry out | 15 + 1 = 0, **overflow** | -1 + 1 = 0, correct |
| `1000` + `1111` | `0111`, carry out | 8 + 15 = 7, **overflow** | -8 + -1 = 7, **overflow** |

**Rules for a + b.**

- **Unsigned overflow:** there is a carry out of the leftmost column.
- **Signed overflow:** both inputs have the same sign, and the result has the other sign. A positive plus a negative always fits.

**Rules for a - b.**

- **Unsigned overflow:** b is larger than a, so the true answer is below 0. (Done as a + ~b + 1, this is when there is *no* carry out.)
- **Signed overflow:** a and b have different signs, and the result does not have the sign of a.

In C, unsigned wrap-around is guaranteed. Signed overflow is "undefined": a correct program avoids it.

### Right shift of negative numbers

The arithmetic right shift copies the sign bit, so a negative number stays negative. `11111000` (-8) shifted right by 1 is `11111100` (-4).

**A trap.** `11111001` (-7) shifted right by 1 is also `11111100` = -4. The exact answer is -3.5. The shift rounds **down**, to -4. Division in C rounds **towards zero**, to -3.

To get C's answer with a shift, first add 2^k - 1 if x is negative. Here k = 1, so add 1: (-7 + 1) >> 1 = -6 >> 1 = -3. Compilers do this.

### Check yourself

1. What is `11101100` as a signed 8-bit number? As unsigned?
2. Write -20 in 8 bits, in binary and in hex.
3. Compute 3 - 5 in 4 bits with a + ~b + 1.
4. Extend the byte `0x9C` to 16 bits, once as signed and once as unsigned.
5. In 4 bits, does `0101` + `0100` overflow as unsigned? As signed?

**Answers**

1. Signed: -128 + 64 + 32 + 8 + 4 = -20. Unsigned: 236.
2. 20 = `00010100`, flipped `11101011`, plus 1 = `11101100` = `0xEC`.
3. `0011` + `1010` + 1 = `1110` = -2.
4. The first digit is 9, so the sign bit is 1. Signed: `0xFF9C` (-100). Unsigned: `0x009C` (156).
5. The result is `1001`. Unsigned: 5 + 4 = 9, correct. Signed: two positive numbers gave -7, so it overflows.

---

## 4. Fractions: floating point

How do we store 1.25, or a very large number, in 32 bits? Scientists write 1200 as 1.2 × 10^3: the important digits, and an exponent that says where the point goes. **Floating point** does the same in base 2.

In binary, the places to the right of the point weigh 1/2, 1/4, 1/8 and so on. So 1.01 in binary is 1 + 1/4 = 1.25.

A 32-bit `float` has three parts, from left to right:

| Part | Bits | Meaning |
|---|---|---|
| **sign** | 1 | 0 = positive, 1 = negative |
| **exponent** | 8 | the power of 2, stored with 127 added |
| **fraction** | 23 | the bits after "1." |

- The 127 is called the **bias**. It lets us store negative exponents without a sign. A stored 129 means exponent 2.
- The "1." in front is not stored. In base 2, the first non-zero digit is always 1, so storing it would waste a bit.

**Rule.** value = ± 1.fraction × 2^(exponent field - 127)

**Example: decode `0xC0A00000`.**

1. Write it in binary: `1100 0000 1010 0000 0000 ...`
2. Cut it into 1, 8 and 23 bits: `1` | `10000001` | `0100000...`
3. Sign 1: negative.
4. Exponent field `10000001` = 129, and 129 - 127 = 2.
5. Put "1." in front of the fraction: 1.01 in binary = 1.25.
6. Value: -1.25 × 2^2 = **-5**.

**Special cases.** Two exponent fields are reserved:

- All 0: **denormalized**, ± 0.fraction × 2^(-126). Used for 0 and for tiny numbers. Zero needs this, because "1.something" can never be 0.
- All 1, and the fraction is zero: plus or minus **infinity**, for example 1.0 / 0.0.
- All 1, and the fraction is not zero: **NaN**, "not a number", for example 0.0 / 0.0.

### Check yourself

1. Decode `0x3FC00000`.
2. What does `0x7F800000` mean?

**Answers**

1. `0` | `01111111` | `1000...`. Exponent 127 - 127 = 0, and 1.1 in binary is 1.5. The value is 1.5.
2. Sign 0, exponent all 1, fraction 0: plus infinity.

---

## 5. Byte order: little-endian

Each address holds one byte. A 32-bit number has four bytes, so it needs four addresses. Which byte goes first?

**Rule.** x86 processors, which this text uses, are **little-endian**: the *least* significant byte goes at the *lowest* address. The little end comes first.

**Storing.** Store `0x11223344` at address `0x1000`. The least significant byte is `44`, so it goes first:

| Address | 0x1000 | 0x1001 | 0x1002 | 0x1003 |
|---|---|---|---|---|
| Byte | 44 | 33 | 22 | 11 |

**Loading.** Memory looks like this:

| Address | 0x200 | 0x201 | 0x202 | 0x203 | 0x204 | 0x205 | 0x206 | 0x207 |
|---|---|---|---|---|---|---|---|---|
| Byte | 11 | 22 | 33 | 44 | 55 | 66 | 77 | 88 |

What do we get if we load 4 bytes from address `0x202`?

1. Start at the address and take 4 bytes going **up**: 33 44 55 66.
2. Write them in **reverse** order: 66 55 44 33.
3. The number is `0x66554433`.

**Watch out.**

- Reverse whole **bytes**, not hex digits. `44` stays `44`, and `0D` never becomes `D0`.
- Only memory has a byte order. A number in the processor is just a number.
- Text is not reversed, because each ASCII character is its own byte. "Hi" is stored as `48 69`.

### Check yourself

1. How is the 32-bit number 1 stored in memory?
2. In the second table above, load 2 bytes from `0x206`.

**Answers**

1. 1 is `0x00000001`, so the bytes are `01 00 00 00`.
2. 77 88, reversed: `0x8877`.

---

## 6. Assembly: registers and instructions

### What assembly is

You write `c = a + b;`. The processor does not understand C. It only understands **machine code**: instructions stored as bytes. For example, the bytes `01 d8` mean "add these two registers".

**Assembly** is machine code written with words. Those two bytes are written `add %ebx, %eax`. One line of assembly is one machine instruction. An **assembler** turns the text into bytes. A **compiler** turns C into assembly.

The list of instructions a processor understands, and what each one does, is its **instruction set architecture** (ISA). We use **x86-64**, the 64-bit one in most PCs and servers.

### Registers

Memory is big, but slow. For the values it is working on right now, the processor has a few very fast storage places inside itself: the **registers**.

There are 16 for general use. Each holds 64 bits, or 8 bytes:

`%rax` `%rbx` `%rcx` `%rdx` `%rsi` `%rdi` `%rbp` `%rsp` and `%r8` to `%r15`

Some have a special job:

| Register | Job |
|---|---|
| `%rax` | the value a function returns |
| `%rdi`, `%rsi`, `%rdx`, `%rcx`, `%r8`, `%r9` | the first six inputs (arguments) of a function, in this order, on Linux |
| `%rsp` | the **stack pointer**: address of the top of the stack (see push and pop) |

Two more are not among the 16. `%rip`, the **instruction pointer**, holds the address of the next instruction. `RFLAGS` holds notes about the last result (part 8).

### Parts of a register

Not all values are 64 bits. So the low part of each register has its own names:

```text
|<----------------------- %rax (8 bytes) ---------------------->|
                                |<------- %eax (4 bytes) ------>|
                                                |<-- %ax (2) -->|
                                                |  %ah  |  %al  |
```

These are **not** separate registers. They are the same storage. If you change `%eax`, then `%rax` changes too.

Say `%rax` = `0x1122334455667788`. Count hex digits from the right (2 digits are 1 byte):

- `%eax` = `0x55667788`
- `%ax` = `0x7788`
- `%al` = `0x88`, and `%ah`, the byte next to it, = `0x77`

```text
8 bytes       4 bytes         2 bytes         1 byte
%rax          %eax            %ax             %al        same pattern: b, c, d
%rsi          %esi            %si             %sil       same pattern: %rdi, %rbp, %rsp
%r8           %r8d            %r8w            %r8b       same pattern: %r9 to %r15
```

Only a, b, c and d have an "h" part (`%ah`, `%bh`, `%ch`, `%dh`).

### Anatomy of an instruction

```asm
addl $5, %eax       # %eax = %eax + 5
```

- `add` is the **opcode**: what to do.
- `l` is the **size suffix**: how many bytes to work on, here 4.
- `$5` and `%eax` are the **operands**: what to do it with.
- `#` starts a comment.

An operand is one of three things:

- **Immediate**, `$5`: the number 5 itself.
- **Register**, `%rcx`: the value in the register.
- **Memory**, `(%rcx)`: the value in memory *at the address* in `%rcx` (part 7).

Normally, **at most one** operand can be memory. To copy from memory to memory you need two instructions, with a register in between.

**Rule.** The **last operand is the destination**: it receives the result. For arithmetic, `op A, B` means **B = B op A**.

So read `sub %rax, %rbx` as "subtract `%rax` *from* `%rbx`". With `%rax` = 3 and `%rbx` = 10, `%rbx` becomes 10 - 3 = 7. `%rax` is still 3.

This way of writing is called **AT&T syntax**. You will also meet **Intel syntax**, where the destination comes *first*:

| AT&T (used here) | Intel |
|---|---|
| `subq %rbx, %rax` | `sub rax, rbx` |
| `movl 8(%rbx,%rcx,4), %eax` | `mov eax, DWORD PTR [rbx+rcx*4+8]` |

If you see `%` signs, it is AT&T, and the destination is last.

### Size suffixes

| Suffix | Bytes | C type (64-bit Linux) |
|---|---|---|
| `b` (byte) | 1 | `char` |
| `w` (word) | 2 | `short` |
| `l` (long) | 4 | `int`, **not** C's `long` |
| `q` (quad word) | 8 | `long`, and every pointer (address) |

You can leave the suffix out when a register shows the size: `mov $5, %eax` must be 4 bytes. But `mov $5, (%rdi)` does not say how many bytes to write. There you need `movl`, or another suffix.

### mov copies

`mov A, B` **copies** A into B. In spite of the name, A keeps its value. If `%eax` is 7, then after `mov %eax, %edx` both are 7.

### Writing to part of a register

Say `%rax` = `0x1111111122222222`. Each line starts again from this value:

```asm
movb $5, %al        # %rax = 0x1111111122222205   the rest is kept
movw $5, %ax        # %rax = 0x1111111122220005   the rest is kept
movl $5, %eax       # %rax = 0x0000000000000005   the top half becomes 0
```

**Rule.** Writing a **32-bit** part sets the upper 32 bits of the register to zero. Writing an 8-bit or 16-bit part leaves the rest alone. This holds for all instructions, not only `mov`.

### Moves that extend

To copy a byte into a 32-bit register, you must choose how to fill the new bits (part 3):

- `movz` = **z**ero extend, for unsigned values
- `movs` = **s**ign extend, for signed values

Then come two size letters: **from, to**. Say `%al` = `0x80`:

```asm
movzbl %al, %ecx    # byte to long, zeros:  %ecx = 0x00000080 = 128
movsbl %al, %edx    # byte to long, sign:   %edx = 0xFFFFFF80 = -128
```

A common one is `movslq %esi, %rsi`. It turns a signed `int` into a 64-bit value. There is no `movzlq`, because a plain `movl` already clears the top half.

### Arithmetic instructions

| Instruction | Effect |
|---|---|
| `add A, B` | B = B + A |
| `sub A, B` | B = B - A |
| `imul A, B` | B = B × A |
| `inc B` / `dec B` | B = B + 1 / B = B - 1 |
| `neg B` | B = -B |
| `and A, B` / `or A, B` / `xor A, B` | bitwise: B = B & A, and so on |
| `not B` | B = ~B |
| `shl $k, B` (also called `sal`) | B = B << k |
| `shr $k, B` | logical right shift (zeros come in) |
| `sar $k, B` | arithmetic right shift (sign bit comes in) |

A small example:

```asm
mov $6, %eax        # %eax = 6
mov $4, %ecx        # %ecx = 4
sub %ecx, %eax      # %eax = 6 - 4 = 2
shl $3, %eax        # %eax = 2 × 2^3 = 16
neg %eax            # %eax = -16 = 0xFFFFFFF0
```

**Division is special.** `idivl A` divides by A. The number to divide has its low half in `%eax` and its top half in `%edx`. So `cltd` comes first: it sign-extends `%eax` into `%edx`. The quotient goes to `%eax` and the remainder to `%edx`. For 17 / 5:

```asm
mov   $17, %eax
mov   $5, %ecx
cltd                # %edx = 0, because 17 is positive
idivl %ecx          # %eax = 3 (quotient), %edx = 2 (remainder)
```

The 64-bit version is `cqto` and `idivq`, with `%rax` and `%rdx`. For unsigned numbers there is `div`, with `%edx` set to 0 first.

### push and pop

The **stack** is an area of memory for putting values aside and taking them back later. It works like a stack of plates: the last one you put on is the first one you take off. `%rsp` holds the address of the top item.

On x86 the stack grows **downwards**, to lower addresses.

**Rule.**

- `push A`: first `%rsp = %rsp - 8`, then store A at the address in `%rsp`.
- `pop B`: first load B from the address in `%rsp`, then `%rsp = %rsp + 8`.

Example. Start with `%rsp` = `0x1000`, `%rax` = 5, `%rbx` = 9:

```asm
push %rax           # %rsp = 0xFF8, and 5 is stored there
push %rbx           # %rsp = 0xFF0, and 9 is stored there
pop  %rcx           # %rcx = 9 (the last one pushed), %rsp = 0xFF8
pop  %rdx           # %rdx = 5,                       %rsp = 0x1000
```

**Example with byte order.** `%rdi` = `0x1122334455667788`. What is in `%eax` after these two lines?

```asm
push %rdi
mov  (%rsp), %eax
```

1. `push` stores 8 bytes, little-endian. From `%rsp` upwards: 88 77 66 55 44 33 22 11.
2. `%eax` has 4 bytes, so take the first four: 88 77 66 55.
3. Reverse them: `%eax` = `0x55667788`. This is the *low* half of the number.

### Check yourself

1. `%rax` = `0xAABBCCDDEEFF0011`. What are `%eax`, `%ax`, `%al` and `%ah`?
2. `%eax` = 10 and `%ecx` = 4. What does `sub %eax, %ecx` do?
3. `%rax` = `0xAAAAAAAABBBBBBBB`. What is `%rax` after `mov $0, %al`? And, from the same start, after `mov $0, %eax`?
4. `%rsp` = `0x7F0`. What is it after two pushes and one pop?

**Answers**

1. `0xEEFF0011`, `0x0011`, `0x11`, `0x00`.
2. `%ecx` = 4 - 10 = -6. `%eax` stays 10.
3. `0xAAAAAAAABBBBBB00`. Then 0, because a 32-bit write clears the top half.
4. `0x7F0` - 16 + 8 = `0x7E8`.

---

## 7. Memory operands

### Brackets mean "go there"

A register may hold an *address*. Round brackets mean: not this number, but what is stored there. Say `%rdi` = `0x1000`, and the 32-bit number 55 is stored at `0x1000`:

```asm
mov %rdi, %rax      # %rax = 0x1000   (the address itself)
mov (%rdi), %ecx    # %ecx = 55       (what is stored there)
mov %ecx, (%rdi)    # the other way: write %ecx to memory at 0x1000
```

The other operand decides how many bytes are read. `%ecx` has 4 bytes, so 4 bytes are read, in little-endian order.

### The full form

Think of an array `a` of `int`s that starts at `0x1000`. Each `int` takes 4 bytes:

```text
element    a[0]     a[1]     a[2]     a[3]
address    0x1000   0x1004   0x1008   0x100C
```

To find a[i] you compute *start + i × 4*. This is so common that one operand can do it. With the start in `%rdi` and i in `%rcx`, `(%rdi,%rcx,4)` is a[i].

**Rule.** `D(B,I,S)` means the memory at address **B + I × S + D**.

- **B**, base: a register, often the start of something.
- **I**, index: a register, often the element number.
- **S**, scale: 1, 2, 4 or 8, the size of one element. If missing, it is 1.
- **D**, displacement: a fixed number, which may be negative.

A missing B, I or D counts as 0.

With `%rdi` = `0x1000` and `%rcx` = 3:

| Operand | Calculation | Address |
|---|---|---|
| `8(%rdi)` | 0x1000 + 8 | `0x1008` |
| `-4(%rdi)` | 0x1000 - 4 | `0xFFC` |
| `(%rdi,%rcx)` | 0x1000 + 3 | `0x1003` |
| `(%rdi,%rcx,4)` | 0x1000 + 12 | `0x100C` |
| `8(%rdi,%rcx,4)` | 0x1000 + 12 + 8 = 0x1000 + 20 | `0x1014` |

**Watch out.** Do not add decimal to hex without converting: 0x1000 + 12 is `0x100C`, not `0x1012`. And only the index is multiplied by the scale, not the base.

### With and without `$`

```asm
mov $0x172, %rdi    # %rdi = the number 0x172
mov 0x172, %rdi     # %rdi = the 8 bytes in memory at address 0x172
```

**Rule.** `$` means "this number itself". An operand that is a number without `$` is an **address**.

The second line would normally crash, because a program may not use that address. This is called a **segmentation fault**.

D and S inside a memory operand never have a `$`: write `8(%rdi)`.

### lea: compute the address, but do not go there

`lea` ("load effective address") does the calculation in the brackets and then **stops**. It stores the address and never touches memory. `mov` goes to the house; `lea` only writes down the house number.

Say `%rdi` = `0x1000`, `%rcx` = 2, and the array holds 10, 20, 30:

```asm
mov (%rdi,%rcx,4), %eax     # goes to 0x1008 and reads: %eax = 30
lea (%rdi,%rcx,4), %rdx     # only calculates:          %rdx = 0x1008
```

Compilers also use `lea` as a small calculator, for sums that have nothing to do with addresses. With x = 2 in `%rdi`:

```asm
lea (%rdi,%rdi,2), %rax     # x + 2x = 3x           %rax = 6
lea 7(%rdi,%rdi,4), %rax    # x + 4x + 7 = 5x + 7   %rax = 17
```

### Addresses relative to %rip

`172(%rip)` means "172 bytes after the start of the next instruction". Compilers use this form to reach global variables. With a name, `counter(%rip)` is simply the variable `counter`.

### Check yourself

`%rax` = `0x200` and `%rdx` = 2. Memory is the table from part 5: `0x200` holds 11, `0x201` holds 22, and so on up to `0x207`, which holds 88.

1. Which address is `-2(%rax,%rdx,2)`?
2. What does `mov (%rax,%rdx,2), %ecx` put in `%ecx`?
3. What does `lea (%rax,%rdx,2), %rcx` put in `%rcx`?
4. What does `movzbl 1(%rax), %ecx` put in `%ecx`?

**Answers**

1. 0x200 + 4 - 2 = `0x202`.
2. The address is `0x204`. The bytes 55 66 77 88, reversed, give `0x88776655`.
3. `0x204`. Memory is not used.
4. One byte, at `0x201`: `0x00000022`.

---

## 8. Decisions: flags, compare and jump

For an `if` or a loop, the processor needs two things: a way to **ask a question**, and a way to **go somewhere else** depending on the answer. These are two separate instructions. The answer is passed between them in the **flags**.

### Labels and jumps

A **label** is a name for a place in the code, written with a colon. A **jump** makes the processor continue at a label.

```asm
    jmp skip
    mov $1, %eax        # never executed
skip:
    mov $2, %eax
```

`jmp` always jumps. A label is not an instruction: if you come to it from above, you just walk past it.

There is also the **indirect jump** `jmp *%rax`. It jumps to the address in `%rax`.

### Flags

**Flags** are single bits in the register `RFLAGS`. Most arithmetic instructions set them. Each flag says one thing about the result:

| Flag | Name | Is 1 when |
|---|---|---|
| **ZF** | zero | the result is 0 |
| **SF** | sign | the sign bit of the result is 1 (it looks negative) |
| **CF** | carry | *unsigned* overflow: a carry out of an addition, or a **borrow** in a subtraction (it went below 0) |
| **OF** | overflow | *signed* overflow |

Examples with bytes:

| Calculation | Result | ZF | SF | CF | OF | Why |
|---|---|---|---|---|---|---|
| 5 - 5 | `0x00` | 1 | 0 | 0 | 0 | zero |
| 5 - 7 | `0xFE` | 0 | 1 | 1 | 0 | -2 is fine as signed, but unsigned went below 0 |
| 100 + 100 | `0xC8` | 0 | 1 | 0 | 1 | 200 fits as unsigned, but not as signed (max 127) |
| 255 + 1 | `0x00` | 1 | 0 | 1 | 0 | unsigned wraps; as signed it is -1 + 1 = 0 |

**Not every instruction sets flags.** `mov`, `lea`, `not`, `push`, `pop` and jumps leave them alone. So a jump can depend on a comparison several lines higher up. (`inc` and `dec` set ZF, SF and OF, but leave CF alone.)

### cmp and test

- **`cmp A, B`** computes **B - A**, sets the flags, and throws the result away. It is a `sub` that does not store.
- **`test A, B`** computes **A & B**, sets the flags, and throws the result away. It is an `and` that does not store.

Neither one changes A or B. Why subtract? If B - A is 0, the two are equal. If it is negative, B is smaller (as signed numbers, when nothing overflows).

### Conditional jumps

A conditional jump is `j` plus a **condition code**. It jumps if the condition is true. Otherwise the processor goes on to the next line.

**Rule.** After `cmp A, B`, the jump asks about **B compared with A**. Start with the *second* operand.

This is the easiest place to lose marks. Rewrite each pair as a sentence:

- `cmp $5, %eax` / `jg L`: if `%eax` > 5, go to L.
- `cmp %ecx, %edx` / `jge L`: if `%edx` >= `%ecx`, go to L.
- `cmp %edx, %ecx` / `jge L`: if `%ecx` >= `%edx`, go to L.

The full list:

| Jump | Jumps if, after `cmp A, B` | Numbers | Flags |
|---|---|---|---|
| `je` (= `jz`) | B == A | any | ZF = 1 |
| `jne` (= `jnz`) | B != A | any | ZF = 0 |
| `jg` | B > A | signed | ZF = 0 and SF = OF |
| `jge` | B >= A | signed | SF = OF |
| `jl` | B < A | signed | SF ≠ OF |
| `jle` | B <= A | signed | ZF = 1 or SF ≠ OF |
| `ja` | B > A | unsigned | CF = 0 and ZF = 0 |
| `jae` | B >= A | unsigned | CF = 0 |
| `jb` (= `jc`) | B < A | unsigned | CF = 1 |
| `jbe` | B <= A | unsigned | CF = 1 or ZF = 1 |
| `js` / `jns` | the result is negative / not negative | | SF = 1 / SF = 0 |

**g**reater and **l**ess are signed. **a**bove and **b**elow are unsigned.

The difference matters. Let `%eax` = -1, which is `0xFFFFFFFF`:

```asm
    cmp $1, %eax
    jg  big             # signed:   -1 > 1?          no, does not jump
    ja  big             # unsigned: 4294967295 > 1?  yes, jumps
```

On paper you rarely need the flags. Decide whether the jump is signed or unsigned, then compare the two numbers directly.

(Signed "less" looks at SF ≠ OF, not just SF = 1, because the sign is wrong when the subtraction overflows.)

### if in assembly

```c
if (x < 10)
    x = x + 1;
```

With x in `%eax`:

```asm
    cmp $10, %eax
    jge after           # if x >= 10, skip the body
    add $1, %eax
after:
```

The condition is **turned around**. C says when to *do* the body. The jump says when to *skip* it. So "less than" becomes "greater or equal". Turn it back when you go from assembly to C.

### Loops

A loop is a jump **backwards**. This one adds 3 + 2 + 1:

```asm
    mov $3, %ecx
    mov $0, %eax
again:
    add %ecx, %eax
    dec %ecx
    jne again           # jump back while %ecx is not 0
```

`%eax` becomes 3, then 5, then 6. `%ecx` becomes 2, then 1, then 0, and the loop stops.

There is no `cmp` here. `dec` has already set ZF, and `jne` just looks at ZF.

This loop tests at the bottom, so its body always runs **at least once**. The loop in part 9 tests at the top.

### Three idioms

An **idiom** is a standard trick that looks odd until you know it.

- **`xor %eax, %eax`** sets `%eax` to 0 (and so all of `%rax`). Any value XOR itself is 0, because no bits differ. It is shorter than `mov $0, %eax`.
- **`test %eax, %eax`** compares `%eax` with 0. x & x is just x, so the flags describe x itself. Read the jump after it as a comparison with 0: `je` jumps if `%eax` == 0, `js` if it is negative, `jle` if it is <= 0.
- **`nop`** does nothing. It is filler, so that the next code starts at a convenient address. It can look strange, like `nopw 0x0(%rax,%rax,1)`. Ignore it.

### Check yourself

1. `%eax` = 3 and `%ecx` = 8. Does `cmp %eax, %ecx` / `jg L` jump?
2. `%edi` = -5. After `test %edi, %edi`, which of `je`, `js` and `jg` would jump?
3. `%esi` = -1 and `%edi` = 3. After `cmp %edi, %esi`, does `jl` jump? Does `jb`?
4. What happens in the loop above if it starts with `%ecx` = 0?

**Answers**

1. Yes. The question is `%ecx` > `%eax`, and 8 > 3.
2. Only `js`.
3. The question is about `%esi` compared with `%edi`. `jl`, signed: -1 < 3, so it jumps. `jb`, unsigned: 4294967295 is not below 3, so it does not.
4. `dec` makes it -1, which is not 0, so the loop goes on. It needs 2^32 rounds, about 4 billion, to come back to 0. This is why you always test the special input 0.

---

## 9. Tracing assembly by hand

**Tracing** means playing the processor on paper: go through the code line by line and write down every change.

### The method

1. **Translate.** Write the meaning beside each line. Join each `cmp` or `test` with its jump into one sentence.
2. **Find the shape.** A jump backwards is a loop. Which jump leaves the loop?
3. **Make a table.** One column for each register that changes, one row for each round.
4. **Run it** for the given input. Change only the destination of each line.
5. **Test special inputs:** 0, negative numbers, and numbers that are too large.

### The program

`%rdi` holds the address of an array of `int`s that begins 5, -2, 13. `%esi` = 3. What is in `%eax` at the end?

```asm
f:    xor  %eax, %eax           # eax = 0
      xor  %ecx, %ecx           # ecx = 0 (and all of %rcx is 0)
loop: cmp  %esi, %ecx
      jge  done                 # if ecx >= esi, go to done
      mov  (%rdi,%rcx,4), %edx  # edx = a[ecx]
      test %edx, %edx
      jle  next                 # if edx <= 0, go to next
      add  %edx, %eax           # eax = eax + edx
next: inc  %ecx                 # ecx = ecx + 1
      jmp  loop                 # next round
done: ret                       # return; the answer is in %eax
```

**Step 1: translate.** The comments do this. On paper you write them yourself. We call the array `a`.

**Step 2: the shape.** `jmp loop` goes backwards, so this is a loop. `jge done` is the way out. `jle next` only skips the `add`.

**Steps 3 and 4: the table.** `%esi` is 3 all the time.

| Round | ecx at `loop` | ecx >= 3? | edx = a[ecx] | edx <= 0? | eax after `add` | ecx after `inc` |
|---|---|---|---|---|---|---|
| 1 | 0 | no | 5 | no | 0 + 5 = 5 | 1 |
| 2 | 1 | no | -2 | **yes, skip** | 5 | 2 |
| 3 | 2 | no | 13 | no | 5 + 13 = 18 | 3 |
| 4 | 3 | **yes, leave** | | | 18 | |

The answer is 18. If the question asks for hex, write **`0x12`**.

In C, the function is:

```c
int f(int *a, int n) {
    int sum = 0;
    for (int i = 0; i < n; i++)
        if (a[i] > 0)
            sum += a[i];
    return sum;
}
```

It returns the sum of the positive elements.

**Step 5: special inputs.**

- **`%esi` = 0.** 0 >= 0 is true at once. The answer is 0.
- **`%esi` = -1.** `jge` is signed, and 0 >= -1 is true. The answer is 0.
- **`%esi` = 4.** The function reads a[3]. If the array is longer than three elements, it ends normally. But we do not know a[3], so we cannot know the answer.

### One small change, a big difference

Replace `jge done` with `je done`. Now the loop stops only when ecx is **exactly equal** to esi.

- **`%esi` = 3 or 0.** Nothing changes: ecx reaches the value exactly.
- **`%esi` = -1.** ecx goes 0, 1, 2, 3, ... and moves *away* from -1. The loop reads further and further past the end of the array. Counting around to -1 would take about 4 billion rounds. Long before that, the address reaches memory that the program may not use: **segmentation fault**.

So always ask: *is the exit test an equality, and can the counter miss that value?*

### How a program can go wrong

- **An unknown value:** the exit is reached, but unknown memory or registers were used.
- **Segmentation fault:** an address keeps moving until it leaves the program's memory.
- **Stack overflow:** `push` or function calls repeat without end, so `%rsp` keeps going down.
- **It never ends:** the exit is never reached, but nothing crashes.

### Check yourself

`%rdi` points to the `int` array 4, 9, 2, and `%esi` = 3.

```asm
g:    mov  (%rdi), %eax
      mov  $1, %ecx
top:  cmp  %esi, %ecx
      jge  out
      mov  (%rdi,%rcx,4), %edx
      cmp  %eax, %edx
      jle  skip
      mov  %edx, %eax
skip: inc  %ecx
      jmp  top
out:  ret
```

1. What is in `%eax` at the end?
2. What does g compute?
3. What does it return for the same array if `%esi` = 0?
4. What if `inc %ecx` is left out, and `%esi` = 3?

**Answers**

1. Before the loop, eax = 4 and ecx = 1.

   | Round | ecx at `top` | ecx >= 3? | edx | edx <= eax? | eax |
   |---|---|---|---|---|---|
   | 1 | 1 | no | 9 | no, so copy | 9 |
   | 2 | 2 | no | 2 | yes, skip | 9 |
   | 3 | 3 | yes, leave | | | **9** |

2. The largest element of the array.
3. The result is 4. It reads a[0] first. Then 1 >= 0 leaves the loop at once.
4. ecx stays 1, so 1 >= 3 is never true. The loop reads a[1] again and again, which is allowed. It never ends.

---

## 10. Bit tricks

These are short formulas that work directly on bits. The first two groups are the most important.

### Set, clear, toggle and read one bit

A byte can hold eight on/off switches. To change only switch number k, first make a mask with a single 1 in place k: `1 << k`. For k = 3 that is `00001000`. Then pick the operator that does the job. In the examples, x = `10100010`:

| Goal | Formula | Example |
|---|---|---|
| **Set** bit k to 1 | `x \| (1 << k)` | k = 3: `10100010 \| 00001000` = `10101010` |
| **Clear** bit k to 0 | `x & ~(1 << k)` | k = 5: `10100010 & 11011111` = `10000010` |
| **Toggle** (flip) bit k | `x ^ (1 << k)` | k = 1: `10100010 ^ 00000010` = `10100000` |
| **Read** bit k | `(x >> k) & 1` | k = 5: `00000101 & 1` = 1 |

**Watch out.** Clearing needs the `~`. AND keeps what is under a 1, so the mask must be 1 everywhere *except* at place k.

### Bit fields

A **bit field** is a group of neighbouring bits that holds a small number of its own. Let x = `10110110`, and look at the field in bits 2 to 4. The mask has 1s exactly there: `00011100`.

**Read the field:** keep only the field, then slide it to the right end.

```text
x                      10110110
x & mask               00010100
(x & mask) >> 2        00000101   = 5
```

**Write 3 (`011`) into the field:** empty the field, then OR in the new value, shifted into place.

```text
x                      10110110
x & ~mask              10100010   (field emptied)
3 << 2                 00001100
OR of the last two     10101110
```

**Rules.** With s = the number of the field's lowest bit:

- Read: `(x & mask) >> s`
- Write y: `(x & ~mask) | (y << s)`, where y must fit in the field

**Watch out.** If you do not empty the field first, old 1s stay behind: `101 | 011` = `111`, not `011`.

### The others, briefly

**Swap without a third variable.** XOR undoes itself: (x ^ y) ^ y = x. With x = `101` and y = `011`:

```c
x = x ^ y;    /* x = 101 ^ 011 = 110             */
y = x ^ y;    /* y = 110 ^ 011 = 101, the old x  */
x = x ^ y;    /* x = 110 ^ 101 = 011, the old y  */
```

It is usually slower than using a third variable, because each step must wait for the one before. It also fails if both names mean the same place in memory: you get 0.

**Minimum without a jump.** `y ^ ((x ^ y) & -(x < y))` gives the smaller of x and y. In C, `x < y` is 1 or 0. So `-(x < y)` is -1 (all ones) or 0 (all zeros), and works as a mask: keep everything or keep nothing.

- x = 3, y = 5: the mask is all ones. y ^ (x ^ y) = x = 3.
- x = 7, y = 5: the mask is 0. y ^ 0 = y = 5.

Why avoid a jump? The processor guesses which way it will go, and a wrong guess costs time. But compilers often do better by themselves, so measure first.

**Lowest set bit.** `x & -x` keeps only the rightmost 1.

```text
x         00101000
-x        11011000   (flip, then add 1)
x & -x    00001000
```

Flipping and adding 1 leaves the rightmost 1, and the zeros after it, as they were. Everything to the left stays flipped, so AND gives 0 there.

**Round up to a power of 2.** 37 should become 64. The idea: subtract 1, fill every place below the highest 1 with 1s, then add 1.

```text
n = 37             00100101
n = n - 1          00100100
n = n | (n >> 1)   00110110
n = n | (n >> 2)   00111111
n = n | (n >> 4)   00111111
n = n + 1          01000000   = 64
```

For 32 bits, also shift by 8 and 16. For 64 bits, also by 32. The `n - 1` makes sure that 64 stays 64 and does not become 128.

**Popcount** ("population count") counts the 1s. The quick way adds neighbours, all at the same time. For x = `10110110`:

```text
x                 1 0 1 1 0 1 1 0
sums of 2 bits     1   2   1   1       = 01 10 01 01
sums of 4 bits       3       2         = 0011 0010
sum of 8 bits            5
```

### Check yourself

1. x = `00001111`. Set bit 6, then clear bit 0 in the result.
2. Read the field in bits 4 to 7 of `0xA7`.
3. What is `12 & -12`?

**Answers**

1. `01001111`, then `01001110`.
2. `(0xA7 & 0xF0) >> 4` = `0xA` = 10.
3. 12 = `1100`. The lowest 1 has weight 4, so the answer is 4.

---

## 11. What an operating system is

Many programs share one processor, one memory and one disk. Who decides whose turn it is, and who stops one program from destroying another's data?

The **operating system** (OS), such as Linux or Windows, is the program that manages the hardware for all the others. It **shares** the hardware safely, and it **hides** the difficult details behind simple ideas. Such a simplified view is called an **abstraction**. There are three main ones:

- **Process**, for the processor. A process is a program that is *running*. The program is the recipe, and the process is the cooking: start the same program twice and you have two processes. Each process seems to have the processor to itself. In fact the OS switches quickly between them.
- **Virtual memory**, for main memory. Each process has its own private addresses. Two processes can both use address `0x5000` and normally find different data there. If a process uses an address it has no right to, the OS stops it. That is a segmentation fault.
- **File**, for disks and other input/output devices. A file is a row of bytes that a program can read and write, whatever the device is.

### Check yourself

1. Two processes both write to address `0x5000`. Do they destroy each other's data?

**Answers**

1. Normally not. Each has its own virtual memory, so the same address leads to different places.

---

## All the rules on one page

**Numbers**

- Bit i weighs 2^i. One hex digit = 4 bits. Two hex digits = 1 byte.
- k bits: unsigned 0 to 2^k - 1; signed -2^(k-1) to 2^(k-1) - 1.
- Hex to signed: if the first digit is 8 or more, take the unsigned value minus 2^k.
- All ones = -1. `1000...` = smallest. `0111...` = largest.
- -x = ~x + 1, and a - b = a + ~b + 1.
- Wider: unsigned fill with 0s, signed copy the sign bit. Narrower: value modulo 2^k.
- a + b overflows: unsigned if there is a carry out; signed if both inputs have the same sign and the result has the other.
- `<< k` multiplies by 2^k. `>> k` divides by 2^k and rounds down.
- Float: 1 sign, 8 exponent, 23 fraction bits; ± 1.fraction × 2^(exponent - 127).
- Little-endian load: take the bytes going up from the address, then reverse them.

**Assembly**

- The destination is last. `sub A, B` is B = B - A.
- Sizes: `b` 1, `w` 2, `l` 4, `q` 8 bytes.
- Arguments: `%rdi %rsi %rdx %rcx %r8 %r9`. Result: `%rax`. Stack: `%rsp`.
- Writing `%eax` clears the top half of `%rax`. Writing `%ax` or `%al` does not.
- `D(B,I,S)` = B + I × S + D. `mov` goes there; `lea` only computes the address.
- `$8` is the number 8. `8` is memory at address 8.
- `push`: `%rsp` - 8, then store. `pop`: load, then `%rsp` + 8.
- `cmp A, B` sets the flags of B - A. Then `jl` jumps if **B < A**.
- `test %eax, %eax` compares `%eax` with 0. `xor %eax, %eax` sets it to 0.
- Signed: `jg jge jl jle`, `movs`, `sar`, `idiv`. Unsigned: `ja jae jb jbe`, `movz`, `shr`, `div`.

**Bit tricks**

- Set `x | (1 << k)`, clear `x & ~(1 << k)`, toggle `x ^ (1 << k)`. Lowest set bit: `x & -x`.
- Field at s: read `(x & mask) >> s`, write `(x & ~mask) | (y << s)`.

**Tracing**

Translate each line. Find the backward jump and the exit. Make a table. Then test 0, negative and too large inputs. If the exit is `je`, ask whether the counter can miss the value.
