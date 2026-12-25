# 07 - Optimization

9 October 2026 | Slides: [07-optimization.pdf](../slides/07-optimization.pdf) (116 pages; the title slide itself says "Lecture 8") | [Course page](https://github.itu.dk/pages/OSC/web26/optimization.html)

Page numbers are PDF page numbers. "(extra)" marks a useful book section that is not assigned for this lecture.

## Assigned reading

| Reading | Sections | Required or background |
|---|---|---|
| [Dive into Systems](https://diveintosystems.org/singlepage/), source-level redundancies | [12 Code Optimization](https://diveintosystems.org/singlepage/#_code_optimization) (the chapter opening covers constant folding/propagation, dead code, simplifying expressions, undefined behavior and aliasing) | Required |
| | [12.1 Code Optimization First Steps: Code Profiling](https://diveintosystems.org/singlepage/#_code_optimization_first_steps_code_profiling) | Required |
| | [12.1.1 Using Callgrind to Profile](https://diveintosystems.org/singlepage/#_using_callgrind_to_profile) | Required |
| | [12.1.2 Loop-Invariant Code Motion](https://diveintosystems.org/singlepage/#_loop_invariant_code_motion) | Required |
| | [12.2 Other Compiler Optimizations: Loop Unrolling and Function Inlining](https://diveintosystems.org/singlepage/#_other_compiler_optimizations_loop_unrolling_and_function_inlining) | Required |
| | [12.2.1 Function Inlining](https://diveintosystems.org/singlepage/#_function_inlining) | Required |
| | [12.2.2 Loop Unrolling](https://diveintosystems.org/singlepage/#_loop_unrolling) | Required |
| | [12.3 Memory Considerations](https://diveintosystems.org/singlepage/#_memory_considerations) | Required |
| | [12.3.1 Loop Interchange](https://diveintosystems.org/singlepage/#_loop_interchange) | Required |
| | [12.3.2 Some Other Compiler Optimizations for Improving Locality: Fission and Fusion](https://diveintosystems.org/singlepage/#_some_other_compiler_optimizations_for_improving_locality_fission_and_fusion) | Required |
| | [12.3.3 Memory Profiling with Massif](https://diveintosystems.org/singlepage/#_memory_profiling_with_massif) | Required |
| | [12.4 Key Takeaways and Summary](https://diveintosystems.org/singlepage/#_key_takeaways_and_summary) | Required |
| Dive into Systems, hardware features | [14.5 Cache Coherence and False Sharing](https://diveintosystems.org/singlepage/#_cache_coherence_and_false_sharing) | Required |
| | [14.5.1 Caches on Multicore Systems](https://diveintosystems.org/singlepage/#_caches_on_multicore_systems) | Required |
| | [14.5.2 False Sharing](https://diveintosystems.org/singlepage/#_false_sharing) | Required |
| | [14.5.3 Fixing False Sharing](https://diveintosystems.org/singlepage/#_fixing_false_sharing) | Required |
| [Algorithms for Modern Hardware](https://en.algorithmica.org/hpc/) (AMH), Slotin | [§3.2-3.5](https://en.algorithmica.org/hpc/pipelining/branching/): cost of branching, branchless programming, instruction tables, throughput | Required |
| | [§9.6-9.7](https://en.algorithmica.org/hpc/cpu-cache/prefetching/): prefetching, alignment and packing | Required |
| | [§10.3-10.6](https://en.algorithmica.org/hpc/simd/reduction/): SIMD reductions up to auto-vectorization | Required |

The AMH links are the ones on the course page. The topic names after them were not checked against the AMH site. **Print AMH §9.6-9.7 and §10.3-10.6**: the slides have only bare title pages for prefetching (p. 71) and alignment/packing (p. 72), and nothing on false sharing or how auto-vectorization works.

## Where to find it

| Concept | Slides | Book section(s) | In short |
|---|---|---|---|
| Why constant factors matter | 2 | [12](https://diveintosystems.org/singlepage/#_code_optimization) | Algorithms and data structures matter most, but source-level and hardware-aware changes can still give 10-100x. |
| What an optimizing compiler may do | 4 | [12](https://diveintosystems.org/singlepage/#_code_optimization) | Any transformation that keeps program behavior; applied repeatedly until nothing changes. `gcc -O1/-O2/-O3`. |
| Macro expansion | 5-6 | [12](https://diveintosystems.org/singlepage/#_code_optimization) | Preprocessor text substitution. *Not* an optimization. |
| Constant folding | 7-8 | [12](https://diveintosystems.org/singlepage/#_code_optimization) | An expression of constants is computed at compile time: `5 - 5` becomes `0`. |
| Constant propagation | 9-10 | [12](https://diveintosystems.org/singlepage/#_code_optimization) | A *variable* whose value is known at that point is replaced by the value: `if (debug)` becomes `if (0)`. |
| Dead-code elimination | 11-13 | [12](https://diveintosystems.org/singlepage/#_code_optimization) | Removes code that never runs and variables that are never used, found by data-flow analysis. |
| Strength reduction / simplifying expressions | 14-15, 29-30 | [12](https://diveintosystems.org/singlepage/#_code_optimization); [7.3.1](https://diveintosystems.org/singlepage/#_bit_shifting_instructions) (extra) | Swap a costly operation for a cheap equal one: `2*x` to `x+x` or `x<<1`; `x*8` to `x<<3`; unsigned `x%8` to `x&7`. |
| All basic steps combined | 16 | [12](https://diveintosystems.org/singlepage/#_code_optimization) | Before/after of `doubleSum`. |
| Common subexpression elimination | 17-19 | slides only | Compute a shared part once and reuse it; the neighbour-sum example goes from 3 multiplications to 1. |
| Code motion (category) | 20 | [12.1.2](https://diveintosystems.org/singlepage/#_loop_invariant_code_motion) | Moving code for speed or for size. |
| Code sinking / hoisting | 21 | slides only | Sink: move into the only branch that needs it. Hoist: move out and up, e.g. out of a loop. |
| Code factoring | 22 | slides only | Merge identical code from several branches into one place; gains *size*. |
| Instruction scheduling | 23 | [5.8.1](https://diveintosystems.org/singlepage/#_pipelining_consideration_data_hazards) (extra) | Put distance between dependent instructions to avoid stalls; mostly done by out-of-order CPUs now. |
| Loop-invariant code motion | 24-30 | [12.1.2](https://diveintosystems.org/singlepage/#_loop_invariant_code_motion) | A value that does not depend on the loop variable is computed once before the loop: saves n-1 evaluations. |
| Loop interchange | 31 | [12.3.1](https://diveintosystems.org/singlepage/#_loop_interchange); [11.3.4](https://diveintosystems.org/singlepage/#_spatial_locality) (extra) | Swap inner and outer loop so the inner one walks along a row (stride 1). |
| Loop fission / fusion | 32 | [12.3.2](https://diveintosystems.org/singlepage/#_some_other_compiler_optimizations_for_improving_locality_fission_and_fusion) | Fission splits a loop, fusion merges two. Fusion saves condition checks but can cause cache contention. (Slide says "not in book"; it is.) |
| Loop unrolling | 33-35 | [12.2.2](https://diveintosystems.org/singlepage/#_loop_unrolling) | Do k old iterations per new one: fewer checks and branches, larger binary, more instruction-level parallelism. |
| Loop unswitching | 36 | slides only | Move an invariant `if` out of the loop and make one loop per branch. |
| Function inlining | 37-41 | [12.2.1](https://diveintosystems.org/singlepage/#_function_inlining) | Body replaces the call: removes call overhead and enables further optimization, e.g. `square(4)` becomes `16`. |
| Blocker: function calls | 43-47 | [12.1.2](https://diveintosystems.org/singlepage/#_loop_invariant_code_motion) | A call may have side effects, so it is not moved unless proven pure. Remedy: move it by hand. |
| `strlen` in a loop condition | 43-46 | [12.1.2](https://diveintosystems.org/singlepage/#_loop_invariant_code_motion) (same issue with `sqrt`) | Re-evaluated every iteration, so `lower` is O(n²); hoisting gives O(n). |
| Pure = referentially transparent = reentrant (slide wording) | 47 | [12.1.2](https://diveintosystems.org/singlepage/#_loop_invariant_code_motion) | Does not depend on or change global state. The slide also wants small and terminating. |
| Blocker: pointers / memory aliasing | 48-53 | [12](https://diveintosystems.org/singlepage/#_code_optimization) | Two pointers may refer to the same memory, so reads and writes cannot be merged. |
| Remedy: pass by value | 54-57 | [12](https://diveintosystems.org/singlepage/#_code_optimization) | `int b` instead of `int *b` cannot alias `*a`, so the compiler can merge the accesses. |
| Remedy: accumulator variable | 58-61 | slides only | Sum in a local variable (register) and store once after the loop. |
| What compilers cannot do | 62 | [12](https://diveintosystems.org/singlepage/#_code_optimization), [12.4](https://diveintosystems.org/singlepage/#_key_takeaways_and_summary) | No better algorithm, no knowledge of runtime input, limited scope, stopped by blockers. |
| Undefined behavior and `-O` levels | - | [12](https://diveintosystems.org/singlepage/#_code_optimization) | Results may differ by level: `(a+1) > a` with `a = INT_MAX` gave 0 unoptimized and 1 with `-O3`. |
| Branchless programming / predication | 64-68 | AMH §3.2-3.5; [7.4.2, cmov](https://diveintosystems.org/singlepage/#_the_cmov_instructions) (extra); [5.8.2](https://diveintosystems.org/singlepage/#_pipelining_hazards_control_hazards) (extra) | Replace an unpredictable branch with arithmetic or `cmov`: `x = c*a + (1-c)*b` with c equal to 0 or 1. |
| Latency vs throughput | 69-70 | AMH §3.2-3.5 | Latency: cycles until the result is ready. Table column: average cycles per instruction (see slide errors). |
| Prefetching | 71 (title only) | AMH §9.6-9.7 | Load a cache line before it is needed; regular strides suit the hardware prefetcher. |
| Alignment and packing | 72 (title only) | AMH §9.6-9.7; [7.9.1](https://diveintosystems.org/singlepage/#_data_alignment_and_structs) (extra) | Fields sit at multiples of their size, with padding between; field order can shrink a struct. |
| Premature optimization, hot code | 74-75 | [12.1](https://diveintosystems.org/singlepage/#_code_optimization_first_steps_code_profiling), [12.4](https://diveintosystems.org/singlepage/#_key_takeaways_and_summary) | Measure first, then optimize where most instructions are executed. |
| `time` and `gettimeofday` | 76-77 | [12.1](https://diveintosystems.org/singlepage/#_code_optimization_first_steps_code_profiling); [17.10](https://diveintosystems.org/singlepage/#timecmd) (extra), [11.5.1](https://diveintosystems.org/singlepage/#_a_first_cut_theoretical_analysis_and_benchmarking) (extra) | `time` measures the whole program (user/system/total); `gettimeofday` a chosen part. |
| Finding hot code by hand | 78-81 | [12.1](https://diveintosystems.org/singlepage/#_code_optimization_first_steps_code_profiling) | Innermost of nested loops and calls is hottest. k iterations evaluate the condition k+1 times. |
| `callgrind` | 82-86 | [12.1.1](https://diveintosystems.org/singlepage/#_using_callgrind_to_profile) | Counts instructions per line and calls per function; compile with `-g`, read with `callgrind_annotate`. |
| Locality by hand | 87-90 | [11.3.1](https://diveintosystems.org/singlepage/#_locality_examples_in_code) (extra), [11.5.1](https://diveintosystems.org/singlepage/#_a_first_cut_theoretical_analysis_and_benchmarking) (extra) | `mat[i][j]` with j innermost is stride 1; `mat[j][i]` is stride n. |
| `cachegrind` | 91-93 | [11.5.2](https://diveintosystems.org/singlepage/#_cache_analysis_in_the_real_world_cachegrind) (extra) | Reports cache reads, writes and misses per function; read with `cg_annotate`. |
| `massif` | - | [12.3.3](https://diveintosystems.org/singlepage/#_memory_profiling_with_massif) | Heap use over time; read with `ms_print`. |
| Vector example: basic optimizations | 95-99 | [12.1.2](https://diveintosystems.org/singlepage/#_loop_invariant_code_motion) | `combine1` to `combine4`: hoist the length, drop bounds checks, use an accumulator. |
| Superscalar, out-of-order CPU | 100-101 | [5.9.1](https://diveintosystems.org/singlepage/#_instruction_level_parallelism) (extra) | Starts several instructions per cycle, not necessarily in program order. |
| Latency bound, sequential dependency | 102-105 | AMH §3.2-3.5 | A chain where each operation needs the previous result cannot beat 1 result per latency. |
| Reassociation (2x1a) | 106-108 | slides only | `x OP (d[i] OP d[i+1])` halves the chain. It can change floating-point results. |
| Separate accumulators (2x2) | 109-112 | AMH §10.3-10.6 | Independent chains run in parallel until the throughput bound is reached. |
| Achievable performance, SIMD/AVX | 113-114 | AMH §10.3-10.6; [15](https://diveintosystems.org/singlepage/#_looking_ahead_other_parallel_systems_and_parallel_programming_models) (extra, SIMD definition) | One instruction works on several elements; goes below the scalar throughput bound. |
| Auto-vectorization | 114 (result only) | AMH §10.3-10.6 | `gcc -O2` may use SSE2, `-mavx2` AVX2, `-mno-sse` disables it (see the exercise on the course page). |
| Cache coherence | - | [14.5](https://diveintosystems.org/singlepage/#_cache_coherence_and_false_sharing), [14.5.1](https://diveintosystems.org/singlepage/#_caches_on_multicore_systems); [11.6.2](https://diveintosystems.org/singlepage/#_the_msi_protocol) (extra) | A write invalidates the *whole line* in other caches (MSI). |
| False sharing | - | [14.5.2](https://diveintosystems.org/singlepage/#_false_sharing), [14.5.3](https://diveintosystems.org/singlepage/#_fixing_false_sharing) | Threads write different variables on the same line, so it keeps being invalidated. Fix: thread-local data, or padding. |
| Embarrassingly parallel | 116 | slides only | Tasks need little or no communication, so they split easily. |

## Formulas and procedures

**Name that optimization**

1. Constant expression computed: *folding*. Known variable replaced by its value: *propagation*. Unreachable or unused code gone: *dead-code elimination*.
2. Cheaper operator, same result: *strength reduction*. Same expression computed once: *common subexpression elimination*.
3. Computed once before the loop: *loop-invariant code motion*. An `if` moved out of the loop: *unswitching*.
4. Loop order swapped: *interchange*. Loop split or merged: *fission / fusion*. Step grows and body repeats: *unrolling*.

**May a call be moved out of a loop?** The arguments must not change in the loop, and the function must be pure (slides and exam: reentrant / referentially transparent). If purity cannot be proven, the compiler leaves it.

**May two memory accesses be merged?** Try the call with both pointers equal. If the result changes, the compiler will not do it. Example: `*a = *a*10; *a += *b` with `a == b` and value 5 gives 100, while `*a = *a*10 + *b` gives 55.

**Cycles per element (CPE)**, D = latency of the operation, p. 103-112

- One chain (`combine4`, plain 2x1 unrolling): CPE ≈ D.
- Reassociated 2x1a, or 2 accumulators: CPE ≈ D/2.
- K accumulators: CPE ≈ max(D/K, throughput bound).
- Slide figures: latency bound 1 / 3 / 3 / 5 and throughput bound 0.5 / 1 / 1 / 0.5 for int + / int × / double + / double ×.

**Expected misses when scanning an array once** (cold cache, no prefetching)

- Stride 1: 1 miss per (block size / element size) elements. The 1000×1000 `int` matrix with 64-byte lines: 1,000,000 / 16 = 62,500; cachegrind shows 62,688 (p. 92).
- Stride n, with rows longer than a line and too many rows to stay cached: about 1 miss per element (1,062,996 on p. 92).
- Miss rate = misses / accesses. Cachegrind's `Dr` also counts reads of stack variables, so its rate is lower than the matrix's own.

**Share of work in callgrind:** instructions of the callee / total. `sqrt`: 13.8 M / 68.3 M ≈ 20 % (p. 86).

## Exam questions on this

| Exam | Question | Asks | Concept | Official answer |
|---|---|---|---|---|
| 2025 | Question 10 | When could a compiler move a loop-independent function call out of the loop? | Purity, code motion (p. 47) | B, the function is reentrant |
| 2025 | Question 8 | Why programs should follow the locality principle | Locality, prefetching (p. 87-93) | B |
| 2025 | Question 30 | Miss rate of a sequential `int` array scan with 16-byte blocks | Stride-1 misses | k = 4 |
| 2024 mock | miscellaneous (a) | Why compilers do not do code motion on function calls | Function calls as blocker (p. 47) | Not all functions are referentially transparent |
| 2024 mock | locality (a)-(b) | Kind of locality of data and instructions in `naive_rotate` | Loop order, stride (p. 31, 90) | `src` spatial, `dst` neither, `i` temporal; `i=0` neither, `j++` temporal, inner body both |
| 2024 mock | caching (b) | What a coherence protocol guarantees | Basis of false sharing | A read gives the most up-to-date value |
| 2024 mock | assembly semantics (b) | Result of the AVX unpack-low instruction `VPUNPCKLBW` | SIMD (AMH §10.3-10.6) | BBAA. Older format: refers to an earlier prflab |
| 2025 re-exam | Topic 6, Optimization | Oral: basic optimizations, code motion, loops, inlining, blockers, profiling | Whole lecture | Topic list only |
| 2025 re-exam | Topics 4 and 5 | Oral: prefetching, alignment; false sharing | Hardware features | Topic list only |

The course's exam page also says that up to 7.5 of the written exam's 100 points come from questions about prflab, so bring your lab notes.

## Easy to mix up

- **Folding vs propagation.** Folding evaluates constants; propagation puts a known value in place of a variable. They usually take turns.
- **Unrolling alone vs breaking the chain.** Plain 2x1 unrolling saves loop overhead only. Reassociation or extra accumulators are what beat the latency bound.
- **Interchange vs invariant code motion.** Interchange changes the order of accesses (locality); code motion removes repeated work.
- **Safe for you vs safe for the compiler.** You may know `strlen(s)` or non-aliasing pointers are harmless; the compiler must prove it.
- **False sharing is not a race condition.** The result is correct but slow. A mutex around different variables does not fix it; separate lines or local copies do.
- **callgrind vs cachegrind vs massif.** Instructions and calls; cache misses; heap memory.

**Slide errors to correct in your printout**

- p. 17-18: `right` should use `i*n + j+1`, not `(i-1)*n + j+1` (p. 19 has it right).
- p. 28-30: `double *r = a * ni` should be `a + ni`.
- p. 51: `5*10 + 6` is 56, not 55. (The book prints 56.)
- p. 52: the 100 comes from the original two-statement `shiftAdd`, although the slide shows the merged body.
- p. 57: with `int b` the calls should pass `x`, not `&x`, as second argument.
- p. 65-66: for a value below 50, `(a[i]-50) >> 31` is -1, so multiplying gives `-a[i]`. The correct branchless form is `((a[i]-50) >> 31) & a[i]`, without subtracting 1.
- p. 69-70: the "Throughput" numbers are *cycles per instruction* (1/3 for `add` means three per cycle), not instructions per cycle as the callout says.
- p. 114: the integer-add latency bound reads 0.50; p. 102-113 say 1.00.
