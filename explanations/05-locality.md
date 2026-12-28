# Locality and caches, explained from scratch

This text builds on [From bits to assembly](01-assembly.md), [C, and how C becomes assembly](02-c.md) ("the second text"), [Computer architecture](03-architecture.md) ("the third text") and [Concurrency](04-concurrency.md). It starts with a book on a desk. It ends with you simulating a cache on paper, and saying how often a loop has to wait for memory.

**Contents**

1. [Memory is slow](#1-memory-is-slow)
2. [Locality](#2-locality)
3. [Blocks, hits and misses](#3-blocks-hits-and-misses)
4. [Row by row or column by column](#4-row-by-row-or-column-by-column)
5. [Splitting an address](#5-splitting-an-address)
6. [The direct-mapped cache](#6-the-direct-mapped-cache)
7. [Writes](#7-writes)
8. [Why did it miss?](#8-why-did-it-miss)
9. [Set-associative caches](#9-set-associative-caches)
10. [Counting misses and time](#10-counting-misses-and-time)
11. [Paging is the same idea](#11-paging-is-the-same-idea)
12. [Real processors and prefetching](#12-real-processors-and-prefetching)
13. [All the rules in short](#all-the-rules-in-short)

The examples use tiny caches and short addresses, so that everything fits on paper. Real caches work in the same way.

---

## 1. Memory is slow

### The problem

You write an essay and need a fact from a book. If the book lies on your desk, you have the fact in seconds. If it is on the shelf, you need a minute. If it is in the library, you need much longer.

A processor has the same problem. It works in **cycles**, the ticks of its clock. Adding two registers takes about 1 cycle. Reading a number from RAM takes about **100**. A program that goes to RAM for every number spends nearly all its time waiting.

For many years, processors became faster much more quickly than RAM did. This growing gap is called the **memory wall**: a faster processor does not help if it only waits for memory.

### Why not build one large, fast memory?

- **Cost.** Fast memory costs more money and power per byte. So you can only have a little of it.
- **Distance.** In one **nanosecond** (a billionth of a second), light moves only about 30 cm. A cycle at 3 GHz is a third of that: 10 cm. The request must go there *and* the answer must come back, and signals in wires are slower than light. So fast memory must be close, and there is little room close by.

### The memory hierarchy

So do what you do with books: a few on the desk, more on the shelf, the rest in the library. This is the **memory hierarchy**:

| Level | Rough time | Kind |
|---|---|---|
| registers | 1 cycle | primary storage |
| CPU caches | 10 cycles | primary storage |
| RAM (main memory) | 100 cycles | primary storage |
| flash disk (SSD) | 1 million cycles | secondary storage |
| magnetic disk | 10 million cycles | secondary storage |

These are only rough sizes, but remember the pattern. Going down, storage becomes **slower, larger and cheaper per byte**.

- **Primary storage** can be used directly by instructions. A `mov` can name a register or a memory address.
- **Secondary storage** cannot. Its data must first be copied into RAM, with the help of the OS.

### Each level is a cache for the level below

A **cache** is a small, fast store that holds copies of *some* data from a larger, slower store. Your desk is a cache for the shelf.

**Rule.** Each level works as a cache for the level below it. The CPU cache holds pieces of RAM. RAM holds pieces of the disk.

If you usually find what you want near the top, the whole memory feels nearly as fast as the top, and costs nearly as little as the bottom. But why should you *usually* find it there? Part 2 answers that.

### Check yourself

1. Is a USB stick primary or secondary storage? Why?
2. Why can a large RAM never be as fast as a register, even if money did not matter?

**Answers**

1. Secondary. Its data must be copied into RAM before instructions can use it.
2. It is farther away, and signals need time to go there and back.

---

## 2. Locality

### Two kinds

A desk helps because your work is not random. You open the *same* book many times, and you read *neighbouring* pages. Programs are like that too:

```c
for (int i = 0; i < n; i++)
    sum += a[i];
```

`sum` is used in every round: the same address again and again. `a[0]`, `a[1]`, `a[2]` are neighbours in memory.

- **Temporal locality** (time): an address that was used recently is used **again** soon.
- **Spatial locality** (space): after an address, a **nearby** address is used soon.

**The principle of locality.** Good programs mostly use addresses that are equal to, or close to, addresses they used recently.

This makes memory accesses **predictable**. The hardware can *keep* what was just used, because it will come again. And it can *fetch the neighbours* at the same time, because they come next.

### Method: classify an access

Take one variable or array at a time. Write down the addresses it uses in a few neighbouring rounds. Then ask:

1. Is the **same address** used again soon? Yes: temporal.
2. Is the **next address** close to the last one? Yes: spatial.

Two times yes is *both*. Two times no is *neither*.

**Example.** `w` has 8 elements, and `m` has 1000 rows of 8. `big` is a very large array.

```c
for (int i = 0; i < 1000; i++) {
    for (int j = 0; j < 8; j++)
        total += w[j] * m[i][j];
    total += big[i * 64];
}
```

| Access | Which elements, in order | Locality |
|---|---|---|
| `total`, `i`, `j` | the same one all the time | temporal |
| `m[i][j]` | one after the other, each one once | spatial |
| `w[j]` | 0, 1, ... 7, then 0, 1, ... 7 again | **both** |
| `big[i * 64]` | 0, 64, 128, ... each one once | **neither** |

### Instructions have locality too

Instructions are in memory as well, and must be fetched. Usually they run one after the other: spatial. In a loop, they run again: temporal.

| In the example | Locality | Why |
|---|---|---|
| the start `i = 0` | neither | one small thing that runs once |
| the step `j++` | temporal | one small thing, repeated |
| the whole body of the inner loop | both | several instructions in a row, and the row is repeated |

**Watch out.**

- Do not say "it is an array, so it is spatial". Look at the **order** of the addresses. `big` is an array, and has no locality.
- An array element that is used once has no temporal locality, even though the *name* `a` appears in every round.
- A compiler may keep `i` and `sum` in registers. For a locality question, treat them as ordinary variables in memory.

### Check yourself

Classify each access. `n` is large.

```c
for (int i = 0; i < n; i++)
    count[digit[i]]++;                  /* digit[i] is 0, 1, 2 or 3 */
```

1. `digit[i]`
2. `count[...]`, an array of 4 `int`s
3. Why is it good that programs have locality? Answer in one sentence.

**Answers**

1. Spatial. Each element is used once, and the next one is its neighbour.
2. Both. The same 4 elements come back soon, and they are close together.
3. Memory accesses become predictable, so that the hardware can have the data ready before it is needed.

---

## 3. Blocks, hits and misses

### Keep a copy nearby

The **CPU cache** is a small, fast memory on the processor chip. The hardware runs it alone. Your program just says `mov (%rdi), %eax`, and the cache looks first:

- **Hit:** the data is in the cache. This takes a few cycles.
- **Miss:** it is not there. Fetch it from the level below, and keep a copy.
- **Eviction:** if the place for the new data is taken, the old data is thrown out.

### Blocks, not bytes

What should we fetch at a miss? Going to RAM costs about 100 cycles, and most of that is waiting. Bringing the neighbours on the same trip costs little extra. And spatial locality says that they will probably be needed next.

**Rule.** Memory is cut into **blocks** of equal size. A block is always moved **as a whole**. The size is a power of 2, on real machines often 64 bytes.

```text
address:   0  1  2  3 | 4  5  6  7 | 8  9 10 11 | 12 13 14 15 | ...      blocks of 4 bytes
block:         0      |     1      |     2      |      3      | ...
```

**Rule.** Block number = address / block size. The remainder is the **offset**, the place inside the block.

**Example.** With 4-byte blocks, address 14 is in block 14 / 4 = **3**, remainder **2**. Reading it also brings addresses 12, 13 and 15.

Very large blocks would be bad again: only a few would fit in the cache, and much of each one might never be used.

### Why blocks help

`int x[8]` starts at address 0. Blocks have 16 bytes, so 16 / 4 = 4 `int`s fit in one. The cache is empty. We read `x[0]` to `x[7]`:

```text
element   x[0]  x[1]  x[2]  x[3] | x[4]  x[5]  x[6]  x[7]
address    0     4     8    12   |  16    20    24    28
block      0     0     0     0   |  1     1     1     1
           M     H     H     H   |  M     H     H     H          M = miss, H = hit
```

The first access to each block misses, and the others hit. 2 of 8 accesses miss. The **miss rate** is misses / accesses = 2/8 = **1/4**. Without blocks, all 8 would miss.

### Block and line

A **cache line** is one *place* in the cache. It holds one block, plus some notes about it. The block is the content, and the line is the drawer.

**Watch out.**

- The **size** of a cache counts only the data, not the notes. 4 lines with 16-byte blocks make a 64-byte cache.
- An access can hit although its address was never used before: another address in the same block was. Compare blocks, not addresses.

### Check yourself

1. Blocks have 16 bytes. Which block is address 50 in, and at which offset?
2. The cache is empty. The program reads the bytes at 30, 31, 32 and 33. Blocks have 16 bytes. Hit or miss?
3. A cache has 1024 bytes and 32-byte blocks. How many lines does it have?

**Answers**

1. 50 / 16 = 3, remainder 2. Block 3, offset 2.
2. M, H, M, H. 30 and 31 are in block 1, 32 and 33 in block 2. Neighbours are not always in the same block.
3. 1024 / 32 = 32 lines.

---

## 4. Row by row or column by column

### Stride

The **stride** is the distance from one access to the next. **Stride 1** means "always the next element". It is the best pattern, because every byte of a block is used. A larger stride wastes a part of each block.

**Watch out.** Some texts count the stride in elements, others in bytes. For `int`s, stride 1 is 4 bytes. In calculations, use bytes.

### The same sum in two orders

Reminder from the second text: C stores a 2D array row after row. `int a[4][8]` has rows of 8 × 4 = 32 bytes. It starts at address 0, and blocks have 16 bytes, so each row is 2 blocks:

```text
          j = 0 1 2 3    j = 4 5 6 7
i = 0       block 0        block 1
i = 1       block 2        block 3
i = 2       block 4        block 5
i = 3       block 6        block 7
```

The cache is empty and has room for only **2 blocks**. When it is full, the block that was not used for the longest time goes (LRU, as with pages).

```c
/* row by row */
for (int i = 0; i < 4; i++)
    for (int j = 0; j < 8; j++)
        sum += a[i][j];

/* column by column */
for (int j = 0; j < 8; j++)
    for (int i = 0; i < 4; i++)
        sum += a[i][j];
```

- **Row by row.** The inner loop moves 4 bytes at a time. Blocks used: 0 0 0 0, 1 1 1 1, 2 2 2 2, ... One miss, then three hits. That is **8 misses** in 32 reads: 1/4.
- **Column by column.** The inner loop jumps a whole row, 32 bytes. Blocks used: 0 2 4 6, then 0 2 4 6 again, ... When we come back to block 0, only blocks 4 and 6 are still there. **All 32 reads miss.**

The sum is the same, but there are four times as many misses. (If the cache could hold blocks 0, 2, 4 and 6 together, column by column would also have only 8 misses. For a large array, it usually cannot hold a block from every row.)

**Rule.** The **last** index should change fastest, so it belongs in the **inner** loop. For `x[k][i][j]`, the best order from outside to inside is k, i, j.

This matters in practice. In one test with a 4096 × 4096 array, column by column took about ten times as long. (This differs between computers.)

**Watch out.** You may swap loops only if the result stays the same. If one round needs the result of an earlier round, a swap can break the program.

### Check yourself

1. `short b[8][16]` (2-byte elements) starts at address 0. Blocks have 16 bytes. The cache is empty, and holds 4 blocks (LRU). How many of the 128 reads miss row by row? And column by column?
2. A loop does `t[j][i] = m[i][j];` with `j` in the inner loop. The arrays are large. Which locality does each array have?

**Answers**

1. Row by row: 8 elements per block, so 128 / 8 = 16 misses. Column by column: a row is 32 bytes, so the 8 reads of one column are in 8 different blocks. Only 4 fit, so all 128 miss.
2. `m`: spatial, because the last index moves. `t`: neither, because each step jumps over a whole row.

---

## 5. Splitting an address

### Where do we put a block?

If a block could be in any line, we would have to search every line at each access. A simple idea: give each block **one fixed place**. With 4 lines, deal the blocks out like cards:

```text
block:   0  1  2  3  4  5  6  7  8  9 10 11 ...
line:    0  1  2  3  0  1  2  3  0  1  2  3 ...
```

**Rule.** Line = block number **mod** number of lines. (*mod* is the remainder, `%` in C.)

To find a block, look in just one line. But line 3 can hold block 3, 7 or 11. Which one is it? We write a note on the line: "this block is from round 0, 1 or 2 of the dealing". This note is the **tag**. It is the block number **divided by** the number of lines.

**Example.** Address 45, blocks of 4 bytes, 4 lines.

1. 45 / 4 = 11, remainder 1. So it is byte **1** of block **11**.
2. 11 / 4 = 2, remainder 3. So it belongs in line **3**, with tag **2**.

### In binary you just cut

45 is `101101`. Dividing by 4 cuts off 2 bits, and we divide by 4 twice:

```text
address 45 =    1 0   |   1 1   |   0 1
                 tag     index    offset
                  2        3         1
```

- **Offset** (lowest bits): which byte inside the block?
- **Index** (middle bits): where do I look?
- **Tag** (the rest): is it really my block?

This is the same trick as in the TLB. There we split only the page number. Here we split the whole address, so there is an offset too.

**Watch out.** Two addresses with the same tag and the same index are in the **same block**. The offset never decides about hit or miss.

### How many bits?

A **set** is a group of lines that share an index. In the simplest cache, each set has just 1 line. Part 9 uses sets with more lines, and the same rule works there.

**Rule.**

```text
number of sets = cache size / (block size × lines per set)

offset bits = log2(block size in bytes)
index bits  = log2(number of sets)
tag bits    = address bits - index bits - offset bits
```

log2(n) asks "2 to which power gives n?" 2^5 = 32, so log2(32) = 5.

**Example 1.** 8-bit addresses, a cache of 32 bytes, 8-byte blocks, 1 line per set.

1. Offset: 8 = 2^3, so **3** bits.
2. Sets: 32 / (8 × 1) = 4 = 2^2, so **2** index bits.
3. Tag: 8 - 2 - 3 = **3** bits.
4. Split `10110101`. Cut **from the right**: 3 bits, then 2, and the rest is the tag.

```text
101 | 10 | 101          tag 101, index 2, offset 5
```

**Example 2.** 16-bit addresses, 4096 bytes, 32-byte blocks, 2 lines per set. Split `0x3A7C`.

1. Offset: 32 = 2^5, so **5** bits.
2. Sets: 4096 / (32 × 2) = 64 = 2^6, so **6** index bits.
3. Tag: 16 - 6 - 5 = **5** bits.
4. `0011 1010 0111 1100` becomes `00111 | 010011 | 11100`: tag `0x7`, index 19, offset 28.

### Backwards: from the bits to the size

**Rule.** Cache size = 2^(index bits) × lines per set × 2^(offset bits). The tag does not matter.

**Example 3.** 5 tag bits, 6 index bits, 5 offset bits, 2 lines per set: 64 × 2 × 32 = **4096 bytes**. This is the cache from example 2.

### Why is the index in the middle?

Take the first four blocks of an array, in the cache of example 1:

| Block | Address of its first byte | Middle bits as index | Top 2 bits as index |
|---|---|---|---|
| 0 | `000 00 000` | 0 | 0 |
| 1 | `000 01 000` | 1 | 0 |
| 2 | `000 10 000` | 2 | 0 |
| 3 | `000 11 000` | 3 | 0 |

With the middle bits, neighbouring blocks go to **different** lines, and all four fit at the same time. With the top bits, they would all fight for line 0, while the other lines stay empty. Programs often use neighbours together, so the middle is better.

**Watch out.**

- "8-byte blocks" means 3 offset bits, not 8. Take the logarithm.
- Count **sets** for the index, not lines.
- Write the address with all its bits. Fill up with zeros on the left if you must.

### Check yourself

1. 12-bit addresses, a 256-byte cache, 16-byte blocks, 2 lines per set. How many bits are offset, index and tag?
2. Split `0x5D6` for that cache.
3. An address has 3 index bits and 4 offset bits, and there is 1 line per set. How large is the cache?

**Answers**

1. Offset 4. Sets: 256 / (16 × 2) = 8, so index 3. Tag 12 - 3 - 4 = 5.
2. `0101 1101 0110` becomes `01011 | 101 | 0110`: tag `01011`, index 5, offset 6.
3. 8 × 1 × 16 = 128 bytes.

---

## 6. The direct-mapped cache

### Valid bit and tag check

A **direct-mapped** cache has 1 line per set. So each block has exactly one place, as in part 5. A line looks like this:

```text
[ V | D | tag | data: one block ]
```

- **V**, the **valid bit**: 1 = the line holds a real block. 0 = ignore this line. When the computer starts, the tags contain rubbish, and one could match by accident.
- **D**, the dirty bit, is about writes (part 7).

**Rule.** It is a **hit** if V = 1 **and** the stored tag equals the tag of the address. Otherwise it is a **miss**.

After a miss, the new block goes into that line: store its tag, and set V = 1.

### Four reads

Take the cache of example 1 in part 5: 8-bit addresses, 8-byte blocks, 4 lines. The split is 3 | 2 | 3. We will use this cache again in part 7. Now it is empty.

**Method.**

1. Split **all** addresses first. After that, forget the offset.
2. For each access, go to the line that the index names. Check V, and compare the tags.
3. Hit: go on. Miss: **write the new tag into the line at once**.

The program reads `10110101`, `10110010`, `00110101`, `10110101`. In all our tables, "Before" shows the line just before the access.

| # | Tag, index, offset | Op | Before | Result | What changes |
|---|---|---|---|---|---|
| 1 | `101 10 101` | read | empty | **M** | load `101` |
| 2 | `101 10 010` | read | `101` | H | nothing |
| 3 | `001 10 101` | read | `101` | **M** | evict `101`, load `001` |
| 4 | `101 10 101` | read | `001` | **M** | evict `001`, load `101` |

- Row 2 is a new *address*, but the same *block*. Only the offset differs.
- Row 4 has the same address as row 1, but misses, because row 3 threw the block out. The other three lines are empty, but that does not help: each block has only one place.

**Watch out.** Forgetting to write down the new tag after a miss is the classic mistake.

### Check yourself

1. A direct-mapped cache has 8 lines. Which line does block 29 go to?
2. A direct-mapped cache has 6-bit addresses, 4-byte blocks and 4 lines, and is empty. Simulate the reads `001000`, `001011`, `111000`, `001001`, `111100`.

**Answers**

1. 29 mod 8 = 5.
2. Offset 2 bits, index 2, tag 2. The result is M H M M M:

| # | Tag, index, offset | Op | Before | Result | What changes |
|---|---|---|---|---|---|
| 1 | `00 10 00` | read | empty | **M** | load `00` |
| 2 | `00 10 11` | read | `00` | H | nothing |
| 3 | `11 10 00` | read | `00` | **M** | evict `00`, load `11` |
| 4 | `00 10 01` | read | `11` | **M** | evict `11`, load `00` |
| 5 | `11 11 00` | read | empty | **M** | load `11` |

---

## 7. Writes

Now there are two copies: one in the cache, and the original in memory. If the program stores 7 in `x`, which one do we change?

### Write hit: now, or later?

- **Write-through:** change the cache **and** memory at once. Simple, but every write goes to slow memory.
- **Write-back:** change **only the cache**. Memory gets the new value later, when the block is evicted.

If a loop writes the same variable 1000 times, write-through sends 1000 writes to memory. Write-back sends one, at the end.

Write-back must remember that the block is newer than memory. That is the **dirty bit** (D), just as for pages. A dirty block (D = 1) must be **written back** before it is evicted. A clean one (D = 0) can simply be overwritten.

### Write miss: load it, or not?

- **Write-allocate:** load the block into the cache, then write to it there. This pays off if the block is used again soon.
- **No-write-allocate:** write directly to memory. The cache does not change.

(Why load a block that we overwrite? Because we may write only 4 of its 16 bytes. The others must be right too.)

Two pairs are usual. **Write-back + write-allocate** keeps the work in the cache. **Write-through + no-write-allocate** sends every write to memory anyway, so there is less reason to load the block.

**Rule.** Simulations, here and in exam-style questions, assume **write-back with write-allocate**, unless the text says something else.

Then reads and writes follow the *same* rule for hit and miss. Only D is different:

| Access | Hit | Miss |
|---|---|---|
| read | D stays as it is | D = 0 |
| write | D = 1 | D = 1 |

### A complete simulation

The same cache as before: 8-bit addresses, split 3 | 2 | 3, 4 lines. At the start:

| Index | V | D | Tag |
|---|---|---|---|
| 0 | 0 | 0 | |
| 1 | 1 | 1 | `010` |
| 2 | 1 | 0 | `110` |
| 3 | 0 | 0 | `101` |

**Method.** Do as in part 6, with two more steps:

1. On a miss: if the old line has V = 1 **and** D = 1, write it back first.
2. After each access: update D with the table above.

In the column "Before", *dirty* means D = 1. If nothing is written there, D = 0.

| # | Tag, index, offset | Op | Before | Result | What changes |
|---|---|---|---|---|---|
| 1 | `010 01 011` | read | `010` dirty | H | nothing |
| 2 | `110 01 000` | read | `010` dirty | **M** | write back `010`, load `110` |
| 3 | `110 01 101` | write | `110` | H | now dirty |
| 4 | `101 11 000` | read | `101`, but V = 0 | **M** | load `101` |
| 5 | `011 10 010` | write | `110` | **M** | evict `110`, load `011`, now dirty |
| 6 | `011 10 110` | read | `011` dirty | H | nothing |
| 7 | `110 10 001` | read | `011` dirty | **M** | write back `011`, load `110` |

Result: H M H M M H M, with two write-backs.

**Watch out.**

- **Row 4:** the tag matches, but V = 0, so it is a miss. Check V first.
- **Row 5:** a write *miss* also makes the line dirty.
- **Row 6:** a read does not clean a dirty line. Only a write-back does.
- D never decides about hit or miss. It only decides if the *old* block must be saved.

### What would no-write-allocate change?

Look at rows 5 and 6 again. Now a write miss does **not** load the block:

| # | Tag, index, offset | Op | Before | Result | What changes |
|---|---|---|---|---|---|
| 5 | `011 10 010` | write | `110` | **M** | nothing, only memory is written |
| 6 | `011 10 110` | read | `110` | **M** | evict `110`, load `011` |

The write misses in both cases. But the read *after* it was a hit, and is now a miss.

**Rule.** Write-back or write-through never changes a hit or a miss. **Write-allocate or not** can: it decides whether the block is there afterwards.

### Check yourself

The same kind of cache. At the start, line 0 holds tag `100` (dirty), and line 2 holds tag `001` (clean). Lines 1 and 3 are empty.

1. Simulate: write `00110000`, read `10000111`, read `01110100`, write `00000001`, read `01110000`.
2. Which lines are dirty at the end?

**Answers**

1. H H M M H, with two write-backs:

| # | Tag, index, offset | Op | Before | Result | What changes |
|---|---|---|---|---|---|
| 1 | `001 10 000` | write | `001` | H | now dirty |
| 2 | `100 00 111` | read | `100` dirty | H | nothing |
| 3 | `011 10 100` | read | `001` dirty | **M** | write back `001`, load `011` |
| 4 | `000 00 001` | write | `100` dirty | **M** | write back `100`, load `000`, now dirty |
| 5 | `011 10 000` | read | `011` | H | nothing |

2. Only line 0. Line 2 holds `011`, which was only read.

---

## 8. Why did it miss?

### Two blocks that fight

A direct-mapped cache has 4 lines. The program uses block 0, then block 4, then 0 again, and so on. Both belong in line 0:

```text
block:   0   4   0   4   0   4   0   4
         M   M   M   M   M   M   M   M        lines 1, 2 and 3 stay empty!
```

We need only two blocks and have room for four, but every access misses.

### Three kinds of misses

| Kind | Meaning | What helps |
|---|---|---|
| **compulsory** (cold) | the first use of this block | larger blocks, or prefetching (part 12) |
| **capacity** | the program uses more blocks than the cache can hold | a larger cache, or using less data at a time |
| **conflict** | there was room, but too many blocks wanted the same place | more places for each block |

**Method.** Ask in this order:

1. Is it the first use of this block? **Compulsory.**
2. Otherwise, count the *different* other blocks used since the last use of this one. As many as the cache has lines, or more? **Capacity.** Fewer? **Conflict.**

(Why? Imagine a cache of the same size where a block may go into *any* line, with LRU. Step 2 asks if the block would have been thrown out there too.)

**Example.** Direct-mapped, 4 lines, empty.

- Blocks 0, 4, 0: the last access is a **conflict** miss. Only 1 other block came in between, and there are 4 lines.
- Blocks 0, 1, 2, 3, 4, 0: the last access is a **capacity** miss. 4 other blocks came in between. The five first uses are compulsory misses.

### Thrashing

**Thrashing** means that blocks are evicted again and again just before they are needed, so that (nearly) every access misses.

- 0, 4, 0, 4, ... is thrashing by **conflict**.
- Going round and round over 5 blocks with 4 lines and LRU is thrashing by **capacity**. The block we need next is always the one that was just evicted.

**Watch out.** The cause of thrashing is **misses** on data that you had a moment ago. A high price per miss makes it hurt more, but does not cause it.

### The other extreme: fully associative

In a **fully associative** cache, a block may go into **any** line. There is only one set, so there are no index bits.

- Good: no conflict misses. Blocks 0 and 4 miss once each, and then always hit.
- Bad: the tag must be compared with *every* line at once. That needs a lot of hardware, so it is only used for small caches.

**Watch out.** This does not make the cache hold more. Capacity misses stay.

### Check yourself

A direct-mapped cache has 4 lines, and is empty.

1. Blocks 1, 5, 1. Which kind is each miss?
2. A program goes through 100 blocks, and then through the same 100 again. Which kind are the misses in the second round?

**Answers**

1. Compulsory, compulsory, conflict. Both blocks want line 1.
2. Capacity. 99 other blocks came in between.

---

## 9. Set-associative caches

### A few places for each block

A **set-associative** cache is the middle way. The index chooses a **set**, and the block may go into **any line of that set**. With 2 lines per set, the cache is called **2-way**. With 4, it is 4-way.

```text
direct-mapped: 4 sets of 1       2-way: 2 sets of 2         fully associative: 1 set of 4

set 0  [    ]                    set 0  [    ] [    ]       set 0  [    ] [    ] [    ] [    ]
set 1  [    ]                    set 1  [    ] [    ]
set 2  [    ]
set 3  [    ]
```

In this 2-way cache, blocks 0 and 4 both belong in set 0, but now they fit side by side: M M H H H H ...

It is a hit if **any** valid line of the set has the right tag.

**The split.** The same cache size, 32 bytes with 4-byte blocks, and 8-bit addresses:

| Design | Lines per set | Sets | Tag | Index | Offset |
|---|---|---|---|---|---|
| direct-mapped | 1 | 8 | 3 | 3 | 2 |
| 2-way | 2 | 4 | 4 | 2 | 2 |
| 4-way | 4 | 2 | 5 | 1 | 2 |
| fully associative | 8 | 1 | 6 | 0 | 2 |

**Rule.** Same size, twice as many lines per set: **one index bit less, one tag bit more**.

### The LRU bit

On a miss in a full set, we evict the least recently used line, as with pages. With only 2 lines, we need no queue. One **LRU bit** per set is enough. It names the line that is **evicted next**:

- LRU = **0**: the **left** line.
- LRU = **1**: the **right** line.

**Rule.** After **every** access, hit or miss, point the bit at the **other** line. Used left: LRU = 1. Used right: LRU = 0.

**Watch out.** The bit does *not* name the line that was just used. Some texts use 0 and 1 the other way round, so read the question.

You may also see the rule "if a line of the set is empty, fill it first". In a normal exam trace, the LRU bit already points at the empty line, so you get the same result either way.

### A complete 2-way simulation

8-bit addresses, 8-byte blocks, 4 sets, 2-way. The split is 3 | 2 | 3 again, because the number of *sets* is the same as in part 7. At the start, sets 0 and 3 are empty with LRU = 0, and:

| Set | LRU | V (left) | D | Tag | V (right) | D | Tag |
|---|---|---|---|---|---|---|---|
| 1 | 0 | 1 | 1 | `010` | 1 | 0 | `110` |
| 2 | 1 | 1 | 0 | `001` | 0 | 0 | |

**Method.**

1. Split the address, and go to the set.
2. Compare the tag with **both** lines. A valid match is a hit.
3. No match: take the line that LRU names. If its old block is dirty, write it back first. Load the new block there.
4. Update D, as in part 7.
5. Point LRU at the other line.

"Before" now shows left / right, and the LRU bit.

| # | Tag, index, offset | Op | Before | Result | What changes |
|---|---|---|---|---|---|
| 1 | `110 01 100` | read | `010` dirty / `110`, LRU 0 | H | used right: LRU 0 |
| 2 | `010 01 000` | read | `010` dirty / `110`, LRU 0 | H | used left: LRU 1 |
| 3 | `101 01 001` | write | `010` dirty / `110`, LRU 1 | **M** | evict `110`, load `101` right, now dirty: LRU 0 |
| 4 | `111 10 000` | read | `001` / empty, LRU 1 | **M** | load `111` right: LRU 0 |
| 5 | `001 10 110` | write | `001` / `111`, LRU 0 | H | used left, now dirty: LRU 1 |
| 6 | `011 10 010` | read | `001` dirty / `111`, LRU 1 | **M** | evict `111`, load `011` right: LRU 0 |
| 7 | `110 01 111` | read | `010` dirty / `101` dirty, LRU 0 | **M** | write back `010`, load `110` left: LRU 1 |
| 8 | `101 01 000` | read | `110` / `101` dirty, LRU 1 | H | used right: LRU 0 |

Result: H H M M H M M H, with one write-back.

**Watch out.**

- **Row 2** is only a hit, but it changes LRU. If you forget that, row 3 evicts `010` instead of `110`, and row 7 wrongly becomes a hit.
- Each set has its own LRU bit. Rows 4 to 6 do not touch the bit of set 1.

### More than two lines per set

One bit cannot order 4 lines. Keep a **queue** for each set, exactly as for pages: front (left) = evicted next, back = just used.

**Example.** One set of a 4-way cache is full. Its queue of tags is A, B, C, D, all clean.

| # | Tag | Op | Before (queue) | Result | What changes |
|---|---|---|---|---|---|
| 1 | B | read | A, B, C, D | H | B to the back |
| 2 | E | read | A, C, D, B | **M** | evict A, add E at the back |
| 3 | A | read | C, D, B, E | **M** | evict C, add A at the back |
| 4 | B | read | D, B, E, A | H | B to the back |

A fully associative cache is one big set, so it has one queue.

### Check yourself

1. A 4-way cache has 64 lines. How many index bits are there?
2. A 2-way cache has 6-bit addresses, 4-byte blocks and 2 sets. It is empty, and LRU = 0 in both sets. Simulate: read `000000`, write `011001`, read `000010`, read `101000`, read `011011`, read `011111`.

**Answers**

1. 64 / 4 = 16 sets = 2^4, so 4 bits.
2. Offset 2, index 1, tag 3. The result is M M H M M M, with one write-back:

| # | Tag, index, offset | Op | Before | Result | What changes |
|---|---|---|---|---|---|
| 1 | `000 0 00` | read | empty / empty, LRU 0 | **M** | load `000` left: LRU 1 |
| 2 | `011 0 01` | write | `000` / empty, LRU 1 | **M** | load `011` right, now dirty: LRU 0 |
| 3 | `000 0 10` | read | `000` / `011` dirty, LRU 0 | H | used left: LRU 1 |
| 4 | `101 0 00` | read | `000` / `011` dirty, LRU 1 | **M** | write back `011`, load `101` right: LRU 0 |
| 5 | `011 0 11` | read | `000` / `101`, LRU 0 | **M** | evict `000`, load `011` left: LRU 1 |
| 6 | `011 1 11` | read | empty / empty, LRU 0 | **M** | load `011` left: LRU 1 |

---

## 10. Counting misses and time

Often the question is not *which* accesses miss, but *how many*. Then you need no full simulation.

### One pass over an array

In part 3, `int`s in 16-byte blocks gave M H H H, M H H H, ... One miss for each block, so 4 / 16 = 1/4.

**Rule.** For one pass over an array:

```text
miss rate = stride in bytes / block size          but never more than 1
```

This simple formula needs three assumptions:

- the array **starts at a block boundary** (its address is a multiple of the block size)
- the cache is **empty** at the start
- there is **no prefetching**

In this part, they always hold. Other variables, such as `i` and `sum`, are in registers.

| Loop | Stride in bytes | Block size | Miss rate |
|---|---|---|---|
| `char`, every element | 1 | 16 | 1/16 |
| `int`, every element | 4 | 16 | 1/4 |
| `double`, every element | 8 | 64 | 1/8 |
| `int`, every 2nd element | 8 | 16 | 1/2 |
| `int`, every 8th element | 32 | 16 | 1 (not 2) |

The **cache size** does not matter here. In a single pass we never come back to an old block.

**Watch out.**

- Miss *rate* is not the *number* of misses. `int a[64]` in 16-byte blocks: stride 1 has 16 misses in 64 reads. Stride 4 has 16 misses in 16 reads.
- If the array does **not** start at a block boundary, it can touch one block more. 8 `int`s at address 0 use two 16-byte blocks. At address 8 they use three.
- **Alignment** helps here too. An aligned `int` is always inside one block. An unaligned one can lie across two, and then both are needed.

### Several accesses in each round

`a[i] = a[i] + 1` is one read **and** one write. With `int`s and 16-byte blocks, each block now gets 4 reads and 4 writes. Only the first read misses, so the rate is **1/8**, not 1/4.

**Rule.** Count the misses per block and the accesses per block. Then divide.

### A second pass

Now the cache size does matter. `int a[64]` has 256 bytes, which is 16 blocks of 16 bytes. The cache is direct-mapped. We read the array **twice**: 128 reads.

- **Cache of 256 bytes.** The whole array fits. First pass 16 misses, second pass 0. The rate is 16/128 = **1/8**.
- **Cache of 128 bytes** (8 lines). Blocks 8 to 15 throw out blocks 0 to 7. In the second pass, block 0 is gone again, and so on. 16 + 16 = 32 misses. The rate is 32/128 = **1/4**, as in a single pass.

**Rule.** If everything fits, only the first pass misses. If not, ask for each block what is still there when you come back.

### Two arrays that collide

```c
int x[16], y[16];                   /* y comes directly after x */
for (int i = 0; i < 16; i++)
    sum += x[i] * y[i];
```

The cache is direct-mapped, 64 bytes, with 16-byte blocks: 4 lines. `x` begins at address 0 and has 64 bytes, so `y` begins at 64. Follow a few accesses:

| Access | Address | Block | Line | Result |
|---|---|---|---|---|
| `x[0]` | 0 | 0 | 0 | **M** |
| `y[0]` | 64 | 4 | 0 | **M**, evicts block 0 |
| `x[1]` | 4 | 0 | 0 | **M**, evicts block 4 |
| `y[1]` | 68 | 4 | 0 | **M**, evicts block 0 |

All 32 accesses miss. This is 0, 4, 0, 4 from part 8 again: thrashing by conflict. Each of these changes brings it down to 8 misses (4 blocks of `x` + 4 blocks of `y`):

- a 2-way cache of the same size
- a direct-mapped cache of 128 bytes
- 16 unused bytes between `x` and `y`, so that `y[i]` moves on by one line

**Rule.** In a direct-mapped cache, two addresses collide if their distance is a multiple of the **cache size**.

### Average access time

- **Hit time:** the time for a hit. *Every* access pays it, because we must look first.
- **Miss penalty:** the *extra* time for a miss.

**Example.** Hit time 1 cycle, miss penalty 100 cycles. 100 accesses, 5 of them miss. All accesses together pay 100 × 1 = 100, and the misses pay 5 × 100 = 500 more. That is 600 cycles, so on average **6**.

**Rule.** Average access time = **hit time + miss rate × miss penalty**. Here: 1 + 0.05 × 100 = 6.

With only 2% misses it is 1 + 0.02 × 100 = **3**. Hit rates of 95% and 98% look almost the same, but the second is twice as fast. That is why people talk about the *miss* rate.

### Check yourself

1. `double d[128]` (1024 bytes), 64-byte blocks. What is the miss rate for one pass with stride 1? And if we use only every 4th element?
2. We read the whole array `d` twice. The cache is direct-mapped with 512 bytes. How many misses are there together?
3. `int x[32], y[32]`, directly after each other. Blocks have 32 bytes, and the direct-mapped cache has 128 bytes. What is the miss rate of `sum += x[i] * y[i]` over the whole loop? And with a cache of 256 bytes?
4. Hit time 2 cycles, miss penalty 80 cycles, 95% hits. What is the average access time?

**Answers**

1. 8/64 = 1/8. Every 4th element: 32/64 = 1/2.
2. The array is twice as big as the cache, so the second pass misses as often as the first: 16 + 16 = 32.
3. `x` has 128 bytes, the same as the cache, so `x[i]` and `y[i]` collide: the rate is 1. With 256 bytes they use different lines: 4 + 4 = 8 misses in 64 accesses, 1/8.
4. 5% misses: 2 + 0.05 × 80 = 6 cycles.

---

## 11. Paging is the same idea

### RAM as a cache for the disk

In the third text, a page that is not in RAM is loaded from the disk, and LRU chooses which page must go. That is a cache. RAM is the cache, a page is the block, a frame is the line, and a page fault is the miss.

| | CPU cache | TLB | RAM, with the page table |
|---|---|---|---|
| Holds copies of | blocks of RAM | page table entries | pages from the disk |
| Size of one piece | often 64 bytes | one translation | often 4 KiB |
| Where can it be? | one set | one set | any frame (fully associative) |
| How is it found? | index and tag of the address | index and tag of the VPN | the VPN is the line number, so no tag |
| A miss is called | cache miss | TLB miss | page fault |
| Who handles it? | hardware | hardware (on x86) | the OS |
| Rough cost of a miss | 100 cycles | one or a few memory reads | 1 million cycles or more |

Why may a page go anywhere, but a block may not? A page fault is so expensive that it pays to avoid every one, and there is time for the OS to choose well. A cache must answer in a few cycles, so it has no time to search.

**Watch out.** The page table itself is *not* a cache. It is the complete list. The **TLB** is a cache of the page table, and **RAM** is a cache of the disk.

### Working set and thrashing

A program with 1000 pages does not use all of them at once. The pages it is using at the moment are its **working set**. Good locality means a small working set.

**Example.** RAM has 8 free frames. Each process has a working set of 3 pages.

- 2 processes need 6 frames. Each page is loaded once, and then everything runs well.
- 3 processes need 9 frames. Now they take frames away from each other, and need the lost pages again right away.

The second case is **thrashing** with pages: the computer mostly copies pages between RAM and disk, and hardly does any work.

**Rule.** If all working sets together are larger than RAM, the system thrashes. What helps: fewer programs at once, more RAM, or better locality.

Loop order matters here too. If a row of an array fills a whole page, then going down a column needs a new page for *every* read.

### One memory access, from start to end

The program uses a virtual address. In our model, the cache uses physical addresses. So the TLB comes first, then the cache.

```text
virtual address --> TLB --hit--> physical address --> cache --hit--> data
                     |                                  |
                    miss: read the page table          miss: read the block from RAM
                     |
                    valid = 0: page fault
```

**Example.** In the third text, virtual address `0x2B7` became physical address `0x1B7`. Add a cache with 16-byte blocks and 4 sets, and split the **physical** address (10 bits):

```text
0x1B7 = 0110 | 11 | 0111        tag 0110, set 3, offset 7
```

**Watch out.** There are two different cuts. For the translation, the offset is the place in the **page**. For the cache, it is the place in the **block**. Finish the first before you begin the second.

### Check yourself

1. RAM has 100 frames. Four programs have working sets of 30, 20, 40 and 20 pages. What happens?
2. A program jumps 4 KiB with each access, and pages have 4 KiB. Which small cache suffers, apart from the CPU cache?

**Answers**

1. Together they need 110 frames, more than 100. The system will thrash.
2. The TLB. Every access is on a new page, and needs a new translation.

---

## 12. Real processors and prefetching

### Several caches

One cache cannot be both large and very fast. So there are several levels, **L1**, **L2** and **L3**. As an example, an older Intel Core i7:

| Cache | Size | Lines per set | Rough time | Belongs to |
|---|---|---|---|---|
| L1, instructions | 32 KiB | 8 | 4 cycles | one core |
| L1, data | 32 KiB | 8 | 4 cycles | one core |
| L2 | 256 KiB | 8 | 11 cycles | one core |
| L3 | 8 MiB | 16 | 30 to 40 cycles | all cores together |

All blocks have 64 bytes. A miss in L1 asks L2, then L3, then RAM.

L1 is split into an **instruction cache** and a **data cache**. So the CPU can fetch an instruction and read data at the same moment, and a big array does not throw out the code of the loop.

### Prefetching

Even a perfect cache misses on the first use of each block. But if you read chapter 1 and then chapter 2, a helper can guess that you want chapter 3, and put it on your desk *before* you ask.

**Prefetching** means loading a block before the program asks for it. If the guess is right and early enough, the miss disappears. But it can also harm:

- **Wrong guess:** memory is busy with a useless block.
- **Too early:** the block pushes out useful data (**cache pollution**), or is itself evicted before it is used.
- **Too late:** the program still waits for a part of the time.

It works well for arrays. It is hard for linked lists, because the address of the next node is only known when this node has arrived. Both data and instructions can be prefetched. It can be done by **hardware**, which watches the addresses, or by **software**, with special instructions from the compiler or the programmer.

### Sequential prefetching

The simplest guess: after block b comes block **b + 1**. There are two versions:

- **On a miss:** when block b *misses*, also fetch b + 1.
- **Tagged:** also do this when a *prefetched* block is used for the **first time**. One extra bit per block remembers this. (It has nothing to do with the tag of an address.)

**Example.** A program goes through blocks 0 to 7. Each prefetched block arrives in time.

```text
block:           0   1   2   3   4   5   6   7
no prefetching:  M   M   M   M   M   M   M   M      8 misses
on a miss:       M   H   M   H   M   H   M   H      4 misses
tagged:          M   H   H   H   H   H   H   H      1 miss
```

With *on a miss*, block 1 is a hit, so nobody asks for block 2. With *tagged*, the first use of block 1 fetches block 2, and so on.

- The **degree** K is how many blocks are fetched ahead. A larger K hides more waiting, but gives more traffic and pollution. An **adaptive** prefetcher raises K when most prefetched blocks are really used, and lowers it when few are.
- A **stream buffer** is a small queue *beside* the cache. Prefetched blocks wait there, and enter the cache only when they are used. So wrong guesses do not pollute the cache.

### Stride prefetching

If a loop goes down a column, "the next block" is the wrong guess. But all jumps are equal. So the hardware keeps a **reference prediction table**, with one line for each recent load or store *instruction*:

| Address of the instruction | Last address it used | Stride | State |
|---|---|---|---|
| `0x401136` | 1400 | 200 | steady |

This instruction read 1000, then 1200, then 1400. The stride was 200 twice, so the state is "steady": the guess can be trusted. The next guess is 1400 + 200 = **1600**.

**Rule.** Predicted address = last address + stride.

### Cache-friendly code, and measuring it

1. Look at the **inner loops** first. Most accesses are there.
2. Go through arrays with **stride 1**.
3. Use the same data again **soon**, and keep data that is used together **close together**.

**Cachegrind** runs your program in a simulated cache and counts the misses: `valgrind --tool=cachegrind --cache-sim=yes ./program`. For the sum of an `int a[1024][1024]` with 64-byte blocks, it counted about 1 miss per 16 reads row by row (4/64, as our formula says), and about 1 miss for every read column by column.

### Check yourself

1. A program goes once through 12 blocks in a row. How many misses are there without prefetching, with *on a miss* and with *tagged*? (All prefetched blocks arrive in time.)
2. A load instruction used the addresses 500, 480, 460. What does a stride prefetcher fetch next?

**Answers**

1. 12, 6 and 1.
2. The stride is -20, so 440.

---

## All the rules in short

**Hierarchy** (rough cycles)

- Registers 1, caches 10, RAM 100, flash 1 million, magnetic disk 10 million. Down = slower, larger, cheaper per byte.
- Primary: used directly by instructions. Secondary: must be copied into RAM first. Each level is a cache for the one below.

**Locality**

- Temporal: the same address again soon (`sum`, `i`). Spatial: a nearby address soon (`a[i]`).
- Both: a small array used again and again; a loop body. Neither: big jumps, each address once; code that runs once.
- Good because accesses are predictable, so caching and prefetching work.
- The last index belongs in the inner loop. Stride 1 is best.

**Address split** (cut from the right)

```text
[ tag | index | offset ]

sets        = cache size / (block size × lines per set)
offset bits = log2(block size in bytes)
index bits  = log2(sets)
tag bits    = the rest
cache size  = 2^(index bits) × lines per set × 2^(offset bits)
```

- Block number = address / block size. Set = block number mod number of sets.
- Lines per set: direct-mapped 1, n-way n, fully associative all (no index bits).
- Same size, twice the lines per set: index one bit less, tag one bit more.
- Index in the middle: neighbouring blocks go to different sets.

**Simulation** (write-back, write-allocate)

1. Split all addresses. Then ignore the offset.
2. V = 1 **and** same tag, in the set of that index: hit. Otherwise miss.
3. Miss: old block dirty? Write it back. Load, store the new tag, V = 1.
4. D: write → 1. Read miss → 0. Read hit → unchanged.
5. 2-way: LRU 0 = left is evicted next, 1 = right. After **every** access: used left → 1, used right → 0.
6. More than 2 lines per set: a queue per set. Evict the front, just used to the back.

**Writes**

- Hit: write-through = memory at once. Write-back = memory at eviction, needs D.
- Miss: write-allocate = load, then write. No-write-allocate = only memory, so a later read can miss.

**Kinds of misses**

- Compulsory: first use. Otherwise count the different other blocks since the last use. At least as many as there are lines: capacity. Fewer: conflict.
- More lines per set help only against conflict.
- Thrashing: evicted again and again just before use.

**Counting** (array starts at a block boundary, cache empty, no prefetching)

- Miss rate = misses / accesses = 1 - hit rate.
- One pass: stride in bytes / block size, at most 1. The cache size does not matter.
- `a[i] = a[i] + 1`: same misses, twice the accesses, half the rate.
- Second pass over an array: no misses if it all fits.
- Direct-mapped: two arrays collide if their distance is a multiple of the cache size.
- Average access time = hit time + miss rate × miss penalty.

**Paging**

- RAM = cache for the disk. Page = block, frame = line, page fault = miss. Any frame, write-back, handled by the OS.
- TLB = cache for the page table. First the TLB (virtual address), then the cache (physical address).
- All working sets together > RAM: thrashing.

**Real caches and prefetching**

- L1 (instructions and data apart), L2, L3 (shared by the cores).
- Prefetch = load before it is asked for. Too early: pollution. Too late: still waiting. Wrong: wasted traffic.
- Sequential, b + 1. On a miss: every second block still misses. Tagged: only the first one misses.
- Degree K = blocks ahead. Stream buffer = queue beside the cache. Stride: last address + stride, one table line per instruction.
