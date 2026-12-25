# 08 - Optimism (security and undefined behavior)

30 October 2026 | Slides: [08-optimism.pdf](../slides/08-optimism.pdf) (170 pages) | [Course page](https://github.itu.dk/pages/OSC/web26/optimism.html)

Page numbers are PDF page numbers. **No Dive into Systems sections are assigned for this lecture**, so every book link below is marked "(extra)". The closest match is [7.10 Real World: Buffer Overflow](https://diveintosystems.org/singlepage/#_real_world_buffer_overflow) (extra).

## Assigned reading

| Reading | Sections | Required or background |
|---|---|---|
| [Computer Security](https://textbook.cs161.org/), Wagner et al. (CS161) | [Memory Safety](https://textbook.cs161.org/memory-safety/): all except "x86 Assembly and Call Stack" | Required |
| [Microarchitectural Timing Attacks](https://search.iczhiku.com/paper/SmSHVmaomk2nb4mE.pdf), Heiser et al. (MTA) ([single-column PDF](https://trustworthy.systems/publications/csiro_full_text/Ge_YCH_18.pdf)) | §1-4 | Required |
| [Computer Security in the Real World](http://bwlampson.site/64-SecurityInRealWorld/Acrobat.pdf), Lampson | Up to and including §2 | Background (non-syllabus) |
| [Reflections on Trusting Trust](https://cs155.stanford.edu/papers/thompson.pdf), Thompson | All | Background (non-syllabus) |

Useful book sections, none assigned: [7.5 Functions in Assembly](https://diveintosystems.org/singlepage/#_functions_in_assembly) (extra), [7.10.3 Taking a Closer Look (Under the C)](https://diveintosystems.org/singlepage/#_taking_a_closer_look_under_the_c) (extra), [7.10.4 Buffer Overflow: First Attempt](https://diveintosystems.org/singlepage/#_buffer_overflow_first_attempt) (extra), [7.10.6 Protecting Against Buffer Overflow](https://diveintosystems.org/singlepage/#_protecting_against_buffer_overflow) (extra), [4.7 Integer Byte Order](https://diveintosystems.org/singlepage/#_integer_byte_order) (extra).

CS161 and MTA were not available when this page was made, so they are cited by chapter, not by exact subsection.

## Where to find it

| Concept | Slides | Reading / book section(s) | In short |
|---|---|---|---|
| Security goals (CIA) | 5 | slides only | Confidentiality, integrity, availability of data and resources. |
| Attacker goals | 6 | slides only | Crash (availability), corrupt data (integrity), bypass checks, run other code, take over the process. |
| Undefined behavior | 8 | [12](https://diveintosystems.org/singlepage/#_code_optimization) (extra) | The C standard sets no required result, e.g. for using uninitialized variables or pointers. |
| Memory safety | 8 | CS161 Memory Safety | Memory is only accessed as intended. The slides trace all violations back to undefined behavior. |
| No bounds checking in C | 9, 18 | CS161 Memory Safety; [1.5.2](https://diveintosystems.org/singlepage/#_array_access_methods) (extra), [7.10](https://diveintosystems.org/singlepage/#_real_world_buffer_overflow) (extra) | `gets` keeps writing past the buffer until the input line ends. |
| Memory layout and drawing direction | 10-13 | [2.1](https://diveintosystems.org/singlepage/#_parts_of_program_memory_and_scope) (extra) | Slides draw low addresses at the top left. The book's layout is not the real Linux/x86 one. |
| String input adds a NUL | 16, 18 | [1.5.4](https://diveintosystems.org/singlepage/#_introduction_to_strings_and_the_c_string_library) (extra) | `gets` replaces the newline with `\0`: n characters write n+1 bytes. |
| Overflow into a neighbouring variable | 19-22 | CS161 Memory Safety | Bytes past `buf` land in the next higher address, e.g. a login flag, and bypass a check. |
| Little endian in memory dumps | 22, 24, 27 | [4.7](https://diveintosystems.org/singlepage/#_integer_byte_order) (extra), [7.10.3](https://diveintosystems.org/singlepage/#_taking_a_closer_look_under_the_c) (extra) | Least significant byte at the lowest address: 0x4006DA is stored `DA 06 40 00 ...`. |
| Overflow into a function pointer | 23-27 | CS161 Memory Safety | Changes *which function* a later call runs. |
| Overflow until a segfault | 28-29 | [7.10.4](https://diveintosystems.org/singlepage/#_buffer_overflow_first_attempt) (extra) | The write reaches memory the process may not access, and the process is stopped. |
| Stack smashing: frame layout | 30-43 | CS161 Memory Safety; [7.5](https://diveintosystems.org/singlepage/#_functions_in_assembly) (extra), [7.10.3](https://diveintosystems.org/singlepage/#_taking_a_closer_look_under_the_c) (extra) | Low to high: local `buf`, saved `%rbp` (8 bytes, may be optimized away), return address (8 bytes). |
| Corrupted saved `%rbp` | 39-41 | [7.5](https://diveintosystems.org/singlepage/#_functions_in_assembly) (extra) | The caller's frame is restored wrongly after the return. |
| Corrupted return address | 42-46 | [7.10.4](https://diveintosystems.org/singlepage/#_buffer_overflow_first_attempt) (extra) | `ret` jumps to whatever value is stored there, so control flow is hijacked. |
| Code injection (concept) | 47-64 | CS161 Memory Safety; [7.10.6](https://diveintosystems.org/singlepage/#_protecting_against_buffer_overflow) (extra) | Input bytes on an executable stack can be run as instructions, with the privileges of the process. |
| Consequences and examples | 65 | [7.10.1](https://diveintosystems.org/singlepage/#_famous_examples_of_buffer_overflow) (extra) | Local or over the network; Morris worm, Skype, Android, Chrome. |
| Bounded input | 66-70 | [7.10.6](https://diveintosystems.org/singlepage/#_protecting_against_buffer_overflow) (extra) | `fgets(buf, sizeof(buf), stdin)` stores at most size-1 characters plus NUL. |
| How `printf` finds arguments | 71-75 | [1.2.1](https://diveintosystems.org/singlepage/#_printf) (extra) | It trusts the format string: each specifier consumes the next argument. |
| Missing arguments | 76-78 | CS161 Memory Safety | More specifiers than arguments: `printf` reads unrelated data. |
| Format string vulnerability | 79-84 | CS161 Memory Safety | `printf(buf)` lets the *user* choose the specifiers. Leaks memory; `%n` even writes. Fix: `printf("%s", buf)`. |
| Integer conversion | 85-91 | CS161 Memory Safety; [4.3.2](https://diveintosystems.org/singlepage/#_twos_complement) (extra) | A negative `int` passes a "smaller than max" check, then becomes huge as an unsigned `size_t`. |
| Off-by-one | 92-96 | CS161 Memory Safety | One extra byte can change the saved `%rbp`, and so indirectly which return address is used later. |
| Memory-safe code | 98 | CS161 Memory Safety; [7.10.6](https://diveintosystems.org/singlepage/#_protecting_against_buffer_overflow) (extra), [3.3](https://diveintosystems.org/singlepage/#_debugging_memory_with_valgrind) (extra) | Avoid unsafe functions, use safe languages and tools. Helps, but does not remove every problem. |
| Non-executable pages | 99 | CS161 Memory Safety; [7.10.6](https://diveintosystems.org/singlepage/#_protecting_against_buffer_overflow) (extra) | A page-table bit marks pages as not executable, so injected stack data cannot run. |
| Return-to-libc, ROP | 99 | CS161 Memory Safety; [7.10.6](https://diveintosystems.org/singlepage/#_protecting_against_buffer_overflow) (extra) | Reuse code that is *already* executable, so non-executable stacks do not stop it. |
| Stack canary | 100 | CS161 Memory Safety; [7.10.6](https://diveintosystems.org/singlepage/#_protecting_against_buffer_overflow) (extra) | A value before the return address, checked before returning; changed means abort. Beaten by guessing or leaking it. |
| ASLR | 101 | CS161 Memory Safety; [7.10.6](https://diveintosystems.org/singlepage/#_protecting_against_buffer_overflow) (extra, "stack randomization") | Random addresses at each start, so targets are unknown. Beaten by guessing or leaking an address. |
| Use-after-free | 102 | CS161 Memory Safety; [2.4.2](https://diveintosystems.org/singlepage/#_malloc_and_free) (extra) | A freed block is handed out again; an old pointer then reads data someone else controls. |
| Side channel: sharing is the root cause | 105-108 | MTA §1-4 | If A and B share E, A can observe or affect B through E. Isolation and sharing pull in opposite directions. |
| CPU and storage channels | 109-111 | MTA §1-4 (timing) | High/low CPU load or free disk space can signal 1/0. |
| Shared cache | 112-113 | MTA §1-4; [11.4](https://diveintosystems.org/singlepage/#_cpu_caches) (extra), [14.5.1](https://diveintosystems.org/singlepage/#_caches_on_multicore_systems) (extra) | Separate address spaces, but the last-level cache is shared between cores. |
| Prime+Probe | 114 | MTA §1-4 | Fill the cache, let the other run, time your own accesses: slow means your line was evicted. |
| Meltdown, Spectre | 115-116 | [5.8.2](https://diveintosystems.org/singlepage/#_pipelining_hazards_control_hazards) (extra, Spectre), [13.1.2](https://diveintosystems.org/singlepage/#_getting_the_os_to_do_something_interrupts_and_traps) (extra, Meltdown) | Meltdown: out-of-order execution. Spectre: branch prediction. Both leak through the cache. |
| Rowhammer | 117 | slides only | Repeated access to a DRAM row flips bits in nearby rows; an *integrity* attack. |
| Network traffic and remote timing | 118-120 | slides only | Timing of messages or replies leaks information (SSH, Tor, OpenSSL). |
| Defences against sharing leaks | 121 | slides only | Prove there is no sharing (information flow control) or partition time and space; costs performance. |
| Air-gap and physical channels | 122-131 | slides only | Sound, light, heat, electromagnetic emissions (Van Eck phreaking). Defence: shielding, jamming. |
| Close-range hardware attacks | 132-139 | slides only | EM analysis, power analysis, chip (IC) analysis; can reveal keys. |
| Physical security | 140 | slides only | Software cannot protect against someone with physical access. |
| Trusted Computing Base | 142-144 | slides only | All hardware and software whose failure could break the system's security; includes the compiler. |
| Bootstrapping a compiler | 145-155 | Thompson (background) | A C compiler written in C is compiled by an older compiler binary. |
| Ken Thompson hack | 156-168 | Thompson (background) | A malicious compiler *binary* re-inserts itself when compiling clean compiler source, so reading source is not enough. |

## Formulas and procedures

**How many input characters reach the return address?**

1. Draw the frame from low to high address: `buf`, any other locals or padding, saved `%rbp`, return address.
2. distance = size of `buf` + everything between it and the return address (saved `%rbp` is 8 bytes on x86-64; add 8 if a canary is drawn there).
3. Does the input function append a NUL (`gets`, `scanf("%s")`)?

| Goal | Characters, NUL appended | Bytes, no NUL appended |
|---|---|---|
| Overflow `buf` at all | size of `buf` | size of `buf` + 1 |
| First corruption of the return address | distance | distance + 1 |
| All 8 bytes covered by input | distance + 8 | distance + 8 |

*2025 exam, Question 32:* `buf` 16 + saved `%rbp` 8 = 24. With 24 characters, the NUL is byte 25 and lands in the return address. Official answer: 24. Without a saved `%rbp`, the same count would be 16.

**Given assembly instead of C:** use the offset, not the declared size. If `buf` starts at `-0x20(%rbp)`, then 0x20 + 8 = 40 bytes lie before the return address, even if `buf` is declared with 12 bytes ([7.10.3](https://diveintosystems.org/singlepage/#_taking_a_closer_look_under_the_c) (extra), [7.10.5](https://diveintosystems.org/singlepage/#_a_smarter_buffer_overflow_second_attempt) (extra)). In a standard frame the saved `%rbp` is at `0(%rbp)` and the return address at `8(%rbp)`.

**Reading an address from a dump:** take the 8 bytes from low to high address and write them in reverse. `56 3E 40 00 00 00 00 00` is 0x403E56.

**Negative int used as unsigned:** add 2^w. For -528: 2^32 - 528 = 4294966768 (p. 90). With a 64-bit `size_t` it is 2^64 - 528 = 18446744073709551088.

**Which defence stops what?**

| Defence | Stops | Does not stop |
|---|---|---|
| Non-executable stack | Running injected data as code | Overwriting variables or return addresses; code reuse (return-to-libc, ROP) |
| Stack canary | Returning after a contiguous overflow across the canary | Overwriting data that lies before the canary; attackers who know the canary |
| ASLR | Relying on fixed addresses | Overflows that need no address (e.g. a flag); attackers who leaked an address |
| Bounds checks, safe language | The overflow itself | Logic errors, side channels |

## Exam questions on this

| Exam | Question | Asks | Concept | Official answer |
|---|---|---|---|---|
| 2025 | Question 32 | Minimum number of input characters that corrupt the return pointer, `char buf[16]` with `gets` and a saved `%rbp` | Stack smashing arithmetic (p. 30-46) | 24 |
| 2025 | Question 22 | `%eax` after 4-byte loads from memory shown byte by byte | Little endian (p. 22-27) | A: 07060504, B: 44556677 |
| 2025 | Question 18 | Behavior of a loop over an array for different lengths, including -1 and one beyond the known values | Out-of-range access, unknown memory contents (p. 8, 28-29) | 3: 4; 0: 7FFFFFFF; -1: S (segmentation fault); 42: U (unknown value) |
| 2025 | Question 12 | Which hardware keeps user processes out of kernel memory | Process isolation (p. 5) | B, the MMU |
| 2024 mock | memory (a) | What a segmentation fault is | Access without permission (p. 29) | The process tried to access memory it is not privileged to access |
| 2024 mock | miscellaneous (b) | What P2 sees at an address that P1 wrote | Isolation by virtual memory (p. 5, 113) | Either the page mapped in P2's own address space, or a segmentation fault |

Only Question 32 tests this lecture directly. None of the available sets asks about format strings, canaries, ASLR or side channels, and the 2025 re-exam has no security topic. The course's exam page does say that up to 7.5 of the 100 points come from questions about seclab, so bring your lab notes.

## Easy to mix up

- **Characters vs bytes.** `gets` writes one byte more than you type. That is why Question 32 is 24, not 25.
- **Stack growth vs write direction.** The stack grows towards low addresses, but a buffer is filled towards *high* addresses, i.e. towards the return address.
- **`fgets` stops the overflow, not the format string bug.** `printf(buf)` is still wrong after a safe read.
- **Corrupting vs controlling.** One wrong byte in the return address already corrupts it (usually a crash); choosing the target takes more bytes.
- **Side channel vs overflow.** A side channel breaks no memory rule. It observes shared resources, so memory-safe languages do not prevent it.
- **Meltdown vs Spectre vs Rowhammer.** Out-of-order execution; branch prediction; flipped DRAM bits (changes data rather than leaking it).

**Slide and book details to treat with care**

- p. 3 lists the Collingridge Dilemma, but no slide explains it; p. 169 (adversarial thinking) is only a title.
- p. 38-42 count the saved `%rbp` as part of the *caller's* frame. In standard x86-64 code the callee pushes it ([7.5](https://diveintosystems.org/singlepage/#_functions_in_assembly), extra). The byte count is the same.
- p. 45-46 do not match: the characters typed encode 0x403E56, which is already the return address, while the result shows 0x4006DA. "Return not to callee" should be "caller".
- p. 48 and 75 place `%rbp` one row away from the saved `%rbp`; in standard code it points *at* it.
- p. 73-83 draw `printf` arguments on the stack. On x86-64 Linux the first six integer/pointer arguments are in registers. The idea (reading arguments that were never passed) still holds.
- p. 82: `%p%p%p%p` is 8 characters, but `fgets` with size 8 keeps only 7.
- p. 90: for a negative `maxlen`, `KSIZE < maxlen` is *false*, and that is why `len = maxlen`.
- p. 94-96: `buf` is labelled 8 bytes but declared with 12. Padding could also absorb the extra byte.
- p. 99: "stops stack smashing" means it stops *running code on the stack*; the return address can still be overwritten.
- p. 100 draws the canary between the saved `%rbp` and the return address; GCC normally puts it below the saved `%rbp`. In a calculation, follow the drawing given.
- p. 102: `-fsanitize=address` checks at *run time*; it is not static analysis.
- p. 117: the slide says the hammered row gets the bit flips; it is the *neighbouring* rows that do.
- Book [7.10.6](https://diveintosystems.org/singlepage/#_protecting_against_buffer_overflow) (extra) uses `scanf("%12s", buf)` for a 12-byte buffer. The NUL makes 13 bytes, an off-by-one; the width should be 11.
