# 06 - Parallelism

Oct 2 2026 | Slides: [06-parallelism.pdf](../slides/06-parallelism.pdf) (121 pages; the title slide says "Lecture 7") | [Course page](https://github.itu.dk/pages/OSC/web26/parallelism.html)

Page numbers below are PDF page numbers. DiS = Dive into Systems, H&H = Harris & Harris. Slide 15 says that where they disagree, the slides overrule the reading.

## Assigned reading

| Reading | Sections | Required or background |
|---|---|---|
| DiS, Single-core (§5.7-5.9.1) | [5.7 Pipelining: Making the CPU Faster](https://diveintosystems.org/singlepage/#_pipelining_making_the_cpu_faster) | Required |
| | [5.8 Advanced Pipelined Instruction Considerations](https://diveintosystems.org/singlepage/#_advanced_pipelined_instruction_considerations): [5.8.1 Data Hazards](https://diveintosystems.org/singlepage/#_pipelining_consideration_data_hazards), [5.8.2 Control Hazards](https://diveintosystems.org/singlepage/#_pipelining_hazards_control_hazards) | Required |
| | [5.9 Looking Ahead: CPUs Today](https://diveintosystems.org/singlepage/#_looking_ahead_cpus_today): [5.9.1 Instruction-Level Parallelism](https://diveintosystems.org/singlepage/#_instruction_level_parallelism) | Required |
| [Digital Design and Computer Architecture](https://github.itu.dk/pages/OSC/web26/resources/book-ddca-harris-7_8.pdf), Harris & Harris | §7.8-7.8.6 (stop there) | Required |
| DiS, Multi-core (§14 opening) | [14 Leveraging Shared Memory in the Multicore Era](https://diveintosystems.org/singlepage/#_leveraging_shared_memory_in_the_multicore_era), up to 14.1. The course page's link lands on [14.1 Programming Multicore Systems](https://diveintosystems.org/singlepage/#_programming_multicore_systems), so skim that too | Required |
| DiS, Multi-core (§5.9.2) | [5.9.2 Multicore and Hardware Multithreading](https://diveintosystems.org/singlepage/#_multicore_and_hardware_multithreading) | Required |
| DiS, Multi-core (§11.6) | [11.6 Looking Ahead: Caching on Multicore Processors](https://diveintosystems.org/singlepage/#_looking_ahead_caching_on_multicore_processors): [11.6.1 Cache Coherency](https://diveintosystems.org/singlepage/#_cache_coherency), [11.6.2 The MSI Protocol](https://diveintosystems.org/singlepage/#_the_msi_protocol), [11.6.3 Implementing Cache Coherency Protocols](https://diveintosystems.org/singlepage/#_implementing_cache_coherency_protocols), [11.6.4 More about Multicore Caching](https://diveintosystems.org/singlepage/#_more_about_multicore_caching) | Required |
| DiS, Multi-core (§15.1) | [15.1 Heterogeneous Computing](https://diveintosystems.org/singlepage/#_GPUs): [15.1.1 Hardware Accelerators](https://diveintosystems.org/singlepage/#_hardware_accelerators), [15.1.2 GPU architecture overview](https://diveintosystems.org/singlepage/#_gpu_architecture_overview), [15.1.3 GPGPU Computing](https://diveintosystems.org/singlepage/#_gpgpu_computing), [15.1.4 CUDA](https://diveintosystems.org/singlepage/#_cuda), [15.1.5 Other Languages for GPGPU Programming](https://diveintosystems.org/singlepage/#_other_languages_for_gpgpu_programming), [15.1.6 References](https://diveintosystems.org/singlepage/#_references_18) | Required |
| [What does multicore assembly look like?](https://stackoverflow.com/questions/980999/what-does-multicore-assembly-language-look-like/991191#991191) | the linked answer | Background (non-syllabus lecture source) |
| [What does the LOCK instruction mean in x86 assembly?](https://stackoverflow.com/a/8891781) | the linked answer | Background (non-syllabus lecture source) |
| [Introduction to Intel AVX](https://hpc.llnl.gov/sites/default/files/intelAVXintro.pdf), Lomont | pages 1-5, skim 16-21 | Background (non-syllabus lecture source) |
| [x86-64 SIMD Instruction List](https://www.officedaytime.com/simd512e/) | skim | Background (non-syllabus lecture source) |
| [Is there an assembly language for CUDA?](https://stackoverflow.com/questions/7353136/is-there-an-assembly-language-for-cuda) | whole page | Background (non-syllabus lecture source) |
| [Pipelining and beyond](https://www.cs.virginia.edu/~jh2jf/courses/cs2130/spring2023/readings/isa.html#pipelining-and-beyond), Tychonievich | that section | Background (optional) |
| [Y86-64 Microprocessor](https://www.cs.cmu.edu/~bryant/pubdir/CMU-CS-18-122.pdf), Bryant | §2.3 only | Background (optional) |
| [Computer Systems: A Programmer's Perspective](https://github.itu.dk/pages/OSC/web26/resources.html#reading) | Ch 4.4-4.5 | Background (optional) |
| [Vectorization](https://cvw.cac.cornell.edu/vector), Cornell Virtual Workshop | all | Background (optional) |
| [Basics of SIMD Programming](http://ftp.cvut.cz/kernel/people/geoff/cell/ps3-linux-docs/CellProgrammingTutorial/BasicsOfSIMDProgramming.html), Levand | all | Background (optional) |
| [CrashCourse Computer Science](https://www.youtube.com/playlist?list=PL8dPuuaLjXtNlUrzyH5r6jN9ulIgZBpdo) | [Advanced CPU Designs](https://www.youtube.com/watch?v=rtAlC5J1U40) | Background (optional video) |
| [Matt Godbolt on Computerphile](https://www.youtube.com/playlist?list=PLzH6n4zXuckpwdGMHgRH5N9xNHzVGCxwf) | [CPU Pipeline](https://www.youtube.com/watch?v=BVNx3wtJ9vs), [CPU Branch Prediction](https://www.youtube.com/watch?v=nczJ58WvtYo), [Out Of Order Operations](https://www.youtube.com/watch?v=jNC9LPc3BI0), [Modern CPUs Assign Registers](https://www.youtube.com/watch?v=Me0GF5zMfAk), [CPU Summary](https://www.youtube.com/watch?v=fpkCNu_dzcM) | Background (optional videos) |
| [What is CUDA?](https://www.youtube.com/watch?v=K9anz4aB0S0) | video | Background (optional) |

The H&H PDF was not available when this index was made, so rows below only say "H&H §7.8", without a subsection.

## Where to find it

| Concept | Slides | Book section(s) | In short |
|---|---|---|---|
| Kinds of parallelism | 2, 55 | [5.9.1](https://diveintosystems.org/singlepage/#_instruction_level_parallelism), [5.9.2](https://diveintosystems.org/singlepage/#_multicore_and_hardware_multithreading) | Instruction level: pipelining, superscalar. Data level: SIMD. Thread level: multicore, SIMT. |
| Pipelining idea | 4-6, 9 | [5.7](https://diveintosystems.org/singlepage/#_pipelining_making_the_cpu_faster) | Overlap the stages of consecutive instructions. |
| Latency versus throughput | 5-8, 109 | [5.7](https://diveintosystems.org/singlepage/#_pipelining_making_the_cpu_faster) | Pipelining raises throughput; the latency of one instruction stays or gets slightly worse. |
| Clock period and pipeline registers | 7-8 | slides only | Clock >= slowest stage + register delay; 320 ps falls to 120 ps with 3 stages. |
| Pipeline limits | 10-11 | slides only | Unequal stages waste time; register overhead grows with depth (6 stages: 28.57% of the cycle). |
| Data dependency versus hazard | 12-14 | [5.8.1](https://diveintosystems.org/singlepage/#_pipelining_consideration_data_hazards) | The dependency is in the program; it becomes a hazard if the pipeline would read too early. |
| Five stages F D E M W | 15 | [5.8](https://diveintosystems.org/singlepage/#_advanced_pipelined_instruction_considerations) | Fetch, decode (read registers), execute, memory, write back. |
| RAW hazard, bubbles, stall | 16 | [5.8.1](https://diveintosystems.org/singlepage/#_pipelining_consideration_data_hazards) | Without forwarding, a dependent next instruction waits 2 cycles. |
| Operand forwarding | 16 | [5.8.1](https://diveintosystems.org/singlepage/#_pipelining_consideration_data_hazards) | The result is passed on right after E, so register-to-register RAW costs 0 cycles. |
| Load/use hazard | 17, 22 | slides only (5.8.1 has the example, not the 1-cycle rule) | The value exists only after M, so using it in the next instruction costs 1 bubble in E even with forwarding. |
| Pipeline diagram, straight-line code | 18-26 (complete: 26) | slides only | Row = cycle; entry = instruction that finished that stage at the end of the cycle. |
| Do instructions skip stages? | 27 | [5.8](https://diveintosystems.org/singlepage/#_advanced_pipelined_instruction_considerations) | The book says some need fewer; in this course every instruction passes all five. |
| Control hazard, stalling | 28-29 | [5.8.2](https://diveintosystems.org/singlepage/#_pipelining_hazards_control_hazards) | The branch outcome is known after E; always waiting costs 2 cycles per branch. |
| Branch prediction and flush | 30-31 | [5.8.2](https://diveintosystems.org/singlepage/#_pipelining_hazards_control_hazards) | Right guess: 0 cycles. Wrong guess: 2 fetched instructions are wiped. |
| Pipeline diagram with a branch | 32-45 (right guess: 44, wrong guess: 45) | slides only | Load/use bubble in cycle 5, misprediction bubbles in D and E in cycle 8. |
| Static predictor | 46 | H&H §7.8 | Always the same guess; "taken" is wrong about 40% of the time per the slide. |
| 1-bit predictor | 47 | H&H §7.8 | Repeats the last outcome; wrong at the first and last branch of a loop. |
| 2-bit predictor | 48 | H&H §7.8 | From a strong state it takes two wrong guesses in a row to flip; wrong only at the loop's end. |
| Branch target buffer | 49 | H&H §7.8 | Table of recent branches and their targets; good predictors exceed 90%. |
| RET hazard | 50-52 | slides only | The return address comes from the stack after M: 3 bubbles into F, no guessing. |
| **Hazard summary** | 53 | slides only | Load/use 1, misprediction 2, RET 3 bubbles. |
| IPC and CPI | 55, 58-61 | [5.9](https://diveintosystems.org/singlepage/#_looking_ahead_cpus_today) | IPC = instructions / cycles = 1/CPI; a simple pipeline reaches at most 1. |
| Superscalar | 57-59 | [5.9.1](https://diveintosystems.org/singlepage/#_instruction_level_parallelism), H&H §7.8 | Several datapaths issue several instructions per cycle; hazards lower the gain (2 versus 1.2 IPC in the examples). |
| VLIW | not on slides | [5.9.1](https://diveintosystems.org/singlepage/#_instruction_level_parallelism) | Like superscalar, but the compiler finds the independent instructions. |
| Out-of-order execution, scoreboard | 60 | [5.9.1](https://diveintosystems.org/singlepage/#_instruction_level_parallelism), H&H §7.8 | Reorder independent instructions; the result must look unchanged to that thread. |
| RAW, WAR, WAW | 16, 60-61 | H&H §7.8 | RAW is a real dependency; WAR and WAW only come from reusing a register name. |
| Register renaming | 61 | H&H §7.8 | Gives writes a fresh register, removing WAR and WAW. |
| Memory consistency model, barriers | 62 | slides only | Says which reorderings are allowed; a barrier forces order. x86 is fairly strong. |
| Diminishing returns of ILP | 63, 107 | [5.9.1](https://diveintosystems.org/singlepage/#_instruction_level_parallelism) | Real code gives about 2-3 parallel instructions even with 6-way datapaths. |
| Micro-operations, microcode | 65 | slides only | Instructions are translated to typically 1-3 simpler steps during F and D. |
| CPU within the CPU | 67 | slides only | Intel ME / AMD PSP: a separate protected processor running its own OS. |
| SIMD, vector registers | 69-70, 73-74 | [5.9.1](https://diveintosystems.org/singlepage/#_instruction_level_parallelism) (vector processors), H&H §7.8 | One instruction, many elements. XMM 128, YMM 256, ZMM 512 bits; YMM holds 8 ints or 4 doubles. |
| AVX instruction names | 71-72 | slides only | `v` = 3-operand AVX form; then `p`/`s` = packed/scalar; last letter `s`/`d` = single/double. |
| Compiler intrinsics | 75, 78 | slides only | C functions that map to vector instructions, e.g. `_mm256_add_pd`; step the loop by the lane count. |
| Moore's law, Dennard scaling | 80-82 | [5.9](https://diveintosystems.org/singlepage/#_looking_ahead_cpus_today), [14 opening](https://diveintosystems.org/singlepage/#_leveraging_shared_memory_in_the_multicore_era) (Moore, power wall) | Transistors double about every 2 years; since ~2005 power no longer scales down, so we get more cores instead of more GHz. |
| Implicit versus explicit parallelism | 83-85 | [5.9.2](https://diveintosystems.org/singlepage/#_multicore_and_hardware_multithreading) | ILP is invisible to the programmer; multicore needs a multithreaded program to speed up one program. |
| How the OS uses the cores | 86 | [14.1.1](https://diveintosystems.org/singlepage/#_the_impact_of_multicore_systems_on_process_execution) | One core boots and wakes the others; each core runs the same kernel and picks from shared tasks. |
| Multicore layout | 87-88 | [5.9.2](https://diveintosystems.org/singlepage/#_multicore_and_hardware_multithreading), [11.6](https://diveintosystems.org/singlepage/#_looking_ahead_caching_on_multicore_processors) | Own registers, ALU and cache per core; a shared cache and RAM. |
| Atomicity, `LOCK` prefix | 90-91 | slides only; mutexes in [14.3.1](https://diveintosystems.org/singlepage/#_mutual_exclusion) (extra) | A single read or write is atomic (per the slide); read-modify-write needs `lock`, also for `cmpxchg`. |
| Cache coherence problem | 92-97 | [11.6.1](https://diveintosystems.org/singlepage/#_cache_coherency) | A write in one core's cache leaves stale copies in others. |
| Invalidation protocol | 98-101 | [11.6.2](https://diveintosystems.org/singlepage/#_the_msi_protocol), [11.6.3](https://diveintosystems.org/singlepage/#_implementing_cache_coherency_protocols) | The writer invalidates other copies; their next read misses and gets the new value. |
| Minimal two-state protocol, MSI, MESI | 102 | [11.6.2](https://diveintosystems.org/singlepage/#_the_msi_protocol) | The slide has only M and I (one owner at a time); MSI adds S so several cores can read. |
| Snooping versus directory | not on slides | [11.6.3](https://diveintosystems.org/singlepage/#_implementing_cache_coherency_protocols) | Snooping watches a shared bus; a directory scales better but is slower. |
| False sharing | not on slides | [11.6.4](https://diveintosystems.org/singlepage/#_more_about_multicore_caching); details in [14.5.2](https://diveintosystems.org/singlepage/#_false_sharing), [14.5.3](https://diveintosystems.org/singlepage/#_fixing_false_sharing) (extra) | Threads write different variables in the same block, which keeps bouncing between caches. Fix: local variables or padding. |
| Hyperthreading / SMT | 103-105 | [5.9.2](https://diveintosystems.org/singlepage/#_multicore_and_hardware_multithreading), [14 opening](https://diveintosystems.org/singlepage/#_leveraging_shared_memory_in_the_multicore_era) | Two threads share one core's units; gains up to ~30%, not a second core. |
| Heterogeneous computing, dark silicon | 110-111 | [15.1](https://diveintosystems.org/singlepage/#_GPUs), [15.1.1](https://diveintosystems.org/singlepage/#_hardware_accelerators) | More cores fit than can be powered, so combine latency cores (CPU) with throughput units (GPU). |
| GPU structure, SIMT | 112-113 | [15.1.2](https://diveintosystems.org/singlepage/#_gpu_architecture_overview) | GPU > SMs > SP cores. A warp of threads runs the same instruction in lockstep on different data. |
| CUDA host and device memory | 114-115, 118 | [15.1.3](https://diveintosystems.org/singlepage/#_gpgpu_computing), [15.1.4](https://diveintosystems.org/singlepage/#_cuda) | `cudaMalloc`, copy in, launch kernel, copy out, `cudaFree`. Copy time counts. |
| CUDA grid, blocks, threads | 116-117 | [15.1.4](https://diveintosystems.org/singlepage/#_cuda) | `kernel<<<blocks, threadsPerBlock>>>`; index = `blockIdx.x * blockDim.x + threadIdx.x`. |
| CUDA scheduling | 119 | [CUDA Thread Scheduling and Synchronization](https://diveintosystems.org/singlepage/#_cuda_thread_scheduling_and_synchronization) | One block runs on one SM; make block size a multiple of the warp size; no order between blocks. |
| Amdahl's law | 110, 121 | [Amdahl's Law](https://diveintosystems.org/singlepage/#_amdahls_law) (extra) | The part you cannot speed up limits the total gain. |
| Embarrassingly parallel | 119, 121 | [15.1.3](https://diveintosystems.org/singlepage/#_gpgpu_computing) | Independent pieces without communication: the ideal case for GPUs and threads. |

## Formulas and procedures

**Throughput of a pipeline**

    clock period = longest stage + register delay
    throughput   = 1 / clock period
    latency      = number of stages * clock period

Slide 8: 100 + 20 = 120 ps, 8.33 GIPS, latency 360 ps. Slide 10: 150 + 20 = 170 ps, 5.88 GIPS, latency 510 ps.

**Pipeline diagram and hazard counting** (5 stages, forwarding, slide 53)

| Situation | Bubbles | Where they appear |
|---|---|---|
| ALU result used by the next instruction | 0 | none (forwarded) |
| Load, and the *next* instruction uses the loaded register | 1 | in E, in the cycle when the load is in M; F and D stay as they were |
| Load, first used two or more instructions later | 0 | none |
| Correctly predicted branch, unconditional `jmp` | 0 | none |
| Mispredicted branch | 2 | in D and E, in the cycle when the branch is in M; the right instruction is in F in that same cycle |
| `ret` | 3 | into F, in the three cycles after `ret` leaves F |

Method:

1. Write the instructions in the order they are fetched, following the predictor's guess (read which predictor the question gives).
2. One row per cycle. Move everything one stage to the right and fetch the next instruction.
3. Before each new row, check the current one. Load in E and its user in D? Then F and D stay and E gets a bubble. Branch in E and wrongly guessed? Then D and E get bubbles and the right instruction enters F. `ret` in F, D or E? Then a bubble enters F; the return address is known only after M.
4. Shortcut: without earlier stalls, the n-th instruction is fetched in cycle n. If a load or a mispredicted branch leaves F after cycle c and is not itself delayed later, its bubbles show up in cycle c + 3.
5. Total cycles = N + 4 + bubbles (N = number of instructions that complete).

Worked: exam 2025 Q20-21 (`%esi` = 3, predictor always says not taken). Order: 1 `mov`, 2 `xor`, 3 `cmp`, 4 `je`, 5 `mov` (load into `%edx`), 6 `cmp %edx,%eax`, 7 `jle`.

    cycle  F  D  E  M  W
      5    5  4  3  2  1
      6    6  5  4  3  2
      7    7  6  5  4  3
      8    7  6  -  5  4    load/use: 6 needs %edx from 5

- `je` (4) needs the flags from 3: forwarded, no bubble. It is not taken, as predicted: no bubble.
- First bubble in **cycle 8**, caused by a **load/use hazard** (option A). Both match the official answers. With the shortcut: the load is fetched in cycle 5, and 5 + 3 = 8.

The course page's own exercise fits the total formula: 6 completed instructions + 4 + 1 (load/use) + 2 (misprediction) = 13 cycles (D in hex).

**Amdahl's law** (P or F = parallel fraction, S = 1 - P, c = cores)

    T(c)       = S * T(1) + P * T(1) / c
    speedup(c) = T(1) / T(c) = 1 / (S + P/c)
    limit for many cores = 1 / S

Exam 2025 Q31, T(1) = 10 minutes, F = 0.4, 2 cores:

- A: serial 6, parallel 4. 6 + 4/2 = **8 minutes**.
- B: serial part reduced to 2, parallel part still 4 minutes of work. 2 + 4/2 = **4 minutes**.

Both match the official answers. Do not reuse F = 0.4 in B: the fractions change when the serial part shrinks.

**IPC** = instructions / cycles in which they retire. Slides 58-61: 6/3 = 2, 6/5 = 1.2, 6/4 = 1.5, 6/3 = 2.

**SIMD lanes** = register bits / element bits: 256/32 = 8 ints, 256/64 = 4 doubles. The speedup from vectorising is a constant factor, roughly bounded by the number of lanes.

**CUDA**: threads = blocks * threads per block, which must cover the array if each thread handles one element. Total GPU time = copy in + kernel + copy out. With the 2024 mock's figures: 640 ints = 2560 bytes at 1 GB/s is about 2.56 microseconds each way, over 5 for the round trip, already more than the CPU's 4.5.

## Exam questions on this

| Exam | Question | Asks | Concept | Official answer |
|---|---|---|---|---|
| 2025 | Q7 | How atomic read-modify-write removes races | atomicity, p90-91 | D (prevents or detects a concurrent update) |
| 2025 | Q9 | How a system uses multiple cores | p86 | C (each core runs the kernel and picks from a shared pool) |
| 2025 | Q20 | Cycle of the first bubble | pipeline diagram, p22, p37 | 8 |
| 2025 | Q21 | Kind of that hazard | load/use, p17, p53 | A |
| 2025 | Q31 | Run time on 2 cores, two variants | Amdahl, p121 | A: 8, B: 4 |
| 2025 re-exam (oral) | Topic 5, Parallelism | Pipelining (hazards, branch prediction), multicore (same kernel, cache coherence, false sharing), other forms | whole lecture; false sharing only in the book | none given |
| 2025 re-exam (oral) | Topic 3, Concurrency | Includes `LOCK` prefix and read-modify-write instructions | p90-91 | none given |
| 2024 mock | assembly semantics (b) | Last two bytes after `VPUNPCKLBW` | SIMD, p69-74. Older format: refers to prflab, and unpack is not explained on the slides | BBAA |
| 2024 mock | assembly program execution (b) | Fill in a pipeline diagram for a Y86-64 program | p18-45. **Older format** (Y86, PIPE; its predictor guesses "taken") | full table in the solution, but see the warning below |
| 2024 mock | caching (b) | What a coherence protocol ensures | p92-102 | ticked: a read gives the most up-to-date value |
| 2024 mock | cuda | Which of four statements about a kernel hold | p112-119 | ticked: only the one saying it minimises the SMs' cache miss rate |
| 2024 mock | miscellaneous (d) | How to make an instruction atomic | `lock`, p90-91 | ticked: an instruction modifier that locks the memory bus |

**Warning, mock pipeline table:** in cycle 6 the solution puts the load/use bubble between instructions 2 and 3, although the load is 3 and its user is 4. By the rule on slides 17 and 53 the bubble belongs between 3 and 4, one cycle later: cycle 6 `5 4 3 2 1`, cycle 7 `5 4 - 3 2`, cycle 8 `6 5 4 - 3`, cycle 9 `7 6 5 4 -`. From cycle A on both versions agree. This looks like an error in the solution; follow the slides.

## Easy to mix up

- **Load/use versus ordinary RAW**: with forwarding, only a load directly followed by its user stalls. Without forwarding (one course exercise assumes this) even ordinary RAW stalls 2 cycles.
- **Which predictor**: the slide example and exam 2025 guess "not taken"; the mock and the course page exercise guess "taken". The bubbles depend on it.
- **Cycle numbering**: the first instruction is in F in cycle 1, and a row shows the state at the *end* of the cycle. Exam 2025 wants the cycle number in hexadecimal.
- **SIMD, SMT, SIMT**: one instruction on a wide register; two threads sharing one core; many GPU threads in lockstep.
- **Coherence versus consistency**: coherence is about one address having one current value across caches; consistency is about the visible order of accesses to different addresses. Neither makes `x++` atomic.
- **Speedup versus time**: Amdahl's 1/(S + P/c) is a factor. If minutes are asked for, compute the time directly.

**Slide and page errors noticed**

- p34, 44, 45: the cycle 2 row prints `[1] [2]`; it should be `[1] [0]`, as the pipe drawing on p34 shows.
- Course page, `simd_add_constant` solution: it loads and stores at `arr` in every iteration instead of `arr + i`, so only the first 8 elements change, and they get `k` added n/8 times. The aligned load also requires a 32-byte aligned array.
- p76-77 are screenshots of a web table, too small to read on the contact sheets used here.
