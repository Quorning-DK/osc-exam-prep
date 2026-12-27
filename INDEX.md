# A–Z index

Look up a term to get the lecture, the slide pages and the section of [Dive into Systems](https://diveintosystems.org/singlepage/). The lecture pages have the one-line explanation and more detail.

At most three places are listed per term. "(extra)" marks a relevant section that was not assigned. If the book does not cover a term, the column names another course reading, or "–" for slides only. Slide pages are PDF page numbers, except the line numbers used for the text notes in lecture 9.

| Term | Lecture | Slides | Book |
|---|---|---|---|
| **ABI / calling convention** | [2](lectures/02-c.md) Argument and return registers | p57, p80 | [7.5.1 Function Parameters](https://diveintosystems.org/singlepage/#_function_parameters) |
| **Access control list (ACL)** | [11](lectures/11-monitors.md) ACLs (`getfacl`) | not on slides | Jaeger §4.2 or the exercise sheet (check) |
| **Address translation** | [5](lectures/05-locality.md) Address translation, page hit | 61-65 | [13.3.3 Paging](https://diveintosystems.org/singlepage/#_paging) (extra) |
|  | [9](lectures/09-kernel.md) Virtual address, physical address, MMU | PT L8-50 | [13.3.2](https://diveintosystems.org/singlepage/#_virtual_address_to_physical_address_translation) (extra) |
| **Aliasing** | [1](lectures/01-assembly.md) Register aliasing | p36-37 | [7.1.2 Advanced Register Notation](https://diveintosystems.org/singlepage/#_advanced_register_notation) |
|  | [7](lectures/07-optimization.md) Blocker: pointers / memory aliasing | 48-53 | [12](https://diveintosystems.org/singlepage/#_code_optimization) |
| **Alignment** | [2](lectures/02-c.md) Alignment and padding | p31-33 | [7.9.1 Data Alignment and structs](https://diveintosystems.org/singlepage/#_data_alignment_and_structs) |
|  | [7](lectures/07-optimization.md) Alignment and packing | 72 (title only) | [7.9.1](https://diveintosystems.org/singlepage/#_data_alignment_and_structs) (extra) |
| **Amdahl's law** | [6](lectures/06-parallelism.md) Amdahl's law | 110, 121 | [Amdahl's Law](https://diveintosystems.org/singlepage/#_amdahls_law) (extra) |
| **AppArmor** | [12](lectures/12-isolation.md) Capabilities vs. seccomp vs. AppArmor | hardening-1 p1-2 | – |
|  | [12](lectures/12-isolation.md) AppArmor profile | hardening-1 p7-10 | – |
| **Array scan and miss rate** | [5](lectures/05-locality.md) Miss rate, hit time, miss penalty | 56 | [11.5.2](https://diveintosystems.org/singlepage/#_cache_analysis_in_the_real_world_cachegrind) |
| **ASCII / characters** | [1](lectures/01-assembly.md) Text, sound, images as numbers | p8-10 | [4 Binary and Data Representation](https://diveintosystems.org/singlepage/#_binary_and_data_representation) |
|  | [8](lectures/08-optimism.md) String input adds a NUL | 16, 18 | [1.5.4](https://diveintosystems.org/singlepage/#_introduction_to_strings_and_the_c_string_library) (extra) |
| **ASLR** | [8](lectures/08-optimism.md) ASLR | 101 | [7.10.6](https://diveintosystems.org/singlepage/#_protecting_against_buffer_overflow) (extra) |
| **Associativity (set-associative cache)** | [5](lectures/05-locality.md) Set-associative cache | 44-45 | [11.4.3](https://diveintosystems.org/singlepage/#_set_associative_caches) |
|  | [5](lectures/05-locality.md) LRU bit (2-way) | 46 | [11.4.3](https://diveintosystems.org/singlepage/#_set_associative_caches) |
|  | [5](lectures/05-locality.md) 2-way trace, reads and writes | 49-54 | [Set Associative Cache Examples](https://diveintosystems.org/singlepage/#_set_associative_cache_examples) |
| **Atomic instructions / LOCK** | [4](lectures/04-concurrency.md) Atomic instructions, memory barrier | 82 | [14.3 Synchronizing Threads](https://diveintosystems.org/singlepage/#_synchronizing_threads) |
|  | [6](lectures/06-parallelism.md) Atomicity, `LOCK` prefix | 90-91 | [14.3.1](https://diveintosystems.org/singlepage/#_mutual_exclusion) (extra) |
| **AVX / SIMD / vectorization** | [6](lectures/06-parallelism.md) SIMD, vector registers | 69-70, 73-74 | [5.9.1](https://diveintosystems.org/singlepage/#_instruction_level_parallelism) |
|  | [6](lectures/06-parallelism.md) AVX instruction names | 71-72 | – |
|  | [7](lectures/07-optimization.md) Achievable performance, SIMD/AVX | 113-114 | [15](https://diveintosystems.org/singlepage/#_looking_ahead_other_parallel_systems_and_parallel_programming_models) (extra) |
| **Barrier** | [4](lectures/04-concurrency.md) Barrier (thread synchronisation) | 79 | [14.3.3, Barriers](https://diveintosystems.org/singlepage/#_barriers) (extra) |
|  | [4](lectures/04-concurrency.md) Atomic instructions, memory barrier | 82 | [14.3 Synchronizing Threads](https://diveintosystems.org/singlepage/#_synchronizing_threads) |
|  | [6](lectures/06-parallelism.md) Memory consistency model, barriers | 62 | – |
| **Benchmarking / profiling** | [7](lectures/07-optimization.md) `callgrind` | 82-86 | [12.1.1](https://diveintosystems.org/singlepage/#_using_callgrind_to_profile) |
|  | [10](lectures/10-hooks.md) Observing: profiling and tracing | None | [12.1](https://diveintosystems.org/singlepage/#_code_optimization_first_steps_code_profiling) (extra) |
| **Binary and hexadecimal** | [1](lectures/01-assembly.md) Hexadecimal | p7 | [4.1.3 Hexadecimal](https://diveintosystems.org/singlepage/#_hexadecimal), [4.2.1 Converting Between Binary and Hexadecimal](https://diveintosystems.org/singlepage/#_converting_between_binary_and_hexadecimal) (extra) |
| **Bitwise operations** | [1](lectures/01-assembly.md) Bitwise versus logical operators | p12 | [4.6 Bitwise Operators](https://diveintosystems.org/singlepage/#_bitwise_operators), [4.6.1 Bitwise AND](https://diveintosystems.org/singlepage/#_bitwise_and) |
| **Boolean logic / gates** | [3](lectures/03-architecture.md) NOT, NAND, NOR, XOR; gates from transistors | 46-49, 57 | [5.3.1 Basic Logic Gates](https://diveintosystems.org/singlepage/#_basic_logic_gates), [5.3.2 Other Logic Gates](https://diveintosystems.org/singlepage/#_other_logic_gates) |
| **Booting** | [3](lectures/03-architecture.md) Boot sequence | 112-134 | [13.1.1 OS Booting](https://diveintosystems.org/singlepage/#_os_booting) |
|  | [3](lectures/03-architecture.md) Boot loader (GRUB2, LILO), MBR | 125-131 | [13.1.1 OS Booting](https://diveintosystems.org/singlepage/#_os_booting) |
|  | [9](lectures/09-kernel.md) Boot | OS L322-353 | [13.1.1](https://diveintosystems.org/singlepage/#_os_booting) (extra) |
| **Branch prediction** | [6](lectures/06-parallelism.md) Branch prediction and flush | 30-31 | [5.8.2](https://diveintosystems.org/singlepage/#_pipelining_hazards_control_hazards) |
| **Branchless programming** | [7](lectures/07-optimization.md) Branchless programming / predication | 64-68 | [7.4.2, cmov](https://diveintosystems.org/singlepage/#_the_cmov_instructions), [5.8.2](https://diveintosystems.org/singlepage/#_pipelining_hazards_control_hazards) (extra) |
| **Buffer cache** | [9](lectures/09-kernel.md) Buffer cache | Not on slides | xv6 ch. 6 |
| **Buffer overflow** | [8](lectures/08-optimism.md) Stack smashing: frame layout | 30-43 | [7.5](https://diveintosystems.org/singlepage/#_functions_in_assembly), [7.10.3](https://diveintosystems.org/singlepage/#_taking_a_closer_look_under_the_c) (extra) |
|  | [11](lectures/11-monitors.md) Buffer overflow exploit | 5 | [7.10](https://diveintosystems.org/singlepage/#_real_world_buffer_overflow) (extra) |
| **Cache (direct-mapped)** | [5](lectures/05-locality.md) Direct-mapped cache | 29-33 | [11.4.1](https://diveintosystems.org/singlepage/#_direct_mapped_caches), [Locating Cached Data](https://diveintosystems.org/singlepage/#_locating_cached_data) |
|  | [5](lectures/05-locality.md) Direct-mapped read trace | 36-39 | [Direct-Mapped Read Examples](https://diveintosystems.org/singlepage/#_direct_mapped_read_examples) |
| **Cache address split (tag, index, offset)** | [5](lectures/05-locality.md) Valid bit and tag check | 31 | [Identifying Cache Contents](https://diveintosystems.org/singlepage/#_identifying_cache_contents) |
|  | [5](lectures/05-locality.md) Computing tag/index/offset sizes | 33-35 (direct), 47-48 (2-way) | [Memory Address Division](https://diveintosystems.org/singlepage/#_memory_address_division) |
| **Cache coherence** | [6](lectures/06-parallelism.md) Cache coherence problem | 92-97 | [11.6.1](https://diveintosystems.org/singlepage/#_cache_coherency) |
|  | [7](lectures/07-optimization.md) Cache coherence | - | [14.5](https://diveintosystems.org/singlepage/#_cache_coherence_and_false_sharing), [14.5.1](https://diveintosystems.org/singlepage/#_caches_on_multicore_systems) (extra) |
| **Canary** | [8](lectures/08-optimism.md) Stack canary | 100 | [7.10.6](https://diveintosystems.org/singlepage/#_protecting_against_buffer_overflow) (extra) |
| **Capabilities (Linux)** | [12](lectures/12-isolation.md) Capability: what it is | capabilities p1 | – |
|  | [12](lectures/12-isolation.md) File capabilities | capabilities p2-3 | [17.7](https://diveintosystems.org/singlepage/#fileperms) (extra) |
|  | [12](lectures/12-isolation.md) Capability through systemd | capabilities p3-4 | – |
| **cgroups** | [12](lectures/12-isolation.md) cgroup: what it is; v1 vs. v2 | cgroups p1, p8 | – |
|  | [12](lectures/12-isolation.md) Put a process in a cgroup | cgroups p2 | – |
|  | [12](lectures/12-isolation.md) `cgroup.subtree_control` | cgroups p3 | – |
| **Code motion** | [7](lectures/07-optimization.md) Code motion (category) | 20 | [12.1.2](https://diveintosystems.org/singlepage/#_loop_invariant_code_motion) |
|  | [7](lectures/07-optimization.md) Loop-invariant code motion | 24-30 | [12.1.2](https://diveintosystems.org/singlepage/#_loop_invariant_code_motion) |
| **Common subexpression elimination** | [7](lectures/07-optimization.md) Common subexpression elimination | 17-19 | – |
| **Condition codes / flags** | [1](lectures/01-assembly.md) Condition codes | p44, p47 | [7.4.1 Preliminaries](https://diveintosystems.org/singlepage/#_preliminaries) |
|  | [3](lectures/03-architecture.md) ALU and condition codes | 60 | [5.5.1 The ALU](https://diveintosystems.org/singlepage/#_the_alu) |
| **Condition variable** | [4](lectures/04-concurrency.md) Condition variable | 78 | [14.3.3, Condition Variables](https://diveintosystems.org/singlepage/#_condition_variables) (extra) |
| **Constant folding and propagation** | [7](lectures/07-optimization.md) Constant folding | 7-8 | [12](https://diveintosystems.org/singlepage/#_code_optimization) |
|  | [7](lectures/07-optimization.md) Constant propagation | 9-10 | [12](https://diveintosystems.org/singlepage/#_code_optimization) |
| **Containers** | [12](lectures/12-isolation.md) Container = isolated process | containers p1, p3 | – |
|  | [12](lectures/12-isolation.md) **Container vs. VM** | containers p1-2, p4 | [15.3.1](https://diveintosystems.org/singlepage/#_cloud_computing) (extra) |
| **Context switch** | [4](lectures/04-concurrency.md) Context switch | 6 | [13.2.1, Context Switching](https://diveintosystems.org/singlepage/#_context_switching) |
| **Critical section** | [4](lectures/04-concurrency.md) Critical section, mutual exclusion | 70-71 | [14.3 Synchronizing Threads](https://diveintosystems.org/singlepage/#_synchronizing_threads), [14.3.1 Mutual Exclusion](https://diveintosystems.org/singlepage/#_mutual_exclusion) |
| **CUDA / GPU** | [6](lectures/06-parallelism.md) GPU structure, SIMT | 112-113 | [15.1.2](https://diveintosystems.org/singlepage/#_gpu_architecture_overview) |
|  | [6](lectures/06-parallelism.md) CUDA host and device memory | 114-115, 118 | [15.1.3](https://diveintosystems.org/singlepage/#_gpgpu_computing), [15.1.4](https://diveintosystems.org/singlepage/#_cuda) |
|  | [6](lectures/06-parallelism.md) CUDA grid, blocks, threads | 116-117 | [15.1.4](https://diveintosystems.org/singlepage/#_cuda) |
| **Deadlock** | [4](lectures/04-concurrency.md) Race, deadlock, livelock, starvation | 67 | [14.3 Synchronizing Threads](https://diveintosystems.org/singlepage/#_synchronizing_threads), [14.3.1 Mutual Exclusion](https://diveintosystems.org/singlepage/#_mutual_exclusion) |
| **Discretionary access control (DAC)** | [11](lectures/11-monitors.md) Discretionary access control (DAC) | 13, 29-30 | Jaeger Ch 2 |
|  | [11](lectures/11-monitors.md) LSM vs. DAC detail; cost; users | 61; 62; 63 | Jaeger Ch 9 |
| **DMA** | [3](lectures/03-architecture.md) Disk read, DMA | 98-100 | [13.1.2 Getting the OS to Do Something: Interrupts and Traps](https://diveintosystems.org/singlepage/#_getting_the_os_to_do_something_interrupts_and_traps) |
| **eBPF** | [10](lectures/10-hooks.md) What eBPF is | None | Abstract, §1 |
|  | [11](lectures/11-monitors.md) BPF LSM | not on slides | [Megahed, LSM](https://ebpf.hamza-megahed.com/docs/chapter5/2-lsm/) |
| **ELF** | [9](lectures/09-kernel.md) `exec` | OS L444-448; PT L290-302 | [13.2.4](https://diveintosystems.org/singlepage/#_exec) (extra) |
| **Endianness** | [1](lectures/01-assembly.md) Byte order (endianness) | not in this deck; see 02-c.pdf p2 | [4.7 Integer Byte Order](https://diveintosystems.org/singlepage/#_integer_byte_order) |
|  | [2](lectures/02-c.md) Endianness (warm-up) | p2 | [4.7 Integer Byte Order](https://diveintosystems.org/singlepage/#_integer_byte_order) |
|  | [8](lectures/08-optimism.md) Little endian in memory dumps | 22, 24, 27 | [4.7](https://diveintosystems.org/singlepage/#_integer_byte_order), [7.10.3](https://diveintosystems.org/singlepage/#_taking_a_closer_look_under_the_c) (extra) |
| **exec** | [4](lectures/04-concurrency.md) `exec` | 17-21 | [13.2.4 exec](https://diveintosystems.org/singlepage/#_exec) |
|  | [6](lectures/06-parallelism.md) Out-of-order execution, scoreboard | 60 | [5.9.1](https://diveintosystems.org/singlepage/#_instruction_level_parallelism) |
|  | [8](lectures/08-optimism.md) Non-executable pages | 99 | [7.10.6](https://diveintosystems.org/singlepage/#_protecting_against_buffer_overflow) (extra) |
| **False sharing** | [6](lectures/06-parallelism.md) False sharing | not on slides | [11.6.4](https://diveintosystems.org/singlepage/#_more_about_multicore_caching), [14.5.2](https://diveintosystems.org/singlepage/#_false_sharing) (extra) |
|  | [7](lectures/07-optimization.md) False sharing | - | [14.5.2](https://diveintosystems.org/singlepage/#_false_sharing), [14.5.3](https://diveintosystems.org/singlepage/#_fixing_false_sharing) |
| **File descriptors** | [9](lectures/09-kernel.md) File descriptors | OS L81-113; FS p18 | xv6 ch. 0, ch. 6 |
|  | [9](lectures/09-kernel.md) `file_table` and `fd_table` | FS p18 | xv6 ch. 6 |
| **Floating point** | [1](lectures/01-assembly.md) Floating point layout | p30-31 | [4.8.2 Floating-Point Representation](https://diveintosystems.org/singlepage/#_floating_point_representation) (extra) |
|  | [1](lectures/01-assembly.md) Floating point special cases | p32 | – |
| **Fork** | [4](lectures/04-concurrency.md) `fork` | 11-13 | [13.2.3, fork](https://diveintosystems.org/singlepage/#_fork) |
|  | [4](lectures/04-concurrency.md) Output order after `fork` | 14-16 | [13.2.3, fork](https://diveintosystems.org/singlepage/#_fork) |
|  | [4](lectures/04-concurrency.md) Orphan, `init`, double fork | 28-33 | [13.2.5 exit and wait](https://diveintosystems.org/singlepage/#_exit_and_wait), [13.2.3 Creating (and Destroying) Processes](https://diveintosystems.org/singlepage/#_creating_and_destroying_processes) |
| **Format string vulnerability** | [8](lectures/08-optimism.md) Format string vulnerability | 79-84 | CS161 Memory Safety |
| **Function inlining** | [7](lectures/07-optimization.md) Function inlining | 37-41 | [12.2.1](https://diveintosystems.org/singlepage/#_function_inlining) |
| **GDB** | [1](lectures/01-assembly.md), [2](lectures/02-c.md) Background reading | – | [3.2](https://diveintosystems.org/singlepage/#_gdb_commands_in_detail), [3.5](https://diveintosystems.org/singlepage/#_debugging_assembly_code) |
| **Hard and symbolic links** | [9](lectures/09-kernel.md) Hard links and reference count | FS p13; OS L142-143 | xv6 ch. 0, ch. 6 |
| **Hazards (pipeline)** | [6](lectures/06-parallelism.md) Data dependency versus hazard | 12-14 | [5.8.1](https://diveintosystems.org/singlepage/#_pipelining_consideration_data_hazards) |
|  | [6](lectures/06-parallelism.md) RAW hazard, bubbles, stall | 16 | [5.8.1](https://diveintosystems.org/singlepage/#_pipelining_consideration_data_hazards) |
|  | [6](lectures/06-parallelism.md) Load/use hazard | 17, 22 | – |
| **Heap / malloc** | [2](lectures/02-c.md) `malloc` / `free` | p44 | [2.4.2 malloc and free](https://diveintosystems.org/singlepage/#_malloc_and_free), [2.4.1 Heap Memory](https://diveintosystems.org/singlepage/#_heap_memory) (extra) |
| **Hooks** | [10](lectures/10-hooks.md) Hook | None | §3.1 |
|  | [10](lectures/10-hooks.md) Networking hooks: XDP and TC | None | §10.1 |
|  | [10](lectures/10-hooks.md) Security hooks: LSM | Lecture 11 slides p49-59 | §10.4 |
| **Inode** | [9](lectures/09-kernel.md) Inode and file layer | FS p6, p17 | xv6 ch. 6 |
|  | [9](lectures/09-kernel.md) Inode number layer | FS p7 | xv6 ch. 6 |
|  | [9](lectures/09-kernel.md) Inode metadata | FS p17 | [17.7](https://diveintosystems.org/singlepage/#fileperms) (extra) |
| **Instruction-level parallelism / out-of-order** | [6](lectures/06-parallelism.md) Superscalar | 57-59 | [5.9.1](https://diveintosystems.org/singlepage/#_instruction_level_parallelism) |
|  | [6](lectures/06-parallelism.md) Out-of-order execution, scoreboard | 60 | [5.9.1](https://diveintosystems.org/singlepage/#_instruction_level_parallelism) |
|  | [6](lectures/06-parallelism.md) Diminishing returns of ILP | 63, 107 | [5.9.1](https://diveintosystems.org/singlepage/#_instruction_level_parallelism) |
| **Integer overflow** | [1](lectures/01-assembly.md) Overflow: unsigned and signed | p15-16, p23 | [4.5.2, Unsigned Overflow](https://diveintosystems.org/singlepage/#_unsigned_overflow), [4.5.2, Signed Overflow](https://diveintosystems.org/singlepage/#_signed_overflow) |
| **Interrupts and IDT** | [3](lectures/03-architecture.md) x86 interrupt path: IRQ, PIC, INTn, idtr, IDT, ISR | 95 | [13.1.2 Getting the OS to Do Something: Interrupts and Traps](https://diveintosystems.org/singlepage/#_getting_the_os_to_do_something_interrupts_and_traps) |
|  | [3](lectures/03-architecture.md) Asynchronous events (interrupts) | 101-103, 108 | [13.1.2 Getting the OS to Do Something: Interrupts and Traps](https://diveintosystems.org/singlepage/#_getting_the_os_to_do_something_interrupts_and_traps) |
| **Jumps and conditionals in assembly** | [1](lectures/01-assembly.md) Jumps and labels | p44-45, p51 | [7.4.1 Preliminaries](https://diveintosystems.org/singlepage/#_preliminaries) |
| **kalloc** | [9](lectures/09-kernel.md) `kalloc` | OS L15-18, L454; PT L207, L267 | xv6 ch. 2; source `kalloc.c` |
| **lea** | [1](lectures/01-assembly.md) `lea` | p34, p40 (opcode only) | [7.3.3 The Load Effective Address Instruction](https://diveintosystems.org/singlepage/#_the_load_effective_address_instruction) |
| **Linux Security Modules (LSM)** | [10](lectures/10-hooks.md) Security hooks: LSM | Lecture 11 slides p49-59 | §10.4 |
|  | [11](lectures/11-monitors.md) Linux before/after LSM | 47-48, 64 | Jaeger Ch 9 |
|  | [11](lectures/11-monitors.md) LSM hooks | 49-52 | Jaeger Ch 9 |
| **Locality** | [5](lectures/05-locality.md) Principle of locality | 19 | [11.3](https://diveintosystems.org/singlepage/#_locality) |
|  | [5](lectures/05-locality.md) Temporal locality | 19-21 | [11.3.3](https://diveintosystems.org/singlepage/#_temporal_locality) |
|  | [5](lectures/05-locality.md) Spatial locality | 19-21 | [11.3.4](https://diveintosystems.org/singlepage/#_spatial_locality) |
| **Logging / crash recovery** | [9](lectures/09-kernel.md) Logging and crash recovery | Not on slides | xv6 ch. 6 |
| **Loop interchange** | [7](lectures/07-optimization.md) Loop interchange | 31 | [12.3.1](https://diveintosystems.org/singlepage/#_loop_interchange), [11.3.4](https://diveintosystems.org/singlepage/#_spatial_locality) (extra) |
| **Loop unrolling** | [7](lectures/07-optimization.md) Loop unrolling | 33-35 | [12.2.2](https://diveintosystems.org/singlepage/#_loop_unrolling) |
| **Mandatory access control (MAC)** | [11](lectures/11-monitors.md) Mandatory protection system (MPS, for MAC) | 31-32, 38 | Jaeger Ch 2 |
|  | [11](lectures/11-monitors.md) - Mandatory protection state | 31-33, 36 | Jaeger Ch 2 |
| **Meltdown and Spectre** | [8](lectures/08-optimism.md) Meltdown, Spectre | 115-116 | [5.8.2](https://diveintosystems.org/singlepage/#_pipelining_hazards_control_hazards), [13.1.2](https://diveintosystems.org/singlepage/#_getting_the_os_to_do_something_interrupts_and_traps) (extra) |
| **Memory hierarchy** | [5](lectures/05-locality.md) Memory hierarchy | 24, 26-28 | [11.1](https://diveintosystems.org/singlepage/#_the_memory_hierarchy) |
| **Memory layout of a process** | [2](lectures/02-c.md) Process memory layout | p23 | [7.2 Common Instructions](https://diveintosystems.org/singlepage/#_common_instructions), [2.1 Parts of Program Memory and Scope](https://diveintosystems.org/singlepage/#_parts_of_program_memory_and_scope) (extra) |
|  | [3](lectures/03-architecture.md) Virtual address space, MMU | 82-86 | [13.3 Virtual Memory](https://diveintosystems.org/singlepage/#_virtual_memory), [13.3.1 Memory Addresses](https://diveintosystems.org/singlepage/#_memory_addresses) |
|  | [8](lectures/08-optimism.md) Memory layout and drawing direction | 10-13 | [2.1](https://diveintosystems.org/singlepage/#_parts_of_program_memory_and_scope) (extra) |
| **MMIO** | [3](lectures/03-architecture.md) Keystroke example, MMIO | 96-97 | [DMA vs. MMIO](https://stackoverflow.com/a/3851690) |
| **MMU** | [3](lectures/03-architecture.md) Virtual address space, MMU | 82-86 | [13.3 Virtual Memory](https://diveintosystems.org/singlepage/#_virtual_memory), [13.3.1 Memory Addresses](https://diveintosystems.org/singlepage/#_memory_addresses) |
|  | [9](lectures/09-kernel.md) Virtual address, physical address, MMU | PT L8-50 | [13.3.2](https://diveintosystems.org/singlepage/#_virtual_address_to_physical_address_translation) (extra) |
| **Moore's law / Dennard scaling** | [3](lectures/03-architecture.md) Moore's law | 44 | [5.9 Looking Ahead: CPUs Today](https://diveintosystems.org/singlepage/#_looking_ahead_cpus_today) (extra) |
|  | [6](lectures/06-parallelism.md) Moore's law, Dennard scaling | 80-82 | [5.9](https://diveintosystems.org/singlepage/#_looking_ahead_cpus_today), [14 opening](https://diveintosystems.org/singlepage/#_leveraging_shared_memory_in_the_multicore_era) |
| **Multicore** | [6](lectures/06-parallelism.md) Multicore layout | 87-88 | [5.9.2](https://diveintosystems.org/singlepage/#_multicore_and_hardware_multithreading), [11.6](https://diveintosystems.org/singlepage/#_looking_ahead_caching_on_multicore_processors) |
| **Mutex** | [4](lectures/04-concurrency.md) Mutex in C | 72 | [14.3.1 Mutual Exclusion](https://diveintosystems.org/singlepage/#_mutual_exclusion) |
|  | [4](lectures/04-concurrency.md) Mutex in the OS (futex) | 76 | – |
| **Namespaces** | [12](lectures/12-isolation.md) Namespace: what it is, eight types | namespaces p1-2 | – |
|  | [12](lectures/12-isolation.md) Same namespace or not? | namespaces p2; containers p2-3 | [17.16.2](https://diveintosystems.org/singlepage/#_proc_and_sys) (extra) |
|  | [12](lectures/12-isolation.md) User namespace, rootless | namespaces p4-6 | – |
| **Overlay file system** | [12](lectures/12-isolation.md) Overlay file system | none | [Evans](https://jvns.ca/blog/2019/11/18/how-containers-work--overlayfs/) |
| **Page fault** | [3](lectures/03-architecture.md) Translation, PTBR, page fault | 93 | [13.3.3, Using a Page Table](https://diveintosystems.org/singlepage/#_using_a_page_table_to_map_virtual_to_physical_addresses), [13.3.3, Paging Implementation](https://diveintosystems.org/singlepage/#_paging_implementation) |
|  | [5](lectures/05-locality.md) Page fault steps | 66-69 | [Implementing Virtual Memory](https://diveintosystems.org/singlepage/#_implementing_virtual_memory_using_ram_disk_and_page_replacement) |
|  | [9](lectures/09-kernel.md) Page fault | PT L121-132 | [Page Replacement](https://diveintosystems.org/singlepage/#_implementing_virtual_memory_using_ram_disk_and_page_replacement) (extra) |
| **Page replacement (LRU)** | [3](lectures/03-architecture.md) Page replacement, dirty bit, LRU | none | [13.3.4, Page Replacement](https://diveintosystems.org/singlepage/#_implementing_virtual_memory_using_ram_disk_and_page_replacement) (extra) |
|  | [5](lectures/05-locality.md) LRU bit (2-way) | 46 | [11.4.3](https://diveintosystems.org/singlepage/#_set_associative_caches) |
|  | [5](lectures/05-locality.md) Page replacement (LRU) | 67-69 (victim page only) | [Implementing Virtual Memory](https://diveintosystems.org/singlepage/#_implementing_virtual_memory_using_ram_disk_and_page_replacement) |
| **Page table** | [3](lectures/03-architecture.md) Page table, PTE, valid bit | 91-92 | [13.3.3, Page Tables](https://diveintosystems.org/singlepage/#_page_tables_for_virtual_to_physical_page_mapping) |
|  | [9](lectures/09-kernel.md) One page table per process | PT L42-50, L172-177; OS L277-284 | [Page Tables](https://diveintosystems.org/singlepage/#_page_tables_for_virtual_to_physical_page_mapping) (extra) |
|  | [9](lectures/09-kernel.md) Page table entry (PTE) | PT L71-80, L118-119 | [Page Tables](https://diveintosystems.org/singlepage/#_page_tables_for_virtual_to_physical_page_mapping) (extra) |
| **Pipelining** | [6](lectures/06-parallelism.md) Pipelining idea | 4-6, 9 | [5.7](https://diveintosystems.org/singlepage/#_pipelining_making_the_cpu_faster) |
|  | [6](lectures/06-parallelism.md) Clock period and pipeline registers | 7-8 | – |
|  | [6](lectures/06-parallelism.md) Pipeline limits | 10-11 | – |
| **Pipes** | [9](lectures/09-kernel.md) Pipes | OS L115-126 | [13.4.2](https://diveintosystems.org/singlepage/#_message_passing), [17.13](https://diveintosystems.org/singlepage/#pipes) (extra) |
| **Pointers** | [2](lectures/02-c.md) Pointers, `&` and `*` | p14-16 | [2.2.1 Pointer Variables](https://diveintosystems.org/singlepage/#_pointer_variables), [2.2.1, Pointer Examples](https://diveintosystems.org/singlepage/#_pointer_examples) (extra) |
|  | [2](lectures/02-c.md) Pointer arithmetic | p18-19 | [7.7 Arrays](https://diveintosystems.org/singlepage/#_arrays), [2.9.4 Pointer Arithmetic](https://diveintosystems.org/singlepage/#_c_ptr_arith_) (extra) |
|  | [2](lectures/02-c.md) Arrays are not pointers | p23 | [1.5.2 Array Access Methods](https://diveintosystems.org/singlepage/#_array_access_methods), [1.5.3 Arrays and Functions](https://diveintosystems.org/singlepage/#_arrays_and_functions) (extra) |
| **Prefetching** | [5](lectures/05-locality.md) Prefetching idea | 85-87 | Primer §1 |
|  | [5](lectures/05-locality.md) Kinds of prefetching | 88-90 | Primer §1 |
|  | [5](lectures/05-locality.md) Sequential prefetching, one block lookahead | 91-92 | Primer §2.1 |
| **Process states** | [4](lectures/04-concurrency.md) Process states | 8, 14, 24, 41, 45 | [13.2.2 Process State](https://diveintosystems.org/singlepage/#_process_state) |
| **Race condition** | [4](lectures/04-concurrency.md) Race, deadlock, livelock, starvation | 67 | [14.3 Synchronizing Threads](https://diveintosystems.org/singlepage/#_synchronizing_threads), [14.3.1 Mutual Exclusion](https://diveintosystems.org/singlepage/#_mutual_exclusion) |
|  | [4](lectures/04-concurrency.md) Data race, read-modify-write | 68-69 | [14.3 Synchronizing Threads](https://diveintosystems.org/singlepage/#_synchronizing_threads) |
| **Reentrant and thread-safe** | [4](lectures/04-concurrency.md) Thread safety, four unsafe classes | 64 | [14.6 Thread Safety](https://diveintosystems.org/singlepage/#_thread_safety), [14.6.1 Fixing Issues of Thread Safety](https://diveintosystems.org/singlepage/#_fixing_issues_of_thread_safety) |
|  | [4](lectures/04-concurrency.md) Reentrant function | 65 | [14.6 Thread Safety](https://diveintosystems.org/singlepage/#_thread_safety) |
|  | [7](lectures/07-optimization.md) Pure = referentially transparent = reentrant (slide wording) | 47 | [12.1.2](https://diveintosystems.org/singlepage/#_loop_invariant_code_motion) |
| **Reference monitor** | [11](lectures/11-monitors.md) Reference monitor: purpose | 39, 46 | Jaeger Ch 2 |
|  | [11](lectures/11-monitors.md) Reference monitor: components | 40 | Jaeger Ch 2 |
| **Registers** | [1](lectures/01-assembly.md) Registers and what they are for | p35, p37 | [7.1.1 Registers](https://diveintosystems.org/singlepage/#_registers) |
|  | [1](lectures/01-assembly.md) Register aliasing | p36-37 | [7.1.2 Advanced Register Notation](https://diveintosystems.org/singlepage/#_advanced_register_notation) |
|  | [2](lectures/02-c.md) Argument and return registers | p57, p80 | [7.5.1 Function Parameters](https://diveintosystems.org/singlepage/#_function_parameters) |
| **Return address** | [2](lectures/02-c.md) Overwriting the return address | p78-79 | [7.10 Real World: Buffer Overflow](https://diveintosystems.org/singlepage/#_real_world_buffer_overflow), [7.10.5 A Smarter Buffer Overflow: Second Attempt](https://diveintosystems.org/singlepage/#_a_smarter_buffer_overflow_second_attempt) (extra) |
|  | [8](lectures/08-optimism.md) Corrupted return address | 42-46 | [7.10.4](https://diveintosystems.org/singlepage/#_buffer_overflow_first_attempt) (extra) |
| **Return-oriented programming / return-to-libc** | [8](lectures/08-optimism.md) Return-to-libc, ROP | 99 | [7.10.6](https://diveintosystems.org/singlepage/#_protecting_against_buffer_overflow) (extra) |
| **Rowhammer** | [8](lectures/08-optimism.md) Rowhammer | 117 | – |
| **Scheduling** | [4](lectures/04-concurrency.md) Schedulers: FIFO, SJF, STCF, RR | 7 | – |
|  | [6](lectures/06-parallelism.md) CUDA scheduling | 119 | [CUDA Thread Scheduling and Synchronization](https://diveintosystems.org/singlepage/#_cuda_thread_scheduling_and_synchronization) |
|  | [7](lectures/07-optimization.md) Instruction scheduling | 23 | [5.8.1](https://diveintosystems.org/singlepage/#_pipelining_consideration_data_hazards) (extra) |
| **seccomp** | [12](lectures/12-isolation.md) Capabilities vs. seccomp vs. AppArmor | hardening-1 p1-2 | – |
|  | [12](lectures/12-isolation.md) seccomp profile | hardening-1 p4-6 | – |
| **SELinux** | [11](lectures/11-monitors.md) SELinux: role, history, goals | 65-68 | Jaeger Ch 9 |
|  | [11](lectures/11-monitors.md) SELinux rules as an MPS | 69, 71-72 | Jaeger Ch 9 |
|  | [11](lectures/11-monitors.md) SELinux `passwd` example | 70 | Jaeger Ch 9 |
| **Semaphore** | [4](lectures/04-concurrency.md) Semaphore | 77 | [14.3.2 Semaphores](https://diveintosystems.org/singlepage/#_semaphores) |
| **Side channels / timing attacks** | [8](lectures/08-optimism.md) Side channel: sharing is the root cause | 105-108 | MTA §1-4 |
| **Signals** | [3](lectures/03-architecture.md) Digital signal; switches as logic | 11-17 | [5.3 Logic Gates](https://diveintosystems.org/singlepage/#_logic_gates) |
|  | [4](lectures/04-concurrency.md) Signals | 50 | [13.2.5 exit and wait](https://diveintosystems.org/singlepage/#_exit_and_wait), [13.4.1 Signals](https://diveintosystems.org/singlepage/#_signals) (extra) |
|  | [4](lectures/04-concurrency.md) Signal vs. broadcast | 78 | [14.3.3, Broadcasting](https://diveintosystems.org/singlepage/#_broadcasting) (extra) |
| **Stack and stack frames** | [1](lectures/01-assembly.md) `push` and `pop` | 02-c.pdf p59-62 | [7.2 Common Instructions](https://diveintosystems.org/singlepage/#_common_instructions) |
|  | [2](lectures/02-c.md) The stack, `push`, `pop` | p58-62 | [7.2 Common Instructions](https://diveintosystems.org/singlepage/#_common_instructions), [7.5 Functions in Assembly](https://diveintosystems.org/singlepage/#_functions_in_assembly) |
|  | [2](lectures/02-c.md) Stack frames across a call chain | p64-75, p83 | [7.5 Functions in Assembly](https://diveintosystems.org/singlepage/#_functions_in_assembly), [7.5.3 Tracing Through main](https://diveintosystems.org/singlepage/#_tracing_through_main) (extra) |
| **Starvation** | [4](lectures/04-concurrency.md) Race, deadlock, livelock, starvation | 67 | [14.3 Synchronizing Threads](https://diveintosystems.org/singlepage/#_synchronizing_threads), [14.3.1 Mutual Exclusion](https://diveintosystems.org/singlepage/#_mutual_exclusion) |
| **Structs and padding** | [2](lectures/02-c.md) `struct`, `.` and `->` | p26-27 | [7.9 structs in Assembly](https://diveintosystems.org/singlepage/#_structs_in_assembly), [2.7.2 Pointers and Structs](https://diveintosystems.org/singlepage/#_pointers_and_structs) (extra) |
|  | [2](lectures/02-c.md) Structs are copied by value | p30 | [1.6.4 Passing Structs to Functions](https://diveintosystems.org/singlepage/#_passing_structs_to_functions) (extra) |
|  | [2](lectures/02-c.md) Compiled code: structs | p100-101 | [7.9 structs in Assembly](https://diveintosystems.org/singlepage/#_structs_in_assembly) |
| **System calls** | [3](lectures/03-architecture.md) System call | 105 | [13.1.2 Getting the OS to Do Something: Interrupts and Traps](https://diveintosystems.org/singlepage/#_getting_the_os_to_do_something_interrupts_and_traps) |
|  | [9](lectures/09-kernel.md) System call interface | OS L44-65 | [13.1.2](https://diveintosystems.org/singlepage/#_getting_the_os_to_do_something_interrupts_and_traps) (extra) |
|  | [9](lectures/09-kernel.md) What a system call does in hardware | OS L300-310 | [13.1.2](https://diveintosystems.org/singlepage/#_getting_the_os_to_do_something_interrupts_and_traps) (extra) |
| **Threads** | [4](lectures/04-concurrency.md) Thread: private vs. shared | 52, 58-59 | [14.1.2 Expediting Process Execution with Threads](https://diveintosystems.org/singlepage/#_expediting_process_execution_with_threads) |
|  | [4](lectures/04-concurrency.md) Passing arguments to threads | 55, 61 | [14.2.5 Improving Scalar Multiplication: Multiple Arguments](https://diveintosystems.org/singlepage/#_improving_scalar_multiplication_multiple_arguments), [14.2.2 The Thread Function](https://diveintosystems.org/singlepage/#_the_thread_function) |
|  | [4](lectures/04-concurrency.md) Thread-local storage | 63 | – |
| **TLB** | [3](lectures/03-architecture.md) TLB | none here (lecture 05, p71-82) | [13.3.4, Making Page Accesses Faster](https://diveintosystems.org/singlepage/#_making_page_accesses_faster) (extra) |
|  | [5](lectures/05-locality.md) TLB, hit and miss | 71-82 | [Making Page Accesses Faster](https://diveintosystems.org/singlepage/#_making_page_accesses_faster) |
|  | [9](lectures/09-kernel.md) TLB | PT L112-116, L276-288 | [Making Page Accesses Faster](https://diveintosystems.org/singlepage/#_making_page_accesses_faster) (extra) |
| **Transistors** | [3](lectures/03-architecture.md) Relay; relay vs. triode vs. transistor | 18-26, 42 | – |
|  | [3](lectures/03-architecture.md) NOT, NAND, NOR, XOR; gates from transistors | 46-49, 57 | [5.3.1 Basic Logic Gates](https://diveintosystems.org/singlepage/#_basic_logic_gates), [5.3.2 Other Logic Gates](https://diveintosystems.org/singlepage/#_other_logic_gates) |
| **Trap, fault, abort** | [3](lectures/03-architecture.md) Synchronous events: trap, fault, abort | 104-108 | [13.1.2 Getting the OS to Do Something: Interrupts and Traps](https://diveintosystems.org/singlepage/#_getting_the_os_to_do_something_interrupts_and_traps) |
| **Two's complement** | [1](lectures/01-assembly.md) Two's complement value | p19, p24 | [4.3.2 Two’s Complement](https://diveintosystems.org/singlepage/#_twos_complement) |
| **Undefined behavior** | [2](lectures/02-c.md) Undefined behaviour | p113 | [1.5.2 Array Access Methods](https://diveintosystems.org/singlepage/#_array_access_methods), [2.4.2 malloc and free](https://diveintosystems.org/singlepage/#_malloc_and_free) (extra) |
|  | [7](lectures/07-optimization.md) Undefined behavior and `-O` levels | - | [12](https://diveintosystems.org/singlepage/#_code_optimization) |
|  | [8](lectures/08-optimism.md) Undefined behavior | 8 | [12](https://diveintosystems.org/singlepage/#_code_optimization) (extra) |
| **unshare** | [12](lectures/12-isolation.md) `unshare` | namespaces p3-5 | – |
| **Use-after-free** | [8](lectures/08-optimism.md) Use-after-free | 102 | [2.4.2](https://diveintosystems.org/singlepage/#_malloc_and_free) (extra) |
| **User mode and kernel mode** | [3](lectures/03-architecture.md) User mode vs. kernel (supervisor) mode | 110-111 | [13.1.2 Getting the OS to Do Something: Interrupts and Traps](https://diveintosystems.org/singlepage/#_getting_the_os_to_do_something_interrupts_and_traps) |
|  | [9](lectures/09-kernel.md) User mode and kernel mode | OS L207-234 | [13.1.2](https://diveintosystems.org/singlepage/#_getting_the_os_to_do_something_interrupts_and_traps) (extra) |
| **User namespace** | [12](lectures/12-isolation.md) User namespace, rootless | namespaces p4-6 | – |
| **Virtual file system (VFS)** | [9](lectures/09-kernel.md) Virtual file system (VFS) | FS p24 | – |
| **Virtual machine / hypervisor** | [12](lectures/12-isolation.md) **Container vs. VM** | containers p1-2, p4 | [15.3.1](https://diveintosystems.org/singlepage/#_cloud_computing) (extra) |
|  | [12](lectures/12-isolation.md) Hypervisor, microVM | containers p1-2 (hypervisor only) | [VM](https://github.itu.dk/pages/OSC/web26/resources/what-is-a-virtual-machine_stephane-robert.pdf), [microVM](https://github.itu.dk/pages/OSC/web26/resources/virtual-machine-container-microvm_stephane-robert.pdf) |
| **Virtual memory** | [1](lectures/01-assembly.md) What an OS is; process, virtual memory, file | p58-60 | – |
|  | [5](lectures/05-locality.md) Virtual memory together with caches | 70 | – |
| **von Neumann architecture** | [3](lectures/03-architecture.md) von Neumann components, buses | 69-71 | [5.2 The von Neumann Architecture](https://diveintosystems.org/singlepage/#_the_von_neumann_architecture), [5.2.1 The CPU](https://diveintosystems.org/singlepage/#_the_cpu) |
| **Write-back / dirty bit** | [3](lectures/03-architecture.md) Page replacement, dirty bit, LRU | none | [13.3.4, Page Replacement](https://diveintosystems.org/singlepage/#_implementing_virtual_memory_using_ram_disk_and_page_replacement) (extra) |
|  | [5](lectures/05-locality.md) Write-through, write-back | 40 | [Writing to Cached Data](https://diveintosystems.org/singlepage/#_writing_to_cached_data) |
|  | [5](lectures/05-locality.md) Dirty bit | 40-43 | [Writing to Cached Data](https://diveintosystems.org/singlepage/#_writing_to_cached_data), [Write Examples](https://diveintosystems.org/singlepage/#_direct_mapped_write_examples_write_back) |
| **xv6 processes** | [9](lectures/09-kernel.md) `struct proc` and `ptable` | OS L286-320 | xv6 ch. 1 |
| **Zombie and orphan** | [4](lectures/04-concurrency.md) `exit`, zombie | 22-27 | [13.2.5 exit and wait](https://diveintosystems.org/singlepage/#_exit_and_wait) |
|  | [4](lectures/04-concurrency.md) Orphan, `init`, double fork | 28-33 | [13.2.5 exit and wait](https://diveintosystems.org/singlepage/#_exit_and_wait), [13.2.3 Creating (and Destroying) Processes](https://diveintosystems.org/singlepage/#_creating_and_destroying_processes) |
