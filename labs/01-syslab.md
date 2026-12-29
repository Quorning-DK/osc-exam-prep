# syslab - Binary Bomb and C list

Worth up to **10** theory points at the exam. Lab pages: [part 1, Binary Bomb, and part 2, C list](https://github.itu.dk/pages/elpo/Pintos_OS/book/lab1/binlab/binlab-introduction.html) (ITU login). All labs: [overview](README.md).

**Full explanation from scratch:** [Reading programs and building lists](../explanations/lab-1-syslab.md). This page is the short version.

**Contents:** [What the lab is about](#what-the-lab-is-about) | [The theory in simple words](#the-theory-in-simple-words) | [Where to find it](#where-to-find-it) | [Likely theory questions (guesses)](#likely-theory-questions-guesses) | [Easy to mix up](#easy-to-mix-up)

## What the lab is about

**Part 1, Binary Bomb.** You get a finished program without its C code. It asks for six lines of text, one for each phase. A wrong line makes the bomb "explode". So you must read the *assembly* to find out what each phase wants. The tools are `gdb`, `objdump` and `strings`.

*What it teaches:* x86-64 instructions, how arguments are passed, the stack, and how to use a debugger.

**Part 2, C list.** You write a linked list of strings in C, which works both as a queue and as a stack. The list can have more than a million elements, `malloc` can fail, and no memory may leak.

*What it teaches:* pointers, structs, `malloc` and `free`, strings, and thinking about running time.

| Part | Points | Pass, bachelor | Pass, master |
|---|---|---|---|
| Binary Bomb | 70, minus 1 for each explosion (at most 10) | 25 | 35 |
| C list | 100 | 75 | 90 |

## The theory in simple words

### Reading a program without its C code

The compiler throws away names, types and comments. What remains is instructions. You can still get the meaning back, because the compiler uses the same patterns again and again:

| You see | It usually means |
|---|---|
| `cmp` or `test`, then a conditional jump | an `if`, or the test of a loop |
| a jump **backwards** | a loop |
| `(%rdi,%rsi,4)` | an element of an `int` array |
| `mov 8(%rdi), %rdi` inside a loop | a walk through a linked list |
| a function that calls itself | recursion |
| a fixed number put in `%esi` just before a `call` | the second argument of the function |

**Three facts solve most of the reading.** Arguments 1 to 6 are in `%rdi, %rsi, %rdx, %rcx, %r8, %r9`. The result comes back in `%rax`. `cmp a, b` works out **b - a** and keeps only the flags.

### What the tools do

- `strings` prints every piece of readable text in the file. It runs nothing.
- `objdump -d` translates all machine code to assembly. `objdump -t` prints the symbol table: the names of functions and global variables. They run nothing either.
- `gdb` **runs** the program, and can stop it. A *breakpoint* stops it before a chosen instruction. `si` runs one instruction and goes *into* a call. `ni` runs one instruction and goes *over* a call. `finish` runs until the current function returns.

Static tools (`strings`, `objdump`) show what *could* happen. `gdb` shows the real values in registers and memory.

### The list node inside the struct

The usual linked list has a node with a pointer to the data. This lab does it the other way round: the node is a small part **inside** the data.

```c
struct list_elem { struct list_elem *next; };
struct text      { char *value; struct list_elem elem; };
```

The list code only knows `list_elem`. So the same list code works for every kind of data. Pintos and Linux use the same idea.

But how do you get from the node back to the string? The compiler knows that `elem` always lies 8 bytes after the start of `struct text`:

```text
struct text:   | value (8 bytes) | elem.next (8 bytes) |
offset           0                 8
                 ^                 ^
                 start             you have this pointer
```

Start of the struct = address of `elem` **minus 8**. If `elem` is at `0x5018`, the struct starts at `0x5010`.

### Memory: who owns what?

- A string of n characters needs **n + 1** bytes, because of the zero byte at the end.
- Copying a `char *` copies only the address. For a copy of your own, allocate new bytes and copy the characters.
- One element here has **two** heap blocks: the struct and its string. Free both. Free the string first, because you find it through the struct.
- `malloc` can return NULL. Then nothing was allocated, and you must not follow the pointer.

### Why speed and recursion matter

With a million elements, "walk to the end each time" is very slow. Adding n elements that way takes about n²/2 steps: 500 000 000 000 for a million. With a direct way to the end, each one takes the same short time, **O(1)**. The price is more fields to keep correct.

Recursion makes a new stack frame for each element. With 48 bytes in a frame, a million elements need 48 MB. The stack on Linux is normally 8 MB. So the program crashes, although the C code looks right. A loop uses one frame.

### Tools that find memory errors

**AddressSanitizer** (`gcc -fsanitize=address`) puts checks into the program when it is compiled. It finds writes outside heap blocks, use after `free`, double `free`, and leaks. **Valgrind** runs the finished program in a simulator and needs no new compilation, but it is slower. You use one or the other, not both.

Both only find errors on paths that the program really runs.

## Where to find it

Slide numbers are PDF page numbers.

| Topic | Our explanation | Slides | Book section |
|---|---|---|---|
| Registers and their parts | [1 Assembly: Registers](../explanations/01-assembly.md#registers), [1 Assembly: Parts of a register](../explanations/01-assembly.md#parts-of-a-register) | [01](../slides/01-assembly.pdf) p35-37 | [7.1.1. Registers](https://diveintosystems.org/singlepage/#_registers), [7.1.2. Advanced Register Notation](https://diveintosystems.org/singlepage/#_advanced_register_notation) |
| Reading an instruction | [1 Assembly: Anatomy of an instruction](../explanations/01-assembly.md#anatomy-of-an-instruction) | [01](../slides/01-assembly.pdf) p40-41, 43 | [7.1.3. Instruction Structure](https://diveintosystems.org/singlepage/#_instruction_structure), [7.2. Common Instructions](https://diveintosystems.org/singlepage/#_common_instructions) |
| Memory operands, `lea` | [1 Assembly: Memory operands](../explanations/01-assembly.md#7-memory-operands) | [01](../slides/01-assembly.pdf) p48-50 | [7.1.4. An Example with Operands](https://diveintosystems.org/singlepage/#_an_example_with_operands), [7.3.3. The Load Effective Address Instruction](https://diveintosystems.org/singlepage/#_the_load_effective_address_instruction) |
| Flags, `cmp`, `test`, jumps | [1 Assembly: Decisions: flags, compare and jump](../explanations/01-assembly.md#8-decisions-flags-compare-and-jump) | [01](../slides/01-assembly.pdf) p44-47, 51-53 | [7.4.1. Preliminaries](https://diveintosystems.org/singlepage/#_preliminaries) |
| `if` and loops in assembly | [2 C: if and loops as assembly](../explanations/02-c.md#8-if-and-loops-as-assembly) | [02](../slides/02-c.pdf) p102-107 | [7.4.2. if Statements in Assembly](https://diveintosystems.org/singlepage/#_if_statements_in_assembly), [7.4.3. Loops in Assembly](https://diveintosystems.org/singlepage/#_loops_in_assembly) |
| Arguments and result | [2 C: Arguments and result](../explanations/02-c.md#arguments-and-result) | [02](../slides/02-c.pdf) p57, 80 | [7.5.1. Function Parameters](https://diveintosystems.org/singlepage/#_function_parameters) |
| Stack, `call`, `ret`, stack frame | [2 C: call and ret: finding the way back](../explanations/02-c.md#call-and-ret-finding-the-way-back), [2 C: The stack frame](../explanations/02-c.md#the-stack-frame) | [02](../slides/02-c.pdf) p58-63, 76-79, 81-82 | [7.5. Functions in Assembly](https://diveintosystems.org/singlepage/#_functions_in_assembly) |
| Saved registers | [2 C: Who saves the registers?](../explanations/02-c.md#who-saves-the-registers) | [02](../slides/02-c.pdf) p57, 82 | [7.5. Functions in Assembly](https://diveintosystems.org/singlepage/#_functions_in_assembly) |
| Recursion | [2 C: Recursion](../explanations/02-c.md#recursion) | [02](../slides/02-c.pdf) p64-65 | [7.6. Recursion](https://diveintosystems.org/singlepage/#_recursion) |
| Arrays and structs in assembly | [2 C: Arrays, pointers and structs as assembly](../explanations/02-c.md#10-arrays-pointers-and-structs-as-assembly) | [02](../slides/02-c.pdf) p95-101 | [7.7. Arrays](https://diveintosystems.org/singlepage/#_arrays), [7.9. structs in Assembly](https://diveintosystems.org/singlepage/#_structs_in_assembly) |
| `gdb` | [Lab 1: gdb: stop and step](../explanations/lab-1-syslab.md#3-gdb-stop-and-step), [Lab 1: gdb: look at memory](../explanations/lab-1-syslab.md#4-gdb-look-at-memory) | [08](../slides/08-optimism.pdf) p26, 48 (only named, for finding addresses) | [3.2.2. Common GDB Commands](https://diveintosystems.org/singlepage/#_common_gdb_commands), [3.5.1. Using GDB to Examine Binary Code](https://diveintosystems.org/singlepage/#_using_gdb_to_examine_binary_code) |
| `objdump` | [Lab 1: One line of objdump](../explanations/lab-1-syslab.md#2-one-line-of-objdump) | [01](../slides/01-assembly.pdf) p51, [02](../slides/02-c.pdf) p3 (output only) | [7.1. Diving into Assembly: Basics](https://diveintosystems.org/singlepage/#_diving_into_assembly_basics), [7.5.2. Tracing Through an Example](https://diveintosystems.org/singlepage/#_tracing_through_an_example) |
| `strings` | [Lab 1: Tools that only look](../explanations/lab-1-syslab.md#tools-that-only-look) | not on the slides | not in the book; see the lab page |
| Pointers | [2 C: Pointers](../explanations/02-c.md#2-pointers) | [02](../slides/02-c.pdf) p14-16 | [2.2.1. Pointer Variables](https://diveintosystems.org/singlepage/#_pointer_variables), [2.3. Pointers and Functions](https://diveintosystems.org/singlepage/#_pointers_and_functions) |
| Pointer arithmetic | [2 C: Adding to a pointer](../explanations/02-c.md#adding-to-a-pointer) | [02](../slides/02-c.pdf) p18-19 | [2.9.4. Pointer Arithmetic](https://diveintosystems.org/singlepage/#_c_ptr_arith_) |
| Structs, `->`, linked list | [2 C: Things that belong together](../explanations/02-c.md#things-that-belong-together), [2 C: The arrow](../explanations/02-c.md#the-arrow) | [02](../slides/02-c.pdf) p26-27 | [2.7.2. Pointers and Structs](https://diveintosystems.org/singlepage/#_pointers_and_structs), [2.7.5. Self-Referential Structs](https://diveintosystems.org/singlepage/#_self_referential_structs) |
| Struct layout and padding | [2 C: Alignment and padding](../explanations/02-c.md#alignment-and-padding) | [02](../slides/02-c.pdf) p31-33 | [7.9.1. Data Alignment and structs](https://diveintosystems.org/singlepage/#_data_alignment_and_structs) |
| From node to surrounding struct | [Lab 1: The node inside the struct](../explanations/lab-1-syslab.md#9-the-node-inside-the-struct); builds on [2 C: Alignment and padding](../explanations/02-c.md#alignment-and-padding) | not on the slides | not in the book; see the lab page |
| `malloc` and `free` | [2 C: malloc and free](../explanations/02-c.md#malloc-and-free), [2 C: The usual errors](../explanations/02-c.md#the-usual-errors) | [02](../slides/02-c.pdf) p44 | [2.4.1. Heap Memory](https://diveintosystems.org/singlepage/#_heap_memory), [2.4.2. malloc and free](https://diveintosystems.org/singlepage/#_malloc_and_free) |
| Strings and the zero byte | [2 C: Strings](../explanations/02-c.md#strings) | [08](../slides/08-optimism.pdf) p16 | [1.5.4. Introduction to Strings and the C String Library](https://diveintosystems.org/singlepage/#_introduction_to_strings_and_the_c_string_library), [2.6.2. Dynamically Allocating Strings](https://diveintosystems.org/singlepage/#_dynamically_allocating_strings) |
| Stack and heap in memory | [2 C: The areas](../explanations/02-c.md#the-areas) | [02](../slides/02-c.pdf) p23 | [2.1. Parts of Program Memory and Scope](https://diveintosystems.org/singlepage/#_parts_of_program_memory_and_scope) |
| AddressSanitizer, Valgrind | [2 C: The usual errors](../explanations/02-c.md#the-usual-errors) (Valgrind only), [Lab 1: Tools that find memory errors](../explanations/lab-1-syslab.md#13-tools-that-find-memory-errors) | [08](../slides/08-optimism.pdf) p98, 102 | [3.3.2. How to Use Memcheck](https://diveintosystems.org/singlepage/#_how_to_use_memcheck) (Valgrind only) |

## Likely theory questions (guesses)

> **These are guesses.** The course has not published questions about the labs. The questions follow the lab text and the style of the past exams. The answers are ours, not official ones.

**1. In gdb you stop at the first instruction of `f(char *s, int n)`. Where are s and n?**
s is in `%rdi`, and n is in `%esi` (the lower half of `%rsi`). They are the first two arguments.

**2. What is the difference between `si` and `ni`?**
Both run one instruction. At a `call`, `si` stops at the first instruction of the called function. `ni` runs the whole function and stops after the call.

**3. The code is `cmp $5, %eax` and then `jle L`. When does it jump?**
When `%eax` ≤ 5, as signed numbers. `cmp` computes `%eax` - 5, the second operand minus the first. This is easy to turn round.

**4. What is the difference between `jg` and `ja` after `cmp`?**
`jg` reads the numbers as signed, `ja` as unsigned. For -1 compared with 1, `jg` does not jump. `ja` does, because -1 read as unsigned is the largest number.

**5. `%rsp` is 0x7ffe1000. What is `%rsp` just after `call f`, and what is stored there?**
0x7ffe0ff8. `call` pushes 8 bytes: the address of the instruction after the `call`.

**6. A function starts with `push %rbx` and ends with `pop %rbx`. Why?**
`%rbx` is callee-saved. The function wants to use it, so it must put the caller's value back before it returns.

**7. Why does a breakpoint on the function that explodes the bomb help?**
The program stops when the function is reached, before it has done its work. You can look at the registers and quit, and the explosion never happens.

**8. Can `strings` find every password in a program?**
No. It only finds text that is stored in the file. A value that is computed, or compared as a number, does not appear as text.

**9. What is the advantage of putting the list node inside the data?**
The list code does not need to know the type of the data, so it can be used again for any struct. There is also no extra `malloc` for each node.

**10. `struct item { int id; char *name; struct list_elem elem; };` and `elem` has one pointer. You have a pointer to `elem` with the value 0x6030. Where does the struct start?**
At 0x6020. `id` is at 0, then come 4 bytes of padding, `name` is at 8, and `elem` is at 16. 0x6030 - 16 = 0x6020.

**11. What is the running time of adding to the end of a singly linked list?**
O(n) if you only know the first element, because you must walk to the end. O(1) if the list also stores where the last element is.

**12. Why can the size of a list be found in O(1)?**
Only if the list stores a counter, which every insertion and removal updates. Otherwise you must count the elements: O(n).

**13. Why is reversing a very long list with recursion dangerous?**
Every call uses a stack frame, and the stack is small (often 8 MB). With a million calls it overflows, and the program gets a segmentation fault. A loop needs only one frame.

**14. Is `char *copy = malloc(strlen(s)); strcpy(copy, s);` correct?**
No. `strlen` does not count the zero byte, so `strcpy` writes one byte too many. It must be `strlen(s) + 1`. You should also check for NULL.

**15. You run `free(t)` and then `free(t->value)`. What is wrong?**
`t->value` is read after `t` was freed. That is undefined behaviour (use after free). Free `t->value` first, then `t`.

**16. The buffer has room for n bytes. How many characters of a string can you copy to it?**
At most n - 1, because the last byte is needed for the zero byte.

**17. Your program passes all tests, and AddressSanitizer is silent. Is it free of memory errors?**
Not certain. The tool only checks what happened in that run. Code that did not run was not checked.

## Easy to mix up

- **`$8` and `8`.** `$8` is the number 8. `8` alone is the memory at address 8.
- **Address and value.** `lea 8(%rdi), %rax` computes an address. `mov 8(%rdi), %rax` reads the memory there.
- **Removed and freed.** An element that you take out of the list still has its memory. Somebody must free it.
- **Leak and use after free.** Leak: freed too late, or never. Use after free: freed too early.
- **NULL list and empty list.** NULL means that there is no list at all. An empty list exists, but has no elements.
