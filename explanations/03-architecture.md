# Computer architecture, explained from scratch

This text builds on [From bits to assembly](01-assembly.md) ("the first text") and [C, and how C becomes assembly](02-c.md) ("the second text"). It starts with a lamp and two switches. It ends with a computer that starts up, runs several programs, and keeps them apart.

**Contents**

1. [From voltage to bits](#1-from-voltage-to-bits)
2. [Logic gates](#2-logic-gates)
3. [Reading a circuit](#3-reading-a-circuit)
4. [Circuits that compute](#4-circuits-that-compute)
5. [Circuits that remember](#5-circuits-that-remember)
6. [The von Neumann machine](#6-the-von-neumann-machine)
7. [Virtual memory](#7-virtual-memory)
8. [Page faults, replacement and the TLB](#8-page-faults-replacement-and-the-tlb)
9. [Interrupts and exceptions](#9-interrupts-and-exceptions)
10. [User mode and kernel mode](#10-user-mode-and-kernel-mode)
11. [Booting](#11-booting)
12. [All the rules in short](#all-the-rules-in-short)

Parts 1 to 6 build a processor out of switches. Parts 7 to 11 show how hardware helps the operating system (OS).

---

## 1. From voltage to bits

### Two states

The **voltage** on a wire is how strongly electricity is pushed through it. It can have any value, such as 0.13 or 0.87 volts. To get a clean 0 or 1, we choose a limit, called a **threshold**, say 0.5 volts. Above it means 1, below it means 0. Now send 1.0 volt through a long, noisy wire. Only 0.8 arrives. That is still above 0.5, so it is still a 1. The error has disappeared.

**Rule.** A bit is a voltage compared with a threshold. Small errors do no harm.

### Switches can do logic

Take a battery, a lamp and two switches. Closed switch = 1, open switch = 0. Lamp on = 1.

```text
Series (one after the other)           Parallel (side by side)

                                                  +---[ a ]---+
battery ---[ a ]---[ b ]--- lamp       battery ---+           +--- lamp
                                                  +---[ b ]---+
```

- **Series:** the current must pass both switches. The lamp is on only if a **and** b are closed.
- **Parallel:** the current can go either way. The lamp is on if a **or** b is closed (or both).

**Rule.** Series = AND. Parallel = OR.

### A switch that electricity controls

A person must press those switches. In a machine, the output of one circuit must press the switch of the *next* one. So we need a switch that is controlled by electricity. Three inventions did this, each better than the last:

| Switch | How it works | Time to switch, roughly | Good or bad |
|---|---|---|---|
| **Relay** | a current makes a magnet, which pulls a metal contact | milliseconds | a part moves: slow, and it wears out |
| **Vacuum tube** (triode) | in a glass tube without air, the voltage on a metal grid lets electrons pass or stops them | microseconds | nothing moves, but it is large, hot and expensive |
| **Transistor** | in a piece of silicon, the voltage on a contact called the **gate** decides if current can flow | picoseconds | tiny and cheap: billions fit on one chip |

**Moore's law** is an observation, not a law of nature: the number of transistors on a chip doubles about every two years. It has slowed down since the 2010s.

### Check yourself

1. Switch a is in series with a pair: b and c in parallel. When is the lamp on?

**Answers**

1. When a is closed, and at least one of b and c is closed: a AND (b OR c).

---

## 2. Logic gates

### What a gate is

A **logic gate** is a small group of transistors with one or two input bits and one output bit. A **truth table** lists every possible input, and the output for each.

**NOT** has one input and flips it: 0 becomes 1, and 1 becomes 0. The other gates have two inputs, so their tables have 2 × 2 = 4 rows:

| A | B | AND | OR | XOR | NAND | NOR |
|---|---|---|---|---|---|---|
| 0 | 0 | 0 | 0 | 0 | 1 | 1 |
| 0 | 1 | 0 | 1 | 1 | 1 | 0 |
| 1 | 0 | 0 | 1 | 1 | 1 | 0 |
| 1 | 1 | 1 | 1 | 0 | 0 | 0 |

- **AND**: 1 only if both are 1. **NAND** ("not AND") is the opposite.
- **OR**: 1 if at least one is 1. **NOR** ("not OR") is the opposite.
- **XOR**: 1 if the inputs are **different**.

### The gates with more than one bit

A gate handles one bit from A and one from B. For longer numbers, use **one gate per column**, side by side. The columns do not affect each other.

Take A = `1100` and B = `1010`. From left to right, their columns are 1 and 1, 1 and 0, 0 and 1, 0 and 0. So one example shows all four rows of the truth table:

| Gate | A | B | Result | Look at each column: when is the result 1? |
|---|---|---|---|---|
| AND | `1100` | `1010` | `1000` | both bits are 1 |
| OR | `1100` | `1010` | `1110` | at least one bit is 1 |
| XOR | `1100` | `1010` | `0110` | the two bits are different |
| NAND | `1100` | `1010` | `0111` | not both bits are 1 (AND, flipped) |
| NOR | `1100` | `1010` | `0001` | no bit is 1 (OR, flipped) |
| NOT | `1100` | | `0011` | the bit of A is 0 |

XOR is the one that people mix up with OR, so here it is column by column:

```text
A       1     1     0     0
B       1     0     1     0
      same  diff. diff. same
XOR     0     1     1     0
OR      1     1     1     0
```

They differ only in the first column, where **both** bits are 1. OR says 1, because at least one bit is 1. XOR says 0, because the bits are the same.

**A second example.** A = `0111` and B = `0101`:

| AND | OR | XOR | NAND | NOR |
|---|---|---|---|---|
| `0101` | `0111` | `0010` | `1010` | `1000` |

A and B differ only in the third column, so XOR has its only 1 there.

### Recognising the symbols

A drawing may have no names on it, so learn the shapes:

| Gate | Shape |
|---|---|
| NOT | a triangle with a small circle at its tip |
| AND | flat back, round front, like a **D** |
| OR | curved back, pointed front |
| XOR | like OR, with a **second curved line** at the back |
| NAND | like AND, with a small circle at the output |
| NOR | like OR, with a small circle at the output |

**Watch out.** The small circle means "flip this bit". It is easy to overlook, and it changes every row of the table.

Wires often cross. A **dot** where they meet means that they are joined, and the same bit goes both ways. No dot, or a small bridge, means that they do not touch.

### Writing it down

| Gate | In this text | You may also see |
|---|---|---|
| NOT A | `!A` | `~A`, `¬A`, or A with a line above |
| A AND B | `A & B` | `A && B`, `A · B`, or just `AB` |
| A OR B | `A \| B` | `A \|\| B`, `A + B` |
| A XOR B | `A ^ B` | `A ⊕ B` |
| NAND, NOR | `!(A & B)`, `!(A \| B)` | |

A wire holds **one** bit. For the values 0 and 1, C's `&` and `&&` give the same answer, and so do `|` and `||`. But C's `~` is not `!`: `~1` flips all 32 bits and gives -2. For one wire, read "not" as `!`.

**Order without brackets:** first `!`, then `&`, then `^`, then `|`. So `A | !B & C` means `A | ((!B) & C)`.

### Gates from switches, and delay

A NAND gate is part 1 again. Two transistors in **series** connect the output to 0, so it is 0 only if both inputs are 1. An AND gate is a NAND followed by a NOT.

A gate's output follows its inputs all the time. But each change takes a very short time, the gate's **delay**. In a long chain of gates the delays add up.

### Check yourself

1. Which gate has a D shape with a small circle?
2. What does a NAND gate do if both its inputs get the same bit A?
3. A = `1011` and B = `0110`. Find AND, OR, XOR, NAND and NOR.

**Answers**

1. NAND.
2. `!(A & A)` = `!A`. It works as a NOT.
3. AND = `0010`, OR = `1111`, XOR = `1101`, NAND = `1101`, NOR = `0000`. Here XOR and NAND happen to be equal, because no column has 0 and 0.

---

## 3. Reading a circuit

### A first example

A circuit with inputs A, B, C and output Q. Signals go from left to right. A gate with two inputs is drawn as a box:

```text
A --------------------+-----+
                      | AND |--- w2 ---+----+
B ---[NOT]--- w1 -----+-----+          | OR |--- Q
C -------------------------------------+----+
```

Give each wire between two gates a **name**, here w1 and w2. Now each gate is one easy step:

- w1 = `!B`
- w2 = `A & w1` = `A & !B`
- Q = `w2 | C` = `(A & !B) | C`

For the truth table, make one column for each wire, and fill it in **one column at a time**:

| A | B | C | w1 = !B | w2 = A & w1 | Q = w2 \| C |
|---|---|---|---|---|---|
| 0 | 0 | 0 | 1 | 0 | **0** |
| 0 | 0 | 1 | 1 | 0 | **1** |
| 0 | 1 | 0 | 0 | 0 | **0** |
| 0 | 1 | 1 | 0 | 0 | **1** |
| 1 | 0 | 0 | 1 | 1 | **1** |
| 1 | 0 | 1 | 1 | 1 | **1** |
| 1 | 1 | 0 | 0 | 0 | **0** |
| 1 | 1 | 1 | 0 | 0 | **1** |

**Method.**

1. Name every wire between gates.
2. Write each wire as an expression of the wires that go **into** its gate.
3. Write all input rows. n inputs give **2^n** rows. Count upwards in binary (000, 001, 010, ...), so that you forget none.
4. Fill in one column per wire, from left to right.
5. For one expression, put the pieces together. Keep brackets around each piece.

### Testing a proposed expression

Which of these are equal to Q = `(A & !B) | C`?

- (a) `(A | C) & (!B | C)`
- (b) `A & (!B | C)`
- (c) `(A & !B) ^ C`

**Rule.** One row that differs proves that an expression is **wrong**. To show that it is **right**, all rows must agree.

So look first for a row that could cause trouble:

- (b) starts with `A &`, so it is 0 whenever A = 0. But in row 001, Q is 1. (b) is **out**.
- (c) has XOR in place of OR. They differ only when both sides are 1: A = 1, B = 0, C = 1. There (c) gives 1 ^ 1 = 0, but Q is 1. (c) is **out**.
- (a): if C = 1, both brackets are 1, so (a) is 1, and so is Q. If C = 0, (a) becomes `A & !B`, and so does Q. All rows agree: (a) is **equal**.

### Simplification rules

Two expressions are **equivalent** if they give the same output for every input. A shorter one needs fewer gates. X, Y and Z may be single wires or whole expressions:

| Name | With AND | With OR |
|---|---|---|
| constants | `X & 1` = X, `X & 0` = 0 | `X \| 0` = X, `X \| 1` = 1 |
| same | `X & X` = X | `X \| X` = X |
| opposite | `X & !X` = 0 | `X \| !X` = 1 |
| **absorption** | `X & (X \| Y)` = X | `X \| (X & Y)` = X |
| hidden opposite | `X & (!X \| Y)` = `X & Y` | `X \| (!X & Y)` = `X \| Y` |
| **take out what they share** | `(X & Y) \| (X & Z)` = `X & (Y \| Z)` | `(X \| Y) & (X \| Z)` = `X \| (Y & Z)` |
| **De Morgan** | `!(X & Y)` = `!X \| !Y` | `!(X \| Y)` = `!X & !Y` |

Also `!!X` = X, `X ^ 0` = X, `X ^ 1` = `!X`, `X ^ X` = 0, and `X ^ Y` = `(X & !Y) | (!X & Y)`.

**Absorption in words.** "I come if it is sunny, or if it is sunny and warm." The second part adds nothing.

**De Morgan in words.** "Not (tea and cake)" means no tea, *or* no cake. "Not (tea or cake)" means no tea *and* no cake. When the NOT moves into the brackets, AND and OR change places.

**Watch out.** `!(X & Y)` is *not* `!X & !Y`. Try X = 1, Y = 0: the first is 1, the second is 0.

### A circuit that simplifies a lot

A `*` marks a joint, where one wire goes two ways.

```text
B --------+------+
          | NAND |--- w1 ---+-----+
A ---*----+------+          | AND |--- w3 ---+-----+
     |                      |     |          | NOR |--- Q
     +---[NOT]--- w2 -------+-----+          |     |
C -------------------------------------------+-----+
```

**Step 1: the wires.** w1 = `!(A & B)`, w2 = `!A`, w3 = `w1 & w2`, Q = `!(w3 | C)`.

**Step 2: simplify, from the inside out.**

```text
w3 = !(A & B) & !A
   = (!A | !B) & !A        De Morgan
   = !A                    absorption, with X = !A and Y = !B

Q  = !(w3 | C)
   = !(!A | C)             put in w3
   = !!A & !C              De Morgan
   = A & !C
```

B has no effect at all!

**Step 3: check with the full table.**

| A | B | C | w1 | w2 | w3 | Q | A & !C |
|---|---|---|---|---|---|---|---|
| 0 | 0 | 0 | 1 | 1 | 1 | **0** | 0 |
| 0 | 0 | 1 | 1 | 1 | 1 | **0** | 0 |
| 0 | 1 | 0 | 1 | 1 | 1 | **0** | 0 |
| 0 | 1 | 1 | 1 | 1 | 1 | **0** | 0 |
| 1 | 0 | 0 | 1 | 0 | 0 | **1** | 1 |
| 1 | 0 | 1 | 1 | 0 | 0 | **0** | 0 |
| 1 | 1 | 0 | 0 | 0 | 0 | **1** | 1 |
| 1 | 1 | 1 | 0 | 0 | 0 | **0** | 0 |

**A shortcut without algebra.** Fill in the table first. Is the output column a copy of one input, or its opposite? Does it stay the same whenever only B changes? This is often faster than the rules.

### Check yourself

1. Simplify `!(A | !B)`.
2. A circuit has w1 = NAND of A and B, w2 = AND of w1 and B, and Q = OR of w2 and C. What is Q for ABC = 010 and for 110? Simplify Q.

**Answers**

1. De Morgan: `!A & !!B` = `!A & B`.
2. For 010: w1 = 1, w2 = 1, Q = 1. For 110: w1 = 0, w2 = 0, Q = 0. In general, w2 = `(!A | !B) & B` = `!A & B`, so Q = `(!A & B) | C`.

---

## 4. Circuits that compute

A **combinational circuit** has no loops: signals only go forward. So its output depends only on the inputs *right now*. It remembers nothing. All circuits so far were of this kind.

### Are two bits equal?

Two bits are equal if both are 1, **or** both are 0. Write exactly that sentence:

`eq = (a & b) | (!a & !b)`

This is also `!(a ^ b)`, because XOR means "different".

**For whole words**, use one such circuit for each pair of bits, and AND the results. Example: `1011` and `1001` give 1, 1, 0, 1. The AND is 0: not equal.

### Choosing: the multiplexer

Two values arrive, and only one may pass. In C you would write `out = s ? a : b;`. The circuit for this is a **multiplexer** (MUX). a and b are the **data**, and s is the **control** input.

`out = (s & a) | (!s & b)`

```text
a ----------------------+-----+
                        | AND |--- w2 ---+----+
s ---*------------------+-----+          |    |
     |                                   | OR |--- out
     +---[NOT]--- w1 ---+-----+          |    |
                        | AND |--- w3 ---+----+
b ----------------------+-----+
```

Each AND is a door. If s = 1, the upper door is open and lets a through. The lower door is closed and gives 0. OR with 0 changes nothing, so out = a. If s = 0, it is the other way round: out = b.

For whole words, use one MUX per bit, all with the same s.

**Rule.** k control bits choose between 2^k inputs.

A **demultiplexer** (DMUX) does the opposite: *one* input, several outputs. The control input decides which output gets the value, and the others get 0. With two outputs: `out1 = s & in` and `out0 = !s & in`.

### Adding two bits: the half adder

There are only four cases:

| a | b | a + b in binary | carry | sum |
|---|---|---|---|---|
| 0 | 0 | 00 | 0 | 0 |
| 0 | 1 | 01 | 0 | 1 |
| 1 | 0 | 01 | 0 | 1 |
| 1 | 1 | 10 | 1 | 0 |

You know these columns already: sum is XOR, and carry is AND.

**Half adder:** `sum = a ^ b`, `carry = a & b`.

### Adding with a carry: the full adder

In a longer addition, a column also gets the carry from the column to its right, the **carry-in** (cin). A **full adder** adds all three, with two half adders and an OR:

```text
s1   = a ^ b          c1 = a & b           first half adder:  a + b
sum  = s1 ^ cin       c2 = s1 & cin        second half adder: s1 + cin
cout = c1 | c2                             carry-out, if either step had a carry
```

**Rule.** `sum = a ^ b ^ cin` and `cout = (a & b) | (cin & (a ^ b))`.

| a | b | cin | cout | sum |
|---|---|---|---|---|
| 0 | 0 | 0 | 0 | 0 |
| 0 | 0 | 1 | 0 | 1 |
| 0 | 1 | 0 | 0 | 1 |
| 0 | 1 | 1 | 1 | 0 |
| 1 | 0 | 0 | 0 | 1 |
| 1 | 0 | 1 | 1 | 0 |
| 1 | 1 | 0 | 1 | 0 |
| 1 | 1 | 1 | 1 | 1 |

**Quick check:** count the 1s in the input. That number, in binary, is `cout sum`. Three 1s give `11`.

### Adding words: the ripple-carry adder

Use one full adder (FA) per column. The carry-out of each column is the carry-in of the next one to the left:

```text
         a3 b3       a2 b2       a1 b1       a0 b0
          | |         | |         | |         | |
cout <---[FA]<--c3---[FA]<--c2---[FA]<--c1---[FA]<--- 0
          |           |           |           |
          s3          s2          s1          s0
```

Example, 5 + 3 = `0101` + `0011`. Start at the right, with bit 0:

| Bit | a | b | cin | sum | cout |
|---|---|---|---|---|---|
| 0 | 1 | 1 | 0 | 0 | 1 |
| 1 | 0 | 1 | 1 | 0 | 1 |
| 2 | 1 | 0 | 1 | 0 | 1 |
| 3 | 0 | 0 | 1 | 1 | 0 |

Read the sums from bit 3 down to bit 0: `1000` = 8.

The carry *ripples* through the columns like a wave, so a wider adder is slower.

### The ALU

The **arithmetic logic unit** (ALU) is the calculator of the processor. It has two data inputs and a control input that chooses the operation. It computes **all** the results at the same time, and lets a MUX pick one.

```text
a, b ---> [ add ] ---+
a, b ---> [ sub ] ---+---> [ MUX ] ---> result
a, b ---> [ AND ] ---+        ^    ---> flags
a, b ---> [ XOR ] ---+        |
                           control
```

**Subtracting is almost free.** The first text showed that a - b = a + ~b + 1. So flip the bits of b, and set the first carry-in to 1. Then the adder subtracts.

**The flags** (from the first text) are extra output wires:

- **ZF**: the NOR of all result bits. It is 1 only if every bit is 0.
- **SF**: a copy of the leftmost result bit.
- **CF**: for an addition, the last carry-out. For a subtraction on x86, that carry *flipped*.
- **OF**: signed overflow.

Example: 5 + 3 gave `1000`, carry-out 0. So ZF = 0, SF = 1, CF = 0, and OF = 1, because two positive numbers gave a negative one.

### Check yourself

1. In a full adder, a = 1, b = 0, cin = 1. Find sum and cout.
2. Compute 3 - 5 in 4 bits as the adder does it. What are ZF and CF?

**Answers**

1. Two 1s make `10`: cout = 1, sum = 0.
2. `0011` + `1010` + 1 = `1110` = -2, so ZF = 0. The carry-out is 0, and flipped that gives CF = 1. That is right: as unsigned, 3 - 5 goes below 0.

---

## 5. Circuits that remember

### Feedback

An adder forgets its answer as soon as the inputs change. How can gates *keep* a bit? Connect two NOT gates in a ring:

```text
+--->[NOT]--- p ---[NOT]--- q ---+
|                                |
+--------------------------------+
```

Suppose q = 1. The first NOT gives p = 0, and the second gives 1 again. The 1 keeps itself alive. If q = 0, the 0 does the same. So the ring stores one bit.

Sending an output back to an input is called **feedback**. A circuit with feedback is called **sequential**: its output depends on the inputs now *and* on what happened before.

But how do we put a new bit in?

### The R-S latch

A **latch** is a circuit that stores one bit. Replace each NOT by a NOR. A NOR with one input at 0 is just a NOT of the other input, so nothing is lost. But each gate now has a free input: R (**reset**, store 0) and S (**set**, store 1).

```text
R ------------+-----+
              | NOR |---*--- Q
    +---------+-----+   |
    |                   |
    |   +---------------+
    |   |
    +---|---------------+
        |               |
        +-----+-----+   |
              | NOR |---*--- Q'
S ------------+-----+
```

(Without a `*`, the wires cross and do not touch.) Q is the stored bit, and Q' is normally its opposite:

- Q = `!(R | Q')`
- Q' = `!(S | Q)`

One fact is enough to understand it: **a 1 at any input of a NOR forces its output to 0.**

| R | S | What happens | Q |
|---|---|---|---|
| 0 | 1 | S forces Q' to 0. The upper gate has 0 and 0, so Q = 1. | 1 (set) |
| 1 | 0 | R forces Q to 0. The lower gate has 0 and 0, so Q' = 1. | 0 (reset) |
| 0 | 0 | Both gates work as NOTs. It is the ring again. | old value (hold) |
| 1 | 1 | Both outputs are forced to 0. They are not opposites any more. | do not use |

So make S = 1 for a moment, then 0 again. Q is still 1: the latch has remembered.

**Watch out: the polarity depends on the gates.** The latch can also be built from two **NAND** gates. In a NAND, an input of **0** is the one that forces the output (to 1). So everything is turned around:

| Gates | To hold | To set or reset |
|---|---|---|
| NOR (or OR followed by NOT) | both inputs 0 | make one input 1 |
| NAND | both inputs 1 | make one input 0 |

Look at which gates are drawn.

### The D latch

We would rather say: "here is the data, store it **now**". The **D latch** has one input for the data (D) and one that says when (C). Two AND gates and a NOT make R and S for a NOR latch:

- S = `D & C`
- R = `!D & C`

R and S can never both be 1, so the forbidden case is gone.

**Rule.** C = 1: Q follows D. C = 0: R = S = 0, so Q holds, whatever D does.

Example, one step after another. Q starts at 0:

| Step | C | D | R | S | Q | |
|---|---|---|---|---|---|---|
| 1 | 1 | 1 | 0 | 1 | 1 | open: Q = D |
| 2 | 0 | 1 | 0 | 0 | 1 | hold |
| 3 | 0 | 0 | 0 | 0 | 1 | hold, although D changed |
| 4 | 1 | 0 | 1 | 0 | 0 | open: Q = D |

### The clock and the register

We want x = x + 1. The stored x goes through an adder and back into the storage. With a D latch this fails: while it is open, x + 1 goes in, comes out, becomes x + 2, goes in again, and so on.

The solution is to load only at one **moment**. The **clock** is a signal that goes 0, 1, 0, 1 at a steady speed. The moment when it goes from 0 to 1 is the **rising edge**. From one rising edge to the next is a **clock cycle**. At 3 GHz there are 3 billion cycles per second.

```text
clock    ____|""""|____|""""|____|""""|____
             ^         ^         ^
             rising edges: registers load here
```

A **register** is a row of storage circuits, one for each bit, with the same clock. (Each can be built from two D latches, one behind the other.)

**Rule.** At the rising edge, a register copies its input to its output. The rest of the time, it holds its output and ignores its input.

Say the input is 5 at one edge, then changes to 9, and is 7 at the next edge. The register gives 5, then 7. The 9 was never stored.

Between two edges, the gates compute the next value. So the slowest path through the gates limits the speed of the clock.

### The accumulator

Combine an adder, a MUX and a register. The result adds up a row of numbers, and is called an **accumulator**:

```text
In ---*---------------------+
      |                     | 1
      +--->[adder]---- 0 -[MUX]--->[register]---*---> Out
              ^             ^          ^        |
              |            Load      clock      |
              +---------------------------------+
```

**Rule.** At each rising edge: if Load = 1, Out becomes In. If Load = 0, Out becomes old Out + In.

| Rising edge | Load | In | Out before | Out after |
|---|---|---|---|---|
| 1 | 1 | 5 | ? | 5 |
| 2 | 0 | 3 | 5 | 5 + 3 = 8 |
| 3 | 0 | 2 | 8 | 8 + 2 = 10 |
| 4 | 1 | 7 | 10 | 7 |

This is the pattern of the whole processor: **registers hold the state, gates compute the next state, and the clock says when to store it.**

### Register file and RAM

`%rax`, `%rbx` and the others live together in the **register file**. The register's *number* works as its address. For 16 registers you need 4 bits, because 2^4 = 16.

An instruction such as `add %rbx, %rax` reads two registers and writes one. So there are two **read ports** and one **write port**. Reading is a MUX, and does not wait for the clock. Writing happens at the rising edge, and only if a signal called **write enable** is 1.

**RAM** (random-access memory) is the main memory. It is the same idea, but outside the processor, much bigger and much slower. With n address bits you can reach 2^n bytes: 10 bits give 1024 bytes, or 1 KiB.

Registers and RAM lose their contents when the power goes off. This matters in part 11.

### Check yourself

1. A NOR latch holds 1. Then R = 1, S = 0 for a moment, and then both are 0. What is Q?
2. A D latch has C = 0 and Q = 0, and D changes from 0 to 1. What is Q?
3. An accumulator gets In = 4, 4, 4 with Load = 1, 0, 0. What is Out after each edge?

**Answers**

1. 0. It was reset, and it holds the 0.
2. Still 0. The latch is closed.
3. 4, 8, 12.

---

## 6. The von Neumann machine

### One idea: the program is data

Some early computers were programmed by moving cables. The better idea: write the program as numbers, and keep it **in memory, next to the data**. A new program is then only new memory contents. This design is called the **von Neumann architecture**. Almost all computers still follow it.

| Part | Job | Contains |
|---|---|---|
| 1. **Processing unit** | calculates | ALU, registers |
| 2. **Control unit** | decides what happens next | PC, IR |
| 3. **Memory unit** | stores instructions *and* data | RAM |
| 4. **Input units** | bring data in | keyboard, disk, network |
| 5. **Output units** | send data out | screen, disk, network |

Parts 1 and 2 together are the **CPU** (central processing unit), the processor. The control unit has two special registers:

- **PC**, the **program counter**: the *address* of the next instruction. On x86-64 it is `%rip`.
- **IR**, the **instruction register**: the *bits* of the instruction being carried out now.

### The buses

The parts are joined by **buses**: groups of wires that several parts share.

| Bus | Carries | To write 7 to `0x200` |
|---|---|---|
| **address bus** | *where* | `0x200` |
| **control bus** | *what to do* | WRITE |
| **data bus** | *the value* | 7 |

For a read, the CPU sends the address and READ, and the memory puts the value on the data bus.

### The instruction cycle

The CPU repeats four steps, for ever:

1. **Fetch.** Read the instruction at the address in PC, and put it in IR. Move PC forward to the next instruction.
2. **Decode.** Look at the bits in IR. Which operation? Which registers? Read their values.
3. **Execute.** The ALU computes.
4. **Write back.** Store the result, in a register or in memory.

### A complete example

We use a very small invented machine. Each instruction has 16 bits, cut into four fields. Each field is one hex digit:

```text
| opcode | source 1 | source 2 | destination |
|   1    |    1     |    2     |      3      |      0x1123 means ADD R1, R2 -> R3
```

The **opcode** says which operation it is: 1 = ADD, 2 = SUB (source 1 - source 2), F = JMP. In a JMP, the other three digits are the address to jump to.

At the start, PC = `0x100`, R1 = 5, R2 = 3, and R3 and R4 are 0. Memory holds:

| Address | Contents | Meaning |
|---|---|---|
| `0x100` | `0x1123` | ADD R1, R2 -> R3 |
| `0x102` | `0x2314` | SUB R3, R1 -> R4 |
| `0x104` | `0xF100` | JMP `0x100` |

Each instruction is 2 bytes, so a fetch moves PC forward by 2.

**The first instruction, step by step:**

1. **Fetch.** The address bus carries `0x100`, the control bus READ, and `0x1123` comes back on the data bus. Now IR = `0x1123` and PC = `0x102`.
2. **Decode.** Opcode 1 is ADD. The register file gives R1 = 5 and R2 = 3.
3. **Execute.** The ALU computes 5 + 3 = 8.
4. **Write back.** R3 = 8.

**All three** (R1 and R2 never change):

| Instruction | IR | PC after the fetch | Execute | R3 at the end | R4 at the end | PC at the end |
|---|---|---|---|---|---|---|
| ADD | `0x1123` | `0x102` | 5 + 3 = 8 | **8** | 0 | `0x102` |
| SUB | `0x2314` | `0x104` | 8 - 5 = 3 | 8 | **3** | `0x104` |
| JMP | `0xF100` | `0x106` | | 8 | 3 | **`0x100`** |

The next fetch reads the ADD again, so this is an endless loop.

So a jump is just **an instruction that writes to PC.** In the same way, `call` pushes the PC on the stack and then changes it, and `ret` loads it back.

**Watch out.**

- After the fetch, PC already points to the **next** instruction. That is why the return address of a `call` is the instruction after it.
- The machine cannot tell instructions from data. `0x1123` is an instruction only because PC pointed to it.

**Simplified.** x86-64 instructions have different lengths. And modern CPUs work on many instructions at the same time, with the same result as one by one.

### Check yourself

1. PC = `0x102`, and memory at `0x102` holds `0x2314`. What are PC and IR after the fetch?
2. In our machine, what does `0x1445` do?

**Answers**

1. PC = `0x104`, IR = `0x2314`.
2. ADD R4, R4 -> R5. It puts 2 × R4 in R5.

---

## 7. Virtual memory

### Why

Two programs run at the same time. Both keep a variable at address `0x5000`. If that were a real place in RAM, they would destroy each other's data.

The solution: programs never use real RAM addresses. Every address in a program is a **virtual address**. For *every* memory access, hardware turns it into a **physical address**, the real place in RAM. This hardware is the **MMU** (memory management unit), a part of the processor chip.

```text
         virtual address           physical address
CPU ----------------------> MMU ----------------------> RAM
             0x5000                    0x1F000            process 1
             0x5000                    0x83000            process 2
```

We gain three things:

- **Private addresses.** The same virtual address leads to different places in different processes.
- **Protection.** A process cannot even *name* the memory of another.
- **More memory than RAM.** Parts that are not in use can wait on the disk.

**Rule.** By default, two processes share **none** of their ordinary memory: not the heap, not the stack, not the data.

### Pages and frames

A list that says where every single *byte* is would be larger than the memory itself. So memory is moved in blocks:

- A **page** is a block of virtual memory.
- A **frame** (or physical page) is a block of RAM of the **same size**.

Any page can be in any frame.

**A tiny example.** Pages of 4 bytes. Where is virtual address 13?

1. 13 / 4 = 3, remainder 1. So it is in **page 3**, at place 1 inside the page. This place is called the **offset**.
2. Say that page 3 is in frame 6. Frame 6 starts at 6 × 4 = 24.
3. The physical address is 24 + 1 = **25**.

A page is moved as a whole, so the offset does not change.

In binary, just cut. The page size is 4 = 2^2, so cut off the last **2** bits: 13 = `11 | 01` is page 3, offset 1. And 25 = `110 | 01` is frame 6, offset 1.

**Rule.** With pages of 2^k bytes, the **low k bits** of an address are the offset. The bits above are the page number. To translate, replace the page number by the frame number, and keep the offset.

```text
virtual address     [ virtual page number, VPN  |  offset, VPO ]
                                 |                       |
                            page table               unchanged
                                 v                       v
physical address    [ frame number, PPN         |  offset, PPO ]
```

(PPN means *physical page number*. It is the same as the frame number.)

### Sizes

For the translations below we use this small computer: **12-bit** virtual addresses, **10-bit** physical addresses, and pages of **64 bytes**.

| What | Rule | Here |
|---|---|---|
| offset (VPO and PPO) | k, where 2^k = page size | 64 = 2^6, so **6** bits |
| VPN | virtual bits - k | 12 - 6 = **6** bits |
| PPN | physical bits - k | 10 - 6 = **4** bits |
| number of virtual pages | 2^(VPN bits) | 2^6 = 64 |
| number of frames | 2^(PPN bits) | 2^4 = 16 |

### The page table

The **page table** says in which frame each page is. It has one line per **virtual** page, called a **page table entry** (PTE). The page number is the line number, as in an array.

- **Each process has its own page table.** The OS writes it, and it is stored in RAM.
- A CPU register, the **page table base register** (PTBR, on x86 `%cr3`), holds the address of the running process's table. When the OS switches to another process, it changes this register.

An entry contains:

- the **valid bit**: 1 = the page is in RAM, in the given frame. 0 = the MMU cannot use this entry.
- the **frame number**
- **permission bits**: may the page be read? Written? Is it only for the kernel?
- a **dirty bit** (part 8)

Here are four lines from the table of our process:

| VPN | Valid | Frame | Write allowed | Kernel only |
|---|---|---|---|---|
| `0xA` | 1 | `0x6` | yes | no |
| `0xB` | 1 | `0x1` | no | no |
| `0xD` | 0 | - | - | - |
| `0xE` | 1 | `0x8` | yes | yes |

### Translation 1: the page is there

The process reads virtual address `0x2B7`.

1. **Write it in binary**, with all 12 bits: `0010 1011 0111`.
2. **Cut off the low 6 bits:** `001010 | 110111`.
3. VPN = `001010` = `0xA`. Offset = `110111` = `0x37`.
4. **Look up line `0xA`.** Valid = 1. Reading is allowed. Frame = `0x6` = `0110`.
5. **Join frame and offset:** `0110 | 110111`. Group again from the right: `01 1011 0111` = **`0x1B7`**.

**Watch out.**

- Cut and join the *bits*, not the hex digits. Here the cut is in the middle of a hex digit.
- Do not *add* the frame number to the offset. Put them side by side. (With numbers: 6 × 64 + 55 = 439 = `0x1B7`.)

### Translation 2: a page fault

The process reads `0x345`.

1. Binary: `0011 0100 0101`. Cut: `001101 | 000101`. VPN = `0xD`, offset = `0x05`.
2. Line `0xD`: valid = **0**. Stop. There is no physical address.

The MMU raises a **page fault**: the CPU stops this instruction and starts the OS (part 8).

The MMU checks the permission bits too. *Reading* `0x2C0` works: it is page `0xB`, offset 0, so the physical address is `0001 | 000000` = `0x040`. But *writing* `0x2C0` is stopped, because that page is read-only.

### The hex shortcut

One hex digit is 4 bits. So if k is a multiple of 4, you can cut between hex digits:

- Pages of 256 bytes = 2^8: the offset is the last **two** hex digits. `0x3A7F` is page `0x3A`, offset `0x7F`.
- Pages of 4 KiB = 2^12 bytes, normal on x86-64: the last **three**. `0x3A7F` is page `0x3`, offset `0xA7F`.

### How big is a page table?

An entry needs at least the valid bit and the frame number: here 1 + 4 = 5 bits, plus the other bits. Say it is rounded up to 1 byte.

**Rule.** The entry for page p is at address **PTBR + p × size of an entry**. With PTBR = `0x300`, the entry for page `0xA` is at `0x30A`.

With 32-bit addresses and 4 KiB pages there are 2^(32 - 12) = 2^20 entries, about a million, **for every process**. So real systems use a tree of small tables, and leave out the parts that are not used. The idea is the same.

### Sharing on purpose

The OS can let the page tables of several processes point to the **same frame**. **Shared libraries** use this: almost every program needs the code of `printf`, and nobody changes it. One copy in RAM is enough. That saves memory, and it is often faster, because the code is probably in memory already.

### Check yourself

A machine has 16-bit virtual addresses, 13-bit physical addresses, and pages of 256 bytes.

1. How many bits are VPO, PPO, VPN and PPN?
2. How many entries does the page table have? How many frames are there?
3. Page `0x3E` is in frame `0x1B`. Translate `0x3E94`.
4. Process P1 stores data at address `0x3E94`. Then process P2 reads `0x3E94`. What can happen?

**Answers**

1. 256 = 2^8, so VPO = PPO = 8. VPN = 16 - 8 = 8. PPN = 13 - 8 = 5.
2. 2^8 = 256 entries, and 2^5 = 32 frames.
3. The offset is the last two hex digits. `0x1B94`.
4. P2 reads its *own* data at that address, or gets a segmentation fault if it has nothing there. It does not see P1's data.

---

## 8. Page faults, replacement and the TLB

### What the OS does at a page fault

A page fault sounds like an error. Often it is not. To save RAM, the OS may leave a page on the disk, or give it no frame at all, until it is really needed.

1. The MMU finds valid = 0, or a forbidden kind of access. The CPU stops the instruction, and starts the OS's page fault handler.
2. The OS checks its own records: is this access legal for this process? If **not**, the process gets a **segmentation fault**, and normally ends.
3. If it is legal, the OS finds a free frame. If there is none, it chooses a page to throw out (**evict**), called the **victim**.
4. If the victim was changed, the OS first writes it to the disk. It sets the victim's valid bit to 0.
5. The OS reads the wanted page from the disk into the frame. This is slow, so another process can run meanwhile. (A brand-new page is filled with zeros instead.)
6. The OS updates the page table: frame number, valid = 1.
7. The **same instruction runs again**. This time it works.

### The dirty bit

Why "if the victim was changed"? If the page is still the same as its copy on the disk, there is nothing to save. The hardware keeps track with the **dirty bit** (D). It is 0 when the page is loaded, and becomes 1 at the first **write** to the page.

**Rule.** A **dirty** page (D = 1) must be written to the disk before it is evicted. A **clean** page (D = 0) can simply be overwritten.

### Which page should go? LRU

**LRU** ("least recently used") evicts the page whose *last use* is longest ago, because it will probably not be needed soon. On paper, keep a **queue**:

- the **front** (left) is the least recently used page: the next victim
- the **back** (right) is the most recently used page

**Rules.**

- **Hit** (the page is in RAM): move it to the **back**.
- **Fault, free frame:** load the page there, and add it at the **back**.
- **Fault, no free frame:** evict the page at the **front**. Put the new page in its frame, and add it at the **back**.

Reads and writes both count as use. A write also sets the dirty bit, but that has nothing to do with hit or fault.

### A complete simulation

A process has 8-bit virtual addresses, 16-byte pages, and only **3 frames**. 16 = 2^4, so the offset is 4 bits. The first 4 bits are the page number.

At the start, frame 0 holds page 5 (dirty), frame 1 holds page 2 (clean), and frame 2 holds page 8 (clean). The queue, front on the left, is **5, 2, 8**.

| # | Address, access | Page | Hit or fault | What happens | Queue afterwards |
|---|---|---|---|---|---|
| 1 | `01010011`, read | 5 | hit | 5 moves to the back | 2, 8, 5 |
| 2 | `00101111`, write | 2 | hit | 2 moves to the back, and becomes dirty | 8, 5, 2 |
| 3 | `11000000`, read | C | **fault** | evict 8 (clean); C into frame 2 | 5, 2, C |
| 4 | `10000001`, read | 8 | **fault** | evict 5 (dirty: write to disk); 8 into frame 0 | 2, C, 8 |
| 5 | `11001110`, write | C | hit | C moves to the back, and becomes dirty | 2, 8, C |
| 6 | `00100000`, read | 2 | hit | 2 moves to the back | 8, C, 2 |
| 7 | `01010100`, write | 5 | **fault** | evict 8 (clean); 5 into frame 0, and it becomes dirty | C, 2, 5 |
| 8 | `01011010`, read | 5 | hit | 5 is already at the back | C, 2, 5 |

**Method.**

1. Turn every address into a page number *first*. Drop the offset bits.
2. For each access: is the page in the queue? Yes = hit. No = fault.
3. Update the queue after **every** access, before you look at the next one.

**Watch out.**

- Different addresses can be on the same page. `01010100` and `01011010` are both page 5.
- Forgetting to move a page after a *hit* is the most common mistake. Without the move in row 2, row 3 would evict page 2 instead of 8, and row 4 would wrongly look like a hit.

### The TLB: do not look it up every time

The page table is in RAM. So one `mov` from memory would need two trips to RAM: first the page table entry, then the data. But programs use the same few pages again and again. So the MMU keeps recent translations in a small, very fast memory of its own: the **TLB** (translation lookaside buffer).

- **TLB hit:** the frame number is there. The page table is not needed.
- **TLB miss:** look in the page table. If the page is valid, copy the translation into the TLB and go on.

**Where in the TLB do we look?** Think of 4 drawers with cards. The low 2 bits of the page number say which drawer. Several pages share a drawer, so each card also shows the rest of the page number. A drawer is called a **set**, its number is the **index**, and the rest is the **tag**.

**Rule.** With 2^i sets, split the **VPN**, not the whole address:

```text
virtual address:   [      VPN       | offset ]
                   [  tag  | index  |        ]       index = the low i bits of the VPN
```

It is a TLB hit if an entry in that set has the **same tag** and **valid = 1**.

"**2-way**" means that each set has room for 2 entries. This does *not* change the split. Only the number of *sets* does.

### Worked TLB lookups

The computer from part 7 (6-bit VPN, 6-bit offset) gets a 2-way TLB with 4 sets. 4 = 2^2, so the index has 2 bits, and the tag has 6 - 2 = 4 bits.

| Set | Tag | PPN | Valid | Tag | PPN | Valid |
|---|---|---|---|---|---|---|
| 0 | `0x2` | `0x2` | 1 | `0x3` | `0x5` | 1 |
| 1 | `0x2` | `0x0` | 0 | `0x7` | `0x4` | 1 |
| 2 | `0x3` | `0x8` | 1 | `0x2` | `0x6` | 1 |
| 3 | `0x2` | `0x1` | 0 | `0x5` | `0x7` | 1 |

**Read `0x2B7`.**

1. VPN = `0xA` = `0010 | 10`. Tag = `0x2`, index = 2.
2. Set 2 has tag `0x2` with valid = 1: **TLB hit**. PPN = `0x6`. No page fault.
3. Physical address `0x1B7`, the same as before, but faster.

**Read `0x2C0`.**

1. VPN = `0xB` = `0010 | 11`. Tag = `0x2`, index = 3.
2. Set 3 has tag `0x2`, but valid = 0: **TLB miss**.
3. Page table, line `0xB`: valid, frame `0x1`. **No page fault.** Physical address `0x040`. The translation goes into set 3.

**Read `0x345`.**

1. VPN = `0xD` = `0011 | 01`. Tag = `0x3`, index = 1.
2. Set 1 has no tag `0x3`: **TLB miss**.
3. Page table, line `0xD`: valid = 0. **Page fault.**

**Watch out.** A TLB miss is not a page fault. It only means "look in the page table". It is a page fault only if the *page table* says valid = 0.

When the OS switches to another process, the TLB is emptied, or each entry is marked with its process.

### Check yourself

1. Pages have 32 bytes. Which page is the 8-bit address `01111000` on?
2. 3 frames, queue 1, 4, 6 (front on the left). The process uses pages 4, 7, 1, 6. Hit or fault for each?
3. The TLB is 4-way with 16 sets. What are index and tag for VPN `0x5C`?

**Answers**

1. 32 = 2^5, so drop 5 bits. `011` = page 3.
2. 4 is a hit (queue 1, 6, 4). 7 is a fault and evicts 1 (6, 4, 7). 1 is a fault and evicts 6 (4, 7, 1). 6 is a fault and evicts 4 (7, 1, 6).
3. 16 = 2^4, so the index is the low 4 bits, `0xC`. The tag is `0x5`. The 4 ways do not matter.

---

## 9. Interrupts and exceptions

### Asking again and again, or being called

Between two key presses, the CPU can run hundreds of millions of instructions. How does it find out that a key was pressed?

- **Polling:** the CPU asks again and again: "any key?" That is like opening the front door every ten seconds.
- **Interrupt:** the CPU does other work, and the *device* gives a signal when something happens. That is a doorbell.

An **interrupt** is a signal from a device that makes the CPU leave the current program, run a piece of OS code, and then go back. That code is called an **interrupt handler** (or ISR, interrupt service routine).

### From the device to the handler

Each device needs its own handler. How does the CPU find the right one? With a **number** and a **table**, like an array of function pointers in C.

```text
device ---IRQ---> interrupt controller ---number n---> CPU ---idtr---> IDT, entry n ---> handler n
```

| Name | What it is |
|---|---|
| **IRQ** | "interrupt request": the signal from a device |
| **interrupt controller** (PIC, or the newer APIC) | hardware that collects the requests, chooses one, and gives the CPU its number |
| **interrupt number** | says which kind of event this is |
| **IDT** | "interrupt descriptor table": a table in memory. Entry n says where handler n is |
| **idtr** | a CPU register that holds the address of the IDT |

The OS fills the IDT and sets idtr when the computer starts.

**What the CPU does, in hardware:**

1. It finishes the current instruction.
2. It saves the PC, the flags and the current mode on the kernel's stack.
3. It switches to **kernel mode** (part 10).
4. It finds entry n of the IDT, and puts the handler's address in PC.

The handler is software. It saves the other registers that it needs, does its work, and puts them back. Then the instruction `iret` ("interrupt return") restores the PC, the flags and the mode. The program goes on with its **next instruction**.

**Rule.** At a hardware interrupt, the CPU transfers control to a handler **at once**. It does not deal with the event itself: the software does. (The kernel can hold interrupts back for a short time, during delicate work.)

### Example: a key press

1. The keyboard sends a number for the key, the **scan code**. The keyboard controller, a chip in the computer, stores it and raises its IRQ.
2. The interrupt controller sends the interrupt number to the CPU.
3. The CPU saves its state, and finds the keyboard handler through idtr and the IDT.
4. The handler reads the scan code from the controller, which is then free for the next key. (On a classic PC, a special instruction, `in`, does this.)
5. The handler gives the key to the program that waits for it.
6. `iret`: the interrupted program continues.

### Talking to devices: MMIO and DMA

A device has small registers of its own. With **memory-mapped I/O** (MMIO), some physical addresses do not lead to RAM, but to a register in a device. The CPU uses ordinary `mov` instructions. For example, the kernel gives orders to a modern disk controller like this. (In C, such addresses need `volatile`.)

An order is a few bytes. But a disk read can be millions, and copying them all would keep the CPU busy. With **DMA** (direct memory access), the device copies the data to RAM **by itself**.

**Rule.** MMIO: the **CPU** moves the bytes, a few at a time. DMA: the **device** moves the bytes, and raises an interrupt at the end.

**Example: a program reads a file, and the data is not in RAM yet.**

1. The program calls `read`. This makes a **system call** (see below), and the CPU enters the kernel.
2. The kernel writes the order to the disk controller's registers with MMIO: *read*, *this block*, *put it at this RAM address*.
3. The disk is slow. So the kernel lets this process wait, and runs another one. This is a **context switch**.
4. The disk controller copies the data to **RAM** (not to the CPU) with DMA.
5. The controller raises an **interrupt**: finished.
6. The handler marks the first process as ready to run. Later it runs, and `read` returns.

### Exceptions: when the program itself causes it

Sometimes the running instruction itself needs the OS: it divides by zero, or touches a page that is not in RAM. Such an event is called an **exception**. It uses the same path: a number, the IDT, a handler.

- **Asynchronous** = from outside, at any time. These are interrupts.
- **Synchronous** = caused by the current instruction. These are exceptions, and there are three kinds: trap, fault and abort.

| Kind | Cause | Continues at | Examples |
|---|---|---|---|
| **interrupt** | a device | the **next** instruction | key press, timer, disk finished |
| **trap** | the program, *on purpose* | the **next** instruction | system call, breakpoint in a debugger |
| **fault** | a problem that can *perhaps be repaired* | the **same** instruction again, or the program ends | page fault, forbidden access, division by zero |
| **abort** | a serious error, *no repair* | nowhere | broken memory hardware |

**Why "same" for a fault and "next" for a trap?** Take `mov (%rdi), %eax` with a page fault. Nothing was loaded yet, so after the repair the `mov` must run again. But a system call has done its work. Running it again would do it twice.

**Watch out.** Some people say "interrupt" for all four. Ask: did the *current instruction* cause it? If yes, was it *on purpose*?

### System calls

A program may not touch the disk or the screen itself. It must ask the kernel. A **system call** is such a request, and it is a trap.

**Method on x86-64 Linux.** Put the *number* of the service in `%rax` and the arguments in `%rdi`, `%rsi`, `%rdx`, and so on. Then execute `syscall`. The result comes back in `%rax`.

```asm
        mov  $1, %eax            # service number 1 = write
        mov  $1, %edi            # 1st argument: 1 = the output, normally the screen
        lea  msg(%rip), %rsi     # 2nd argument: address of the text
        mov  $3, %edx            # 3rd argument: number of bytes
        syscall                  # enter the kernel: prints "Hi" and a new line
```

(`msg` is a label in front of the 3 bytes "Hi\n".) In C, the library function `write` does this for you.

Older 32-bit programs use `int $0x80`, which goes through the IDT. The newer `syscall` takes the kernel's address from a special CPU register instead.

### Page fault or segmentation fault?

A page fault is a *question* from the hardware. A segmentation fault is one possible *answer* from the OS: "you had no right to do this". The process gets a message called `SIGSEGV`, and normally ends.

- You use a new page of the heap for the first time. Page fault. The access is legal, so the OS provides a frame. All is well.
- `*p = 1;` with p = NULL. Nothing at address 0 belongs to the program: segmentation fault.
- You write to the text constant `"abc"`. The page exists, but it is read-only: segmentation fault.

**Watch out.** The MMU checks whole **pages**, not arrays. With `int a[10]`, the line `a[10] = 0` is wrong, but it usually hits the same page. The MMU sees nothing, so the bug can stay hidden.

### Check yourself

1. Interrupt, trap, fault or abort? (a) The program runs `syscall`. (b) A network packet arrives. (c) The program touches a page that is on the disk.
2. After which of these does the *same* instruction run again?
3. With DMA, who copies the data to RAM? How does the CPU learn that it is finished?

**Answers**

1. (a) Trap. (b) Interrupt. (c) Fault.
2. (c).
3. The device. It raises an interrupt.

---

## 10. User mode and kernel mode

### Two modes

If every program could change the page tables, the protection from part 7 would be worth nothing. So the CPU has two modes:

- **Kernel mode** (or supervisor mode): everything is allowed. The **kernel**, the central part of the OS, runs here.
- **User mode**: some instructions and some memory are forbidden. All normal programs run here.

Instructions that work only in kernel mode are called **privileged**. Examples: change the page table base register, change idtr, turn interrupts off, stop the CPU. If a user program tries one, the CPU raises a fault.

### Where is the mode stored?

**Rule.** In the **CPU** itself. Not in RAM, not on the stack, not in the page table.

On x86, it is the low two bits of the register `%cs`. They are called the **current privilege level** (CPL): **0** = kernel mode, **3** = user mode. A normal Linux program that reads `%cs` finds `0x33` = `0011 0011`. The low two bits are `11` = 3.

A program can *read* these bits, but the hardware does not let it write a 0 there.

### What switches the mode?

| Direction | What does it |
|---|---|
| user → kernel | an interrupt, an exception or a system call |
| kernel → user | a special return instruction, such as `iret` |

This is safe, because when the mode becomes "kernel", the PC is set *at the same moment* to an address that the kernel has chosen. So a program can never run its *own* code in kernel mode.

### What protects the kernel's memory?

**Rule.** The **MMU**. At every access, it compares the permission bits in the page table entry with the mode and the kind of access.

Example: a normal program reads `0x3A0` on the computer from part 7. That is page `0xE`.

1. The **CPU** knows the mode: user.
2. The **page table entry** says: kernel only.
3. The **MMU** compares the two, stops the access, and raises a fault.
4. The **kernel** handles the fault, and normally ends the program with `SIGSEGV`.

**Watch out.** The interrupt handler is not the protection. It only runs *after* the MMU has stopped the access.

### Switching between processes: the minimum

One CPU core can run many processes by switching quickly between them. This is **timesharing**. A **context switch** from process P to process Q:

1. The **timer**, a clock device, raises an interrupt. The hardware saves P's PC, and jumps to the kernel.
2. The kernel saves P's other registers in memory.
3. The kernel chooses Q. It sets the page table base register to Q's page table, and loads Q's registers.
4. The kernel returns to user mode, at Q's saved PC. Q continues where it was stopped.

Without the timer, a program in an endless loop would keep the CPU for ever.

What must the *hardware* do, at the very least? The jump to the handler **overwrites the PC**, so no software could save the old one in time. The other registers still hold P's values when the handler starts, so software can save them.

**Rule.** The minimum hardware support for context switching: **at an interrupt, save the PC of the running process.** (Real CPUs also save a little more, such as the flags and the mode.)

### Check yourself

1. Why can a program not use `syscall` to run its own code in kernel mode?
2. `%cs` holds `0x10`. Which mode is it?

**Answers**

1. The CPU jumps to an address that the kernel chose, not the program.
2. `0x10` = `0001 0000`. The low two bits are `00`: kernel mode.

---

## 11. Booting

### The problem

RAM is empty after power on, and the OS is on the disk. To read the disk, you need a program. Where does the *first* program come from?

From a chip on the motherboard (the main circuit board), which keeps its contents without power. The program in it is called the **firmware**. The old kind is **BIOS**, the new kind **UEFI**. **Booting** is a chain, where each step starts the next.

### Step by step

1. **Power.** The power supply checks itself. When the voltage is stable, it sends the signal **power good**.
2. **Firmware.** The CPU starts with a fixed address in its PC. This address leads to the firmware.
3. **POST** ("power-on self-test"). The firmware tests the CPU, the memory, the keyboard and the disks. If something important is broken, it stops with a message or a beep.
4. **Boot device.** The firmware goes through a list, for example first USB, then disk. It takes the first device that it can start from.
5. **Boot loader.** The firmware loads a small program from that device into RAM, and starts it. On Linux this is often **GRUB**.
6. **Kernel.** The boot loader finds the kernel on the disk, **puts it in RAM**, and starts it.
7. **The kernel prepares.** It sets up page tables, fills the IDT and sets idtr. It starts the **drivers**, the code that controls the devices.
8. **First process.** The kernel starts the first user process, on most Linux systems **systemd**. It runs in user mode, and starts everything else, up to the login.

### Firmware or boot loader?

| | Firmware (BIOS/UEFI) | Boot loader (such as GRUB) |
|---|---|---|
| Where is it stored? | in a chip on the motherboard | on the disk or USB stick |
| Main job | test the hardware, start the boot loader | **put the kernel in RAM and start it** |

**Watch out.** "What puts the operating system in RAM?" Normally the **boot loader**. The firmware only loads the boot loader, and POST is only a test.

**An older detail: the MBR.** With BIOS, the boot loader begins in the first 512 bytes of the disk, the **master boot record**: 446 bytes of code + 64 bytes for the table of disk parts (partitions) + 2 bytes that say "you can boot from me" (`0x55 0xAA`). This code loads the rest. UEFI reads the boot loader from an ordinary file instead.

### Check yourself

1. Put in order: kernel, POST, boot loader, systemd, power good.

**Answers**

1. Power good, POST, boot loader, kernel, systemd.

---

## All the rules in short

**Gates**

- Above the threshold = 1, below = 0. Series = AND, parallel = OR. Relay → vacuum tube → transistor.

| A B | AND | OR | XOR | NAND | NOR |
|---|---|---|---|---|---|
| 0 0 | 0 | 0 | 0 | 1 | 1 |
| 0 1 | 0 | 1 | 1 | 1 | 0 |
| 1 0 | 0 | 1 | 1 | 1 | 0 |
| 1 1 | 1 | 1 | 0 | 0 | 0 |

- More bits: one column at a time. `1100` and `1010`: AND `1000`, OR `1110`, XOR `0110`, NAND `0111`, NOR `0001`.
- A small circle = NOT. Order: `!`, then `&`, then `^`, then `|`.

**Reading a circuit**

- Name each wire, write its expression, fill one column per wire. n inputs: 2^n rows.
- One different row: not equal. Equal: all rows agree.
- `X | (X & Y)` = X. `X & (X | Y)` = X. `X | (!X & Y)` = `X | Y`. `X & (!X | Y)` = `X & Y`.
- `(X & Y) | (X & Z)` = `X & (Y | Z)`. `(X | Y) & (X | Z)` = `X | (Y & Z)`.
- `!(X & Y)` = `!X | !Y`. `!(X | Y)` = `!X & !Y`.

**Circuits that compute** (no loops, no memory)

- Equal: `(a & b) | (!a & !b)`. MUX: `(s & a) | (!s & b)`. k control bits choose between 2^k inputs. DMUX: one input to one of several outputs.
- Half adder: `sum = a ^ b`, `carry = a & b`.
- Full adder: `sum = a ^ b ^ cin`, `cout = (a & b) | (cin & (a ^ b))`. Ripple carry: each cout is the next cin.
- Subtract: flip b, first carry-in = 1. The ALU computes everything, and a MUX chooses.

**Circuits that remember** (feedback)

- NOR latch: 0 0 holds, S = 1 sets, R = 1 resets, 1 1 not allowed. NAND latch: 1 1 holds, and a 0 acts.
- D latch: C = 1, Q follows D. C = 0, Q holds.
- Register: loads at the rising edge, holds the rest of the time.
- Accumulator: Load = 1 stores In. Load = 0 stores old Out + In.
- Register file: number = address. Read at any time, write at the rising edge.

**The von Neumann machine**

- Processing unit (ALU, registers), control unit (PC, IR), memory, input, output.
- Buses: address (where), control (read or write), data (the value).
- Fetch (IR = memory at PC, move PC forward), decode, execute, write back.
- PC = address of the *next* instruction. IR = the *current* instruction. A jump writes to PC.

**Virtual memory** (n-bit virtual address, m-bit physical address, pages of 2^k bytes)

- Offset (VPO = PPO): k bits, unchanged. VPN: n - k bits. PPN: m - k bits.
- One page table per process, in RAM, with 2^(n - k) entries. Number of frames: 2^(m - k).
- Smallest entry: 1 + (m - k) bits, plus other bits. Entry p is at PTBR + p × entry size.
- Translate: write binary, cut off k bits, look up the VPN. Valid = 0: page fault. Valid = 1: frame number, then the offset.
- Offset in hex digits: 2 for 256-byte pages, 3 for 4 KiB pages.
- By default, processes share none of their memory.

**Page faults, LRU, TLB**

- Legal? → free frame, or evict a victim (dirty: write it to disk first) → load the page → update the table → **same** instruction again.
- Queue, front on the left. Hit: move to the back. Fault: evict the front, add at the back.
- A write sets the dirty bit. It does not affect hit or fault.
- TLB with 2^i sets: index = low i bits of the VPN, tag = the rest. Hit = same tag **and** valid. The ways do not change the split.
- A TLB miss is not a page fault: look in the page table.

**Interrupts and exceptions**

- Device → IRQ → interrupt controller → number n → CPU → idtr → IDT entry n → handler → `iret`.

| Kind | Cause | Continues at |
|---|---|---|
| interrupt | a device (asynchronous) | next instruction |
| trap | on purpose, such as a system call | next instruction |
| fault | perhaps repairable, such as a page fault | same instruction, or the program ends |
| abort | no repair | nowhere |

- MMIO: device registers at physical addresses, and the CPU moves the bytes. DMA: the device copies to RAM, then interrupts.
- System call: number in `%rax`, arguments in `%rdi %rsi %rdx`, then `syscall`.
- Page fault: the hardware asks. Segmentation fault: the OS says "not allowed".

**Modes**

- The mode is in the CPU (`%cs`, low two bits: 0 = kernel, 3 = user). The permissions are in the page table. The MMU checks them.
- Into the kernel: interrupt, exception, system call, always to an address the kernel chose. Back: `iret`.
- Minimum hardware for a context switch: save the PC at an interrupt.

**Booting**

- Power good → firmware (BIOS/UEFI) → POST → boot device → boot loader → kernel in RAM → systemd.
- The **boot loader** puts the kernel in RAM.
