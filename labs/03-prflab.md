# prflab - making image code fast

Worth up to **7.5** theory points at the exam. Lab pages: [Performance lab](https://github.itu.dk/pages/elpo/Pintos_OS/book/lab3/perflab/) (ITU login). All labs: [overview](README.md).

**Full explanation from scratch:** [Making image code fast](../explanations/lab-3-prflab.md). This page is the short version.

**Contents:** [What the lab is about](#what-the-lab-is-about) | [The theory in simple words](#the-theory-in-simple-words) | [Where to find it](#where-to-find-it) | [Likely theory questions (guesses)](#likely-theory-questions-guesses) | [Easy to mix up](#easy-to-mix-up)

## What the lab is about

You get slow, correct C functions that work on square images of N × N pixels. You make them faster, without changing the result.

| Function | What it does | What you may use | Speedup to pass, bachelor / master |
|---|---|---|---|
| `rotate` | turns the image by 90 degrees | better C code | 4.0 / 4.5 |
| `rotate_t` | the same | threads | 10 / 12 |
| `smooth` | each pixel becomes the average of itself and its neighbours | better C code | 3.0 / 3.2 |
| `smooth_n` | the same | anything | 6 / 7 |
| `blend`, `blend_v` | mixes an image with a background | C code; SIMD for `blend_v` | optional, can cover small gaps |

*What it teaches:* caches, what compilers can and cannot do, instruction-level parallelism, threads and SIMD.

The course says that you must find the solutions yourself. This page explains the ideas, not what to write.

## The theory in simple words

### How speed is measured

- **CPE** (cycles per element) = clock cycles / number of pixels = cycles / N². Lower is better.
- **Speedup** = CPE of the slow version / CPE of your version. Higher is better.
- The score is the **geometric mean** over several image sizes: multiply the n speedups and take the n-th root. For 2, 4 and 8: (2 × 4 × 8)^(1/3) = 64^(1/3) = **4**. One very good size cannot hide a bad one as easily as with the ordinary average.

The result depends on the computer: its caches, cores and instructions. Always measure on the machine that counts.

### Why the simple rotate is slow

```c
for (i = 0; i < dim; i++)
    for (j = 0; j < dim; j++)
        dst[RIDX(dim-1-j, i, dim)] = src[RIDX(i, j, dim)];
```

`RIDX(i,j,n)` is `i*n + j`: row i, column j, stored row by row. A pixel is four `unsigned short`, so **8 bytes**. A cache line of 64 bytes holds **8 pixels**.

- **Reading src:** j goes along a row. Stride 1. One miss, then 7 hits: miss rate **1/8**.
- **Writing dst:** j goes along a *column*. Each write is N pixels away from the last. If the image is large, each write goes to a line that is not in the cache: miss rate **1**.

Together: (1/8 + 1) / 2 = 9/16 = **56.25 %** misses, for a large image and without prefetching. Swapping the two loops only moves the problem from dst to src.

### Blocking (also called tiling)

You cannot make both images stride 1. But you can work on small squares. Finish one square before you go to the next.

For a square of 8 × 8 pixels that is aligned with the cache lines, you need 8 lines of src and 8 lines of dst. That is little enough to stay in the cache. Every line is used completely before it is thrown out. So both images get close to 1 miss for each 8 pixels.

**Rule.** The square must be small enough for its lines from *both* images to stay in the cache. If it is too small, there is more loop work.

### Why powers of two can be bad

Take N = 1024. One row is 1024 × 8 = 8192 bytes. A typical L1 cache has 32 kB, 8 lines for each set, and lines of 64 bytes. That is 32768 / (8 × 64) = 64 sets.

Going down one row moves 8192 / 64 = 128 lines. 128 is a multiple of 64, so you land in the **same set** every time. A whole column shares one set, and only 8 lines fit. The rest of the cache is empty, but it does not help. These are **conflict misses**.

### What the compiler does, and what stops it

At `-O0` the compiler does almost nothing. Local variables live on the stack, and each use reads memory. So tidying the code by hand helps a lot. At `-O2` it does much by itself. But it must keep the result the same in **every** possible case. Two things stop it:

- **Aliasing.** If `src` and `dst` might point to the same memory, each write to dst could change src. So values must be read again. *You* know that they are separate. The compiler does not.
- **Function calls.** The called function may change something that the compiler cannot see. So it may not remove or move the call.

What you can do by hand:

| Name | Idea |
|---|---|
| Code motion | compute a value that never changes *before* the loop |
| Strength reduction | replace an expensive operation by a cheap one: `i*n` in a loop becomes "add n each time" |
| Common subexpressions | compute something once and use it several times |
| Inlining | put the function's body in the place of the call |
| Unrolling | do several elements in each round, so there are fewer tests and jumps |
| Accumulator | add up in a local variable, and write to memory once at the end |

### Reusing work in smooth

The new pixel is the average of a 3 × 3 square. Pixels at the edge have fewer neighbours: 9 in the middle, 6 at an edge, 4 in a corner. Two ideas from theory:

- **Neighbouring squares overlap.** Two squares next to each other share 6 of their 9 pixels. The simple version adds them up again each time.
- **Special cases cost everywhere.** If each pixel first asks "am I at the edge?", the many middle pixels pay for the few edge pixels.

**Watch out for the type.** The sum of nine 16-bit values can be 9 × 65535 = 589 815. That does not fit in 16 bits, so the sum needs a wider type.

### Instruction-level parallelism

A modern CPU core works on several instructions at the same time, if they do not need each other's results. In `x = x * d[i]`, each round needs the x from the round before. So one round cannot start before the last one is finished. The speed is limited by the **latency** of one multiplication.

With two accumulators, `x0 = x0 * d[i]; x1 = x1 * d[i+1];`, there are two independent chains, and it runs almost twice as fast. In the end you combine x0 and x1. When all units are busy, more does not help: this is the **throughput** limit. If you use too many variables, they no longer fit in the 16 registers. Then some go to the stack, which is called **register spilling**.

A wrongly guessed branch also costs time, because the work that was started must be thrown away.

### Threads

Split the image in parts, and give each thread a part. No thread needs another one's result, so this is **embarrassingly parallel**, and no lock is needed. But the speedup is not equal to the number of threads:

- **Amdahl's law.** With a part P that can be parallel, on N cores: speedup = 1 / ((1 - P) + P/N). With P = 0.9 and N = 8: 1 / (0.1 + 0.1125) = **4.7**, not 8.
- **Creating and joining threads costs time.** For a small image, that is more than you save.
- **More threads than cores** only take turns.
- **All cores share the memory.** If memory is the slowest part, more cores do not help.
- **False sharing.** Two threads write to *different* pixels in the *same* cache line. The line moves back and forth between the cores. So let each thread write to lines of its own.

Wait for all threads with `pthread_join` before you use the result.

### SIMD

**SIMD** = single instruction, multiple data. One instruction does the same thing to several values. AVX2 registers (`ymm`) have 256 bits:

| Type | Bits | Values in one register |
|---|---|---|
| `short` | 16 | 16, that is 4 pixels |
| `int`, `float` | 32 | 8 |
| `double` | 64 | 4 |

Blending is D = α × S + (1 - α) × B for each colour, where α goes from 0 to 1. The colours are 16-bit integers. For arithmetic with `float` they must be made wider first, so only 8 fit instead of 16. Afterwards they are packed again.

In C you use **intrinsics**: functions that each become about one instruction. `_mm256_add_ps` = 256 bits, add, *packed single* (floats). `epi16` and `epi32` in a name mean packed integers of 16 and 32 bits.

## Where to find it

Slide numbers are PDF page numbers. "None yet" links to the lecture page instead.

| Topic | Our explanation | Slides | Book section |
|---|---|---|---|
| Locality | [5 Locality: Locality](../explanations/05-locality.md#2-locality) | [05](../slides/05-locality.pdf) p19-21 | [11.3. Locality](https://diveintosystems.org/singlepage/#_locality), [11.3.1. Locality Examples in Code](https://diveintosystems.org/singlepage/#_locality_examples_in_code) |
| Row or column order, stride | [5 Locality: Row by row or column by column](../explanations/05-locality.md#4-row-by-row-or-column-by-column) | [05](../slides/05-locality.pdf) p22-23 | [11.3.4. Spatial Locality](https://diveintosystems.org/singlepage/#_spatial_locality), [12.3.1. Loop Interchange](https://diveintosystems.org/singlepage/#_loop_interchange) |
| 2D arrays in one block (`RIDX`) | [2 C: Two dimensions](../explanations/02-c.md#two-dimensions) | [05](../slides/05-locality.pdf) p22-23 (as `a[i][j]`) | [7.8.1. Contiguous Two-Dimensional Arrays](https://diveintosystems.org/singlepage/#_contiguous_two_dimensional_arrays) |
| Cache lines | [5 Locality: Blocks, hits and misses](../explanations/05-locality.md#3-blocks-hits-and-misses) | [05](../slides/05-locality.pdf) p29, 35 | [11.4.1. Direct-Mapped Caches](https://diveintosystems.org/singlepage/#_direct_mapped_caches) |
| Conflict misses, thrashing | [5 Locality: Why did it miss?](../explanations/05-locality.md#8-why-did-it-miss) | [05](../slides/05-locality.pdf) p44 | [11.4.2. Cache Misses and Associative Designs](https://diveintosystems.org/singlepage/#_cache_misses_and_associative_designs) |
| Sets and ways, a real L1 cache | [5 Locality: Set-associative caches](../explanations/05-locality.md#9-set-associative-caches), [5 Locality: Several caches](../explanations/05-locality.md#several-caches) | [05](../slides/05-locality.pdf) p44, 55 | [11.4.3. Set Associative Caches](https://diveintosystems.org/singlepage/#_set_associative_caches) |
| Counting misses, access time | [5 Locality: Counting misses and time](../explanations/05-locality.md#10-counting-misses-and-time) | [05](../slides/05-locality.pdf) p56-57 | [11.4.2. Cache Misses and Associative Designs](https://diveintosystems.org/singlepage/#_cache_misses_and_associative_designs) |
| Cache-friendly code | [5 Locality: Cache-friendly code, and measuring it](../explanations/05-locality.md#cache-friendly-code-and-measuring-it) | [05](../slides/05-locality.pdf) p58 | [11.5.2. Cache Analysis in the Real World: Cachegrind](https://diveintosystems.org/singlepage/#_cache_analysis_in_the_real_world_cachegrind) |
| Blocking / tiling | [Lab 3](../explanations/lab-3-prflab.md#3-blocking-work-in-small-squares) | not on the slides | not in the book; see the lab pages |
| Prefetching | [5 Locality: Prefetching](../explanations/05-locality.md#prefetching) | [05](../slides/05-locality.pdf) p85-95 | not in the book |
| What a compiler does | [Lab 3](../explanations/lab-3-prflab.md#4-what-the-compiler-does-and-what-stops-it) | [07](../slides/07-optimization.pdf) p4 | [12. Code Optimization](https://diveintosystems.org/singlepage/#_code_optimization), [What Compilers Cannot Always Do: Benefits of Learning Code Optimization](https://diveintosystems.org/singlepage/#_what_compilers_cannot_always_do_benefits_of_learning_code_optimization) |
| Code motion | [Lab 3](../explanations/lab-3-prflab.md#code-motion) | [07](../slides/07-optimization.pdf) p20, 24-30 | [12.1.2. Loop-Invariant Code Motion](https://diveintosystems.org/singlepage/#_loop_invariant_code_motion) |
| Strength reduction, common subexpressions | [Lab 3](../explanations/lab-3-prflab.md#strength-reduction) | [07](../slides/07-optimization.pdf) p14-15, 17-19 | [What Compilers Cannot Always Do: Benefits of Learning Code Optimization](https://diveintosystems.org/singlepage/#_what_compilers_cannot_always_do_benefits_of_learning_code_optimization) (uses "strength reduction" only for choosing a better algorithm) |
| Loop interchange, fission and fusion | [7 Optimization: loop transformations](../explanations/07-optimization.md#4-loop-transformations) | [07](../slides/07-optimization.pdf) p31-32 | [12.3.1. Loop Interchange](https://diveintosystems.org/singlepage/#_loop_interchange), [12.3.2. Some Other Compiler Optimizations for Improving Locality: Fission and Fusion](https://diveintosystems.org/singlepage/#_some_other_compiler_optimizations_for_improving_locality_fission_and_fusion) |
| Loop unswitching (moving an `if` out of a loop) | [Lab 3](../explanations/lab-3-prflab.md#moving-an-if-out-of-a-loop) | [07](../slides/07-optimization.pdf) p36 | not in the book |
| Unrolling | [Lab 3](../explanations/lab-3-prflab.md#unrolling) | [07](../slides/07-optimization.pdf) p33-35, 104-105 | [12.2.2. Loop Unrolling](https://diveintosystems.org/singlepage/#_loop_unrolling) |
| Inlining, function calls as blocker | [Lab 3](../explanations/lab-3-prflab.md#blocker-2-function-calls) | [07](../slides/07-optimization.pdf) p37-41, 43-47 | [12.2.1. Function Inlining](https://diveintosystems.org/singlepage/#_function_inlining) |
| Aliasing as blocker, accumulators | [Lab 3](../explanations/lab-3-prflab.md#blocker-1-aliasing) | [07](../slides/07-optimization.pdf) p48-53, 58-61 | [What Compilers Cannot Always Do: Benefits of Learning Code Optimization](https://diveintosystems.org/singlepage/#_what_compilers_cannot_always_do_benefits_of_learning_code_optimization) (aliasing) |
| Several accumulators, reassociation | [Lab 3](../explanations/lab-3-prflab.md#several-accumulators) | [07](../slides/07-optimization.pdf) p106-112 | not in the book |
| Latency and throughput | [Lab 3](../explanations/lab-3-prflab.md#latency-and-throughput) | [07](../slides/07-optimization.pdf) p69-70, 102-103, 107, 110 | [5.9.1. Instruction-Level Parallelism](https://diveintosystems.org/singlepage/#_instruction_level_parallelism) |
| Pipeline and data hazards | [Lab 3](../explanations/lab-3-prflab.md#7-several-instructions-at-once) | [06](../slides/06-parallelism.pdf) p5-8, 15-17 | [5.7. Pipelining: Making the CPU Faster](https://diveintosystems.org/singlepage/#_pipelining_making_the_cpu_faster), [5.8.1. Pipelining Consideration: Data Hazards](https://diveintosystems.org/singlepage/#_pipelining_consideration_data_hazards) |
| Branch prediction, branchless code | [Lab 3](../explanations/lab-3-prflab.md#branches-guessing-the-way) | [06](../slides/06-parallelism.pdf) p28-31, [07](../slides/07-optimization.pdf) p64-68 | [5.8.2. Pipelining Hazards: Control Hazards](https://diveintosystems.org/singlepage/#_pipelining_hazards_control_hazards) |
| Superscalar, out of order | [Lab 3](../explanations/lab-3-prflab.md#the-laundry) | [06](../slides/06-parallelism.pdf) p55-60, [07](../slides/07-optimization.pdf) p100-101 | [5.9.1. Instruction-Level Parallelism](https://diveintosystems.org/singlepage/#_instruction_level_parallelism) |
| Threads: create and join | [4 Concurrency: Create and join](../explanations/04-concurrency.md#create-and-join) | [04](../slides/04-concurrency.pdf) p54-56 | [14.2.1. Creating and Joining Threads](https://diveintosystems.org/singlepage/#_creating_and_joining_threads) |
| Independent work | [Lab 3](../explanations/lab-3-prflab.md#bands) | [06](../slides/06-parallelism.pdf) p119, 121, [07](../slides/07-optimization.pdf) p115-116 | [15.1.3. GPGPU Computing](https://diveintosystems.org/singlepage/#_gpgpu_computing) |
| Amdahl's law, speedup | [Lab 3](../explanations/lab-3-prflab.md#amdahls-law) | [06](../slides/06-parallelism.pdf) p110, 121 | [Amdahl’s Law](https://diveintosystems.org/singlepage/#_amdahls_law), [Speedup](https://diveintosystems.org/singlepage/#_speedup) |
| Cache coherence | [6 Parallelism: several caches](../explanations/06-parallelism.md#11-several-caches-one-memory) | [06](../slides/06-parallelism.pdf) p92-102 | [11.6.1. Cache Coherency](https://diveintosystems.org/singlepage/#_cache_coherency), [14.5.1. Caches on Multicore Systems](https://diveintosystems.org/singlepage/#_caches_on_multicore_systems) |
| False sharing | [Lab 3](../explanations/lab-3-prflab.md#false-sharing) | not on the slides (coherence: [06](../slides/06-parallelism.pdf) p98-102) | [14.5.2. False Sharing](https://diveintosystems.org/singlepage/#_false_sharing), [14.5.3. Fixing False Sharing](https://diveintosystems.org/singlepage/#_fixing_false_sharing) |
| SIMD, AVX, intrinsics | [Lab 3](../explanations/lab-3-prflab.md#9-simd-several-values-at-once) | [06](../slides/06-parallelism.pdf) p69-78, [07](../slides/07-optimization.pdf) p114 | [5.9.1. Instruction-Level Parallelism](https://diveintosystems.org/singlepage/#_instruction_level_parallelism) (vector processors), [A Whole New World: Flynn’s Taxonomy of Architecture](https://diveintosystems.org/singlepage/#_a_whole_new_world_flynns_taxonomy_of_architecture) (SIMD); no AVX |
| Measuring, finding the hot code | [Lab 3](../explanations/lab-3-prflab.md#measure-first) | [07](../slides/07-optimization.pdf) p74-77, 82-86 | [12.1. Code Optimization First Steps: Code Profiling](https://diveintosystems.org/singlepage/#_code_optimization_first_steps_code_profiling) |

## Likely theory questions (guesses)

> **These are guesses.** The course has not published questions about the labs. One hint exists: the [2024 mock exam](../exams/osc24-mock.pdf) asked about `naive_rotate` (p3) and about an AVX "unpack" instruction like the one used in prflab (p2). The answers are ours, except where we name the [official solution](../exams/osc24-mock-solution.pdf).

**1. What kind of data locality does `naive_rotate` have for `src`, `dst` and `i`?** *(asked in the 2024 mock)*
Official solution (p3): src **spatial**, dst **neither**, i **temporal**. src is read along a row. dst is written down a column. i is used again and again.

**2. What are the miss rates of `naive_rotate` for a large image? A pixel is 8 bytes and a line is 64 bytes.**
src: 1/8 = 12.5 %. dst: 100 %. Together 56.25 %.

**3. Does it help to swap the two loops?**
It does not remove the problem. Then dst is written with stride 1, and src is read with stride N. (The two can still differ somewhat in time, because reads and writes are handled differently.)

**4. Why does blocking make rotate faster, although it does not copy fewer pixels?**
The same pixels are copied, but in a better order. Each cache line is used completely while it is in the cache, so there are fewer misses.

**5. How do you choose the block size?**
The lines of one block, from both images, must stay in the cache together. Larger than that brings the misses back. Very small blocks give more loop overhead. The best value depends on the machine, so measure.

**6. An image with N = 1024 runs worse per pixel than one with N = 1000. How is that possible?**
With 1024, the pixels of one column can fall in the same cache set, and push each other out: conflict misses. With 1000, a row is 8000 bytes, so the columns are spread over more sets.

**7. Why does the compiler not move `f(n)` out of `for (i = 0; i < f(n); i++)`?**
`f` might have side effects, or give another result next time. The compiler must be sure. If you know that it is safe, you can move it yourself.

**8. Why does `b[i] += a[j]` in an inner loop write to memory each time?**
`a` and `b` might overlap, so the write could change the next a[j]. With a local accumulator there is no such doubt. The sum can stay in a register.

**9. You unroll a sum by 2 as `x = (x * d[i]) * d[i+1]`. Why is it hardly faster?**
Each multiplication still waits for the one before. There is one chain, so the latency is the limit. `x * (d[i] * d[i+1])`, or two accumulators, breaks the chain.

**10. Why does the compiler not do that change itself for `double`?**
Rounding makes (a × b) × c slightly different from a × (b × c). The compiler may not change the result. For integers it gives the same result.

**11. What happens if you unroll too much?**
You run out of registers (spilling), the code needs more room in the instruction cache, and you cannot go below the throughput limit.

**12. 90 % of a program can run in parallel. What is the speedup with 8 cores, and what is the largest possible?**
1 / (0.1 + 0.9/8) = 4.7. With infinitely many cores: 1 / 0.1 = 10.

**13. Why can the version with threads be slower for a small image?**
Creating, starting and joining the threads costs a fixed time. For little work, it is more than the time you save.

**14. Does `rotate` with threads need a mutex?**
No. The threads only read src, and each writes its own pixels in dst. There is no race.

**15. Two threads never write to the same pixel, but the program is slow. Name a possible reason.**
False sharing: the pixels lie in the same cache line. The result is still correct. It is only slow.

**16. How many pixels fit in a 256-bit register? How many colours, if you compute with `float`?**
A pixel has 64 bits: 4 pixels, or 16 colours of 16 bits. As `float` with 32 bits: 8 colours, or 2 pixels.

**17. VPUNPCKLBW takes bytes from two registers in turn. One is all AA, the other all BB. What are the last two bytes of the result?** *(asked in the 2024 mock)*
Official solution (p2): **BBAA**. The lowest byte comes from the first source, the next one from the second. Unpacking against zeros is a usual way to make values wider.

**18. Speedups of 2, 4 and 8. What is the geometric mean?**
(2 × 4 × 8)^(1/3) = 4. (The ordinary average would be 4.67.)

**19. Why must the 3 × 3 sum not be kept in an `unsigned short`?**
Nine values of up to 65535 give up to 589 815. That is more than 65535, so the sum would wrap around.

## Easy to mix up

- **Latency and throughput.** Latency: how long one operation takes. Throughput: how often a new one can start. The table on slide 69-70 of lecture 7 lists *cycles per instruction*: 1/3 for `add` means three adds per cycle.
- **Threads and SIMD.** Threads use several cores. SIMD does more in one instruction, on one core. You can use both.
- **False sharing and a race.** A race gives wrong results. False sharing gives right results, slowly.
- **Conflict and capacity misses.** Conflict: the *set* is full. Capacity: the whole *cache* is too small.
- **CPE and speedup.** CPE should go down. Speedup should go up.
- **Unrolling and more accumulators.** Unrolling removes tests and jumps. Several accumulators break the chain. You often need both.
