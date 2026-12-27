# 05 - Locality

Sep 25 2026 | Slides: [05-locality.pdf](../slides/05-locality.pdf) (96 pages; the title slide says "Lecture 6") | [Course page](https://github.itu.dk/pages/OSC/web26/locality.html)

Page numbers below are PDF page numbers. DiS = Dive into Systems.

## Assigned reading

| Reading | Sections | Required or background |
|---|---|---|
| DiS, Locality (§11-11.3) | [11 Storage and the Memory Hierarchy](https://diveintosystems.org/singlepage/#_storage_and_the_memory_hierarchy) | Required |
| | [11.1 The Memory Hierarchy](https://diveintosystems.org/singlepage/#_the_memory_hierarchy) | Required |
| | [11.2 Storage Devices](https://diveintosystems.org/singlepage/#_storage_devices): [11.2.1 Primary Storage](https://diveintosystems.org/singlepage/#_primary_storage), [11.2.2 Secondary Storage](https://diveintosystems.org/singlepage/#_secondary_storage) | Required |
| | [11.3 Locality](https://diveintosystems.org/singlepage/#_locality): [11.3.1 Locality Examples in Code](https://diveintosystems.org/singlepage/#_locality_examples_in_code), [11.3.2 From Locality to Caches](https://diveintosystems.org/singlepage/#_from_locality_to_caches), [11.3.3 Temporal Locality](https://diveintosystems.org/singlepage/#_temporal_locality), [11.3.4 Spatial Locality](https://diveintosystems.org/singlepage/#_spatial_locality) | Required |
| DiS, Caching (§11.4-11.5) | [11.4 CPU Caches](https://diveintosystems.org/singlepage/#_cpu_caches): [11.4.1 Direct-Mapped Caches](https://diveintosystems.org/singlepage/#_direct_mapped_caches), [11.4.2 Cache Misses and Associative Designs](https://diveintosystems.org/singlepage/#_cache_misses_and_associative_designs), [11.4.3 Set Associative Caches](https://diveintosystems.org/singlepage/#_set_associative_caches) | Required |
| | [11.5 Cache Analysis and Valgrind](https://diveintosystems.org/singlepage/#_cache_analysis_and_valgrind): [11.5.1 A First Cut: Theoretical Analysis and Benchmarking](https://diveintosystems.org/singlepage/#_a_first_cut_theoretical_analysis_and_benchmarking), [11.5.2 Cache Analysis in the Real World: Cachegrind](https://diveintosystems.org/singlepage/#_cache_analysis_in_the_real_world_cachegrind) | Required |
| DiS, Caching (§11.7) | [11.7 Summary](https://diveintosystems.org/singlepage/#_summary_6) | Required |
| DiS, Caching (§13.3.4) | [13.3.4 Memory Efficiency](https://diveintosystems.org/singlepage/#_memory_efficiency) (paging as a cache, LRU, TLB) | Required |
| [A Primer on Hardware Prefetching](https://github.itu.dk/pages/OSC/web26/resources/a_primer_on_hardware_prefetching.pdf), Falsafi & Wenisch ("Primer") | §1, §2.1, §3.1 only | Required |
| [How to properly use prefetch instructions?](https://stackoverflow.com/a/48995540) | the linked answer | Background (optional, not syllabus) |

## Where to find it

| Concept | Slides | Book section(s) | In short |
|---|---|---|---|
| Why registers, RAM and disk are separate | 4-5 | [11.1](https://diveintosystems.org/singlepage/#_the_memory_hierarchy), [11.2](https://diveintosystems.org/singlepage/#_storage_devices) | Cost: the faster a technology is, the more it costs per byte and the less of it you get. |
| RAM as a cache for disk (paging, swap) | 6-8 | [13.3.4](https://diveintosystems.org/singlepage/#_memory_efficiency) | A page fault brings the page in from disk; staying within few pages avoids faults. |
| Memory wall | 9 | [14 opening](https://diveintosystems.org/singlepage/#_leveraging_shared_memory_in_the_multicore_era) (extra) | CPU speed grew much faster than RAM speed, so relative RAM latency keeps growing. |
| Latency numbers | 13-17 | [11.2](https://diveintosystems.org/singlepage/#_storage_devices) | Rough scale in cycles is on p27; ns charts for different years are on p14-17. |
| Grace Hopper's nanosecond | 18 | [11.2](https://diveintosystems.org/singlepage/#_storage_devices) | About 11.8 inches (30 cm) per ns: distance alone limits speed. |
| Principle of locality | 19 | [11.3](https://diveintosystems.org/singlepage/#_locality) | Use addresses equal or close to recent ones; that makes accesses predictable. |
| Temporal locality | 19-21 | [11.3.3](https://diveintosystems.org/singlepage/#_temporal_locality) | Same address again soon (loop counter, `sum`, instructions in a loop body). |
| Spatial locality | 19-21 | [11.3.4](https://diveintosystems.org/singlepage/#_spatial_locality) | Nearby address soon (array elements, instructions in sequence). |
| Row-wise versus column-wise loops | 22-23 | [11.3.1](https://diveintosystems.org/singlepage/#_locality_examples_in_code), [11.5.1](https://diveintosystems.org/singlepage/#_a_first_cut_theoretical_analysis_and_benchmarking) | C is row-major: the inner loop should vary the last index, `a[i][j]` with `j` innermost. |
| Row-major layout of 2D arrays | 22-23 | [2D array memory layout](https://diveintosystems.org/singlepage/#_two_dimensional_array_memory_layout) (extra) | `a[i][j]` is at base + (i*N + j)*element size, N = number of columns. |
| Stride pattern | 23 | [11.3.4](https://diveintosystems.org/singlepage/#_spatial_locality) | Distance between consecutive accesses; stride-1 is best. |
| Memory hierarchy | 24, 26-28 | [11.1](https://diveintosystems.org/singlepage/#_the_memory_hierarchy) | Registers 1 cycle, caches ~10, RAM ~100, flash ~1M, disk ~10M; each level caches the one below. |
| Primary versus secondary storage | 27 | [11.2.1](https://diveintosystems.org/singlepage/#_primary_storage), [11.2.2](https://diveintosystems.org/singlepage/#_secondary_storage) | Primary is directly addressable by instructions; secondary must be copied into RAM first. |
| Cache, hit, miss, eviction | 28 | [11.4](https://diveintosystems.org/singlepage/#_cpu_caches) | Small fast copy of part of a larger slower store. |
| Cache block / cache line | 29 | [11.4.1](https://diveintosystems.org/singlepage/#_direct_mapped_caches) | Block = unit of transfer (typically 64 bytes); line = block + metadata (V, D, tag). |
| Direct-mapped cache | 29-33 | [11.4.1](https://diveintosystems.org/singlepage/#_direct_mapped_caches), [Locating Cached Data](https://diveintosystems.org/singlepage/#_locating_cached_data) | Each block has exactly one possible line: block number mod number of lines. |
| Index bits | 30, 33 | [Locating Cached Data](https://diveintosystems.org/singlepage/#_locating_cached_data) | Middle bits pick the line or set, so neighbouring blocks land on different lines. |
| Valid bit and tag check | 31 | [Identifying Cache Contents](https://diveintosystems.org/singlepage/#_identifying_cache_contents) | Hit only if V = 1 and the stored tag equals the address tag. |
| Offset bits | 32-33 | [Retrieving Cached Data](https://diveintosystems.org/singlepage/#_retrieving_cached_data) | Lowest bits pick the byte within the block; irrelevant for hit or miss. |
| Computing tag/index/offset sizes | 33-35 (direct), 47-48 (2-way) | [Memory Address Division](https://diveintosystems.org/singlepage/#_memory_address_division) | offset = log2(block size), index = log2(sets), tag = the rest. |
| Direct-mapped read trace | 36-39 | [Direct-Mapped Read Examples](https://diveintosystems.org/singlepage/#_direct_mapped_read_examples) | Four reads: miss, hit, miss, miss (the last replaces a different tag). |
| Write-through, write-back | 40 | [Writing to Cached Data](https://diveintosystems.org/singlepage/#_writing_to_cached_data) | Through: update memory at once. Back: update memory only on eviction. |
| Write-allocate, no-write-allocate | 40 | slides only ([11.4](https://diveintosystems.org/singlepage/#_cpu_caches) describes loading on a write miss without naming it) | Write miss: load the block and then write, or write memory only. Usual pairs: back + allocate, through + no-allocate. |
| Dirty bit | 40-43 | [Writing to Cached Data](https://diveintosystems.org/singlepage/#_writing_to_cached_data), [Write Examples](https://diveintosystems.org/singlepage/#_direct_mapped_write_examples_write_back) | D = 1: line differs from memory and must be saved before eviction. |
| Miss types | 44 | [11.4.2](https://diveintosystems.org/singlepage/#_cache_misses_and_associative_designs) | Compulsory (first use), capacity (too much data), conflict (same line although space is left). |
| Thrashing | 44 (cache), 60 (paging) | slides only; an example in [14.5.2](https://diveintosystems.org/singlepage/#_false_sharing) (extra) | Data keeps being evicted right before reuse, so (nearly) every access misses. |
| Fully associative cache | 44 | [11.4.2](https://diveintosystems.org/singlepage/#_cache_misses_and_associative_designs) | Block may go anywhere: no conflict misses, but costly lookup. No index bits. |
| Set-associative cache | 44-45 | [11.4.3](https://diveintosystems.org/singlepage/#_set_associative_caches) | Index picks a set; the block may use any line in it; all tags in the set are compared. |
| LRU bit (2-way) | 46 | [11.4.3](https://diveintosystems.org/singlepage/#_set_associative_caches) | Names the line to evict next: 0 = left, 1 = right. After using a line, point it at the other one. |
| 2-way trace, reads and writes | 49-54 | [Set Associative Cache Examples](https://diveintosystems.org/singlepage/#_set_associative_cache_examples) | Same six accesses as the direct-mapped trace, now without conflict misses. |
| Real cache hierarchy (L1/L2/L3) | 55 | [11.6](https://diveintosystems.org/singlepage/#_looking_ahead_caching_on_multicore_processors) (extra here, assigned in lecture 06) | Core i7: separate L1 i- and d-cache and own L2 per core, shared L3, 64-byte lines. |
| Miss rate, hit time, miss penalty | 56 | slides only; measured miss rates in [11.5.2](https://diveintosystems.org/singlepage/#_cache_analysis_in_the_real_world_cachegrind) | Miss rate = misses / accesses = 1 - hit rate. |
| Average access time | 57 | slides only | hit time + miss rate * miss penalty; going from 97% to 99% hits halves it (4 to 2 cycles). |
| Cache-friendly code | 58 | [11.3.1](https://diveintosystems.org/singlepage/#_locality_examples_in_code), [12.3.1 Loop Interchange](https://diveintosystems.org/singlepage/#_loop_interchange) (extra) | Optimise the inner loops: reuse variables, use stride-1. |
| Measuring misses with Cachegrind | not on slides | [11.5.2](https://diveintosystems.org/singlepage/#_cache_analysis_in_the_real_world_cachegrind) | Simulates I1, D1 and last-level cache and reports miss rates. |
| Working set | 60 | [13.3.4](https://diveintosystems.org/singlepage/#_memory_efficiency) (the idea, not the term) | Pages in active use; if all working sets together exceed RAM, paging thrashes. |
| Address translation, page hit | 61-65 | [13.3.3 Paging](https://diveintosystems.org/singlepage/#_paging) (extra) | VPN indexes the page table to get the PPN; the offset is copied. Two memory accesses without a TLB. |
| Page fault steps | 66-69 | [Implementing Virtual Memory](https://diveintosystems.org/singlepage/#_implementing_virtual_memory_using_ram_disk_and_page_replacement) | V = 0: trap, choose victim, write it out if dirty, load page, update PTE, restart instruction. |
| Page replacement (LRU) | 67-69 (victim page only) | [Implementing Virtual Memory](https://diveintosystems.org/singlepage/#_implementing_virtual_memory_using_ram_disk_and_page_replacement) | Evict the page unused for the longest time. |
| Virtual memory together with caches | 70 | slides only | In the slide's picture both PTEs and data are looked up in L1 by physical address. |
| TLB, hit and miss | 71-82 | [Making Page Accesses Faster](https://diveintosystems.org/singlepage/#_making_page_accesses_faster) | Cache of page number to frame number inside the MMU; a hit saves one memory access. Misses are rare thanks to locality. |
| Prefetching idea | 85-87 | Primer §1 | Fetch before the demand access. Too early pollutes the cache, too late does not hide the stall. |
| Kinds of prefetching | 88-90 | Primer §1 | Instruction or data; software or hardware controlled; arrays or pointer structures. |
| Sequential prefetching, one block lookahead | 91-92 | Primer §2.1 | Access to block b triggers b+1; either only on a miss, or tagged (also on first use of a prefetched block). |
| Prefetch degree, adaptive | 93 | Primer §2.1, §3.1 | Fetch K > 1 blocks ahead; adjust K by useful / total prefetches. |
| Stream buffer | 89, 94 | Primer §3.1 | Prefetched blocks wait in a FIFO outside the cache, so they do not pollute it. |
| Stride prefetching, reference prediction table | 95-96 | Primer §3.1 | Per load/store instruction, remember last address, stride and state; predict last address + stride. |

The Primer PDF was not available when this index was made. Its section references are matched by topic, so check them against your print.

## Formulas and procedures

**Address split** (right to left, address of *m* bits)

    offset bits = log2(block size in bytes)
    index bits  = log2(number of sets)          direct-mapped: sets = lines
    tag bits    = m - index - offset
    sets        = cache size / (block size * lines per set)

| System | offset | index | tag |
|---|---|---|---|
| Slide 35: 16-bit, direct-mapped, 128 lines, 32 B | 5 | 7 | 4 |
| Slide 48: 16-bit, 2-way, 64 sets, 32 B | 5 | 6 | 5 |
| Exam 2025 Q28: 8-bit, direct-mapped, 8 lines, 4 B | 2 | 3 | 3 |
| Exam 2025 Q29: 8-bit, 2-way, 4 sets, 4 B | 2 | 2 | 4 |

**Direct-mapped simulation**

1. Split the address into tag, index, offset. Ignore the offset.
2. Line[index]: V = 1 and tag equal is a **hit**. Otherwise a **miss**: store the new tag, set V = 1 (if the old line had V = 1 and D = 1, it is written back first).
3. D after the access: a write sets D = 1 (hit or miss). A read miss sets D = 0; a read hit leaves D alone.

Worked: exam 2025 Q28. Start: lines 2 and 3 have tag 001 (both dirty), line 4 has tag 101; the others are invalid.

| | Address (tag index offset) | Op | Stored tag before | Result |
|---|---|---|---|---|
| A | 001 011 01 | R | 001 | H |
| B | 010 011 01 | R | 001 (dirty) | M |
| C | 001 011 01 | W | 010 | M |
| D | 100 100 00 | R | 101 | M |
| E | 100 100 00 | W | 100 | H |
| F | 101 100 00 | R | 100 (dirty) | M |
| G | 001 011 10 | R | 001 | H |
| H | 010 011 10 | R | 001 (dirty) | M |
| I | 001 011 10 | W | 010 | M |

HMMMHMHMM matches the official answer sheet. This assumes write-allocate, as in the slides: C is a write miss that loads the block, which is why G hits. Without write-allocate, G would miss.

**2-way set-associative simulation with LRU**

1. Split the address; the index picks a *set*.
2. Compare the tag with every valid line in the set. Any match is a **hit**.
3. No match is a **miss**: fill the line the LRU bit names (0 = left, 1 = right), writing it back first if dirty.
4. After **every** access, hit or miss, set LRU to the *other* line: used left gives 1, used right gives 0.

Worked: exam 2025 Q29. Start: set 0 has 1001 left and 1011 right, LRU 0; set 2 has 0010 left and 0100 right, LRU 1; sets 1 and 3 are empty, LRU 0.

| | Address (tag index offset) | Op | What happens | LRU after | Result |
|---|---|---|---|---|---|
| A | 0010 11 00 | R | set 3 empty, fill left | 1 | M |
| B | 0100 11 00 | R | fill right | 0 | M |
| C | 0010 11 00 | W | left matches | 1 | H |
| D | 1001 00 00 | R | left matches | 1 | H |
| E | 1001 00 00 | W | left matches | 1 | H |
| F | 1011 00 00 | R | right matches | 0 | H |
| G | 0010 11 01 | R | left matches | 1 | H |
| H | 0100 11 01 | R | right matches | 0 | H |
| I | 0010 11 01 | W | left matches | 1 | H |

MMHHHHHHH matches the official answer sheet. With more than two lines per set, keep a queue per set as in Q27.

**Page hit or fault with an LRU queue** (exam 2025 Q27: 8-bit address, 16-byte pages, so page number = first hex digit)

1. Page in RAM: hit; move it to the back of the queue.
2. Otherwise: fault; evict the front of the queue, add the new page at the back.

| | Page | Queue before (front first) | Result |
|---|---|---|---|
| A | 7 | 7 3 B 9 | H |
| B | 2 | 3 B 9 7 | M, evicts 3 |
| C | 4 | B 9 7 2 | M, evicts B |
| D | 2 | 9 7 2 4 | H |
| E | 9 | 9 7 4 2 | H |
| F | 9 | 7 4 2 9 | H |
| G | B | 7 4 2 9 | M, evicts 7 |
| H | 2 | 4 2 9 B | H |
| I | 4 | 4 9 B 2 | H |

HMMHHHMHH matches the official answer sheet.

**Miss rate**

    miss rate = misses / accesses = 1 - hit rate
    one pass over an array, cold cache, no prefetching, aligned:
      stride of 1 element:  element size / block size
      stride of k elements: min(1, k * element size / block size)

Exam 2025 Q30: 4-byte ints, 16-byte blocks: 4/16 = 1/4, so **k = 4** (matches the official answer). The cache size does not matter for a single pass. It would for a second pass: the array is 2048 bytes and the direct-mapped cache 512, so the rate would be 1/4 again instead of 0.

**Average access time** = hit time + miss rate * miss penalty. Slide 57: 1 + 0.03 * 100 = 4 cycles, 1 + 0.01 * 100 = 2 cycles.

**TLB lookup** (2024 mock)

    offset bits = log2(page size)       VPN = the remaining high bits
    TLB index   = lowest log2(TLB sets) bits of the VPN       TLB tag = the rest of the VPN
    physical address = PPN followed by the unchanged offset

Example 0x11f2, 256-byte pages, 4 TLB sets: VPN 0x11 = 0100 01, so tag 4, index 1. Hit with PPN 6, giving physical address 0x6f2.

## Exam questions on this

| Exam | Question | Asks | Concept | Official answer |
|---|---|---|---|---|
| 2025 | Q8 | Why programs should follow the locality principle | locality, p19 | B (predictable access, so caching and prefetching work) |
| 2025 | Q27 | Page hit or fault for 9 accesses, LRU queue | paging as cache, p7, p66-69 | H M M H H H M H H |
| 2025 | Q28 | Hit or miss for 9 accesses, direct-mapped | p36-43 | H M M M H M H M M |
| 2025 | Q29 | Hit or miss for 9 accesses, 2-way | p49-54 | M M H H H H H H H |
| 2025 | Q30 | Miss rate 1/k for summing an int array | spatial locality, miss rate, p23, p56 | k = 4 |
| 2025 re-exam (oral) | Topic 4, Locality | Data and instruction locality, spatial and temporal, direct-mapped, set-associative, alignment, prefetching | whole lecture; alignment is not on this deck | none given |
| 2024 mock | locality (a) | Locality of data in `naive_rotate` | p19-23 | `src` spatial; `dst` neither; `i` temporal |
| 2024 mock | locality (b) | Locality of instructions | p20-21 | `i=0` neither; `j++` temporal; inner loop body both |
| 2024 mock | caching (a) | Causes of thrashing | p44 | ticked: cache miss, capacity miss |
| 2024 mock | caching (b) | What cache coherence ensures | lecture [06](06-parallelism.md) | ticked: a read gives the most up-to-date value |
| 2024 mock | virtual memory (a) | Bits in VPO, PPO, VPN, PPN | p61 | 8, 8, 6, 4 |
| 2024 mock | virtual memory (b) | Translate 0x11f2 via the TLB | p71-82 | VPN 11, index 1, tag 4, TLB hit Y, page fault N, PPN 6 |

## Easy to mix up

- **LRU bit**: it names the line to *evict next*, not the one just used. The slides use 0 = left, 1 = right, but the book warns that encodings differ, so read the question. It also changes on hits.
- **Sets versus lines**: a 2-way cache has half as many sets as lines, so it has one index bit less and one tag bit more than a direct-mapped cache of the same size.
- **Block number, not address, decides**: addresses that differ only in the offset bits are the same block and hit after the first miss.
- **Conflict versus capacity miss**: conflict means other lines were still free (associativity helps); capacity means the data simply does not fit (associativity does not help).
- **TLB miss versus page fault**: a TLB miss costs an extra page table read; a page fault means the page is not in RAM and the OS must fetch it from disk.
- **Stride units**: slide 23 counts stride in bytes, while slide 20 calls stepping through array elements stride-1. For ints, the next element is 4 bytes further.
