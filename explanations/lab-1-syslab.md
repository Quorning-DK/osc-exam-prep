# Reading programs and building lists, explained from scratch

This text is about the theory behind the first lab, syslab. It builds on [From bits to assembly](01-assembly.md) ("the first text") and [C, and how C becomes assembly](02-c.md) ("the second text"), and a little on [Locality and caches](05-locality.md). Part A starts with a program that has lost its C code. It ends with you finding the one input that an unknown function accepts. Part B starts with a linked list. It ends with you saying why a million elements change everything.

**Contents**

Part A: reading a program without its source

1. [What is left of a program](#1-what-is-left-of-a-program)
2. [One line of objdump](#2-one-line-of-objdump)
3. [gdb: stop and step](#3-gdb-stop-and-step)
4. [gdb: look at memory](#4-gdb-look-at-memory)
5. [A method for an unknown function](#5-a-method-for-an-unknown-function)
6. [The patterns](#6-the-patterns)
7. [A complete worked example](#7-a-complete-worked-example)

Part B: the list

8. [Linked list or array?](#8-linked-list-or-array)
9. [The node inside the struct](#9-the-node-inside-the-struct)
10. [A queue and a stack in one list](#10-a-queue-and-a-stack-in-one-list)
11. [Reversing a list](#11-reversing-a-list)
12. [Who owns the memory?](#12-who-owns-the-memory)
13. [Tools that find memory errors](#13-tools-that-find-memory-errors)
14. [Running time](#14-running-time)
15. [All the rules in short](#all-the-rules-in-short)

**About the examples.** All programs here are our own small ones, not the ones from the lab. The assembly is what `gcc -Og` (light optimisation) makes on 64-bit Linux, with a few extras turned off to keep it short. On your machine, the addresses will be different.

---

# Part A: reading a program without its source

## 1. What is left of a program

### What the compiler throws away

Somebody gives you a cake, but not the recipe. You can still cut it open and look, or eat a piece and see what happens. With a finished program you can do the same: **look at the file**, or **run it**.

Our example is a small program called `door`. You start it with a word and a number, and it opens only if both are right:

```c
void fail(void) { puts("Wrong!"); exit(1); }

void check_word(char *s)  { if (strcmp(s, "green tea") != 0) fail(); }
void check_number(int n)  { if (n * 3 != 126) fail(); }
```

What is left of this after compiling?

| In the C code | In the finished program |
|---|---|
| comments, and names such as `s` and `n` | gone: s is just `%rdi` |
| types such as `char *` | gone: only the size is left, here 8 bytes |
| the `if` | a comparison and a jump |
| the text `"green tea"` | **still there**, as bytes in the file |
| the function name `check_word` | **usually still there**, as a symbol |

A **symbol** is a name with an address, such as "`check_word` starts at `0x401180`". The **symbol table** is the list of them. Functions and global variables have symbols. Local variables do not.

A program runs without its symbol table, so it can be removed. The program is then **stripped**, and you only have addresses.

### Tools that only look

These tools do not run the program. They are called **static**, and nothing can go wrong when you use them.

**`strings door`** prints every piece of readable text (at least 4 characters) in the file. Most of the 85 lines belong to the system. These three are ours:

```text
Wrong!
green tea
Open!
```

**`objdump -t door`** prints the symbol table. Three of its lines:

```text
0000000000401180 g     F .text   000000000000001c   check_word
000000000040119c g     F .text   000000000000000f   check_number
0000000000404070 g     O .data   0000000000000010   prices
```

From the left: the address, `g` for global, `F` for a function or `O` for a variable, the area (`.text` is code, `.data` is global variables), the size in hex, and the name. So `prices` is a variable of `0x10` = 16 bytes. Is it four `int`s or two pointers? The table does not say.

**`objdump -d door`** turns the machine code back into assembly. This is called **disassembling**. check_number begins like this:

```asm
  40119c:  cmp    $0x2a,%edi
  40119f:  jne    4011a2 <check_number+0x6>
```

`0x2a` is 42. Where are the 3 and the 126? The compiler solved n × 3 = 126 by itself. So you get the *meaning* back, but not always the C code.

### A tool that runs the program

**gdb** is a **debugger**. It runs the program, stops it where you want, and shows registers and memory. That makes it a **dynamic** tool.

| Tool | Runs the program? | Shows | Cannot show |
|---|---|---|---|
| `strings` | no | text stored in the file | numbers, or text built while running |
| `objdump -t` | no | names, addresses, sizes | what a function does |
| `objdump -d` | no | all the code, also parts that never run | the values in registers and memory |
| `gdb` | **yes** | the real values, at one moment | what happens with other inputs |

**Watch out.** `strings` finds text, not answers. "green tea" is easy to find, but the 42 is a number inside an instruction. And a text that you do find may be an error message, or not used at all.

---

## 2. One line of objdump

This is check_word in full:

```asm
0000000000401180 <check_word>:
  401180:  48 83 ec 08       sub    $0x8,%rsp
  401184:  be 0b 20 40 00    mov    $0x40200b,%esi
  401189:  e8 b2 fe ff ff    call   401040 <strcmp@plt>
  40118e:  85 c0             test   %eax,%eax
  401190:  75 05             jne    401197 <check_word+0x17>
  401192:  48 83 c4 08       add    $0x8,%rsp
  401196:  c3                ret
  401197:  e8 ca ff ff ff    call   401166 <fail>
```

Each line has three columns: the **address** of the instruction, its **machine code** in bytes, and the **instruction** in words. Take the line at `401190`:

1. **Address.** The instruction starts at `0x401190`.
2. **Bytes.** `75 05` is 2 bytes, so the next instruction is at 0x401190 + 2 = `0x401192`.
3. **Target.** `401197 <check_word+0x17>` is one place, written in two ways: the address, and "`0x17` bytes after the start of check_word". Check: 0x401180 + 0x17 = `0x401197`.
4. **The target in the bytes.** `75` means `jne`, and `05` is the distance from the *next* instruction: 0x401192 + 5 = `0x401197`.

So a jump to `<check_word+...>` stays inside the function. A name with no plus, such as `<fail>`, is the start of a function.

Constants are in the bytes too, in little-endian order: `be 0b 20 40 00` holds the number `0x0040200b`.

`strcmp@plt` is a function from a shared library. The "plt" part is a small stop on the way to it. Read it as `strcmp`.

**Watch out.**

- All numbers are **hex**, also addresses and jump targets without `0x`.
- `+0x17` counts **bytes**, not lines. gdb writes the same place in decimal: `<check_word+23>`.

### Lines you can skip

| You see | Meaning |
|---|---|
| `sub $0x8,%rsp` and `add $0x8,%rsp` | keeps `%rsp` at a multiple of 16 for a `call`; no variable |
| `endbr64` at the start of a function | a security marker |
| `mov %fs:0x28,%rax`, and a check of it before `ret` | the canary from the [second text](02-c.md#buffer-overflow) |
| `mov $0x0,%eax` before calling `printf` or `sscanf` | "no fractions among the arguments" |

And `lea 0xddb(%rip),%rsi  # 200b` puts the address of a global or a text in `%rsi`. objdump has worked out the address for you, after the `#`.

---

## 3. gdb: stop and step

### Stopping in time

objdump is the script of a film. gdb is the pause button.

**Rule.** A **breakpoint** is a place where the program pauses. It stops **before** the instruction there runs.

So put a breakpoint on the function that does the damage, here fail. When the program reaches it, not one instruction of fail has run. Nothing is printed, and nothing is reported. You can look around, and then end the program with `kill`. (If you type `continue`, the damage happens.)

### A real session

We give a wrong word on purpose: "green pea". The lines with `(gdb)` are what we type, and the output is shortened.

**1. Set the breakpoints before you run.** One on fail as a safety net, and one on the function we study.

```text
$ gdb ./door
(gdb) break fail
Breakpoint 1 at 0x401166
(gdb) break check_word
Breakpoint 2 at 0x401180
(gdb) run "green pea" 42
Breakpoint 2, 0x0000000000401180 in check_word ()
```

**2. Look at the argument.** The first argument is in `%rdi`. In gdb you write `$` instead of `%`. `x/s` shows a string (part 4).

```text
(gdb) x/s $rdi
0x7fffffffbe08: "green pea"
```

**3. See where you are.** `disas` shows the function. The arrow marks the instruction that comes **next**. It has not run yet.

```text
(gdb) disas
=> 0x0000000000401180 <+0>:   sub    $0x8,%rsp
   0x0000000000401184 <+4>:   mov    $0x40200b,%esi
   0x0000000000401189 <+9>:   call   0x401040 <strcmp@plt>
   ...
```

**4. Take two steps.** Now `%esi` is set, and the `call` is next. What will our word be compared with?

```text
(gdb) ni
(gdb) ni
(gdb) x/s $rsi
0x40200b: "green tea"
```

There is the word we need.

**5. Step over the call, and look at the result.**

```text
(gdb) ni
(gdb) print $eax
$1 = -4
```

Not 0, so the texts differ (part 6). The `$1` is only gdb's number for this answer.

**6. Go on.** The safety net catches us, and "Wrong!" is never printed:

```text
(gdb) continue
Breakpoint 1, 0x0000000000401166 in fail ()
(gdb) backtrace
#0  0x0000000000401166 in fail ()
#1  0x000000000040119c in check_word ()
#2  0x00000000004011ec in main ()
(gdb) kill
```

`backtrace` (or `bt`) shows who called whom, newest first.

### The commands for moving

| Command | Runs |
|---|---|
| `run ARGS` | from the start, until a breakpoint or the end |
| `continue` | on, until the next breakpoint or the end |
| `si` (`stepi`) | one instruction; at a `call` it goes **into** the function |
| `ni` (`nexti`) | one instruction; at a `call` it runs the **whole** function and stops after it |
| `finish` | until the current function has returned; the result is then in `$rax` |

`info registers` shows all registers, and `info registers rdi rsi` only these two.

`break *0x401190` stops at exactly that address. The star is needed: without it, gdb looks for a function with that name.

**Watch out.**

- `ni` at `call fail` runs all of fail, and the program ends. Only a breakpoint *inside* fail stops you in time.
- If a function starts with `push %rbp` and `mov %rsp,%rbp`, `break f` may stop just *after* them. `break *f` always stops at the very first instruction.

### The stack at the first instruction

**Rule.** At the first instruction of a function, `%rsp` points to the **return address**.

`call` has just pushed it, and the function has not pushed anything yet. At the start of check_word:

```text
(gdb) x/gx $rsp
0x7fffffffb468: 0x00000000004011ec
```

`0x4011ec` is the instruction in main right after `call check_word`. You saw the same number in the backtrace. After the first `push` or `sub`, the return address is no longer at `(%rsp)`, but higher up.

---

## 4. gdb: look at memory

### print or x?

**Rule.** `print $rdi` shows the **number** in the register. `x $rdi` ("examine") uses that number as an **address**, and shows what is stored there.

It is the difference between `p` and `*p`. If the register does not hold an address, `x` fails. Say a function has returned 130, which is `0x82`:

```text
(gdb) print $rax
$1 = 130
(gdb) x/dw $rax
Cannot access memory at address 0x82
```

That is a useful hint: 130 is a value, not an address.

`print/x` shows a number in hex, `print/d` in decimal.

For `x` you say how many, in which format, and in which size:

```text
x / 4 d w  $rdi
    | | |
    | | +-- size:    b = 1 byte, h = 2, w = 4, g = 8
    | +---- format:  d decimal, x hex, c character, s string, i instruction
    +------ how many
```

| You want to see | Command |
|---|---|
| a string | `x/s $rdi` |
| 4 `int`s | `x/4dw $rdi` |
| 2 pointers, or a node | `x/2gx $rdi` |
| the next 3 instructions | `x/3i $rip` |

**Watch out.** In gdb, `w` is **4** bytes. In assembly, the suffix `w` is 2 bytes and `l` is 4.

### An array

We stop in a function whose first argument is the array 10, 25, 40, 55:

```text
(gdb) x/4dw $rdi
0x404070 <prices>:   10   25   40   55
(gdb) x/2gx $rdi
0x404070 <prices>:   0x000000190000000a   0x0000003700000028
```

The second command has the wrong size. It shows the same 16 bytes, taken 8 at a time. `0x0a` is 10 and `0x19` is 25: two `int`s glued together, with the first one on the right. If you see numbers like these, try `w`.

### A linked list

Now a function that gets the first node of a list. It is the node from the second text, `struct node { int value; struct node *next; }`: value at offset 0, next at offset 8, 16 bytes in all.

```text
(gdb) x/2gx $rdi
0x404040 <n1>:   0x0000000000000005   0x0000000000404050
(gdb) x/2gx 0x404050
0x404050 <n2>:   0x0000000000000007   0x0000000000404060
(gdb) x/2gx 0x404060
0x404060 <n3>:   0x0000000000000009   0x0000000000000000
```

The first number holds the value, and the second is the address of the next node. So copy that address into the next command. The last next is 0, which is NULL. The list is 5, 7, 9.

(Only the low 4 bytes of the first number belong to the value. The others are padding and may hold garbage. `x/dw $rdi` shows the value alone.)

**A string inside a struct** also needs two steps. The struct holds only a pointer, so first read the pointer with `x/gx`, and then use `x/s` on that address.

---

## 5. A method for an unknown function

You find a note in a foreign language. First you see whether it is a letter or a shopping list. Only then do you translate it, word by word. Do the same here: **shape first, details later**.

1. **Arguments and result.** Which argument registers are *read before they are written*? Is `%eax` set before `ret`?
2. **Calls.** Which functions are called? A known name such as `strcmp` tells you a lot.
3. **Jump targets.** Mark each line that something jumps to, and draw an arrow for every jump.
4. **Loops and exits.** An arrow backwards is a loop. Mark every `ret` and every call to a failure function.
5. **Names.** Write "`%edi` = n", "`%eax` = sum". A register can change its job on the way.
6. **C.** Write one small piece at a time.
7. **Test** it on paper with a small input.

If the function can fail, also work **backwards**: which jumps lead to the failure, and which values avoid them all?

### Example: walking a linked list

```asm
  4011c7:  mov    $0x0,%eax
  4011cc:  jmp    4011d4 <walk+0xd>
  4011ce:  add    (%rdi),%eax
  4011d0:  mov    0x8(%rdi),%rdi
  4011d4:  test   %rdi,%rdi
  4011d7:  jne    4011ce <walk+0x7>
  4011d9:  ret
```

1. `%rdi` is read first, all 8 bytes and in brackets: one argument, a pointer. `%eax` is the result.
2. No calls.
3. The targets are `4011d4` and `4011ce`.
4. `jne 4011ce` goes backwards: a loop. The `jmp` at the start goes to its test. The loop ends when `%rdi` is 0.
5. `%rdi` = p, `%eax` = s.
6. In the loop, s grows by the `int` at offset 0, and p becomes the pointer at offset 8:

   ```c
   int s = 0;
   while (p != NULL) { s += p->value; p = p->next; }
   return s;
   ```

7. For the list 5, 7, 9: s is 5, 12, 21. For NULL, it returns 0 at once.

**Remember this pattern.** `mov 0x8(%rdi),%rdi` in a loop means `p = p->next`. An array *adds* a fixed number to the pointer. A list *loads* a new pointer from memory.

---

## 6. The patterns

The compiler uses the same few shapes again and again. For each one you see a small C function, its assembly, and how to recognise it. In all of them, `fail` ends the program and never returns.

### Compare with a constant

check_number from part 1, complete:

```asm
  40119c:  cmp    $0x2a,%edi
  40119f:  jne    4011a2 <check_number+0x6>
  4011a1:  ret
  4011a2:  sub    $0x8,%rsp
  4011a6:  call   401166 <fail>
```

**Recognise it:** `cmp $number`, a jump, and a call to the failure function on one of the two ways.

If n is not 42, the jump goes to fail. So n must be 42.

**Watch out.**

- Do not learn "`jne` is bad". The compiler can also use `je` to jump *over* the call. Always ask: **which way leads to the call?**
- `0x2a` is hex. A program that reads a decimal number wants 42.

### Compare two strings

**Rule.** `strcmp(a, b)` returns **0 if the texts are equal**. Otherwise it returns a negative or a positive number, depending on which text comes first.

So 0, which usually means "no", here means "no difference". From check_word:

```asm
  401184:  mov    $0x40200b,%esi          # 2nd argument: address of the text
  401189:  call   401040 <strcmp@plt>     # 1st argument: still in %rdi
  40118e:  test   %eax,%eax               # is the result 0?
  401190:  jne    401197 <check_word+0x17> # not 0 = different: go to fail
```

**Recognise it:** a fixed address goes into `%esi` (or `%edi`), then a call, then `test %eax,%eax`. To see the text, type `x/s 0x40200b`.

**Watch out.** A program may have its own comparison function, which could return 1 for equal. Then you must read that function.

### Read numbers with sscanf

The user types `5 15`. That is a text of four characters, not two numbers. `sscanf` reads the numbers out of a text:

```c
void two(char *s) {
    int a, b;
    if (sscanf(s, "%d %d", &a, &b) != 2) fail();
    if (b != a + 10) fail();
}
```

It must *change* a and b, so it needs their **addresses**. It returns **how many** values it could read. For `5 15` that is 2, and for `5 x` it is 1.

```asm
  401180:  sub    $0x18,%rsp              # room for a and b
  401184:  lea    0x8(%rsp),%rcx          # 4th argument: &b
  401189:  lea    0xc(%rsp),%rdx          # 3rd argument: &a
  40118e:  mov    $0x40200b,%esi          # 2nd argument: the format
  401193:  mov    $0x0,%eax
  401198:  call   401050 <__isoc99_sscanf@plt>
  40119d:  cmp    $0x2,%eax               # were 2 values read?
  4011a0:  jne    4011b4 <two+0x34>       # no: fail
  4011a2:  mov    0xc(%rsp),%eax          # a
  4011a6:  add    $0xa,%eax               # a + 10
  4011a9:  cmp    0x8(%rsp),%eax          # compare it with b
  4011ad:  jne    4011b9 <two+0x39>       # not equal: fail
  4011af:  add    $0x18,%rsp
  4011b3:  ret
```

**Recognise it:** one `lea ...(%rsp)` for each number, then the call, then `%eax` compared with a small number.

1. **Look at the format.** `x/s 0x40200b` shows `"%d %d"`: two `int`s.
2. **See where the numbers go.** The first `%d` belongs to the 3rd argument, `%rdx`: the address `0xc(%rsp)`. The second belongs to `%rcx`: `0x8(%rsp)`.
3. **Write the names down:** `0xc(%rsp)` = a, `0x8(%rsp)` = b. Read on with the names.

So b must be a + 10, and `5 15` is accepted.

**Watch out.** After the call, `x/2dw $rsp+8` shows `15 5`. The first number typed does not have to come first in memory. Only the order of the **arguments** counts.

### Two limits, one comparison

A die shows 1 to 6. In C, you test both ends:

```c
void dice(int n) { if (n < 1 || n > 6) fail(); }
```

In the assembly there is only one comparison:

```asm
  4011be:  sub    $0x1,%edi               # n - 1
  4011c1:  cmp    $0x5,%edi
  4011c4:  ja     4011c7 <dice+0x9>       # above 5, unsigned: fail
  4011c6:  ret
```

The trick: first move the good values down to 0 to 5. Then compare them as **unsigned**. A negative number, read as unsigned, is huge.

| n | n - 1 | Read as unsigned | Above 5? |
|---|---|---|---|
| 1 | 0 | 0 | no: accepted |
| 6 | 5 | 5 | no: accepted |
| 7 | 6 | 6 | yes: fail |
| 0 | -1 | 4294967295 | yes: fail |

**Rule.** Subtract L, `cmp $N`, `ja` to fail: the value must be from **L to L + N**. If nothing is subtracted, L is 0.

The subtraction may also be written as `lea -0x1(%rdi),%eax`.

**Watch out.** With `jg` (signed) instead of `ja`, 0 and all negative numbers would be accepted. **a**bove and **b**elow are unsigned, **g**reater and **l**ess are signed.

### A loop over an array

```c
void triple(int *a) {
    for (int i = 0; i < 4; i++)
        if (a[i] != 3 * i) fail();
}
```

```asm
  4011d0:  mov    $0x0,%eax               # i = 0
  4011d5:  jmp    4011da <triple+0xa>
  4011d7:  add    $0x1,%eax               # i++
  4011da:  cmp    $0x3,%eax
  4011dd:  jg     4011f3 <triple+0x23>    # i > 3: finished
  4011df:  movslq %eax,%rdx
  4011e2:  lea    (%rax,%rax,2),%ecx      # i + 2i = 3i
  4011e5:  cmp    %ecx,(%rdi,%rdx,4)      # a[i] compared with 3i
  4011e8:  je     4011d7 <triple+0x7>     # equal: next round
  4011ea:  sub    $0x8,%rsp
  4011ee:  call   401166 <fail>
  4011f3:  ret
```

**Recognise it:** a register starts at 0, grows by 1, is compared with a limit, and is the index in `(base,index,4)`.

- C says "go on while i < 4". The assembly says "leave if i > 3". For whole numbers this is the same.
- Each round demands one value. The array must be 0, 3, 6, 9.
- Here `je` is the *good* way: it jumps back, away from the call.

There is another form without a counter. The pointer itself moves, `add $0x4,%rdi`, until it reaches an end address. The 4 is the size of one element.

### switch with a jump table

In a hotel lobby, a board says "room 3: second floor, left". You do not try every door. For a `switch` with many cases, the compiler makes such a board. It is called a **jump table**: an array of code addresses, where the case number is the index.

```c
int pick(int k, int x) {
    switch (k) {
    case 0: return x + 7;
    case 1: return x * x;
    case 2:
    case 4: return x - 1;
    case 3: return -x;
    default: return 0;
    }
}
```

```asm
  4011f4:  cmp    $0x4,%edi
  4011f7:  ja     401215 <pick+0x21>      # not 0 to 4: default
  4011f9:  mov    %edi,%edi               # clears the top half of %rdi
  4011fb:  jmp    *0x402038(,%rdi,8)      # jump to table[k]
  401202:  lea    0x7(%rsi),%eax          # x + 7
  401205:  ret
  401206:  mov    %esi,%eax               # x * x
  401208:  imul   %esi,%eax
  40120b:  ret
  40120c:  lea    -0x1(%rsi),%eax         # x - 1
  40120f:  ret
  401210:  mov    %esi,%eax               # -x
  401212:  neg    %eax
  401214:  ret
  401215:  mov    $0x0,%eax               # default
  40121a:  ret
```

**Recognise it:** a range check with `ja`, then `jmp *` with an index and scale 8.

The `*` means: read an address from the table, and jump to *that*. The table starts at `0x402038`, and k can be 0 to 4. So print five entries of 8 bytes:

```text
(gdb) x/5gx 0x402038
0x402038:   0x0000000000401202   0x0000000000401206
0x402048:   0x000000000040120c   0x0000000000401210
0x402058:   0x000000000040120c
```

| k | Entry | Code there |
|---|---|---|
| 0 | `0x401202` | x + 7 |
| 1 | `0x401206` | x × x |
| 2 | `0x40120c` | x - 1 |
| 3 | `0x401210` | -x |
| 4 | `0x40120c` | x - 1, the same as 2 |

For k = 3 and x = 5, the result is -5.

**Watch out.**

- The pieces of code need not be in the order of the case numbers. Only the table knows.
- A case that is missing in the C code has the address of the default in the table.
- Many programs store 4-byte *distances* instead of addresses. Then you see `movslq (%rdx,%rdi,4),%rax`, `add %rdx,%rax`, `jmp *%rax`. The idea is the same: entry k plus the start of the table.

### Recursion

How many 1-bits are in n? Look at the last bit. Then ask the same question about the rest.

```c
int ones(unsigned n) {
    if (n == 0) return 0;
    return (n & 1) + ones(n >> 1);
}
```

```asm
  40121b:  test   %edi,%edi
  40121d:  jne    401225 <ones+0xa>
  40121f:  mov    $0x0,%eax               # n == 0: return 0
  401224:  ret
  401225:  push   %rbx
  401226:  mov    %edi,%ebx
  401228:  and    $0x1,%ebx               # keep n & 1 during the call
  40122b:  shr    $1,%edi                 # new argument: n >> 1
  40122d:  call   40121b <ones>           # calls itself
  401232:  add    %ebx,%eax               # result + the kept bit
  401234:  pop    %rbx
  401235:  ret
```

**Recognise it:** a `call` to the function's own start. Then find three things:

1. **The stop.** When does it return without calling? Here n = 0.
2. **The new argument.** Here n without its last bit.
3. **The work after the call.** Here the kept bit is added.

Then start with the smallest input and go up. For n = 5, which is `101`:

```text
ones(0) = 0
ones(1) = 1 + ones(0) = 1
ones(2) = 0 + ones(1) = 1
ones(5) = 1 + ones(2) = 2
```

**Watch out.** Do not forget the work after the call. The stop returns 0, but the function as a whole does not.

### A character as an index

In a secret code, a table says which letter replaces which. In C, the letter itself can choose the place in the table:

```c
const char table[] = "planters";

void code(char *s, char *out) {
    for (int i = 0; i < 3; i++)
        out[i] = table[s[i] & 7];
    out[3] = '\0';
}
```

A character is a number, such as 101 for 'e'. The table has only 8 letters. So `& 7` keeps the lowest 3 bits, which gives a number from 0 to 7. The heart of the loop, with i in `%rcx`:

```asm
  401240:  movzbl (%rdi,%rcx,1),%edx      # one character of s
  401244:  and    $0x7,%edx               # its lowest 3 bits
  401247:  movzbl 0x402060(%rdx),%edx     # the letter in the table
  40124e:  mov    %dl,(%rsi,%rcx,1)       # store it in out
```

**Recognise it:** `movzbl` (one byte), `and` with a mask such as `$0x7` or `$0xf`, and then the result as an index from a **fixed address**.

Which input gives "eat"? Work **backwards**:

1. **Number the letters in the table.** `x/s 0x402060` shows it:

   ```text
   index    0  1  2  3  4  5  6  7
   letter   p  l  a  n  t  e  r  s
   ```

2. **Look up the wanted letters.** e is 5, a is 2, t is 4.
3. **Find characters with these lowest 3 bits.** The small letters start at 'a' = `0x61`, which ends in `001` = 1. So b gives 2, c gives 3, d gives 4, e gives 5, f gives 6 and g gives 7. Then h gives 0, and it starts again.
4. The input is **"ebd"**.

It is not the only one. 'm' = `0x6d` also ends in `101` = 5, so "mbd" works too. A mask throws bits away, so several inputs can give the same result.

---

## 7. A complete worked example

An unknown function gets two numbers, and calls fail if they are wrong. Which numbers does it accept?

```asm
000000000040125e <mystery>:
  40125e:  sub    $0x8,%rsp
  401262:  lea    -0x1(%rdi),%eax
  401265:  cmp    $0x5,%eax
  401268:  ja     401284 <mystery+0x26>
  40126a:  mov    $0x0,%eax
  40126f:  add    %edi,%eax
  401271:  sub    $0x1,%edi
  401274:  jne    40126f <mystery+0x11>
  401276:  cmp    %esi,%eax
  401278:  jne    401289 <mystery+0x2b>
  40127a:  cmp    $0xf,%eax
  40127d:  jle    40128e <mystery+0x30>
  40127f:  add    $0x8,%rsp
  401283:  ret
  401284:  call   401166 <fail>
  401289:  call   401166 <fail>
  40128e:  call   401166 <fail>
```

**Step 1: arguments and result.** `%edi` and `%esi` are read before they are written, 4 bytes each: `int a` and `int b`. At the `ret`, `%eax` only holds something left over, so there is probably no result.

**Step 2: calls.** Only fail, three times.

**Step 3: jump targets.** The three calls at the end, and `40126f`.

**Step 4: loops and exits.** `jne 40126f` goes backwards: a loop of three instructions. The only good exit is the `ret`. To get there, we must pass three tests: `ja`, `jne 401289` and `jle`.

**Step 5: name the values, piece by piece.**

*The first test, `401262` to `401268`.* `%eax` is a - 1. Above 5, unsigned: fail. This is the range check from part 6, so **a is from 1 to 6**.

*The loop.* `%eax` starts at 0. Call it r. `%edi` is still a:

```text
again:  r = r + a
        a = a - 1
        if a is not 0, go to again
```

There is no `cmp`, because `sub` sets the flags too. For a = 3, r is 3, then 5, then 6. So r = a + (a - 1) + ... + 1.

*The second test, `401276`.* b must be equal to r.

*The third test, `40127a`.* If r <= 15, fail. So **r must be more than 15**.

**Step 6: write C.**

```c
void mystery(int a, int b) {
    if (a < 1 || a > 6) fail();
    int r = 0;
    do { r += a; a--; } while (a != 0);
    if (r != b) fail();
    if (r <= 15) fail();
}
```

**Step 7: solve and test.** There are only six values of a:

| a | 1 | 2 | 3 | 4 | 5 | 6 |
|---|---|---|---|---|---|---|
| r | 1 | 3 | 6 | 10 | 15 | **21** |

Only 21 is more than 15. So the answer is **a = 6 and b = 21**. We ran it with many other pairs, and it rejected them all.

**Watch out.** `jle` means less than *or equal*. So 15 fails, and a = 5 is not accepted.

**Could gdb have done this for you?** Partly. Put breakpoints on fail and at `0x401276`, and run with 6 and a wrong b, such as 20. `print $eax` then shows 21, the b you need. But if you had started with a = 5, gdb would show 15, which fails later. Reading the code tells you *why*.

### Check yourself: part A

1. A program contains `cmp $0x539,%edi` and prints "Access denied" for a wrong number. What can `strings` find: the message, the number, or both?
2. A line is `401194:  74 0a   je ...`. Which address does it jump to?
3. You stand on `call sum` in gdb. Where do you stop after `si`? After `ni`?
4. You stop at the first instruction of `f(long *p, int n)`. How do you see n? The first 3 elements of p? The return address?
5. `sub $0x61,%eax`, `cmp $0x19,%eax`, `ja` to fail. `%eax` holds a character. Which characters are accepted? ('a' is `0x61`.)
6. After `call strcmp` come `test %eax,%eax` and `je` to a call of fail. When does the program fail?
7. The user types `20 5` in the sscanf example. What is at `0x8(%rsp)` after the call, and what is in `%eax`? Is the input accepted?
8. With the table "planters" and the mask 7, find an input that gives "net".
9. What does this function compute? `%rdi` points to a node (value at 0, next at 8), and `%esi` is an `int`.

   ```asm
   q:  mov  $0, %eax
       jmp  T
   N:  mov  8(%rdi), %rdi
   T:  test %rdi, %rdi
       je   X
       cmp  %esi, (%rdi)
       jle  N
       add  $1, %eax
       jmp  N
   X:  ret
   ```

**Answers**

1. Only the message. The number, 1337, is part of an instruction.
2. The next instruction is at `0x401196`. 0x401196 + 0xa = `0x4011a0`.
3. `si`: at the first instruction of sum. `ni`: at the instruction after the `call`, when sum has finished.
4. `print $esi`. `x/3dg $rdi`, because a `long` has 8 bytes. `x/gx $rsp`.
5. 'a' to 'z'. `0x19` is 25, so the difference must be 0 to 25. Anything below 'a' becomes negative, which is huge as unsigned.
6. When the texts are **equal**, because then the result is 0.
7. 5, the second number. `%eax` is 2. It is not accepted, because 5 is not 20 + 10.
8. n is 3, e is 5, t is 4. So "ced", for example.
9. It counts the nodes whose value is **greater than** the second argument. `jle` skips the counting when the value is less or equal. For 5, 8, 3 and `%esi` = 4 it returns 2.

---

# Part B: the list

## 8. Linked list or array?

An **array** is a row of numbered seats. Seat 57 is easy to find. But if somebody new must sit at the front, everybody has to move.

A **linked list** is a treasure hunt. Each note tells you where the next one is. A new note at the front is easy. But to reach note 57, you must follow all the notes before it.

We write **O(1)** when the time does not depend on the number of elements n, and **O(n)** when it grows in step with n.

| Operation | Array | Linked list |
|---|---|---|
| read element i | O(1): start + i × size | O(n): follow i arrows |
| insert or remove at the front | O(n): move all the others | O(1): change a pointer or two |
| insert at the end | O(1) if there is room, otherwise copy everything to a bigger block | O(1) if you store where the last node is, otherwise O(n) |
| remove at the end | O(1) | O(n): you need the node *before* the last |

This is a **singly** linked list: each node knows only the next one, so you cannot go back.

**Watch out.** "Inserting into a list is O(1)" is only true if you already stand at the place. *Finding* a place in the middle costs O(n).

### Memory and cache

Store a million `int`s, and then add them up.

- **Space.** The array takes 4 MB. In a list, each `int` needs a node of 16 bytes: 4 for the value, 4 of padding, 8 for the pointer. `malloc` also keeps its own records, so on our machine each node used 32 bytes. That is 32 MB, eight times as much.
- **Cache.** A cache block of 64 bytes holds 16 `int`s of the array: at most one miss, then 15 hits. The nodes of a list can lie anywhere, so each one may be a miss. And the processor cannot fetch the next node early, because its address is *inside* the current one.

One test gave the times below. They are only rough, and depend on the machine.

| Data | Time to add a million `int`s |
|---|---|
| array | about 0.6 ms |
| list, nodes in order in memory | about 3 ms |
| list, nodes in random order in memory | about 100 ms |

All three are O(n), so O(n) does not tell you everything.

**When is a list right?** When you mostly add and remove at the ends, and do not know the size in advance. A queue is exactly that.

---

## 9. The node inside the struct

### Why

In part A, a node held an `int`. A list of songs would need another kind of node, and the same list code once more. But the list code only cares about the arrows. So from here on, **`struct node` is only the arrow**, and we put it *inside* the data:

```c
struct node { struct node *next; };       /* only an arrow, no value */

struct song {
    int id;
    char *title;
    struct node link;                     /* the arrow, inside the song */
};
```

The list in the lab is built this way too. Think of a coat with a small loop sewn into it. The hook needs only the loop, whatever kind of coat it is. Here `link` is the loop.

```text
             song 1                 song 2                 song 3
          +----------+           +----------+           +----------+
          | id       |           | id       |           | id       |
          | title    |           | title    |           | title    |
head ---> | link   --|---------> | link   --|---------> | link NULL|
          +----------+           +----------+           +----------+
```

**Rule.** The arrows go from **node to node**. They point to the field `link` in the *middle* of a song, not to its start.

This has two advantages:

- The same list code works for songs, photos, and anything else with a node in it.
- The node needs no `malloc` of its own. That is one block less, and one call less that can fail.

### The way back

The list gives you a pointer to a node. You want the song. How do you get from the loop to the coat? First the layout, with the rules from [Alignment and padding](02-c.md#alignment-and-padding):

```text
address   0x5000   0x5004    0x5008    0x5010    0x5018
          | id     | padding | title   | link    |
offset    0        4         8         16        24
          ^                            ^
          the song starts here         you have this address
```

`link` is always 16 bytes after the start. So the start is always 16 bytes *before* `link`: 0x5010 - 0x10 = `0x5000`.

**Rule.** Address of the struct = address of the node **minus the offset** of the node in the struct.

You need not count the 16 yourself. `offsetof(struct song, link)`, from `<stddef.h>`, is worked out by the compiler. If you add a field later, it is still right.

### The macro, piece by piece

A **macro** is a piece of text that is pasted into your code before it is compiled. The usual one for this job is called `container_of` or `list_entry`. In a simple form:

```c
#define container_of(p, type, member) \
    ((type *)((char *)(p) - offsetof(type, member)))

struct song *s = container_of(n, struct song, link);
```

You give it **what you have** (a pointer to the node), **what you want** (the type around it), and **the name of the field**. Read it from the inside, with n = `0x5010`:

| Piece | What it does | Value |
|---|---|---|
| `p` | the pointer to the node | `0x5010` |
| `(char *)(p)` | the same address, but now it counts in **bytes** | `0x5010` |
| `offsetof(type, member)` | the distance from the start to link | 16 |
| `(char *)(p) - 16` | go back 16 bytes | `0x5000` |
| `(type *)(...)` | "this is the address of a song" | `0x5000` |

**Why the cast to `char *`?** Subtracting from a pointer moves by whole *elements*. A `struct node` has 8 bytes. So without the cast, "minus 16" goes back 16 × 8 = 128 bytes, to `0x4f90`, far outside the song. A `char` has 1 byte, so with the cast, 16 means 16 bytes.

In assembly, all of this is one instruction, and no memory is read: `lea -0x10(%rdi),%rax`.

**Watch out.**

- Nothing checks the macro. If the node really sits in a photo and you ask for a `struct song`, you get a wrong address and no warning.
- Test for NULL *before* you use it. NULL minus 16 is a strange address that is not NULL.
- `(struct song *)n`, without the subtraction, is right only if the node is the *first* field.

---

## 10. A queue and a stack in one list

A **queue** is first in, first out, like people waiting in a shop. A **stack** is last in, first out, like a pile of plates. The first node of a list is the **head**, and the last is the **tail**.

**Rule.** Always remove at the head. Insert at the **tail**, and you have a queue. Insert at the **head**, and you have a stack.

| Insert A, B, C | The list | Removed first |
|---|---|---|
| at the tail (queue) | A → B → C | A, the oldest |
| at the head (stack) | C → B → A | C, the newest |

### What the list remembers

```c
struct list {
    struct node *head;      /* first node, or NULL */
    struct node *tail;      /* last node, or NULL  */
    int size;               /* number of nodes     */
};
```

`head` alone would be enough. The other two are there for speed. Without `tail`, you must walk to the end for each new element. Without `size`, you must count. With them, both are O(1).

The price is that three things must now always agree. Something that is true before and after every operation is called an **invariant**. This list has four:

1. If the list is empty, `head` **and** `tail` are NULL.
2. If it is not empty, `tail` is the node you reach by following the arrows to the end.
3. The last node's `next` is NULL.
4. `size` is the number of nodes.

Now three fragments, for a list that already has several elements. The special cases come after them.

### Insert at the head

```c
n->next = list->head;       /* 1. the new node points to the old first */
list->head = n;             /* 2. the list starts at the new node      */
```

If you do line 2 first, the only copy of the old first address is overwritten. Then line 1 makes n point to *itself*:

```text
right:   head -> n -> A -> B -> NULL

wrong:   head -> n --+         A -> B -> NULL   (lost)
                 ^   |
                 +---+
```

A and B can no longer be reached, and a walk through the list never ends.

**Rule.** Connect the **new** node first. Then change the list. Before you overwrite a pointer, ask: *is this the only place where that address is stored?*

### Insert at the tail

```c
n->next = NULL;             /* it will be the last         */
list->tail->next = n;       /* the old last points to it   */
list->tail = n;             /* now it is the last          */
```

If you swap the last two lines, `list->tail` is already n. So n points to itself, and the old last node never learns about it.

### Remove at the head

```c
struct node *n = list->head;     /* remember it                    */
list->head = n->next;            /* the second becomes the first   */
```

n is now outside the list, but it still exists in memory (part 12).

### The special cases

| Case | What goes wrong with the fragments | What to do |
|---|---|---|
| **NULL list**: there is no list at all | even `list->head` follows NULL | test `list == NULL` first, and report failure |
| **empty list**, insert | there is no old tail, so `list->tail->next` follows NULL | the new node becomes head **and** tail |
| **empty list**, remove | there is nothing to take, and `n->next` follows NULL | test `list->head == NULL`, and report failure |
| **one element**, remove | `head` becomes NULL by itself, but `tail` does not | set `tail` to NULL too |

The last one is easy to miss, because nothing looks wrong at first. But `tail` still points to the removed node. The *next* insert at the tail connects the new element to that old node, and `head` stays NULL. The new element has disappeared. If the old node was freed, it is also a use after free.

**Method.** Go through the four invariants for **no list, 0, 1, 2 and many** elements. Change `size` in the same function that changes the arrows, but only if the operation succeeded.

**Watch out.** The order of the tests matters: `if (list == NULL || list->head == NULL)`. If `list` is NULL, `||` never looks at the second part. The other way round, you follow a NULL pointer.

---

## 11. Reversing a list

### Turn one arrow at a time

You follow a trail of arrows, and turn each one round. Before you turn an arrow, remember where it pointed. Otherwise you cannot go on.

So you need three pointers: `prev` (the node before), `cur` (the node now) and `next` (the node after).

```c
struct node *prev = NULL, *cur = head;
while (cur != NULL) {
    struct node *next = cur->next;    /* 1. save the way forward */
    cur->next = prev;                 /* 2. turn the arrow       */
    prev = cur;                       /* 3. move prev            */
    cur = next;                       /* 4. move cur             */
}
/* now prev is the new first node */
```

With the list A → B → C:

| After round | prev | cur | Already turned | Still to do |
|---|---|---|---|---|
| start | NULL | A | nothing | A → B → C |
| 1 | A | B | A | B → C |
| 2 | B | C | B → A | C |
| 3 | C | NULL | C → B → A | nothing |

`cur` is NULL, so the loop ends. The new head is `prev`, which is C.

- **The tail.** The old first node, A, is now the last. So `tail` must change too. `size` does not.
- **Empty list:** the loop never runs, and `prev` is NULL. **One element:** its arrow is set to NULL again. Both are right without extra code.
- **Cost:** O(n) time and three extra pointers. No node moves, and nothing is allocated.

**Watch out.** Without line 1, line 2 overwrites the only arrow to the rest of the list. If you then write `cur = cur->next`, you get NULL in round 1. The loop stops, and B and C are lost.

### Why not recursion?

You can also reverse the rest of the list with a call to yourself, and then attach the first node at the end. That is correct C, and it works for a thousand elements. With a million, it crashes. Why?

**Rule.** Each call that waits for another needs its own stack frame. If the recursion goes one level deeper per element, n elements need n frames at the same time.

We compiled such a function without optimisation. One call needs:

```text
return address     8 bytes     (pushed by call)
saved %rbp         8 bytes     (push %rbp)
locals            32 bytes     (sub $0x20,%rsp)
                  --------
                  48 bytes
```

The stack on Linux is normally limited to 8 MB. (`ulimit -s` prints 8192, in units of 1024 bytes.)

```text
needed:       1 000 000 × 48  =  48 000 000 bytes, about 48 MB
available:    8192 × 1024     =   8 388 608 bytes
so at most:   8 388 608 / 48  =   about 174 000 calls
```

When we ran it, 170 000 elements worked, and 180 000 gave a segmentation fault. With `-O1` a frame took only 16 bytes, but 16 MB is still too much.

The C code has no wrong pointer. The stack is just too small. A loop uses **one** frame, however long the list is. The same holds for counting or freeing a list.

---

## 12. Who owns the memory?

### One owner for each block

Two friends share a library book. If each thinks "the other one will return it", it never comes back: a **leak**. If both try to return it, that is wrong too: a **double free**.

**Rule.** Every block from `malloc` has exactly one **owner**: the part of the program that must free it. For each function, ask: does it take over a block, give one away, or only borrow it?

### Two blocks per element

Somebody gives your function a `char *title`. Why not just store the pointer, `s->title = title`? That copies the *address*. If the caller then changes or frees the text, the song's title is changed or dangling too. So the song needs its own copy, and each element has **two** heap blocks:

```text
block 1: the song, 24 bytes                 block 2: the text, 4 bytes
0x5000                                      0x6000
+------+---------+----------+--------+      +---+---+---+----+
| id   | padding | 0x6000   | link   |      | c | a | t | \0 |
+------+---------+----------+--------+      +---+---+---+----+
                     |                        ^
                     +------------------------+
```

`strlen("cat")` is 3, but the zero byte needs room too. So ask for `strlen(title) + 1` bytes.

**Watch out.**

- `malloc(sizeof(s))` gives 8 bytes, the size of the *pointer*. Write `sizeof(struct song)`, or `sizeof(*s)`.
- `strlen(title + 1)` has the bracket in the wrong place. For "cat" it is the length of "at": 2.

### When malloc fails halfway

You pack a suitcase, and the trip is cancelled. You unpack, and everything is as before.

```c
struct song *s = malloc(sizeof(struct song));
if (s == NULL)
    return NULL;                          /* nothing to undo */

s->title = malloc(strlen(title) + 1);
if (s->title == NULL) {
    free(s);                              /* undo the first malloc */
    return NULL;
}
strcpy(s->title, title);                  /* copies the zero byte too */
```

**Rule.**

1. Check **every** `malloc`, right after the call.
2. If one fails, free what *this* function has allocated so far, and report failure.
3. Change the list **last**, when nothing can fail any more.

| What fails | Already allocated | Undo | The list |
|---|---|---|---|
| first `malloc` | nothing | nothing | unchanged |
| second `malloc` | the struct | `free(s)` | unchanged |
| nothing | struct and text | | now connect the node: this cannot fail |

Connecting the node only changes pointers. So if it comes last, the list never holds a half-finished song. The caller sees "all or nothing".

**Watch out.** `if (s->title == NULL) return NULL;` tests for the failure, but leaks the struct. s held its only address, and s disappears when the function returns.

### Copying into a buffer of n bytes

Now the caller gives you a buffer and its size, and wants a text in it. The text may be too long. Put "green" into 4 bytes:

```text
wrong:   g r e e       no zero byte: this is not a string
right:   g r e \0      three letters and the zero byte
```

**Rule.** A buffer of n bytes holds at most **n - 1** characters. Always write the zero byte.

```c
if (n > 0) {
    size_t len = strlen(text);
    if (len > n - 1) len = n - 1;     /* too long: cut it off */
    memcpy(buf, text, len);
    buf[len] = '\0';
}
```

**Watch out.**

- Why `n > 0`? A `size_t` is unsigned. For n = 0, `n - 1` is not -1 but the largest number there is, and nothing is cut off.
- `strncpy(buf, text, n)` looks like the answer. But if the text has n characters or more, it writes **no** zero byte. Then you must set `buf[n - 1] = '\0'` yourself.

### Freeing a whole list

```c
for (n = head; n != NULL; n = n->next)     /* WRONG */
    free(container_of(n, struct song, link));
```

After the `free`, `n = n->next` reads from the freed block: use after free. So save the way forward first, as in the reversal:

```c
while (n != NULL) {
    struct node *next = n->next;           /* save first */
    /* ... free the text, then the song around n ... */
    n = next;
}
```

**The order inside.** Free the text **before** the song. The only pointer to the text is in the song, and after `free(s)` you may not read `s->title`.

**Which address?** `free` needs exactly the address that `malloc` returned: `0x5000`, the song. `free(n)`, with the node at `0x5010`, is an error. The node is *inside* block 1, and disappears with it.

### Removing is not freeing

- **Remove**: take the element out of the chain. Its memory still exists, and somebody owns it. Often it is the caller, who wants to read the title.
- **Free**: give the memory back. After that, nobody may use it.

| Mistake | Result |
|---|---|
| remove, but nobody frees | memory leak |
| free, but do not remove | the list points to freed memory |
| the list frees it, and the caller too | double free |

---

## 13. Tools that find memory errors

### Two tools

A program with a memory error can look perfectly fine. Two tools watch it *while it runs*, and report what goes wrong:

- **AddressSanitizer** (ASan) is part of the compiler. It adds a check around each memory access, and puts forbidden zones around each block.
- **Valgrind** runs the finished program in a simulated processor, and watches from outside.

```text
gcc -g -fsanitize=address prog.c -o prog        AddressSanitizer
./prog

gcc -g prog.c -o prog                           Valgrind
valgrind --leak-check=full ./prog
```

`-g` adds line numbers, so that the report can name the line.

| | AddressSanitizer | Valgrind |
|---|---|---|
| Compile again? | **yes** | no (but `-g` helps) |
| Speed (rough, depends on the program) | about 2 times slower | about 10 to 50 times slower |
| At the first error | normally stops | goes on |
| Outside a heap block, use after free, double free, leaks | yes | yes |
| Outside a **local array** | yes | usually **no** |
| Using a value that was **never set** | **no** | yes |

Use one or the other, not both in the same run.

### Reading a report

This function forgets the zero byte:

```c
char *copy(const char *s) {
    char *c = malloc(strlen(s));      /* line 5 */
    strcpy(c, s);                     /* line 6 */
    return c;
}
```

We call `copy("cat")` in line 10, and print the result. Without a tool, the program prints `cat`, and nobody notices. With ASan (shortened):

```text
ERROR: AddressSanitizer: heap-buffer-overflow on address 0x502000000013
WRITE of size 4 at 0x502000000013 thread T0
    #0 in strcpy
    #1 in copy copy.c:6
    #2 in main copy.c:10
0x502000000013 is located 0 bytes after 3-byte region
allocated by thread T0 here:
    #0 in malloc
    #1 in copy copy.c:5
```

**Method.** Ask four questions:

1. **What kind of error?** `heap-buffer-overflow`: outside a heap block.
2. **Read or write?** A write of 4 bytes.
3. **Where in my code?** Go down the list to the first line in *your* file: line 6. The top line is often a library function.
4. **Which block?** "0 bytes after 3-byte region": directly behind a block of 3 bytes, made in line 5.

So 3 bytes were reserved, and 4 were needed. The report starts where the damage *happened* (line 6), but the mistake is where the block was *made* (line 5).

Valgrind calls the same error "Invalid write of size 1 ... 0 bytes after a block of size 3 alloc'd". Size 1 is right too: only one of the 4 bytes is outside.

**Use after free.** This is the wrong loop from part 12, as Valgrind sees it. (Here the text is freed as well, in the line before the song.)

```text
Invalid read of size 8
   at main (songs.c:17)
 Address 0x4a7a100 is 16 bytes inside a block of size 24 free'd
   at free
   by main (songs.c:19)
```

It reads 8 bytes, so perhaps a pointer. The block has 24 bytes, so it is a song. Offset 16 is `link`. "free'd" in line 19: the song is already gone. So this is `n = n->next` after the `free`. ASan calls it `heap-use-after-free`.

**A leak.** Here the song was freed, but not its text:

```text
4 bytes in 1 blocks are definitely lost in loss record 1 of 1
   at malloc
   by main (leak.c:7)
```

"Definitely lost" means that no pointer leads to the block any more. The report shows where the block was **made**, not where the `free` is missing. If you forget the whole song, its text is called "indirectly lost": only a lost block points to it.

### Why silence proves nothing

```c
char *p = malloc(8);
if (argc > 1) strcpy(p, argv[1]);    /* argv[1]: a word typed after the program name */
free(p);
```

Run it without a word, and both tools are silent. Run it with `toolongstring`, and ASan reports an overflow. The mistake was there all the time, but the first run did not go that way.

**Rule.** A report shows a real mistake. Silence only means: *in this run, nothing happened that this tool can see*.

So test the special cases too: NULL, empty, one element, a text that is too long. In normal runs `malloc` almost never fails, so make it fail on purpose. Otherwise the lines that handle it never run.

---

## 14. Running time

### Count the steps

You put books on a long shelf, always at the end. If you walk from the left each time, the first books are quick, but the thousandth takes a thousand steps.

In the same way, build a list of n elements by inserting at the tail, **without** a tail pointer. The first insertion walks past 0 nodes, the second past 1, and so on:

```text
0 + 1 + 2 + ... + (n - 1)  =  n × (n - 1) / 2,  about n²/2
```

This is **O(n²)**. For a million elements, compare:

| Order | Example | Steps | If one step takes 1 nanosecond |
|---|---|---|---|
| O(1) | read `size`, insert at the head | a few | a few nanoseconds |
| O(n) | count the nodes, reverse, free all | 1 000 000 | 1 ms |
| O(n²) | insert them all at the tail, walking each time | 500 000 000 000 | 500 s, more than 8 minutes |

(1 nanosecond is a number that is easy to calculate with. A step that misses the cache takes much longer.)

**With** a tail pointer, each insertion is O(1), so all n together are O(n).

**Rule.** When n doubles, O(1) stays the same, O(n) doubles, and O(n²) becomes **4 times** as much.

We measured the insertions at the tail. The times are rough and depend on the machine, but look at how they grow:

| n | Walking each time | With a tail pointer |
|---|---|---|
| 10 000 | 0.07 s | 0.0002 s |
| 20 000 | 0.26 s | 0.0004 s |
| 40 000 | 1.1 s | 0.0007 s |
| 80 000 | 4.4 s | 0.0015 s |

**Watch out.** *One* insertion with a walk is O(n), and one millisecond is nothing. But n of them are n × O(n) = O(n²).

### Check yourself: part B

`struct photo { char kind; int size; struct node link; char *name; };`

1. Find the offsets and the size of `struct photo`.
2. A node inside a photo is at `0x7048`. Where does the photo start? Where is its field name?
3. In `container_of`, somebody leaves out `(char *)`. How many bytes does it go back for a photo?
4. What is wrong here? `list->tail = n; list->tail->next = n;`
5. You remove the only element of a list. Which fields must change, and to what?
6. The list A → B → C → D is reversed with the loop from part 11. What are `prev` and `cur` after two rounds, and which arrows are there?
7. A recursion uses 64 bytes for each call. Does it work for 200 000 elements, with a stack of 8 MB?
8. A list holds 3 songs. You free the three structs, but not the titles. How many blocks leak?
9. A buffer has 8 bytes. What is in it after a correct copy of "elephants"?
10. Valgrind says "Invalid write of size 1 ... 0 bytes after a block of size 12 alloc'd". What is the likely mistake?
11. Why is removing the *last* element O(n), although the list has a tail pointer?
12. ASan is silent for your program. Name two kinds of errors that can still be there.

**Answers**

1. kind at 0, size at 4 (after 3 bytes of padding), link at 8, name at 16. The size is 24.
2. 0x7048 - 8 = `0x7040`. The field name is at 0x7040 + 16 = `0x7050`.
3. The offset is 8, but it counts in nodes of 8 bytes: 8 × 8 = 64 bytes instead of 8.
4. After the first statement, `list->tail` is n. So n points to itself, and the old last node does not lead to n. The two must be swapped.
5. All three: head = NULL, tail = NULL, size = 0.
6. `prev` is B and `cur` is C. The arrows are B → A → NULL and C → D → NULL.
7. No. 200 000 × 64 = 12 800 000 bytes, and the stack has only 8 388 608.
8. Three: one text for each song.
9. "elephan" and the zero byte: 7 characters + 1.
10. The + 1 for the zero byte was forgotten. The text has 12 characters and needs 13 bytes.
11. The node *before* the last must become the new tail, and its `next` must be NULL. To find it, you must walk from the head.
12. Errors in code that did not run, for example when `malloc` fails. And the use of values that were never set.

---

## All the rules in short

**The tools**

- Gone after compiling: comments, types, names of local variables. Left: instructions, stored texts, and symbols (unless stripped).
- Static, run nothing: `strings` (text), `objdump -t` (symbols), `objdump -d` (assembly). Dynamic: gdb, real values for one input.
- objdump line: address, bytes, instruction. All in hex. `<f+0x17>` = `0x17` bytes after the start of f. A jump distance counts from the *next* instruction.

**gdb**

| Command | What it does |
|---|---|
| `break f`, `break *0x401190` | stop at a function, at an address |
| `run ARGS`, `continue` | start; go on to the next breakpoint |
| `si` / `ni` | one instruction: **into** / **over** a call |
| `finish` | run until the function returns; the result is in `$rax` |
| `disas` | show the function; `=>` is the next instruction |
| `info registers`, `info breakpoints` | show all registers, all breakpoints |
| `print $rax`, `print/x $rax` | the **number** in the register, decimal or hex |
| `x/s $rdi` | go to the address: a string |
| `x/4dw $rdi` | 4 `int`s, decimal |
| `x/2gx $rdi` | 2 × 8 bytes, hex: a node, pointers, the stack |
| `x/3i $rip` | the next 3 instructions |
| `backtrace` | who called whom |
| `kill`, `quit` | end the program, leave gdb |

- Sizes for `x`: `b` 1, `h` 2, `w` 4, `g` 8 bytes.
- A breakpoint stops **before** the instruction runs. So one on the failure function stops in time.
- At the first instruction of a function, `(%rsp)` is the return address.

**Reading an unknown function**

Arguments and result → calls → jump targets → loops and exits → names → C → test with a small input.

| You see | It means |
|---|---|
| `cmp $N, X`, a jump, a call of fail | X must (or must not) be N: which way leads to the call? |
| `call strcmp`, `test %eax,%eax` | compares texts; 0 = equal |
| `lea` into `%rdx` and `%rcx`, `call sscanf`, `cmp $2,%eax` | reads two numbers: the 1st to `(%rdx)`, the 2nd to `(%rcx)` |
| subtract L, `cmp $N`, `ja` to fail | X is from L to L + N |
| `(base,index,4)`, index + 1, a jump back | loop over an `int` array |
| `ja`, then `jmp *T(,%rdi,8)` | `switch`; print the table with `x/gx` |
| a `call` to itself | recursion: find the stop, the new argument, the work after the call |
| `and $0x7`, then an index from a fixed address | table with 8 entries; work backwards from the wanted letter |
| `mov 0x8(%rdi),%rdi` in a loop | p = p->next |

- `ja jb` unsigned, `jg jl` signed. A negative number is huge as unsigned.

**The list**

- Array: element i in O(1), small, good for the cache. List: O(1) at the head, and at the tail for inserting. O(n) to find something.
- Struct = address of the node - `offsetof(type, field)`. Cast to `char *` first, to count in bytes.
- Remove at the head. Insert at the tail: queue. Insert at the head: stack.
- Connect the new node first, then change the list. Never overwrite the only copy of an address.
- Empty list: head = tail = NULL, size = 0. Test with no list, 0, 1, 2 and many elements.
- Reverse: save next, turn the arrow, move prev, move cur. The old head becomes the tail.
- Recursion per element: 1 000 000 × 48 bytes = 48 MB, but the stack has about 8 MB. Use a loop.

**Memory**

- Each block has one owner, who frees it once. Removing is not freeing.
- A copy of a text needs `strlen + 1` bytes. A buffer of n bytes: at most n - 1 characters, then `'\0'`. Beware of n = 0.
- Check every `malloc`. If the second fails, free the first. Change the list last.
- Freeing: save next, free the text, then the struct.
- ASan: compile with it, sees local arrays. Valgrind: no new compilation, slower, sees values that were never set. Silence proves nothing about code that did not run.

**Running time**

- n doubles: O(1) the same, O(n) twice, O(n²) four times.
- n insertions with a walk each: about n²/2 steps. With a tail pointer: about n.
