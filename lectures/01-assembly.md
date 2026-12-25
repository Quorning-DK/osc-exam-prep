# 01 - Assembly

Aug 28 2026 | Slides: [01-assembly.pdf](../slides/01-assembly.pdf) (75 pages) | [Course page](https://github.itu.dk/pages/OSC/web26/asm.html)

`pN` = PDF page of the slide deck. `(extra)` = useful book section that is not required reading for this lecture.

## Assigned reading

| Reading | Sections | Required or background |
|---|---|---|
| Dive into Systems, data | [4 Binary and Data Representation](https://diveintosystems.org/singlepage/#_binary_and_data_representation) (chapter opening) | Required |
| | [4.1.3 Hexadecimal](https://diveintosystems.org/singlepage/#_hexadecimal)<br>[4.1.4 Storage Limitations](https://diveintosystems.org/singlepage/#_storage_limitations) | Required |
| | [4.3 Signed Binary Integers](https://diveintosystems.org/singlepage/#_signed_binary_integers)<br>[4.3.1 Signed Magnitude](https://diveintosystems.org/singlepage/#_signed_magnitude)<br>[4.3.2 Two’s Complement](https://diveintosystems.org/singlepage/#_twos_complement) | Required |
| | [4.4 Binary Integer Arithmetic](https://diveintosystems.org/singlepage/#_binary_integer_arithmetic)<br>[4.4.1 Addition](https://diveintosystems.org/singlepage/#_addition)<br>[4.4.2 Subtraction](https://diveintosystems.org/singlepage/#_subtraction)<br>[4.4.3 Multiplication and Division](https://diveintosystems.org/singlepage/#_multiplication_and_division) | Required |
| | [4.5 Integer Overflow](https://diveintosystems.org/singlepage/#_integer_overflow)<br>[4.5.1 Odometer Analogy](https://diveintosystems.org/singlepage/#_odometer_analogy)<br>[4.5.2 Binary Integer Overflow](https://diveintosystems.org/singlepage/#_binary_integer_overflow)<br>[4.5.3 Overflow Summary](https://diveintosystems.org/singlepage/#_overflow_summary)<br>[4.5.4 Overflow Consequences](https://diveintosystems.org/singlepage/#_overflow_consequences) | Required |
| | [4.6 Bitwise Operators](https://diveintosystems.org/singlepage/#_bitwise_operators)<br>[4.6.1 Bitwise AND](https://diveintosystems.org/singlepage/#_bitwise_and)<br>[4.6.2 Bitwise OR](https://diveintosystems.org/singlepage/#_bitwise_or)<br>[4.6.3 Bitwise XOR (Exclusive OR)](https://diveintosystems.org/singlepage/#_bitwise_xor_exclusive_or)<br>[4.6.4 Bitwise NOT](https://diveintosystems.org/singlepage/#_bitwise_not)<br>[4.6.5 Bit Shifting](https://diveintosystems.org/singlepage/#_bit_shifting) | Required |
| | [4.7 Integer Byte Order](https://diveintosystems.org/singlepage/#_integer_byte_order) | Required |
| Dive into Systems, instructions | [7 64-bit x86 Assembly (x86-64)](https://diveintosystems.org/singlepage/#_x64_assembly_chapter) (chapter opening) | Required |
| | [7.1 Diving into Assembly: Basics](https://diveintosystems.org/singlepage/#_diving_into_assembly_basics)<br>[7.1.1 Registers](https://diveintosystems.org/singlepage/#_registers)<br>[7.1.2 Advanced Register Notation](https://diveintosystems.org/singlepage/#_advanced_register_notation)<br>[7.1.3 Instruction Structure](https://diveintosystems.org/singlepage/#_instruction_structure)<br>[7.1.4 An Example with Operands](https://diveintosystems.org/singlepage/#_an_example_with_operands)<br>[7.1.5 Instruction Suffixes](https://diveintosystems.org/singlepage/#_instruction_suffixes) | Required |
| | [7.2 Common Instructions](https://diveintosystems.org/singlepage/#_common_instructions)<br>[7.2.1 Putting It All Together: A More Concrete Example](https://diveintosystems.org/singlepage/#_putting_it_all_together_a_more_concrete_example) | Required |
| | [7.3 Arithmetic Instructions](https://diveintosystems.org/singlepage/#_arithmetic_instructions)<br>[7.3.1 Bit Shifting Instructions](https://diveintosystems.org/singlepage/#_bit_shifting_instructions)<br>[7.3.2 Bitwise Instructions](https://diveintosystems.org/singlepage/#_bitwise_instructions)<br>[7.3.3 The Load Effective Address Instruction](https://diveintosystems.org/singlepage/#_the_load_effective_address_instruction) | Required |
| | [7.4 Conditional Control and Loops](https://diveintosystems.org/singlepage/#_conditional_control_and_loops)<br>[7.4.1 Preliminaries](https://diveintosystems.org/singlepage/#_preliminaries) - stop at the "goto Statement" part (that is lecture 02) | Required |
| Dive into Systems, number bases | [4.1 Number Bases and Unsigned Integers](https://diveintosystems.org/singlepage/#_number_bases_and_unsigned_integers)<br>[4.1.1 Decimal Numbers](https://diveintosystems.org/singlepage/#_decimal_numbers)<br>[4.1.2 Unsigned Binary Numbers](https://diveintosystems.org/singlepage/#_unsigned_binary_numbers) | Background |
| | [4.2 Converting Between Bases](https://diveintosystems.org/singlepage/#_converting_between_bases)<br>[4.2.1 Converting Between Binary and Hexadecimal](https://diveintosystems.org/singlepage/#_converting_between_binary_and_hexadecimal)<br>[4.2.2 Converting to Decimal](https://diveintosystems.org/singlepage/#_converting_to_decimal)<br>[4.2.3 Converting from Decimal](https://diveintosystems.org/singlepage/#_converting_from_decimal) | Background |
| Dive into Systems, debugging | [3.5 Debugging Assembly Code](https://diveintosystems.org/singlepage/#_debugging_assembly_code)<br>[3.5.1 Using GDB to Examine Binary Code](https://diveintosystems.org/singlepage/#_using_gdb_to_examine_binary_code)<br>[3.5.2 Using DDD to Debug at the Assembly Level](https://diveintosystems.org/singlepage/#_using_ddd_to_debug_at_the_assembly_level)<br>[3.5.3 GDB Assembly Code Debugging Commands and Examples](https://diveintosystems.org/singlepage/#_gdb_assembly_code_debugging_commands_and_examples)<br>[3.5.4 Quick Summary of Common Commands for Assembly Debugging](https://diveintosystems.org/singlepage/#_quick_summary_of_common_commands_for_assembly_debugging) | Background |
| [Executable and Linkable Format (ELF)](https://ocw.cs.pub.ro/courses/cns/labs/lab-02), Dumitru | Up to the "Tasks" heading | Background |

The course page also has a "More (Optional)" list (videos, Tychonievich's notes, CS:APP ch. 2, 3 and 7). It is explicitly not syllabus.

## Where to find it

| Concept | Slides | Book section(s) | In short |
|---|---|---|---|
| Place value; binary and unsigned range | p4-5 | [4.1.2 Unsigned Binary Numbers](https://diveintosystems.org/singlepage/#_unsigned_binary_numbers) (extra); [4.1.4 Storage Limitations](https://diveintosystems.org/singlepage/#_storage_limitations) | Bit i weighs 2^i; k bits hold 2^k values, 0 to 2^k-1. |
| Byte, word, byte-addressable memory | p5 | [4.1.4 Storage Limitations](https://diveintosystems.org/singlepage/#_storage_limitations) | 1 byte = 8 bits; every address names one byte; a machine word here is 64 bits. |
| Hexadecimal | p7 | [4.1.3 Hexadecimal](https://diveintosystems.org/singlepage/#_hexadecimal); [4.2.1 Converting Between Binary and Hexadecimal](https://diveintosystems.org/singlepage/#_converting_between_binary_and_hexadecimal) (extra) | One hex digit = exactly 4 bits, so convert digit by digit. |
| Converting to and from decimal | p4-5 | [4.2.2 Converting to Decimal](https://diveintosystems.org/singlepage/#_converting_to_decimal) (extra); [4.2.3 Converting from Decimal](https://diveintosystems.org/singlepage/#_converting_from_decimal) (extra) | Halve repeatedly; the remainders give the bits from lowest to highest. |
| Text, sound, images as numbers | p8-10 | [4 Binary and Data Representation](https://diveintosystems.org/singlepage/#_binary_and_data_representation) | Meaning comes from the encoding: ASCII codes, sampled amplitudes, RGB values per pixel. |
| Bitwise versus logical operators | p12 | [4.6 Bitwise Operators](https://diveintosystems.org/singlepage/#_bitwise_operators); [4.6.1 Bitwise AND](https://diveintosystems.org/singlepage/#_bitwise_and) | `& \| ~ ^` work per bit; `&& \|\| !` treat all-zero as false, anything else as true, and yield 0 or 1. |
| Zero extension | p13 | [4.3.2, Sign Extension](https://diveintosystems.org/singlepage/#_sign_extension) | Unsigned widening: fill the new high bits with 0; the value is unchanged. |
| Truncation | p14 | [4.1.4 Storage Limitations](https://diveintosystems.org/singlepage/#_storage_limitations); [4.5.2, Unsigned Overflow](https://diveintosystems.org/singlepage/#_unsigned_overflow) | Dropping high bits keeps the value modulo 2^k. |
| Modular arithmetic (the number circle) | p15, p23 | [4.5.1 Odometer Analogy](https://diveintosystems.org/singlepage/#_odometer_analogy); [4.5.2, Unsigned Overflow](https://diveintosystems.org/singlepage/#_unsigned_overflow) | k-bit arithmetic wraps modulo 2^k. |
| Binary addition and carry | p16 | [4.4.1 Addition](https://diveintosystems.org/singlepage/#_addition) | Per column: result = XOR of the inputs and carry-in; carry-out = majority of the three. |
| Logical shift | p17 | [4.6.5, Shifting Left](https://diveintosystems.org/singlepage/#_shifting_left); [4.6.5, Shifting Right](https://diveintosystems.org/singlepage/#_shifting_right) | Bits falling off are lost, zeros come in. Left by k = times 2^k (mod 2^width). |
| Arithmetic right shift | p21 | [4.6.5, Shifting Right](https://diveintosystems.org/singlepage/#_shifting_right); [7.3.1 Bit Shifting Instructions](https://diveintosystems.org/singlepage/#_bit_shifting_instructions) | Copies the sign bit into the gap; this is what signed `>>` normally compiles to (`sar`). |
| Binary multiplication | p18 | [4.4.3, Multiplication](https://diveintosystems.org/singlepage/#_multiplication) | Sum of shifted copies; a k-bit product can need 2k bits and is cut to k. |
| Two's complement value | p19, p24 | [4.3.2 Two’s Complement](https://diveintosystems.org/singlepage/#_twos_complement) | Same as unsigned except that the top bit weighs -2^(w-1). |
| Sign extension | p20 | [4.3.2, Sign Extension](https://diveintosystems.org/singlepage/#_sign_extension) | Signed widening: repeat the sign bit; the value is unchanged. |
| One adder for signed and unsigned | p22-23 | [4.4 Binary Integer Arithmetic](https://diveintosystems.org/singlepage/#_binary_integer_arithmetic); [4.4.1 Addition](https://diveintosystems.org/singlepage/#_addition) | The bits produced are identical; only the interpretation differs. |
| Negation | p25 | [4.3.2, Negation](https://diveintosystems.org/singlepage/#_negation) | `-x == ~x + 1`, because `x + ~x` is all ones = -1. |
| Subtraction | p26 | [4.4.2 Subtraction](https://diveintosystems.org/singlepage/#_subtraction) | `a - b = a + ~b + 1`. Slide p26 leaves out the `+ 1` (see "Easy to mix up"). |
| Overflow: unsigned and signed | p15-16, p23 | [4.5.2, Unsigned Overflow](https://diveintosystems.org/singlepage/#_unsigned_overflow); [4.5.2, Signed Overflow](https://diveintosystems.org/singlepage/#_signed_overflow); [4.5.3 Overflow Summary](https://diveintosystems.org/singlepage/#_overflow_summary) | Unsigned: result wrapped past 0 or 2^k-1. Signed: same-sign operands gave the other sign. |
| Division | p27 | [4.4.3, (Integer) Division](https://diveintosystems.org/singlepage/#_integer_division); [7.3 Arithmetic Instructions](https://diveintosystems.org/singlepage/#_arithmetic_instructions) | Long division; the fraction is dropped. `idiv S`: quotient in `%rax`, remainder in `%rdx`. |
| Floating point layout | p30-31 | [4.8.2 Floating-Point Representation](https://diveintosystems.org/singlepage/#_floating_point_representation) (extra) | 32-bit: 1 sign, 8 exponent (bias 127), 23 fraction bits. |
| Floating point special cases | p32 | slides only | Exponent all 0: denormalized. All 1 with zero fraction: infinity; with non-zero fraction: NaN. |
| Byte order (endianness) | not in this deck; see [02-c.pdf](../slides/02-c.pdf) p2 | [4.7 Integer Byte Order](https://diveintosystems.org/singlepage/#_integer_byte_order) | x86 is little-endian: the least significant byte is at the lowest address. |
| ISA and anatomy of an instruction | p34, p38 | [7.1 Diving into Assembly: Basics](https://diveintosystems.org/singlepage/#_diving_into_assembly_basics); [7.1.3 Instruction Structure](https://diveintosystems.org/singlepage/#_instruction_structure) | Opcode plus 0-3 operands; in AT&T the last operand is the destination. |
| Registers and what they are for | p35, p37 | [7.1.1 Registers](https://diveintosystems.org/singlepage/#_registers) | 16 general-purpose 64-bit registers; `%rsp` stack pointer, `%rip` next instruction, `%rax` return value. |
| Register aliasing | p36-37 | [7.1.2 Advanced Register Notation](https://diveintosystems.org/singlepage/#_advanced_register_notation) | `%rax` / `%eax` / `%ax` / `%al` are the low 8/4/2/1 bytes of one register; `%r8` / `%r8d` / `%r8w` / `%r8b`. |
| AT&T versus Intel syntax | p39 | [7 64-bit x86 Assembly (x86-64)](https://diveintosystems.org/singlepage/#_x64_assembly_chapter) | AT&T `op src, dst` with `%` and `$`; Intel `op dst, src` with `[...]` for memory. |
| Common opcodes | p40 | [7.2 Common Instructions](https://diveintosystems.org/singlepage/#_common_instructions); [7.3 Arithmetic Instructions](https://diveintosystems.org/singlepage/#_arithmetic_instructions); [7.3.2 Bitwise Instructions](https://diveintosystems.org/singlepage/#_bitwise_instructions) | `subq %rax, %rbx` means `%rbx = %rbx - %rax`. |
| `push` and `pop` | [02-c.pdf](../slides/02-c.pdf) p59-62 | [7.2 Common Instructions](https://diveintosystems.org/singlepage/#_common_instructions) | `push`: `%rsp -= 8`, then store. `pop`: load, then `%rsp += 8`. |
| `lea` | p34, p40 (opcode only) | [7.3.3 The Load Effective Address Instruction](https://diveintosystems.org/singlepage/#_the_load_effective_address_instruction) | Computes the address expression and stores it; never touches memory. |
| Size suffixes and C types | p41-42 | [7.1.5 Instruction Suffixes](https://diveintosystems.org/singlepage/#_instruction_suffixes) | `b` 1, `w` 2, `l` 4, `q` 8 bytes; pointers use `q`. |
| Extending moves `movz`, `movs` | p43 | [4.3.2, Sign Extension](https://diveintosystems.org/singlepage/#_sign_extension) (the idea); instruction names: slides only | `movzbl` = zero-extend byte to long; `movslq` = sign-extend long to quad. Two suffixes: from, to. |
| 32-bit writes clear the top half | p43 | slides only | Writing `%eax` zeroes the upper 32 bits of `%rax`; writing `%ax` or `%al` does not. |
| Status flags | p45-46 | [7.4.1 Preliminaries](https://diveintosystems.org/singlepage/#_preliminaries) | ZF result zero, SF sign bit set, CF unsigned carry/borrow, OF signed overflow. |
| Condition codes | p44, p47 | [7.4.1 Preliminaries](https://diveintosystems.org/singlepage/#_preliminaries) | `g`/`l` are signed, `a`/`b` unsigned, `e`/`ne` both. |
| Direct addressing modes | p48 | [7.1.3 Instruction Structure](https://diveintosystems.org/singlepage/#_instruction_structure); [7.1.4 An Example with Operands](https://diveintosystems.org/singlepage/#_an_example_with_operands) | `$172` is the number; `0x172` without `$` is memory at that address. At most one memory operand. |
| Indirect addressing, full form | p49-50 | [7.1.4 An Example with Operands](https://diveintosystems.org/singlepage/#_an_example_with_operands) | `D(B, I, S)` = `B + I*S + D`, S in {1, 2, 4, 8}. |
| `%rip`-relative addressing | p49 | slides only | Address is an offset from the instruction pointer; used for globals. |
| Jumps and labels | p44-45, p51 | [7.4.1 Preliminaries](https://diveintosystems.org/singlepage/#_preliminaries) | `jmp L` always; `jCC L` only if the flags match; `jmp *...` jumps to a computed address. |
| Idioms `xor r,r`, `test r,r`, `nop` | p52-54 | [7.3.2 Bitwise Instructions](https://diveintosystems.org/singlepage/#_bitwise_instructions); [7.4.1 Preliminaries](https://diveintosystems.org/singlepage/#_preliminaries) | Zero a register; check for zero (then `je`/`jne`); padding for alignment. |
| What an OS is; process, virtual memory, file | p58-60 | slides only (covered by later lectures) | They abstract the processor, main memory and I/O devices. |
| Set, clear, toggle bit k | p63-65 | [4.6 Bitwise Operators](https://diveintosystems.org/singlepage/#_bitwise_operators); [4.6.5 Bit Shifting](https://diveintosystems.org/singlepage/#_bit_shifting) (operators only) | `x \| (1<<k)`, `x & ~(1<<k)`, `x ^ (1<<k)`. |
| Extract or set a bit field | p66-67 | operators in [4.6 Bitwise Operators](https://diveintosystems.org/singlepage/#_bitwise_operators); trick: slides only | `(x & mask) >> s`; `(x & ~mask) \| (y << s)`. |
| XOR swap, branch-free min, merge | p68-71 | slides only | `min = y ^ ((x ^ y) & -(x < y))`. Swap is slow (no parallelism); branchless merge is usually slower with `clang -O3`. |
| Lowest set bit, round up, popcount | p73-75 | slides only | `x & -x` isolates the lowest 1; smear bits right to round up to a power of 2. |

## Formulas and procedures

**Ranges, w bits**

| | min | max | w = 8 | w = 32 |
|---|---|---|---|---|
| Unsigned | 0 | 2^w - 1 | 0..255 | 0..0xFFFFFFFF |
| Signed | -2^(w-1) | 2^(w-1) - 1 | -128..127 | 0x80000000..0x7FFFFFFF |

All ones is always -1; `1000...0` is always the minimum (this answers the question on p24).

**Hex to signed decimal.** Top bit 0: read as unsigned. Top bit 1: read as unsigned and subtract 2^w, or flip, add 1, and put a minus in front.

**Decimal negative to hex.** Write |x| in binary at full width, flip, add 1. Example, 8 bits: 13 = `00001101`, flipped `11110010`, plus 1 = `11110011` = 0xF3.

**Subtraction on paper (4 bits, exercise on p26).** 14 - 5 = `1110 + 1010 + 1` = `1001` = 9. 14 - 11 = `1110 + 0100 + 1` = `0011` = 3. 11 - 14 = `1011 + 0001 + 1` = `1101` = 13 unsigned (wrapped), -3 signed.

**Overflow test.** Addition: unsigned overflow if there is a carry out. Subtraction done as `a + ~b + 1`: unsigned overflow if there is *no* carry out. Signed, in the addition: overflow only if both inputs have the same sign and the result has the other.

**Dividing by 2^k with shifts.** `shr` for unsigned. `sar` rounds down (towards minus infinity), but C division rounds towards 0, so for negative x use `(x + (1<<k) - 1) >> k`. Example: -7 `sar` 1 = -4, while C gives -7/2 = -3.

**Address operands.** `D(B, I, S)` -> `B + I*S + D`. A missing base, index or displacement counts as 0, a missing scale as 1. With `%rdi = 0xF000`, `%rcx = 3`: `0(%rdi,%rcx,4)` -> 0xF00C. `mov` then reads memory there; `lea` returns 0xF00C itself.

**Reading a value from a byte table (little-endian).** Take as many bytes as the destination register has, starting at the address, and write them down in *reverse* order. Memory `04 05 06 07` -> 0x07060504.

**Compare and jump.** `cmp A, B` computes B - A and keeps only the flags, so `cmp A, B; jl L` jumps if **B < A**. `test A, B` computes A & B.

| Suffix | Jumps if (after `cmp A, B`) | Flags | On p47? |
|---|---|---|---|
| `e` / `ne` | B == A / B != A | ZF=1 / ZF=0 | yes |
| `g` | B > A signed | ZF=0 and SF=OF | no |
| `ge` | B >= A signed | SF=OF | yes |
| `l` | B < A signed | SF≠OF | no |
| `le` | B <= A signed | ZF=1 or SF≠OF | no |
| `a` | B > A unsigned | CF=0 and ZF=0 | yes |
| `ae` | B >= A unsigned | CF=0 | yes |
| `b` | B < A unsigned | CF=1 | no (same as `c`) |
| `be` | B <= A unsigned | CF=1 or ZF=1 | no |
| `s` / `ns` | result negative / not negative | SF=1 / SF=0 | no |

**Tracing assembly by hand.** Make a table with one column per register plus the flags. Write the C meaning beside each line, mark jump targets, find the backward jump (the loop) and the exit test, then run it for the given input. Test the edge cases 0 and negative separately.

**32-bit float to value.** Exponent field e not all 0 or all 1: (-1)^s * 1.fraction * 2^(e-127). Exponent all 0: (-1)^s * 0.fraction * 2^(1-127).

## Exam questions on this

The current exam form is a 3-hour written exam in which 40 of the 100 points come from questions about the labs, so also bring your own notes on reading the binary bomb's assembly. The older exam sets were 5 hours.

| Exam | Question | What it asks | Concept | Official answer |
|---|---|---|---|---|
| [2025](../exams/osc25-exam.pdf) p7-8 | Q18 | Final `%eax` (or abnormal behaviour) of a 12-line loop for `%esi` = 3, 0, -1, 42 | Tracing, `cmp`/`je`/`jle`, scaled addressing | 3: 4; 0: 7FFFFFFF; -1: S (segfault); 42: U (unknown value) |
| 2025 p8 | Q19 | What the function in Q18 does | Reading a loop as C (it is a minimum search) | C (returns a value from the array) |
| 2025 p9 | Q22 A | 4-byte load from a byte table | Little-endian | 07060504 |
| 2025 p9 | Q22 B | `push` of a 64-bit value, then a 4-byte load from `(%rsp)` | Stack plus little-endian | 44556677 |
| 2025 p8 | Q20-21 | First pipeline bubble when Q18's code runs | Pipelining: see lecture [03](03-architecture.md); needs the code from Q18 | Q20: 8; Q21: A (load/use hazard) |
| [Mock 2024](../exams/osc24-mock.pdf) | assembly semantics (a) | Stage-by-stage values for a Y86-64 `CALL` on SEQ | `call` pushes the return address. **Older format** (Y86/SEQ) | `%rsp` 5568 -> 5560; return address 720bee19 stored there; PC = 720bef28. Full table in [solution](../exams/osc24-mock-solution.pdf) p2 |
| Mock 2024 | assembly semantics (b) | Last two bytes after an AVX256 byte-unpack | Vector instructions; this lecture only names the YMM registers (p35) | BBAA |
| Mock 2024 | assembly program execution (a) | Final `%rax` of a short Y86-64 loop for given D and S | Tracing. **Older format** (Y86), but the skill is the same | D=1,S=3: 30; D=2,S=6: 44; D=2,S=3: undefined |
| Mock 2024 | assembly program execution (b) | Which instruction is in which pipeline stage | **Older format** (Y86/PIPE), see lecture 03 | Table in solution p3 |
| [2025 re-exam](../exams/osc25-re-exam.pdf) (oral) p2 | Topic 1, Programs | Registers, condition codes, `mov`, push/pop, call/ret, memory layout | This lecture and lecture [02](02-c.md) | Topic list only, no answers |

Why Q18 comes out as it does: `%eax` starts at the largest int and is replaced by every smaller element. With 0 elements it is never replaced. The exit test is equality (`je`), so -1 is not reached before the index runs off the stack. With 42, elements after the five known ones are read, and their values are not given.

## Easy to mix up

1. **`a - b` is `a + ~b + 1`.** Slide p26 writes `a + ~b`, which is one too small and contradicts p25 and book section 4.4.2.
2. **Operand order.** AT&T `sub A, B` is B - A and `cmp A, B; jg` means B > A. Intel syntax is the other way round.
3. **"Word" means two things.** On p5 it is the 64-bit register size; in x86 names (p42) a word is 2 bytes, `l` is 4 and `q` is 8.
4. **`$0x10` versus `0x10`, and `lea` versus `mov`.** Without `$` it is a memory access. `lea` never accesses memory, although its operand looks as if it does.
5. **Signed versus unsigned instructions.** Add, sub and the low half of a product can share one instruction. Right shift (`sar`/`shr`), widening (`movs`/`movz`), jumps (`l`/`b`) and x86 division (`idiv`/`div`) cannot, even though p27 suggests one divider covers both.
6. **`test` does change the flags.** The wording on p53 can be read as if RFLAGS were untouched; what `test` leaves alone is its operands.

Slide display problems: the sum formulas on p4-5 show raw LaTeX, and p23, p24 and p30-32 are cropped at the edges.
