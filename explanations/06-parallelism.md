# Parallelism in hardware, explained from scratch

This text builds on [Computer architecture](03-architecture.md) ("the third text"), [Concurrency](04-concurrency.md) ("the fourth text"), [Locality and caches](05-locality.md) ("the fifth text") and [Making image code fast](lab-3-prflab.md) ("the lab text"). It starts with an assembly line. It ends with you drawing, cycle by cycle, what a processor does.

**Contents**

1. [Where can things happen at the same time?](#1-where-can-things-happen-at-the-same-time)
2. [Pipelining and the clock](#2-pipelining-and-the-clock)
3. [Five stages and the pipeline table](#3-five-stages-and-the-pipeline-table)
4. [Data hazards](#4-data-hazards)
5. [Control hazards](#5-control-hazards)
6. [Complete pipeline tables](#6-complete-pipeline-tables)
7. [Branch predictors](#7-branch-predictors)
8. [More than one instruction per cycle](#8-more-than-one-instruction-per-cycle)
9. [SIMD in brief](#9-simd-in-brief)
10. [Why several cores?](#10-why-several-cores)
11. [Several caches, one memory](#11-several-caches-one-memory)
12. [Two threads on one core, and GPUs](#12-two-threads-on-one-core-and-gpus)
13. [Amdahl's law](#13-amdahls-law)
14. [All the rules in short](#all-the-rules-in-short)

Short of time? Learn parts 3 to 6 first. Drawing a pipeline table is a typical exam task.

---

## 1. Where can things happen at the same time?

A kitchen must make 100 sandwiches. Nobody can move their hands faster. But one person can cut while the next one adds cheese (an assembly line). A wide knife can cut eight breads at once. And there can be more cooks. A computer does all three:

```text
instruction level    several INSTRUCTIONS of one thread are in progress at once
                        pipelining (parts 2 to 7), superscalar (part 8)

data level           one instruction works on several VALUES
                        SIMD (part 9)

thread level         several THREADS run at once
                        multicore (parts 10, 11), hyperthreading and GPUs (part 12)
```

**Who must do something?** Instruction-level parallelism (ILP) is free: the hardware finds it. For SIMD, the compiler or you must choose special instructions. For threads, somebody must *write* a program with several threads.

### Check yourself

1. Which level is it? (a) One instruction adds 8 pairs of `int`s. (b) The CPU fetches one instruction while it executes another. (c) Four cores each sum a quarter of an array.

**Answers**

1. (a) Data. (b) Instruction. (c) Thread.

---

## 2. Pipelining and the clock

### Latency and throughput

The [laundry in the lab text](lab-3-prflab.md#the-laundry) showed the idea: while load 1 is in the dryer, load 2 can be washed. Two words describe the speed:

- **Latency**: the time for *one* instruction, from start to end.
- **Throughput**: how many instructions are finished *per second*.

**Rule.** Pipelining improves the **throughput**. The latency of one instruction does *not* get better. It usually gets a little worse.

### What decides the clock period

Remember from the [third text](03-architecture.md#the-clock-and-the-register): gates compute, and at each clock edge a register stores the result. Say that all the work for one instruction takes 240 **ps** (picoseconds, 1000 ps = 1 nanosecond). Storing into a register takes 20 ps, the **register delay**.

Now cut the work into three equal **stages**, with a register after each. This **pipeline register** holds the half-finished instruction, so that the stage is free for the next one.

```text
no pipeline:   [ ---------- 240 ---------- ][20]                 one cycle = 260 ps

3 stages:      [ -- 80 -- ][20][ -- 80 -- ][20][ -- 80 -- ][20]   one cycle = 100 ps
```

| | No pipeline | 3 stages |
|---|---|---|
| clock period | 240 + 20 = 260 ps | 80 + 20 = **100 ps** |
| throughput | 1 / 260 ps = 3.8 billion per second | 1 / 100 ps = **10 billion** per second |
| latency | 260 ps | 3 × 100 = **300 ps** |

The instruction now passes three registers instead of one. That is why the latency grows.

**Rule.**

```text
clock period = slowest stage + register delay
throughput   = 1 / clock period                  (best case: one instruction per cycle)
latency      = number of stages × clock period
```

**Handy:** 1000 divided by the period in ps gives billions of instructions per second (**GIPS**).

### Limit 1: stages of unequal length

All stages share one clock, so everybody waits for the slowest one.

**Example.** Four stages need 200, 150, 250 and 150 ps. The register delay is 20 ps.

1. Without a pipeline: 200 + 150 + 250 + 150 + 20 = 770 ps. Throughput 1000 / 770 = 1.3 GIPS.
2. With a pipeline, the slowest stage has 250 ps. Period: 250 + 20 = **270 ps**.
3. Throughput: 1000 / 270 = **3.7 GIPS**. That is 2.9 times as much, not 4 times.
4. Latency: 4 × 270 = **1080 ps**.

**What should we improve?** Only the slowest stage. Cut the 250 ps into two stages of 125. Now 200 is the slowest: 200 + 20 = 220 ps, 4.5 GIPS. Splitting a 150 ps stage instead would change nothing: the period stays 270.

**Watch out.** Do not use the average or the sum of the stages.

### Limit 2: too many stages

If shorter stages are better, why not a hundred? Because the register delay does not shrink. Here are 600 ps of work in equal stages, with a register delay of 30 ps:

| Stages | Period | Throughput | Latency | Part of the period used by the register |
|---|---|---|---|---|
| 1 | 630 ps | 1.6 GIPS | 630 ps | 5% |
| 3 | 230 ps | 4.3 GIPS | 690 ps | 13% |
| 6 | 130 ps | 7.7 GIPS | 780 ps | 23% |
| 20 | 60 ps | 16.7 GIPS | 1200 ps | **50%** |

From 6 to 20 stages, the throughput grows only 2.2 times. Also, a longer pipeline loses more work when it guessed wrong (part 5), and a faster clock needs more power. Real processors have roughly 10 to 20 stages.

### Check yourself

1. Three stages need 90, 140 and 110 ps. The register delay is 10 ps. Find period, throughput and latency. Which stage would you split?

**Answers**

1. 140 + 10 = 150 ps. 1000 / 150 = 6.7 GIPS. 3 × 150 = 450 ps. Split the one with 140 ps.

---

## 3. Five stages and the pipeline table

### The stages

The third text had [four steps](03-architecture.md#the-instruction-cycle). Our pipeline has five, because data memory gets a stage of its own:

| Stage | Name | What happens |
|---|---|---|
| **F** | fetch | read the instruction from memory, at the address in PC |
| **D** | decode | find out what it is, and **read its registers** |
| **E** | execute | the ALU computes. For a jump with a condition: is the condition true? |
| **M** | memory | **read or write data memory** |
| **W** | write back | **write the result** into the register |

**Rule.** **Every** instruction goes through all five stages, one cycle each, even if it has nothing to do in some of them. An `add` still spends a cycle in M. (Some books let instructions skip stages. We do not.)

### The table

**Rule.** One **row per cycle**, one column per stage. In each field stands the *number of the instruction* that is in this stage in this cycle, and has finished it when the cycle ends. From row to row, everything moves one place to the right, and a new instruction enters F.

Four instructions that do not disturb each other:

```text
cycle   F  D  E  M  W
  1     1  .  .  .  .
  2     2  1  .  .  .
  3     3  2  1  .  .
  4     4  3  2  1  .
  5     .  4  3  2  1
  6     .  .  4  3  2
  7     .  .  .  4  3
  8     .  .  .  .  4
```

- A **dot** means "nothing": before the start, or after the end.
- A **dash** `-` will mean a *bubble*, a gap inside the pipeline (part 4).
- Read row 4: instruction 4 is fetched, 3 is decoded, 2 is executed, 1 is in M.
- To check: without waiting, each instruction runs down a diagonal.

**How cycles are counted.** The first instruction is in F in **cycle 1**, not 0. Exams may want the cycle in **hexadecimal**, so all our tables count in hex: after 9 come A, B, C, D, E, F, and then 10, which is sixteen.

**Rule.** Without waiting, instruction n is in F in cycle **n** and in W in cycle **n + 4**. So N instructions need **N + 4** cycles. Here 4 + 4 = 8.

### What we assume

Unless we say otherwise, all tables in this text use these rules:

- five stages, and one new instruction per cycle
- **forwarding** (part 4)
- a branch is decided at the end of E, and the return address of `ret` is known at the end of M (part 5)
- the branch predictor always says **not taken** (part 5)
- memory always answers within one cycle

**Watch out.** An exam question may say something else: no forwarding, or a predictor that says "taken". Read this first and write it down. The method stays the same, but the numbers change.

### Check yourself

1. How many cycles do 12 undisturbed instructions need, in decimal and in hex?
2. In which stage is instruction 6 in cycle 9, if nothing waits?

**Answers**

1. 12 + 4 = 16 = `0x10`.
2. F in 6, D in 7, E in 8, **M in 9**.

---

## 4. Data hazards

### Dependency and hazard

You write "x = 5" on a note, and a friend brings it to the board. Your colleague looks at the board *before* the friend gets there, and sees the old value. The same can happen in a pipeline:

```asm
1        mov  $4, %ecx
2        add  %ecx, %edx
```

Instruction 1 writes `%ecx` in W, in cycle 5. But 2 reads its registers in D, in cycle 3. It would read the *old* value.

- A **data dependency** is a fact about the *program*: one instruction needs the result of an earlier one. This kind is called **RAW**, *read after write*.
- A **data hazard** is a problem in the *pipeline*: the value would be read too early.

**Rule.** Every data hazard comes from a dependency, but not every dependency is a hazard. If the two instructions are far enough apart, the value is there in time.

### Without forwarding: wait

The simple solution is a **stall**: instruction 2 waits in D until the value can be read. The stage in front of it gets nothing to do. This gap is called a **bubble**. It moves through the pipeline like an instruction that does nothing.

```text
cycle   F  D  E  M  W
  1     1  .  .  .  .
  2     2  1  .  .  .
  3     .  2  1  .  .
  4     .  2  -  1  .     2 waits in D
  5     .  2  -  -  1     1 writes %ecx, and 2 can read it now
  6     .  .  2  -  -
  7     .  .  .  2  -
  8     .  .  .  .  2
```

A register that is written in a cycle can be read in the same cycle. So 2 leaves D after cycle 5. Two bubbles: 2 + 4 + 2 = 8 cycles.

**Rule.** Without forwarding, an instruction that needs the result of the one **directly before** it waits **2** cycles. With one other instruction in between, it waits 1. With two or more, 0.

### Forwarding

But the 4 is known already when instruction 1 leaves **E**, at the end of cycle 3. It is only not in the register yet. So tell your colleague "x is 5" directly, without the board.

**Forwarding** (or **operand forwarding**) is extra wires that bring a result straight to the instruction that needs it.

```text
cycle   F  D  E  M  W
  1     1  .  .  .  .
  2     2  1  .  .  .
  3     .  2  1  .  .     the end of E: the 4 is known
  4     .  .  2  1  .     2 gets it through the wire
  5     .  .  .  2  1
  6     .  .  .  .  2
```

**Rule.** With forwarding, a *calculated* result can be used by the next instruction with **0** bubbles. This also holds for the [flags](01-assembly.md#flags): `cmp` and then `je` needs no waiting.

### Load/use: what forwarding cannot do

A **load** is a `mov` *from* memory. Its value arrives at the end of **M**, one stage later than a calculated value.

```asm
1        mov  (%rdi), %eax       # load
2        add  %eax, %ecx         # uses %eax
3        mov  $7, %edx
```

When 1 has finished E, only the *address* is known. The value is there one cycle later. So 2 must wait one cycle:

```text
cycle   F  D  E  M  W
  1     1  .  .  .  .
  2     2  1  .  .  .
  3     3  2  1  .  .     load 1 in E, its user 2 in D
  4     3  2  -  1  .     load in M: bubble in E, F and D stay
  5     .  3  2  -  1     2 gets the value by forwarding
  6     .  .  3  2  -
  7     .  .  .  3  2
  8     .  .  .  .  3
```

**Rule (load/use hazard).** If the instruction **directly after** a load uses the loaded register, there is **1 bubble**. It appears **in E**, in the cycle when the load is in **M**. In that cycle, F and D stay as they were.

**Watch out.**

- Only the *next* instruction counts. With another one in between, there is no bubble.
- `mov %eax, (%rsi)` writes *to* memory. It is a **store**, not a load. But it *uses* `%eax` and `%rsi`. Directly after a load of one of them, it must wait, like any other user.
- An *address* is a use too: `mov (%rdi), %rax` and then `mov (%rax), %ecx` is load/use.
- Without forwarding, *every* use directly after costs 2, load or not.

### Check yourself

1. With forwarding, how many bubbles? (a) `mov $1, %eax`, `add %eax, %ecx`. (b) `mov (%rsi), %eax`, `add $1, %edx`, `add %eax, %ecx`. (c) `mov (%rsi), %eax`, `mov %eax, (%rdi)`.
2. The same three without forwarding?

**Answers**

1. (a) 0. (b) 0, another instruction stands in between. (c) 1.
2. (a) 2. (b) 1. (c) 2.

---

## 5. Control hazards

### Which way?

```asm
1        cmp  $10, %eax
2        jg   BIG
3        add  $1, %eax           # if we do not jump
4        add  $2, %eax
5  BIG:  sub  $10, %eax          # if we jump
```

One cycle after the fetch of 2, the pipeline wants to fetch again. 3 or 5? The answer is known only when 2 has finished **E**, two cycles after its fetch. This is a **control hazard**: we do not know which instruction comes next.

A jump with a condition is a **branch**. It is **taken** if it jumps, and **not taken** if the program goes on with the next line. If we always waited, *every* branch would cost 2 cycles, and in typical code roughly every fifth instruction is a jump.

### Guess, and repair if needed

So the processor **predicts** the branch, and fetches from the guessed place at once. The two simplest predictors never change their mind:

- always **not taken** (also "predicts false"): go on with the line *below*
- always **taken**: go on at the *target* of the jump

**Rule.**

- **Right guess:** 0 bubbles.
- **Wrong guess** (**misprediction**): two wrong instructions are already in F and D. They are wiped out (**flushed**). This gives **2 bubbles, in D and E**, in the cycle when the branch is in **M**. In that same cycle, the right instruction is in **F**.

In our example, the predictor says "not taken", but the jump is taken:

```text
cycle   F  D  E  M  W
  1     1  .  .  .  .
  2     2  1  .  .  .
  3     3  2  1  .  .     guess: not taken, so fetch 3
  4     4  3  2  1  .     2 finishes E. The guess was wrong!
  5     5  -  -  2  1     3 and 4 are wiped, 5 is fetched
```

Is it safe to throw 3 and 4 away? Yes. They have not reached M or W, so they have changed no memory and no register.

**Watch out.** It is the *wrong guess* that costs 2, not the jump. With a predictor that says "taken", the jump that does *not* happen costs 2.

### jmp, call and ret

**Rule.** `jmp` and `call` always go to the same known place. The next fetch is the target: **0 bubbles**.

`ret` is different. The return address lies on the stack, [in memory](02-c.md#call-and-ret-finding-the-way-back). So it is known only after **M**. A function can be called from many places, so our pipeline does not guess. It waits.

**Rule (ret hazard).** `ret` costs **3 bubbles**. They enter at **F**, in the three cycles after `ret` was in F. When `ret` is in W, the right instruction is in F.

```text
cycle   F  D  E  M  W
  1     1  .  .  .  .
  2     -  1  .  .  .
  3     -  -  1  .  .
  4     -  -  -  1  .     the address arrives
  5     2  -  -  -  1     2, the instruction at the return address
```

(Large modern CPUs remember the last `call`s and guess the return address after all.)

### The numbers to know

| Situation, with forwarding | Bubbles | Where and when |
|---|---|---|
| result of a calculation, used by the next instruction | 0 | |
| **load, used by the next instruction** | **1** | in E, when the load is in M |
| load, used later | 0 | |
| branch guessed right, `jmp`, `call` | 0 | |
| **branch guessed wrong** | **2** | in D and E, when the branch is in M |
| **`ret`** | **3** | in F, when `ret` is in D, in E and in M |

**Why 1, 2, 3?** Ask when the missing thing is known. A loaded value comes one stage later than a calculated one: 1. The direction of a branch is known after E, two stages after F: 2. The return address is known after M, three stages after F: 3.

### Check yourself

1. The predictor always says "taken". A `jne` at the end of a loop runs 8 times and jumps back 7 times. How many bubbles?
2. Why are the wrongly fetched instructions harmless?

**Answers**

1. One wrong guess, the last time: 2 bubbles.
2. They are flushed before they reach M or W.

---

## 6. Complete pipeline tables

This is the most important skill in this text.

### The method

1. **Conditions.** Is there forwarding? Which predictor?
2. **Order.** Follow the program with its real values, and write down the instructions in the order they *run*. For each branch, note if the guess is right or wrong.
3. **Rows.** Row 1 has instruction 1 in F. Before each new row, look at the *last* row, and take the **first** line that fits:

| In the last row | The new row |
|---|---|
| a **load in E**, and its **user in D** | F and D stay, bubble in E, the rest moves on |
| a **wrongly guessed branch in E** | right instruction in F, bubbles in D and E, the rest moves on |
| a **`ret` in F, D or E** | bubble in F, the rest moves on |
| none of these | everything moves on, and the next instruction (as guessed) enters F |

4. **Check the total:**

```text
cycles = N + 4 + bubbles
```

N counts the instructions that are *completed*. In a loop, each round counts again. Flushed instructions do not count. If the last instruction is a `ret`, its bubbles come behind it. They do not count, and we leave them out of the table.

### Table 1: straight code

```asm
1        mov  $5, %ecx
2        mov  (%rdi), %eax       # load
3        add  %ecx, %eax         # uses %eax and %ecx
4        mov  4(%rdi), %edx      # load
5        add  $1, %ecx
6        add  %edx, %eax         # uses %edx
```

```text
cycle   F  D  E  M  W
  1     1  .  .  .  .
  2     2  1  .  .  .
  3     3  2  1  .  .
  4     4  3  2  1  .     load 2 in E, its user 3 in D
  5     4  3  -  2  1     load/use: 3 and 4 wait, bubble in E
  6     5  4  3  -  2
  7     6  5  4  3  -
  8     .  6  5  4  3     load 4 in E, but D holds 5: fine
  9     .  .  6  5  4
  A     .  .  .  6  5
  B     .  .  .  .  6
```

- 3 needs `%ecx` from 1. That is a calculated value, so it is forwarded.
- 3 needs `%eax` from the load directly before it: 1 bubble.
- 6 needs `%edx` from the load 4, but 5 stands in between: no bubble.
- Check: 6 + 4 + 1 = 11 = `0xB`.

**Can we avoid the bubble?** Swap 3 and 4. Now each load has another instruction between it and its user. The result is the same, and it takes 10 cycles. Compilers do this for you.

### Table 2: a branch, guessed right and wrong

```asm
1        mov  (%rdi), %eax
2        cmp  $10, %eax
3        jg   BIG
4        add  $1, %eax
5        jmp  END
6  BIG:  sub  $10, %eax
7  END:  mov  %eax, (%rdi)
```

**The number in memory is 5.** 5 > 10 is false, so the branch is not taken, as guessed. Order: 1 2 3 4 5 7.

```text
cycle   F  D  E  M  W
  1     1  .  .  .  .
  2     2  1  .  .  .
  3     3  2  1  .  .     load 1 in E, its user 2 in D
  4     3  2  -  1  .     load/use
  5     4  3  2  -  1
  6     5  4  3  2  -     branch 3 in E: guess right
  7     7  5  4  3  2     5 is a jmp: 7 comes at once
  8     .  7  5  4  3
  9     .  .  7  5  4
  A     .  .  .  7  5
  B     .  .  .  .  7
```

6 + 4 + 1 = 11 = `0xB`.

**The number is 15.** The branch is taken. The guess is wrong. Order: 1 2 3 6 7.

```text
cycle   F  D  E  M  W
  1     1  .  .  .  .
  2     2  1  .  .  .
  3     3  2  1  .  .
  4     3  2  -  1  .     load/use
  5     4  3  2  -  1
  6     5  4  3  2  -     branch 3 in E: guess wrong
  7     6  -  -  3  2     4 and 5 are wiped, 6 is fetched
  8     7  6  -  -  3
  9     .  7  6  -  -
  A     .  .  7  6  -
  B     .  .  .  7  6
  C     .  .  .  .  7
```

5 + 4 + 1 + 2 = 12 = `0xC`. One instruction *fewer*, but one cycle *more*. Up to cycle 6, both tables are equal: the processor does not know yet that its guess is wrong.

**With a predictor that says "taken"**, everything is turned around. After 3 it fetches 6. For 15 that is right: 5 + 4 + 1 = 10 cycles. For 5 it is wrong: 6 + 4 + 1 + 2 = 13 cycles.

### Table 3: a loop

```asm
1        mov  $2, %ecx           # two rounds
2        mov  $0, %eax
3  L:    add  %ecx, %eax
4        sub  $1, %ecx           # sets the flags
5        jne  L                  # back, if %ecx is not 0
6        add  $10, %eax
7        mov  %eax, (%rsi)
8        ret
```

The branch 5 is taken after round 1, and not taken after round 2. Order: 1 2 3 4 5 3 4 5 6 7 8, so N = 11.

**Predictor: not taken.** It is wrong after round 1.

```text
cycle   F  D  E  M  W
  1     1  .  .  .  .
  2     2  1  .  .  .
  3     3  2  1  .  .
  4     4  3  2  1  .
  5     5  4  3  2  1
  6     6  5  4  3  2
  7     7  6  5  4  3     branch 5 in E: guessed 6, should be 3
  8     3  -  -  5  4     6 and 7 are wiped, 3 is fetched
  9     4  3  -  -  5
  A     5  4  3  -  -
  B     6  5  4  3  -
  C     7  6  5  4  3     branch 5 again: this time 6 is right
  D     8  7  6  5  4
  E     .  8  7  6  5
  F     .  .  8  7  6
 10     .  .  .  8  7
 11     .  .  .  .  8
```

**Predictor: taken.** It is wrong after round 2, when the loop ends.

```text
cycle   F  D  E  M  W
  1     1  .  .  .  .
  2     2  1  .  .  .
  3     3  2  1  .  .
  4     4  3  2  1  .
  5     5  4  3  2  1
  6     3  5  4  3  2
  7     4  3  5  4  3     branch 5 in E: 3 was right
  8     5  4  3  5  4
  9     3  5  4  3  5
  A     4  3  5  4  3     branch 5 again: guessed 3, should be 6
  B     6  -  -  5  4     3 and 4 are wiped, 6 is fetched
  C     7  6  -  -  5
  D     8  7  6  -  -
  E     .  8  7  6  -
  F     .  .  8  7  6
 10     .  .  .  8  7
 11     .  .  .  .  8
```

Both need 11 + 4 + 2 = 17 = `0x11` cycles. (The number names the *line of the program*, not the round. So the same number can stand in one row twice.)

They are equal only because the loop is so short. With 100 rounds, N = 2 + 3 × 100 + 3 = 305:

| Predictor | Wrong guesses | Cycles |
|---|---|---|
| not taken | 99 | 305 + 4 + 198 = **507** |
| taken | 1 | 305 + 4 + 2 = **311** |

**Rule.** For a branch at the **end** of a loop, "taken" is the good guess. If the exit test is at the **top** (`je` out of the loop), "not taken" is the good guess.

### Table 4: call and ret

```asm
1        mov  $3, %edi
2        call f
3        mov  %eax, (%rsi)
4        ret
5  f:    lea  1(%rdi), %eax
6        ret
```

Order: 1 2 5 6 3 4.

```text
cycle   F  D  E  M  W
  1     1  .  .  .  .
  2     2  1  .  .  .
  3     5  2  1  .  .     after the call comes 5 at once
  4     6  5  2  1  .
  5     -  6  5  2  1     ret in D
  6     -  -  6  5  2     ret in E
  7     -  -  -  6  5     ret in M: the address is read
  8     3  -  -  -  6     back in main
  9     4  3  -  -  -
  A     .  4  3  -  -
  B     .  .  4  3  -
  C     .  .  .  4  3
  D     .  .  .  .  4
```

6 + 4 + 3 = 13 = `0xD`. (4 is a `ret` too, but it is the last instruction.)

### In which cycle is the first bubble?

You do not always need the whole table.

**Rule.** As long as there was no bubble, the n-th instruction *fetched* is in F in cycle n. So find the first problem in the order of fetching:

| First problem, in F in cycle n | First bubble in cycle |
|---|---|
| load, and the next instruction uses it | **n + 3** |
| wrongly guessed branch | **n + 3** |
| `ret` | **n + 1** |

**Why n + 3?** In F in cycle n, D in n + 1, E in n + 2, M in **n + 3**. Both kinds of bubble appear when their instruction is in M.

**Example.** This function adds up `%esi` numbers. Now `%esi` = 1.

```asm
1        xor  %eax, %eax
2  L:    test %esi, %esi
3        je   X
4        mov  (%rdi), %edx
5        add  $4, %rdi
6        add  %edx, %eax
7        dec  %esi
8        jmp  L
9  X:    ret
```

1. **Order:** 1 2 3 4 5 6 7 8, then 2 3, then 9.
2. **Load/use?** After the load 4 comes 5, which does not use `%edx`. 6 does, but it is two away. No bubble.
3. **First `je`:** `%esi` is 1, so it is not taken. Guess right.
4. **`jmp`:** no bubble. So 2 is fetched in cycle 9, and 3 in cycle 10.
5. **Second `je`:** `%esi` is 0, so it is taken. Guess **wrong**. It was in F in cycle 10, so the first bubble is in cycle 10 + 3 = 13 = **`0xD`**.
6. **Which hazard?** A control hazard: a wrongly guessed branch, and not a `ret` hazard.
7. **Total:** N = 11, and 11 + 4 + 2 = 17 = `0x11` cycles.

The last part of the table, as a check:

```text
cycle   F  D  E  M  W
  A     3  2  8  7  6     3 (je) for the second time
  B     4  3  2  8  7
  C     5  4  3  2  8     3 in E: guess wrong
  D     9  -  -  3  2     the first bubbles
  E     .  9  -  -  3
  F     .  .  9  -  -
 10     .  .  .  9  -
 11     .  .  .  .  9
```

**Now swap 5 and 6.** The load 4 *is* directly followed by its user. It is in F in cycle 4, so the first bubble is in cycle **7**, and it is a **load/use hazard**.

**Watch out.**

- Take the problem that comes *first*. A dependency that is forwarded is not the answer.
- Count in the order of *fetching*, not the lines on the paper.
- For the *second* bubble, remember that the first one has moved everything back.
- A `ret` that was fetched by a wrong guess behaves like a `ret` until it is wiped. With a "taken" predictor, 9 is fetched after 3, in cycle 4. So a bubble enters F already in cycle 5. When 3 turns out to be guessed wrong, `ret` and its bubble are wiped too, so this bubble does not count in the total.

### Check yourself

**Program P.** It doubles the larger of two numbers.

```asm
1        mov  (%rdi), %eax
2        mov  (%rsi), %ecx
3        cmp  %ecx, %eax
4        jge  L
5        mov  %ecx, %eax
6  L:    add  %eax, %eax
7        ret
```

1. The numbers are 8 and 3, so `jge` is taken. The predictor says not taken. Draw the table.
2. In which cycle is the first bubble, and which hazard is it?
3. How many cycles does it take for the numbers 3 and 8?
4. Both cases again, with a predictor that says "taken"?

**Program Q.**

```asm
1        mov  $3, %ecx
2  L:    add  %ecx, %eax
3        dec  %ecx
4        jne  L
5        mov  %eax, %edx
```

5. First bubble and total, if the predictor says not taken?
6. The same, if it says taken?

**Answers**

1. 2 is a load, and 3 uses `%ecx`. Then the branch is guessed wrong. Total: 6 + 4 + 1 + 2 = 13 = `0xD`.

```text
cycle   F  D  E  M  W
  1     1  .  .  .  .
  2     2  1  .  .  .
  3     3  2  1  .  .
  4     4  3  2  1  .
  5     4  3  -  2  1
  6     5  4  3  -  2
  7     6  5  4  3  -
  8     6  -  -  4  3
  9     7  6  -  -  4
  A     .  7  6  -  -
  B     .  .  7  6  -
  C     .  .  .  7  6
  D     .  .  .  .  7
```

2. The load 2 is in F in cycle 2, so the bubble is in cycle **5**. Load/use.
3. All 7 instructions and 1 bubble: 7 + 4 + 1 = 12 = `0xC`.
4. For 8 and 3, the guess is right: 6 + 4 + 1 = 11 = `0xB`. For 3 and 8, it is wrong: 7 + 4 + 1 + 2 = 14 = `0xE`.
5. Three rounds: N = 1 + 3 × 3 + 1 = 11. The first `jne` is the 4th fetch, and the guess is wrong: cycle **7**. Two wrong guesses: 11 + 4 + 4 = 19 = **`0x13`**.
6. Only the third `jne` is wrong. It is the 10th fetch: cycle 13 = **`0xD`**. Total 11 + 4 + 2 = 17 = **`0x11`**.

---

## 7. Branch predictors

A wrong guess costs 2 cycles in our pipeline, and very roughly 10 to 20 in a long real one.

A predictor that never changes its mind is called **static**. Over whole programs, "always taken" is still wrong for very roughly 40% of the branches. A **dynamic** predictor does better: it remembers what each branch did before.

We write **T** for taken and **N** for not taken. The branch at the end of a loop with 4 rounds gives T T T N.

### One bit: the same as last time

**Rule (1-bit predictor).** Remember only the last outcome, and guess that it happens again.

The loop runs twice. At the start, the bit says N:

| Branch | 1 | 2 | 3 | 4 | 5 | 6 | 7 | 8 |
|---|---|---|---|---|---|---|---|---|
| guess | N | T | T | T | N | T | T | T |
| really | T | T | T | N | T | T | T | N |
| wrong? | **X** | | | **X** | **X** | | | **X** |

It is wrong **twice** each time the loop runs: in the last round, and in the *first* round of the next run.

### Two bits: change your mind only after two surprises

The **2-bit predictor** also knows how *sure* it is. It has four states in a row:

```text
   strongly          weakly           weakly          strongly
    taken            taken           not taken        not taken
     ST       <-->     WT      <-->     WN      <-->     SN
  guess T           guess T          guess N          guess N

     <------ one step left for each T      one step right for each N ------>
```

**Rule.** Each T moves one step to the left, each N one step to the right. At the ends, you stay. From a *strong* state, it takes **two** wrong guesses in a row to change the guess.

The same loop. Start in ST:

| Branch | 1 | 2 | 3 | 4 | 5 | 6 | 7 | 8 |
|---|---|---|---|---|---|---|---|---|
| state before | ST | ST | ST | ST | WT | ST | ST | ST |
| guess | T | T | T | T | T | T | T | T |
| really | T | T | T | N | T | T | T | N |
| wrong? | | | | **X** | | | | **X** |

Now only **one** wrong guess each time, in the last round. After branch 4 the state is only *weakly* taken, but the guess is still T.

**In numbers.** A loop with 6 rounds (T T T T T N) runs 100 times. Each wrong guess costs 2 cycles.

| Predictor | Wrong guesses | Lost cycles |
|---|---|---|
| always not taken | 5 × 100 = 500 | 1000 |
| always taken | 1 × 100 = 100 | 200 |
| 1 bit, start N | 2 × 100 = 200 | 400 |
| 2 bits, start ST | 1 × 100 = 100 | 200 |

**Watch out.**

- The *start state* matters. From SN, the 2-bit predictor is also wrong for the first two branches: 102.
- T N T N T N ... is hard for both. The 1-bit predictor, starting at N, is *always* wrong. The 2-bit one, starting in ST, is wrong half of the time.

### Where does it jump to?

"Taken" is not enough. The processor must fetch from the target in the very next cycle, before the branch is even decoded.

**Rule.** The **branch target buffer** (BTB) is a small, fast table of recent branches: *address of the branch → address it jumped to*. It is looked up during the fetch.

**Example.** PC is `0x401120`. The BTB has the line `0x401120 → 0x401100`, and the predictor says "taken". So the next fetch is from `0x401100`.

Modern predictors also look at longer patterns, and are usually right in well over 90% of the cases. Code that helps them is in the [lab text](lab-3-prflab.md#branches-guessing-the-way).

### Check yourself

1. A branch does T T N T T T N. How many wrong guesses has (a) always taken, (b) 1 bit, start N, (c) 2 bits, start SN?

**Answers**

1. (a) 2. (b) The guesses are N T T N T T T, so branches 1, 3, 4 and 7 are wrong: 4. (c) The states before each branch are SN WN WT WN WT ST ST, so the guesses are N N T N T T T. Branches 1, 2, 3, 4 and 7 are wrong: 5.

---

## 8. More than one instruction per cycle

### IPC and CPI

**Rule.**

```text
IPC (instructions per cycle) = instructions / cycles             higher is better
CPI (cycles per instruction) = cycles / instructions = 1 / IPC   lower is better
```

Our pipeline starts at most one instruction per cycle, so its IPC is at most 1. In a long program the 4 extra cycles at the end do not matter:

**Rule.** For our pipeline, CPI = 1 + bubbles / instructions.

**Example.** 1000 instructions. 200 are loads, and 30% of them are directly followed by their user. 150 are branches, and 20% are guessed wrong. 20 are `ret`.

1. Load/use: 200 × 0.3 × 1 = 60 bubbles.
2. Wrong guesses: 150 × 0.2 × 2 = 60 bubbles.
3. `ret`: 20 × 3 = 60 bubbles.
4. CPI = 1 + 180 / 1000 = **1.18**. IPC = 1 / 1.18 = **0.85**.

### Superscalar: two lines side by side

A **superscalar** processor starts several instructions in the *same* cycle. It has several ALUs and wider stages. With two lines, the IPC is at most 2.

But an instruction can only start when its inputs are ready. In this example, up to 2 instructions start E in each cycle. A calculated value can be used 1 cycle later, a loaded value 2 cycles later. (That is load/use again.)

```asm
1        mov  (%rdi), %eax       # load
2        add  %eax, %ebx         # needs 1
3        mov  $7, %eax           # writes %eax again
4        add  %eax, %ecx         # needs 3
5        add  $4, %rsi
6        add  $1, %edx
```

**In order** means that nobody may overtake. 2 waits for the load, and all others wait behind 2:

| Cycle | 1 | 2 | 3 | 4 | 5 |
|---|---|---|---|---|---|
| starts | 1 | | 2, 3 | 4, 5 | 6 |

6 instructions in 5 cycles: IPC 6 / 5 = **1.2**.

### Out of order: whoever is ready goes first

One customer waits for a price check. Why should the whole queue wait?

**Rule.** With **out-of-order execution**, the processor starts any instruction that is ready. It keeps a table of what each one still waits for (a **scoreboard**). The thread itself must not notice: its result must be the same as in program order.

| Cycle | 1 | 2 | 3 | 4 |
|---|---|---|---|---|
| starts | 1, 5 | 6 | 2, 3 | 4 |

IPC 6 / 4 = **1.5**. But why did 3 not start in cycle 1? It needs nothing at all!

### Three kinds of dependency

If 3 ran first, it would put 7 into `%eax`. Then the load 1 would arrive later and overwrite the 7, and 4 would add the wrong number. So 3 must wait, but only because it uses the same *name*.

Take two instructions, the earlier one first:

| Name | Earlier one | Later one | In our example | Real? |
|---|---|---|---|---|
| **RAW**, read after write | writes `%eax` | reads `%eax` | 1 → 2, 3 → 4 | **yes**: the value must exist first |
| **WAR**, write after read | reads `%eax` | writes `%eax` | 2 → 3 | no, only the name |
| **WAW**, write after write | writes `%eax` | writes `%eax` | 1 → 3 | no, only the name |

### Register renaming

Two people in the office are called Kim, and their letters get mixed up. Give one of them another name on the letterbox, and the problem is gone.

**Rule.** The processor has many more registers inside than the names we can write. With **register renaming**, every *write* gets a fresh inner register, and later reads use the newest one. This removes **WAR** and **WAW**. RAW stays: nobody can use a value that does not exist yet.

```text
before                       after (p1, p2, ... are inner registers)
1   mov  (%rdi), %eax        p1 = load from (%rdi)
2   add  %eax, %ebx          p2 = %ebx + p1
3   mov  $7, %eax            p3 = 7                    not the same place as p1
4   add  %eax, %ecx          p4 = %ecx + p3
```

| Cycle | 1 | 2 | 3 |
|---|---|---|---|
| starts | 1, 3 | 4, 5 | 2, 6 |

IPC 6 / 3 = **2**, the best that two lines can do.

### Other cores can see another order

One thread does not notice the reordering. But *another core* may see its memory operations in a different order. x and y start at 0, both in memory:

| Thread 1 | Thread 2 |
|---|---|
| `x = 1;` | `y = 1;` |
| `r1 = y;` | `r2 = x;` |

One of the two writes comes second, and the read after it should find the other thread's 1. So r1 = r2 = 0 looks impossible. We tried it 300 000 times on one Intel machine: in roughly one of ten cases, *both* were 0. A core puts its write into a small waiting list (the **store buffer**), and may do the read before that write is visible outside. With a [memory barrier](04-concurrency.md#memory-barrier) between the two lines of each thread, it happened 0 times.

**Rule.** The **memory consistency model** of a processor says which reorderings other cores may see. x86 is quite strict and allows little more than the case above. ARM allows more. A **memory barrier** forces the order, and mutexes have barriers built in.

### Micro-operations

`add %eax, (%rdi)` reads memory, adds, and writes memory. That is too much for one step. So the processor translates each instruction into simple steps of its own, typically 1 to 3, called **micro-operations** (µops): here a load, an add and a store. The built-in list of steps for complicated instructions is called **microcode**.

### Why not 20 lines?

Real programs are full of RAW dependencies, wrong guesses and cache misses. Processors that could start six instructions per cycle often reach only about 2 to 3. ILP has **diminishing returns**: each new line brings less than the one before. Against a long [chain](lab-3-prflab.md#a-chain), only [changing the code](lab-3-prflab.md#several-accumulators) helps.

### Check yourself

1. 600 instructions run in 750 cycles. IPC and CPI?
2. `add %ecx, %eax` (1), `mov %eax, %edx` (2), `mov $0, %ecx` (3), `mov $1, %edx` (4). Find RAW, WAR and WAW. Which ones does renaming remove?

**Answers**

1. IPC = 600 / 750 = 0.8. CPI = 1.25.
2. RAW: 1 → 2 (`%eax`). WAR: 1 → 3 (`%ecx`). WAW: 2 → 4 (`%edx`). Renaming removes WAR and WAW.

---

## 9. SIMD in brief

The lab text explains [lanes, intrinsics and unpack](lab-3-prflab.md#9-simd-several-values-at-once). New here are the names in *assembly*.

| Register | Bits | `int` or `float` | `double` | Name |
|---|---|---|---|---|
| `%xmm0` | 128 | 4 | 2 | SSE |
| `%ymm0` | 256 | 8 | 4 | AVX, AVX2 |
| `%zmm0` | 512 | 16 | 8 | AVX-512 |

`%xmm0` is the low half of `%ymm0`, just as `%eax` is the low half of `%rax`.

**Reading AVX names.** `vaddps %ymm0, %ymm1, %ymm2` puts ymm1 + ymm0 into ymm2:

| Piece | Meaning |
|---|---|
| **v** | the AVX form, usually with three operands: two sources, then the destination |
| **add** | the operation |
| **p** or **s** | **p**acked = all lanes, **s**calar = only the lowest lane |
| **s** or **d** | **s**ingle = `float`, **d**ouble = `double` |

So `vmulpd` multiplies all `double` lanes, and `vaddss` adds one single `float`. For whole numbers, the `p` comes first: `vpaddd` adds packed 32-bit `int`s.

### Check yourself

1. What does `vsubpd %ymm3, %ymm1, %ymm0` do?

**Answers**

1. ymm0 = ymm1 - ymm3, for 4 `double`s at once.

---

## 10. Why several cores?

### Two laws, and one of them broke

- **[Moore's law](03-architecture.md#a-switch-that-electricity-controls):** the number of transistors on a chip doubles about every two years.
- **Dennard scaling:** smaller transistors also need less voltage and current. So a full chip of the same size needs no more *power* than before, and can run at a faster clock.

So for decades, every new computer ran your old program faster.

Around **2005**, Dennard scaling ended. The voltage could not go much lower, because tiny transistors leak current even when they are off. A faster clock now meant more heat than we can remove. This is the **power wall**. The clock has stayed at a few GHz since then. The extra transistors were used for more **cores**.

**Why are two slower cores better than one fast core?** As a rough rule, power grows with voltage² × clock speed, and a faster clock needs a higher voltage. Let both go down to 80%:

1. One core needs 0.8 × 0.8 × 0.8 = 0.51 of the power.
2. *Two* such cores need 1.02, about as much as the old one.
3. Together they do up to 2 × 0.8 = **1.6** times the work, *if* the work can be shared.

### The price: the programmer must do something

Pipelining and superscalar are **implicit**: the hardware does it alone. Multicore is **explicit**: a program with *one* thread uses *one* core, and is not faster on 16. The programmer must split the work into threads, and deal with [races](04-concurrency.md#7-races) and locks.

### Who gives work to the cores?

**Rule.** No boss hands out the work. **Each core runs the same kernel**, which picks a task from a **pool that is shared** with the other cores.

1. At power on, only **one** core runs. It starts the kernel, and wakes the others with a special interrupt from core to core.
2. When a core needs work, because its timer interrupts or its thread blocks, the kernel code *on that core* picks a ready thread from the pool.
3. A program creates a new thread with a system call. The kernel puts it into the pool, and *any* core may pick it.

**Watch out.** There is no assembly instruction for "start a process on core 3", and the hardware does not assign tasks. The kernel does it, in software. The pool is shared data, so the kernel itself needs locks. (Real kernels often keep one list per core and move threads between them.)

### Check yourself

1. An old program with one thread moves from 4 to 8 cores of the same kind. How much faster is it?

**Answers**

1. Not at all.

---

## 11. Several caches, one memory

### The problem

Two flatmates each copy the shopping list from the fridge door: "milk". One buys milk and crosses it out on their *own* copy. The other still reads "milk", and buys it again.

Each core has [its own L1 and L2 cache](05-locality.md#several-caches). x is 5 in memory:

| Step | A's cache | B's cache | Memory |
|---|---|---|---|
| core A reads x | 5 | | 5 |
| core B reads x | 5 | 5 | 5 |
| core A writes 7 | **7** | 5 | 5 |
| core B reads x: a *hit* | 7 | **5: old!** | 5 |

This is the **cache coherence problem**.

**Rule.** A **cache coherence protocol** ensures that **a read from an address gives its most up-to-date value**, whichever core wrote it.

### The idea: invalidate

**Rule.** Before a core writes to a block, all copies in *other* caches are made **invalid**. Their next read is a miss, and gets the new value.

The smallest protocol gives each block in each cache one of two states: **M** ("I have the only copy") or **I** (invalid, "not here"). Whoever wants to read or write must own the block, and takes it away from the owner before. This is correct, but slow: if two cores take turns *reading* x (A B A B A B), all 6 reads miss.

### MSI: one writer, or several readers

So add a third state, **S**:

| State | Meaning | My core reads | My core writes |
|---|---|---|---|
| **M**, modified | the only copy. Memory is out of date | hit | hit, no message |
| **S**, shared | a clean copy. Others may have one too | hit | make all others I, then M |
| **I**, invalid | nothing useful here | miss, get the block, then S | miss, make all others I, then M |

And what happens to *my* copy if **another** core uses the block?

| My state | Another core reads | Another core writes |
|---|---|---|
| **M** | write back, then S | write back, then I |
| **S** | stay S | I |

**Rule.** For each block there is *either* one M and all others are I, *or* any number of S and no M.

Now A B A B A B misses only twice.

**A trace.** Three cores, x = 5 in memory, all caches empty. Next to the state stands the value:

| # | Event | A | B | C | Memory | What happens |
|---|---|---|---|---|---|---|
| 1 | A reads | **S 5** | I | I | 5 | miss |
| 2 | B reads | S 5 | **S 5** | I | 5 | miss |
| 3 | A writes 7 | **M 7** | **I** | I | 5 | B is invalidated |
| 4 | A writes 8 | **M 8** | I | I | 5 | hit, no message |
| 5 | B reads | **S 8** | **S 8** | I | **8** | miss, A writes back |
| 6 | C writes 9 | **I** | **I** | **M 9** | 8 | miss, A and B are invalidated |
| 7 | A reads | **S 9** | I | **S 9** | **9** | miss, C writes back |
| 8 | B writes 6 | **I** | **M 6** | **I** | 9 | miss, A and C are invalidated |

**Method.**

1. Which state has the core that acts? Is it a hit or a miss?
2. Change the *others* first. An M writes back, and becomes S for a read or I for a write. For a write, every S becomes I.
3. Then change the acting core: a read miss gives S, a write gives M.
4. Check: if there is an M, all others must be I.

**Watch out.**

- Memory changes only at a write-back. After row 3 it still holds 5. That is fine, because whoever asks gets the 7 from A. (We use [write-back caches](05-locality.md#write-hit-now-or-later).)
- When another core *reads* an M block, the owner goes to **S**, not to I.
- Only the core that reads gets a copy. In row 7, B stays I.

**In a line each:**

- **MESI** adds **E** (exclusive): the only copy, and still clean. The first write to it needs no message.
- **Snooping:** all caches listen on a shared bus. Simple, but the bus is too crowded with many cores.
- **Directory:** a list says who has which block, and only those get a message. A detour, but it works for many cores.

### False sharing

The states belong to a whole **block**, not to a variable. Say that x and y lie in the same block. A writes only x, and B writes only y, in turns. Then every write finds state I and is a miss, although nobody uses the other's variable. This is **false sharing**. Cures are in the [lab text](lab-3-prflab.md#false-sharing).

### Coherent is not atomic

`x++` is a read *and* a write. Two cores do it at the same time, with x = 5:

| Step | A | B | A's cache | B's cache |
|---|---|---|---|---|
| 1 | reads 5 | | S 5 | I |
| 2 | | reads 5 | S 5 | S 5 |
| 3 | writes 6 | | M 6 | I |
| 4 | | writes 6 | I | M 6 |

Every step follows the protocol, and still one addition is lost. This happens even with a single instruction such as `addl $1, (%rdi)`, because inside it is a load, an add and a store.

**Rule.** One simple aligned read or write of up to 8 bytes is atomic by itself. An instruction that **reads, changes and writes** memory is not, unless it has the prefix **`lock`**. That is also true for `cmpxchg`. (`xchg` with memory locks by itself.)

We let two threads each add 1 a million times. Without `lock`, we got for example 1 433 596. With `lock`, always 2 000 000.

**How does it work?** In the simple picture, the core locks the memory bus. Modern processors usually do something cheaper: the core brings the block into state **M**, and does not give it away until read, change and write are done.

These [atomic read-modify-write instructions](04-concurrency.md#atomic-instructions) end races, because they **prevent** another update in the middle (`lock add`) or **detect** it (`lock cmpxchg`).

### Coherence or consistency?

- **Coherence** is about **one** address: does everybody get the newest value of x?
- **Consistency** is about **several** addresses: in which *order* do others see my writes to x and y? That was the [store buffer example](#other-cores-can-see-another-order) in part 8.

### Check yourself

1. MSI, three cores, x = 1 in memory, all caches empty. A writes 3, B reads, C reads, B writes 4, A reads. Give states and memory after each step.
2. Does a coherence protocol prevent races on `x++`?

**Answers**

1.

| Event | A | B | C | Memory |
|---|---|---|---|---|
| A writes 3 | M 3 | I | I | 1 |
| B reads | S 3 | S 3 | I | 3 |
| C reads | S 3 | S 3 | S 3 | 3 |
| B writes 4 | I | M 4 | I | 3 |
| A reads | S 4 | S 4 | I | 4 |

2. No. Use `lock` or a mutex.

---

## 12. Two threads on one core, and GPUs

### Hyperthreading

One cook often waits for the oven. A second cook in the *same* kitchen can use the free table in the meantime. But there is still only one oven.

**Simultaneous multithreading** (SMT; Intel calls it **Hyperthreading**): one core runs **two** threads at once. Each has its own registers and PC. They share the ALUs, the pipeline and the caches.

**Rule.** To the OS, one core with SMT looks like two. The gain is up to roughly 30%, not 100%. If both threads need the same unit all the time, there is no gain.

### CPU or GPU?

A sports car brings 2 people quickly. A bus is slower, but it brings 50. A **CPU** is built for **latency**: each thread should finish soon. A **GPU** (graphics processing unit) is built for **throughput**: very many threads together should finish soon.

| | CPU | GPU |
|---|---|---|
| cores | few, complicated | hundreds or thousands, simple |
| chip area goes to | caches, branch prediction, out of order | ALUs |
| good at | different tasks, many decisions | the same calculation on a lot of independent data |

Inside a GPU:

- An **SM** (streaming multiprocessor) is a group of simple cores. In our examples it has 32. Newer ones have more.
- A **warp** is a group of **32 threads** that run together on one SM (on NVIDIA GPUs).
- All threads of a warp execute the **same instruction at the same time**, in **lockstep**, each on its own data.

This is called **SIMT**: single instruction, multiple **threads**. It is like SIMD, but you write the code for *one* thread, and the hardware does the grouping.

**Watch out.** If the threads of a warp disagree at an `if`, the warp does *both* sides, one after the other. So avoid such branches in GPU code.

| Easy to mix up | |
|---|---|
| **SIMD** | one instruction on several lanes of a wide register |
| **SMT** | two threads share one CPU core |
| **SIMT** | 32 GPU threads in lockstep |

### CUDA in brief

**CUDA** is NVIDIA's extension of C and C++ for GPUs. The CPU side is the **host**, the GPU side the **device**. They have **separate memories**. A function that runs on the GPU is a **kernel**. (It has nothing to do with the kernel of the OS.)

This multiplies each element by k. (We had no GPU. We ran it on a CPU, with loops in place of the GPU threads.)

```c
__global__ void scale(int *a, int n, int k)          /* runs on the GPU, once per thread */
{
    int i = blockIdx.x * blockDim.x + threadIdx.x;   /* which element is mine? */
    if (i < n)                                       /* there may be too many threads */
        a[i] = a[i] * k;
}

void scale_on_gpu(int *a, int n, int k)              /* runs on the host */
{
    int *d;                                          /* a device address */
    int blocks = (n + 63) / 64;                      /* n / 64, rounded up */
    cudaMalloc(&d, n * sizeof(int));                                 /* 1. allocate */
    cudaMemcpy(d, a, n * sizeof(int), cudaMemcpyHostToDevice);       /* 2. copy in  */
    scale<<<blocks, 64>>>(d, n, k);                                  /* 3. start    */
    cudaMemcpy(a, d, n * sizeof(int), cudaMemcpyDeviceToHost);       /* 4. copy out */
    cudaFree(d);                                                     /* 5. free     */
}
```

The kernel has **no loop**. Each thread does one element. Threads are grouped into **blocks**, and all blocks together are the **grid**. `scale<<<blocks, threads per block>>>` says how many of each.

**Rule.**

```text
i = blockIdx.x * blockDim.x + threadIdx.x        (block number × block size + place in the block)
```

**Example.** n = 1000, with 64 threads per block.

1. Blocks: 1000 / 64 = 15.6, rounded **up** to 16.
2. Threads: 16 × 64 = 1024, so 24 too many. Without `if (i < n)`, they would write outside the array.
3. Block 3, thread 5: i = 3 × 64 + 5 = **197**.
4. Who handles element 200? 200 / 64 = 3, remainder 8: block 3, thread 8.

**How blocks run.** One block runs on **one** SM. The blocks run in any order, so no block may depend on another.

**Rule.** Make the block size a **multiple of the warp size**, 32.

**Example.** A GPU has 8 SMs, and in our simple model each SM runs one warp at a time. We need 512 threads.

| Start | Warps per block | Blocks per SM | Rounds |
|---|---|---|---|
| `<<<8, 64>>>` | 64 / 32 = 2 | 1 | 2 × 1 = **2** |
| `<<<16, 32>>>` | 1 | 2 | 1 × 2 = **2** |
| `<<<13, 40>>>` | 40 / 32, rounded up: 2 | up to 2 | 2 × 2 = **4** |

With 40 threads, the second warp has only 8 threads, and 24 places stay empty.

### Is the GPU worth it?

**Rule.** GPU time = copy in + kernel + copy out. Compare *all* of it with the CPU.

**Example.** An array has 2 000 000 `float`s. The connection carries 8 GB per second (1 GB = 10⁹ bytes).

1. Size: 2 000 000 × 4 = 8 000 000 bytes.
2. One copy: 8 000 000 / 8 000 000 000 s = 0.001 s = **1 ms**.
3. Compare. (The other times are invented.)

| Work per element | CPU | GPU: in + kernel + out | Better |
|---|---|---|---|
| little | 1.5 ms | 1 + 0.1 + 1 = **2.1 ms** | CPU |
| a lot | 60 ms | 1 + 1 + 1 = **3 ms** | GPU, 20 times faster |

In the first row, the kernel alone is 15 times faster, and the GPU still loses.

**Watch out.** If a question gives a transfer rate, use it.

A GPU pays off for **much** data, **much work per element**, few `if`s, and elements that do not depend on each other ([embarrassingly parallel](lab-3-prflab.md#bands)).

### Check yourself

1. A kernel is started with `<<<20, 32>>>`. How many threads are there? Which index has thread 7 of block 4?
2. 640 000 bytes must go to the GPU and back, at 1 GB per second. The kernel takes 20 µs. The CPU alone needs 900 µs. Which is faster?
3. True or false: with SMT, each thread has its own L1 cache.

**Answers**

1. 20 × 32 = 640. 4 × 32 + 7 = 135.
2. One copy takes 640 000 / 10⁹ s = 640 µs. GPU: 640 + 20 + 640 = 1300 µs. The CPU is faster.
3. False. They share the caches of the core.

---

## 13. Amdahl's law

The [lab text](lab-3-prflab.md#amdahls-law) introduced it with cooks who can share the cooking, but not the shopping. Here are the ways it can be asked.

**Rule.** P (or F) is the part of the *time* that can run in parallel, and c is the number of cores.

```text
time on c cores = serial time + parallel time / c
speedup         = old time / new time = 1 / ((1 - P) + P / c)
limit           = 1 / (1 - P)                                    (c very large)
```

### Question 1: minutes, and the serial part gets faster

A program takes 30 minutes on one core, and F = 0.8. **A.** How long does it take on 4 cores? **B.** The serial part is reduced to 2 minutes. How long now?

1. Split the *minutes* first. Parallel: 0.8 × 30 = 24. Serial: 30 - 24 = 6.
2. **A:** 6 + 24 / 4 = **12 minutes**.
3. **B:** only the serial part changes: 2 + 24 / 4 = **8 minutes**.

**Watch out.**

- In B, do not use F = 0.8 again. The program now has 2 + 24 = 26 minutes of work, so F is 24 / 26 = 0.92. The 24 minutes have not changed.
- Read carefully: reduced **to** 2 minutes, or **by** 2 minutes?
- The formula 1 / ((1 - P) + P / c) is a **factor**, not a time.

### Question 2: how many cores do I need?

P = 0.8. How many cores for a speedup of 4? And for 6?

1. We need (1 - P) + P / c = 1 / 4, so 0.2 + 0.8 / c = 0.25.
2. 0.8 / c = 0.05, so c = **16**.
3. For 6: the limit is 1 / 0.2 = 5. **Impossible**, with any number of cores.

### Question 3: find P

A program is 2.5 times faster on 4 cores. What is P?

1. (1 - P) + P / 4 = 1 / 2.5 = 0.4.
2. 1 - 0.75 × P = 0.4, so P = 0.6 / 0.75 = **0.8**.

Real programs do [worse than the law says](lab-3-prflab.md#what-else-limits-the-speedup).

### Check yourself

1. A program takes 20 minutes on one core, and F = 0.4. How long on 2 cores? And if the serial part is reduced to 4 minutes?
2. A program is 1.6 times faster on 2 cores. What is P?

**Answers**

1. Serial 12, parallel 8. 12 + 8 / 2 = 16 minutes. Then 4 + 8 / 2 = 8 minutes.
2. 1 / 1.6 = 0.625 = 1 - P / 2, so P = 0.75.

---

## All the rules in short

**Kinds**

- Instruction level: pipelining, superscalar. Data level: SIMD. Thread level: multicore, SMT, SIMT.

**Clock**

- Period = slowest stage + register delay. Throughput = 1 / period (GIPS = 1000 / period in ps). Latency = stages × period.
- Throughput gets better, latency does not. Split the slowest stage.

**Pipeline table**

- F fetch, D read registers, E compute, M data memory, W write register. Every instruction uses all five.
- One row per cycle. The first instruction is in F in cycle 1. Hex: 10 = `A`, 11 = `B`, 16 = `10`.
- First check: forwarding? Which predictor?

| Situation, with forwarding | Bubbles | Where | First bubble, if in F in cycle n |
|---|---|---|---|
| load, used by the next instruction | 1 | E, when the load is in M. F and D stay | n + 3 |
| wrong guess | 2 | D and E, when the branch is in M. Right instruction in F | n + 3 |
| `ret` | 3 | F, in the next three cycles | n + 1 |
| calculation then use, load used later, right guess, `jmp`, `call` | 0 | | |

- Before each new row, take the first that fits: load in E and user in D? Wrong branch in E? `ret` in F, D or E? Otherwise everything moves on.
- **Cycles = N + 4 + bubbles.** N = completed instructions, each round of a loop counted. Bubbles behind the last `ret` do not count.
- Without forwarding: use directly after = 2, one between = 1, two between = 0.
- Dependency = in the program. Hazard = the pipeline would read too early.

**Predictors**

- 1 bit: same as last time, wrong twice per run of a loop. 2 bits (ST, WT, WN, SN): once warm, wrong once per run.
- BTB: address of the branch → target, looked up during the fetch.

**More than one per cycle**

- IPC = instructions / cycles = 1 / CPI. Our pipeline: CPI = 1 + bubbles / instructions.
- Out of order: whatever is ready starts. The thread itself does not notice, but other cores may. A memory barrier forces the order.
- RAW is real. WAR and WAW are only names, and renaming removes them.

**SIMD**

- xmm 128, ymm 256, zmm 512 bits. `v` + operation + `p` (all lanes) or `s` (one) + `s` (`float`) or `d` (`double`).

**Several cores**

- Moore: twice the transistors about every two years. Dennard: same power for a full chip, ended around 2005. So more cores.
- Each core runs the same kernel, and picks tasks from a shared pool.
- One aligned read or write is atomic. Read-modify-write needs `lock`, which prevents or detects an update in the middle.

| MSI, my state | I read | I write | Another reads | Another writes |
|---|---|---|---|---|
| **M** | hit | hit | write back, S | write back, I |
| **S** | hit | make others I, M | S | I |
| **I** | miss, S | miss, make others I, M | I | I |

- One M alone, or many S. Memory changes only at a write-back. MESI: E = only copy, still clean.
- Snooping: all listen. Directory: a list. False sharing: different variables, same block.
- Coherence = newest value of one address. Consistency = order between addresses. Neither makes `x++` atomic.

**SMT and GPU**

- SMT: two threads share one core, up to roughly 30% more.
- CPU: latency. GPU: throughput. Warp = 32 threads in lockstep.
- i = `blockIdx.x * blockDim.x + threadIdx.x`. Round the blocks up, and test `i < n`. Block size = a multiple of 32.
- GPU time = copy in + kernel + copy out.

**Amdahl**

- Time = serial + parallel / c. Speedup = 1 / ((1 - P) + P / c). Limit = 1 / (1 - P).
- If the serial part changes, the parallel minutes stay the same. Calculate in minutes.
