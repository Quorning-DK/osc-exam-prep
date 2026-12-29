# Making image code fast, explained from scratch

This text is about the theory behind the third lab, prflab. It builds above all on [Locality and caches](05-locality.md) ("the fifth text"), and a little on [C, and how C becomes assembly](02-c.md) ("the second text") and [Concurrency](04-concurrency.md) ("the fourth text"). It starts with a stopwatch. It ends with you looking at a slow loop, naming what makes it slow, and saying what would help.

**Contents**

1. [How fast is fast?](#1-how-fast-is-fast)
2. [The naive rotate, seen from the cache](#2-the-naive-rotate-seen-from-the-cache)
3. [Blocking: work in small squares](#3-blocking-work-in-small-squares)
4. [What the compiler does, and what stops it](#4-what-the-compiler-does-and-what-stops-it)
5. [Improvements by hand](#5-improvements-by-hand)
6. [Averages: do not do the same work twice](#6-averages-do-not-do-the-same-work-twice)
7. [Several instructions at once](#7-several-instructions-at-once)
8. [Several threads](#8-several-threads)
9. [SIMD: several values at once](#9-simd-several-values-at-once)
10. [Putting it together](#10-putting-it-together)
11. [All the rules in short](#all-the-rules-in-short)

**The lab in one line.** Slow, correct functions work on images of N × N pixels. Make them faster *without changing the result*.

**About the examples.** The fast code here is our own: sums, transposes, a 1D average. It is not a solution to the lab. For calculations we use one **example processor**: 64-byte cache lines, an L1 cache of 32 KiB with 8 lines per set, and the instruction times in part 7. Real machines differ. Where we say "measured", it was one computer with gcc 13. Look at the pattern, not at the digits.

---

## 1. How fast is fast?

### Cycles per element

A large image takes longer than a small one. So divide by the number of pixels.

**Rule.**

```text
CPE (cycles per element) = clock cycles / number of elements      lower is better
speedup                  = old time / new time                    higher is better
```

**Example.** A 3 GHz processor has 3 000 000 000 cycles per second. A function needs 12 ms for N = 1000.

1. Cycles: 0.012 × 3 000 000 000 = 36 000 000.
2. Pixels: 1000 × 1000 = 1 000 000.
3. CPE: 36 000 000 / 1 000 000 = **36**.
4. A new version has CPE 9. The speedup is 36 / 9 = **4**.

**Watch out.** Divide by N², not by N.

### One number for several speedups

You measure two image sizes. On one, your code is twice as fast (2). On the other, it is half as fast (0.5). Together you have won nothing. But the ordinary mean says (2 + 0.5) / 2 = 1.25.

**Rule.** The **geometric mean** of n numbers: *multiply* them, and take the n-th root. Here √(2 × 0.5) = √1 = **1**, the honest answer.

**Example.** Speedups 2, 2 and 16. The product is 64. The third root is **4**, because 4 × 4 × 4 = 64. The ordinary mean is 6.7. With the geometric mean, one very good result cannot hide several bad ones so easily.

### Measure first

**Hot code** is the small part of a program where most of the time goes. Usually it is the innermost loop. Find it by measuring (**profiling**), improve it, and measure again.

**Example.** A program takes 100 ms: 80 in `f` and 20 in `g`. Make `f` 4 times faster: 20 + 20 = 40 ms. Make `g` 4 times faster instead: 80 + 5 = 85 ms.

Results depend on:

- **N.** Two images of 32 × 32 pixels with 8 bytes each need 16 KiB, and fit in L1. For N = 1024 they need 16 MiB. A method that wins there can lose for N = 32.
- **The machine:** its caches, cores and instructions.
- **Noise:** other programs run too, so measure several times.

### Check yourself

1. A 2 GHz processor needs 8 ms for N = 1000. What is the CPE? An improved version needs 2.5 ms. What is the speedup?
2. The speedups are 3, 3 and 24. Find both means.

**Answers**

1. 16 000 000 cycles for 1 000 000 pixels: CPE 16. The speedup is 8 / 2.5 = 3.2.
2. Geometric: 3 × 3 × 24 = 216 = 6 × 6 × 6, so 6. Ordinary: 30 / 3 = 10.

---

## 2. The naive rotate, seen from the cache

Rotate this 3 × 3 image by 90 degrees, against the clock:

```text
src:   a b c          dst:   c f i
       d e f                 b e h
       g h i                 a d g
```

The first *row* of src, a b c, becomes the first *column* of dst, from the bottom up. That is the whole problem in one sentence.

```c
#define RIDX(i,j,n) ((i)*(n)+(j))

void naive_rotate(int dim, pixel *src, pixel *dst)
{
    int i, j;
    for (i = 0; i < dim; i++)
        for (j = 0; j < dim; j++)
            dst[RIDX(dim-1-j, i, dim)] = src[RIDX(i, j, dim)];
}
```

An image is one long array, row after row. `RIDX(i,j,n)` is row i, column j: skip i rows, then j pixels. A `pixel` is four `unsigned short` (red, green, blue, alpha), so **8 bytes**.

### Which locality?

Follow the inner loop: i stays, and j grows by 1. For dim = 4 and i = 0, src uses elements 0, 1, 2, 3, and dst uses 12, 8, 4, 0.

| Access | Next step | Locality |
|---|---|---|
| read `src` | the next pixel | **spatial** |
| write `dst` | a whole row back | **neither** |
| `i`, `j` | the same variable | **temporal** |

For the instructions: `i = 0` runs once: neither. `j++` is one small thing, repeated: temporal. The inner loop body is several instructions in a row, repeated: both.

**Watch out.** "dst is an array, so it is spatial" is wrong. Only the *order* of the addresses counts.

### Miss rates

These numbers need some assumptions, so write them down in an exam:

- the image is **large**: the lines of one whole column do not fit in the cache
- both images start at a **line boundary**, and the cache is empty
- there is **no prefetching**, and i, j and dim are in registers
- a write miss loads the line (write-allocate)

Now count. A line holds 64 / 8 = **8 pixels**.

- **src:** one miss, then 7 hits. Miss rate 1/8 = **12.5%**.
- **dst:** each write is on another line. When we come back for the neighbour pixel, one column later, about dim other lines of dst were used. Ours is gone. Miss rate **100%**.
- **Together:** each round has one read and one write, so (1/8 + 1) / 2 = 9/16 = **56.25%**.

For N = 1000, that is 125 000 + 1 000 000 = 1 125 000 misses in 2 000 000 accesses. Our cache simulator gives exactly this number.

**Why "large"?** One column needs one line per row. L1 has 32768 / 64 = 512 lines. For N = 200, the 200 lines of a column stay in the cache, and dst misses only 1/8 too. For N = 1000, they do not fit.

### Swapping the loops

Put j outside and i inside. Now dst moves one pixel at a time: 1/8. But src jumps a whole row: 1. Together again **9/16**.

**Rule.** If one array goes by rows and the other by columns, swapping the loops only *moves* the problem.

**Watch out.** In the fifth text, swapping did help. There, the loop used only one array. (On a real machine, the two orders can differ somewhat, because reads and writes are handled differently.)

### Check yourself

1. A grey image has 1 byte per pixel. What are the miss rates of the naive rotate now, for a large image?
2. `t[j][i] = m[i][j]` with i in the *inner* loop. Which array has stride 1?

**Answers**

1. src 1/64, dst 1. Together (1/64 + 1) / 2 = 65/128, about 51%.
2. `t`, because its last index changes fastest.

---

## 3. Blocking: work in small squares

### The idea

You copy addresses from a phone book into another book that is sorted differently. Each address needs a new page in the second book, and your desk has room for only a few open pages. So take a *small part* that needs only a few pages of both books. Finish it, and then put those pages away for good.

**Blocking** (or **tiling**) cuts the image into small squares, and finishes one square before the next. The same elements are copied. Only the **order** changes.

**Watch out.** "Block" can also mean the 64 bytes that move into the cache. Here, a square is a **tile**, and the 64 bytes are a **line**.

### By hand: a 4 × 4 transpose

A **transpose** makes rows into columns: `t[j][i] = a[i][j]`. It has the same cache problem as a rotation.

`int a[4][4], t[4][4]`. Lines are tiny: 8 bytes, so 2 `int`s. Each row is 2 lines, so a has lines A0 to A7, and t has T0 to T7. The cache is empty and holds **4 lines**. A line may go into any place, and the least recently used one is evicted (LRU).

**Without tiles.** Copy the first row of a. The four values go to four different rows of t:

```text
read   a[0][0]  a[0][1]  a[0][2]  a[0][3]     lines  A0 A0 A1 A1     M H M H
write  t[0][0]  t[1][0]  t[2][0]  t[3][0]     lines  T0 T2 T4 T6     M M M M
```

Next comes `t[0][1]`, on line T0. But four other lines were used since then, so T0 is gone. In this way *every* write misses: 16 misses in t and 8 in a, **24 of 32**.

**With 2 × 2 tiles.** Do the top left tile completely:

| Copy | Line of a | | Line of t | |
|---|---|---|---|---|
| `t[0][0] = a[0][0]` | A0 | **M** | T0 | **M** |
| `t[1][0] = a[0][1]` | A0 | H | T2 | **M** |
| `t[0][1] = a[1][0]` | A2 | **M** | T0 | H |
| `t[1][1] = a[1][1]` | A2 | H | T2 | H |

One tile uses only 4 lines, and they fit. 4 tiles with 4 misses each: **16 of 32**. It cannot be better, because the arrays have 16 lines, and each must be loaded once. Every line is now **used completely before it is evicted**.

### The loops

The two outer loops choose a tile. The two inner loops walk inside it.

```c
#define B 8                                      /* the tile size */

void transpose_tiles(long *a, long *t, int n)
{
    for (int ii = 0; ii < n; ii += B)
        for (int jj = 0; jj < n; jj += B)
            for (int i = ii; i < ii + B && i < n; i++)
                for (int j = jj; j < jj + B && j < n; j++)
                    t[j*n + i] = a[i*n + j];
}
```

**Leftovers.** If n = 20 and B = 8, the tiles start at 0, 8 and 16. The last one would end at 24, outside the array. The tests `i < n` and `j < n` cut it off at 20.

### Choosing the tile size

**Rule.** The lines of one tile, from **both** arrays, must stay in the cache together. And a tile should be at least one line wide.

With 8-byte elements, a line holds 8. A B × B tile has B rows of B / 8 lines in each array, so it needs 2 × B × (B / 8) lines. L1 has 512.

| B | Lines for one tile, both arrays | Fits in 512? |
|---|---|---|
| 8 | 2 × 8 × 1 = 16 | yes |
| 16 | 2 × 16 × 2 = 64 | yes |
| 32 | 2 × 32 × 4 = 256 | yes |
| 64 | 2 × 64 × 8 = 1024 | no |

- **Too large:** lines are evicted before they are finished. The misses come back.
- **Too small:** with B = 4, each line is only half used when we leave the tile. There is also more loop work.

In between, **measure**. (The rule is on the safe side: a slightly larger tile can still work.)

### Why powers of two can be bad

The table counts lines in the *whole* cache. But a line can only go into **one set** (see [Set-associative caches](05-locality.md#9-set-associative-caches)). Our L1 has 32768 / (64 × 8) = **64 sets** with 8 lines each. Go down one column. In which sets do we land?

**N = 1024**, 8-byte elements:

1. One row is 1024 × 8 = 8192 bytes = 8192 / 64 = 128 lines.
2. 128 mod 64 = **0**. One row down is the *same set* again.
3. So a whole column wants one set, with room for 8 lines. The ninth row evicts the first, although the other 63 sets are free. These are **conflict misses**.

**N = 1000:** a row is 8000 bytes = 125 lines, and 125 mod 64 = 61. The rows land in sets 0, 61, 58, 55, ... and spread out over all 64.

**Rule.** If (lines per row) mod (number of sets) = 0, a column falls into a single set. With 64 sets and 64-byte lines, this happens when a row is a multiple of 4096 bytes.

Miss rates of the transpose in our simulator, for all accesses:

| | no tiles | B = 4 | B = 8 | B = 16 | B = 32 |
|---|---|---|---|---|---|
| N = 1000 | 56% | 19% | 12.5% | 12.5% | 12.5% |
| N = 1024 | 56% | 19% | 13% | **56%** | **56%** |

With N = 1024, a tile of 8 rows just fits in the 8 places of a set. With 16 rows, the misses are back, although 64 lines are far fewer than 512. A real machine agreed roughly. For N = 1024, we measured CPE 24 without tiles, 5 with B = 8, and 14 with B = 16 (the larger L2 cache still helps there).

**What helps:** smaller tiles, or a few unused elements at the end of each row (**padding**), if you may choose the layout. With 8 extra elements per row, the simulated rate for B = 16 is 12.5% again.

### Check yourself

1. Why does blocking make a transpose faster, although it copies just as many elements?
2. `int a[8][8], t[8][8]`, 16-byte lines, a cache of 8 lines (LRU, any place). How many misses without tiles? And with 4 × 4 tiles?
3. L1 as above, 8-byte pixels. Is N = 512 a bad size? And N = 520?

**Answers**

1. Each line is used completely while it is in the cache, so there are fewer misses.
2. Each array has 16 lines. Without tiles: 16 in a, and all 64 writes: 80 of 128. With tiles: 4 + 4 lines per tile, which fit. 4 tiles × 8 = 32 of 128.
3. 512 × 8 = 4096 bytes = 64 lines, and 64 mod 64 = 0: bad. 520 × 8 = 4160 bytes = 65 lines, and 65 mod 64 = 1: each row lands in the next set. Good.

---

## 4. What the compiler does, and what stops it

### The levels

| Option | What gcc does, roughly |
|---|---|
| `-O0` (if you say nothing) | almost nothing. Local variables live on the stack, and every use goes to memory |
| `-O1` | simple things: variables in registers, fewer repeated calculations |
| `-O2` | most improvements that do not make the program much larger |
| `-O3` | also those that can: more SIMD (part 9), more copies of loops |

For the loop `s += a[i]`, gcc made 11 instructions per round at `-O0`, and 7 of them used memory. At `-O2` it was 4, and only 1 used memory. So tidying up by hand helps a lot at `-O0`. At `-O2`, much of it is already done.

### The one law

You ask a friend to tidy your kitchen, but "everything must work exactly as before". They see a strange jar, do not know if it is important, and leave it.

**Rule.** The compiler may only make a change if a correct program gives the same result in **every possible case**. If it cannot prove that, it leaves the code alone.

*You* know that src and dst are different images. The compiler does not. Three things stop it most often.

### Blocker 1: aliasing

**Aliasing** means that two pointers lead to the same memory. Here are two ways to add up an array:

```c
void sum_mem(int *a, int n, int *res)
{
    *res = 0;
    for (int i = 0; i < n; i++)
        *res += a[i];
}

void sum_acc(int *a, int n, int *res)
{
    int s = 0;
    for (int i = 0; i < n; i++)
        s += a[i];
    *res = s;
}
```

Do they do the same? Take `int a[3] = {1, 2, 3};`. With a separate result variable, both give 6. But somebody may call them with `res = &a[1]`:

- `sum_mem`: first a[1] = 0. Then a[1] = 0 + 1 = 1. Then a[1] = 1 + a[1] = 2. Then 2 + 3 = **5**.
- `sum_acc`: 1 + 2 + 3 = **6**.

The results differ. So the compiler may not turn the first into the second. It writes to memory in *every* round of `sum_mem`, even at `-O3`. This is the loop at `-O1`:

```asm
.L3:
    movl  (%rax), %ecx      # load a[i]
    addl  %ecx, (%rdx)      # *res += a[i]: memory is read and written
    addq  $4, %rax          # next element
    cmpq  %rsi, %rax
    jne   .L3
```

**Two cures:**

1. A **local accumulator**, as in `sum_acc`. Nobody else can point to it, so it stays in a register.
2. The word **`restrict`**: `int *restrict a, int n, int *restrict res`. It is a *promise* from you: "what I change through this pointer is not reached through any other". With it, gcc moved the write out of the loop.

**Watch out.** Nobody checks `restrict`. If you break the promise, the behaviour is undefined.

### Blocker 2: function calls

```c
for (int i = 0; i < limit(n); i++)
    s += i;
```

`limit(n)` looks the same in every round. Why not call it once? Because it might look like this:

```c
int calls = 0;
int limit(int n) { calls++; return n; }
```

A **side effect** is a change that can be seen outside the function: writing a global variable, printing. Here, `calls` ends as n + 1. If the call moved out of the loop, it would end as 1.

**Rule.** A call may be moved out of a loop if its arguments do not change and the function is **reentrant**. As in the [fourth text](04-concurrency.md#reentrant-functions), this means that it touches **no shared data**. So it changes nothing that others can see, and the same arguments always give the same answer. "It always ends" is not enough.

If the function is in another file, the compiler normally sees only its name, and must fear the worst. *You* can look, and then write `int m = limit(n);` before the loop.

### Blocker 3: the order of floating point

For whole numbers, (a + b) + c is a + (b + c). For [fractions](01-assembly.md#4-fractions-floating-point) it is not always, because every step is rounded to the digits that fit:

```text
(1e20 + -1e20) + 1.0   =   0 + 1.0         =  1
1e20 + (-1e20 + 1.0)   =   1e20 + -1e20    =  0        the 1 was too small to be kept
```

So the compiler keeps your order for `float` and `double`. (The option `-ffast-math` lets it change the order, and the result a little.) This matters in part 7.

**Watch out.** Do not expect the compiler to find a better *method*, to cut your loops into tiles, or to change how your data lies in memory. That part is yours.

### Check yourself

1. `*a = *a * 10; *a += *b;` Both a and b point to a variable that holds 5. What is the result? Why may the compiler not write `*a = *a * 10 + *b;`?
2. When could a compiler move a function call out of a loop: when the function terminates, or when it is reentrant?

**Answers**

1. First 50. Then 50 + 50 = 100, because `*b` is the same variable. The short version gives 50 + 5 = 55.
2. Reentrant. A function that terminates can still have side effects.

---

## 5. Improvements by hand

At `-O2` the compiler does many of these itself, if nothing blocks it. All variables are `int`s, and the arrays do not overlap.

### Code motion

**Rule.** A value that is the same in every round is computed **once, before the loop**.

```c
/* before */                              /* after */
for (int j = 0; j < n; j++)               int *r = a + i*n;
    a[i*n + j] = b[j];                    for (int j = 0; j < n; j++)
                                              r[j] = b[j];
```

n multiplications become one.

### Strength reduction

**Rule.** Replace an expensive operation by a cheap one with the same result. On our example processor, adding takes 1 cycle, multiplying 3, and dividing about 20.

`x * 8` becomes `x << 3`. In a loop, "i times n" becomes "n more than last time". This adds up the diagonal, elements 0, n + 1, 2n + 2, ...:

```c
/* before */                              /* after */
for (int i = 0; i < n; i++)               int k = 0;
    d += a[i*n + i];                      for (int i = 0; i < n; i++) {
                                              d += a[k];
                                              k += n + 1;
                                          }
```

**Watch out.** `x / 8` and `x >> 3` are the same only if x is not negative: -7 / 8 is 0, but -7 >> 3 is -1.

### Common subexpressions

**Rule.** If the same calculation appears several times, do it once and keep the result.

```c
/* before */                              /* after */
s = a[i*n + j] + a[i*n + j + 1]           int k = i*n + j;
  + a[(i+1)*n + j];                       s = a[k] + a[k + 1] + a[k + n];
```

One row down is n elements further: (i+1)×n + j = k + n.

### Inlining

**Rule.** **Inlining** puts the body of a function in the place of the call.

```c
int get(int *m, int n, int i, int j) { return m[i*n + j]; }

/* before */                              /* after */
s += get(m, n, i, j);                     s += m[i*n + j];
```

The call disappears. And now the compiler *sees* `i*n`, and can move it out of the loop. At `-O2`, gcc inlines small functions from the same file by itself. The price: a larger program, which may no longer fit in the instruction cache.

### Unrolling

A loop pays for each round: add 1 to i, test, jump. **Unrolling** does several elements in each round.

```c
int sum4(int *a, int n)
{
    int s = 0, i;
    for (i = 0; i + 3 < n; i += 4)              /* four at a time */
        s = s + a[i] + a[i+1] + a[i+2] + a[i+3];
    for ( ; i < n; i++)                         /* the leftovers */
        s += a[i];
    return s;
}
```

**Example.** n = 10. The first loop runs for i = 0 and i = 4. At i = 8, the test 8 + 3 < 10 is false. The second loop does `a[8]` and `a[9]`.

**Watch out.** With the test `i < n` in the first loop, the round i = 8 would read `a[10]` and `a[11]`, outside the array.

### Moving an if out of a loop

**Rule.** If a condition has the same answer in every round, test it once, and write two loops. This is **loop unswitching**.

```c
/* before */                              /* after */
for (int i = 0; i < n; i++) {             if (invert)
    if (invert)                               for (int i = 0; i < n; i++)
        p[i] = 255 - p[i];                        p[i] = 255 - p[i];
    else                                  else
        p[i] = p[i] / 2;                      for (int i = 0; i < n; i++)
}                                                 p[i] = p[i] / 2;
```

The price is longer code. A condition that depends on i, such as `p[i] > 100`, must stay inside.

### Check yourself

1. Improve this with two changes, and name them: `for (j = 0; j < n; j++) *out += m[i*n + j] * scale(k);`. You know that `scale` is reentrant, and that nothing overlaps.
2. A loop is unrolled by 8, and n = 45. How many rounds does the main loop do, and how many leftovers are there?

**Answers**

1. Code motion: `int f = scale(k); int *r = m + i*n;` before the loop. Local accumulator: `int s = 0;`, then `s += r[j] * f;` in the loop, and `*out += s;` after it.
2. 45 / 8 = 5 rounds, and 5 leftovers.

---

## 6. Averages: do not do the same work twice

**Smoothing** makes an image softer: each new pixel is the average of the 3 × 3 square around the old one. We study the ideas in one dimension, where they are easier to see.

### Windows overlap

For the array 4 8 6 1 5, take the sum of each element and its two neighbours:

```text
a:             4   8   6   1   5
              [4 + 8 + 6]           = 18
                  [8 + 6 + 1]       = 15
                      [6 + 1 + 5]   = 12
```

Two neighbouring windows share two of their three numbers. So do not start again. From 18 to 15: the 1 comes in and the 4 goes out, 18 + 1 - 4 = 15.

**Rule (sliding sum).** New sum = old sum + what comes in - what goes out.

That is 2 operations for *any* width. For 101 numbers, it replaces 100 additions. For 3 numbers, it replaces 2, so nothing is won yet. But in two dimensions there is more to share: 3 × 3 squares next to each other have **6 of their 9** pixels in common.

**Watch out.**

- Do not write the averages into the *same* array. The next window would read new values.
- With `float`, small rounding errors stay in the sum. With whole numbers it is exact.

### Edges are special

The first element has no left neighbour. The simple code asks about this every time:

```c
void avg_slow(int *a, int *out, int n)
{
    for (int i = 0; i < n; i++) {
        int sum = 0, count = 0;
        for (int k = i - 1; k <= i + 1; k++)
            if (k >= 0 && k < n) {              /* asked 3 times for each element */
                sum += a[k];
                count++;
            }
        out[i] = sum / count;
    }
}
```

But only 2 of the n elements are at an edge. So treat them separately, and let the middle run without questions (for n >= 2):

```c
void avg_fast(int *a, int *out, int n)
{
    out[0] = (a[0] + a[1]) / 2;                 /* left edge: 2 values */
    for (int i = 1; i < n - 1; i++)             /* middle: always 3 values */
        out[i] = (a[i-1] + a[i] + a[i+1]) / 3;
    out[n-1] = (a[n-2] + a[n-1]) / 2;           /* right edge */
}
```

In an N × N image, the pixels at the edge have a smaller square:

| Kind | How many | Pixels in the square |
|---|---|---|
| corner | 4 | 4 |
| other edge pixel | 4 × (N - 2) | 6 |
| middle | (N - 2)² | 9 |

For N = 1000, 99.6% are in the middle. Nearly all questions are wasted.

### The sum needs room

Three grey values of 200 have the average 200. But keep the sum in an `unsigned char`, which holds 0 to 255:

```text
200 + 200 + 200 = 600        kept in 8 bits: 600 - 2 × 256 = 88        88 / 3 = 29
```

A light area becomes nearly black.

**Rule.** The type of the *sum* must hold number of values × largest value. For nine 16-bit values: 9 × 65535 = **589 815**. That is too much for 16 bits (65535), and easy for an `int`.

### Division is slow

Divide **once**, at the end. And if the compiler knows the divisor, it avoids the division: for `x / 9`, gcc makes a multiplication and a shift. For `x / count`, it must use the real `idiv`.

So separate edges help twice: no questions, and a **constant** divisor in the middle.

### Check yourself

1. The window sum over 5 elements is 70. The element that goes out is 12, and the one that comes in is 20. What is the new sum?
2. How many corner, edge and middle pixels does a 10 × 10 image have?
3. You add 25 values of type `unsigned char`. Is `unsigned short` enough?

**Answers**

1. 70 + 20 - 12 = 78.
2. 4 corners, 4 × 8 = 32 edge pixels, 8 × 8 = 64 middle pixels. Together 100.
3. Yes. 25 × 255 = 6375, less than 65535.

---

## 7. Several instructions at once

### The laundry

Washing takes one hour, drying one hour, folding one hour. For 4 loads, one after the other, you need 12 hours. But when the first load is in the dryer, the washer is free:

```text
hour:       1     2     3     4     5     6
load 1    wash   dry  fold
load 2          wash   dry  fold
load 3                wash   dry  fold
load 4                      wash   dry  fold
```

Now it is 6 hours. Each load still takes 3.

This is a **pipeline**. The CPU cuts the work on an instruction into steps, such as fetch, decode, execute, memory, write back. While one instruction is executed, the next is decoded, and the one after that is fetched.

**Rule.** k steps and n instructions need **k + (n - 1)** cycles, if nobody must wait. 5 steps and 100 instructions: 104 cycles, not 500.

Modern CPUs also have several "washers", so they start several instructions per cycle. And they run whatever is ready, even if an older instruction still waits. The result stays the same. All this happens inside **one** core, without threads: **instruction-level parallelism**.

### Latency and throughput

- **Latency:** how many cycles until the result of *one* operation can be used. (One load: 3 hours.)
- **Throughput:** how often a *new* one can start. We write it as **cycles per operation**. 0.5 means two per cycle.

This is our example processor:

| Operation | Latency | Throughput (cycles per operation) |
|---|---|---|
| whole number + | 1 | 0.5 |
| whole number × | 3 | 1 |
| whole number / | 20 | 20 |
| `double` + | 3 | 1 |
| `double` × | 5 | 0.5 |

**Watch out.** Some tables give the throughput the other way round, as *operations per cycle*. Then 0.5 becomes 2. Read the heading.

### A chain

You cannot fold what is still wet. If an instruction needs the result of another, it must wait. This is a **data dependency**. Here, each round needs the x from the round before:

```c
for (int i = 0; i < n; i++)
    x = x * a[i];
```

This is a **chain**. For whole numbers, six multiplications need 6 × 3 = 18 cycles, although a new one *could* start in every cycle:

```text
cycle:  1  2  3  4  5  6  7  8  9 10 11 12 13 14 15 16 17 18
        [ a[0] ][ a[1] ][ a[2] ][ a[3] ][ a[4] ][ a[5] ]
```

**Rule.** One chain: CPE = latency. Here 3.

### Several accumulators

Two people count two halves of a pile of coins, and add their results at the end. So make two chains:

```c
long product2(long *a, int n)
{
    long x0 = 1, x1 = 1;
    int i;
    for (i = 0; i + 1 < n; i += 2) {
        x0 = x0 * a[i];                 /* chain 0 */
        x1 = x1 * a[i+1];               /* chain 1, does not need x0 */
    }
    for ( ; i < n; i++)
        x0 = x0 * a[i];
    return x0 * x1;                     /* put them together */
}
```

```text
cycle:     1  2  3  4  5  6  7  8  9 10
chain 0:   [ a[0] ][ a[2] ][ a[4] ]
chain 1:      [ a[1] ][ a[3] ][ a[5] ]
```

10 cycles instead of 18, plus one last multiplication. For a long array, the CPE is 3 / 2 = 1.5. With three chains, a new multiplication starts in every cycle, and a fourth chain brings nothing. This is the **throughput limit**.

**Rule.**

```text
CPE           = the larger one of   latency / number of chains   and   throughput
useful chains = latency / throughput
```

**Example.** `double` ×, with latency 5 and throughput 0.5. Useful chains: 5 / 0.5 = 10.

| Chains | Latency / chains | Throughput | CPE |
|---|---|---|---|
| 1 | 5 | 0.5 | **5** |
| 2 | 2.5 | 0.5 | **2.5** |
| 10 | 0.5 | 0.5 | **0.5** |

### Unrolling alone is not enough

Unroll by 2, with only one variable:

```c
x = (x * a[i]) * a[i+1];                x = x * (a[i] * a[i+1]);
```

- **Left:** both multiplications wait for x. It is still one long chain: CPE = latency.
- **Right:** `a[i] * a[i+1]` does not need x, so it can be done early. Only *one* multiplication per round is in the chain: CPE = latency / 2.

Moving the brackets like this is called **reassociation**. We measured it for `double`. The left version was as slow as the plain loop. The right one, and two accumulators, were about 2 times faster.

**Watch out.** For `double`, both tricks change the order, so the last digits can change (part 4). That is why the compiler does not do it by itself. For whole numbers, the result is the same.

### Too many variables: spilling

x86-64 has 16 general registers, and 16 for fractions and SIMD (more on some CPUs). If a loop needs more values at once, some must live on the stack, and are loaded and stored again and again. This is **register spilling**. When we compiled a loop with 20 `double` accumulators at `-O1`, five of them went to the stack.

### Branches: guessing the way

The pipeline must fetch the next instruction *before* the `if` has been decided. So the CPU **guesses** from what happened before. This is **branch prediction**.

- **Right guess:** almost free. The jump at the end of a loop is easy: "back again".
- **Wrong guess** (**misprediction**): the work that was started is thrown away. On our example processor, this costs 15 cycles.

**Rule.** Extra cycles per element = share of wrong guesses × cost of one. For a test on random data, half of the guesses are wrong: 0.5 × 15 = **7.5**.

**Branch-free code** computes instead of jumping. Add up only the bright pixels:

```c
/* before: a branch */                    /* after: branch-free */
if (p[i] >= 128)                          int keep = -(p[i] >= 128);
    s += p[i];                            s += p[i] & keep;
```

A comparison gives 1 or 0, so `keep` is -1 or 0. In bits, -1 is all ones. So `p[i] & keep` is p[i] itself, or 0. No jump, no guess. The compiler can do the same with [`cmov`](02-c.md#cmov-choose-without-a-jump), and gcc did so here at `-O2`.

When we forced a real jump, random pixels had a CPE of about 13. *Sorted* pixels, which are easy to guess, had 1. The branch-free version had 1 for both.

**Watch out.** Branch-free is not always better, because it does the work every time. If the guess is nearly always right, the `if` is fine.

### Check yourself

1. Whole number ×: what is the CPE of a product with 1, 2, 3 and 6 accumulators?
2. Somebody unrolls a product by 4 as `x = x * a[i] * a[i+1] * a[i+2] * a[i+3];` and is disappointed. Why?
3. A branch is wrong in 10% of the cases. What does it cost per element on our example processor?

**Answers**

1. 3, 1.5, 1 and 1. From 3 on, the throughput is the limit.
2. C works from left to right: `(((x * a[i]) * a[i+1]) * ...`. It is still one chain.
3. 0.1 × 15 = 1.5 cycles.

---

## 8. Several threads

### Bands

Four painters paint a fence. Give each one a quarter of it, and they never have to talk. An image works the same way. Cut the rows into **bands**, one for each thread. This one makes its band darker:

```c
struct band { unsigned char *p; int n, from, to; };

void *darken_band(void *arg)
{
    struct band *b = arg;
    for (int i = b->from; i < b->to; i++)
        for (int j = 0; j < b->n; j++)
            b->p[i * b->n + j] /= 2;
    return NULL;
}
```

**Rule.** With n rows and T threads, thread k takes the rows from `k*n/T` up to, but not including, `(k+1)*n/T`. For 10 rows and 4 threads: 0-1, 2-4, 5-6, 7-9.

**Watch out.** Multiply **before** you divide. With `k*(n/T)`, each thread gets 10 / 4 = 2 rows, and rows 8 and 9 are lost.

Create, join and the struct work as in the [fourth text](04-concurrency.md#passing-arguments).

**Do we need a lock?** A [race](04-concurrency.md#7-races) needs shared data that at least one thread *writes*, with no forced order. If the threads only read the input, and each output pixel is written by one thread, there is no race, and **no lock is needed**. Work that splits so easily is called **embarrassingly parallel**.

### Amdahl's law

A meal takes 60 minutes: 15 for shopping, 45 for cooking. Only the cooking can be shared. With 3 cooks: 15 + 45/3 = 30 minutes. Three times as many cooks, but only twice as fast. And the 15 minutes for shopping always stay.

**Rule (Amdahl's law).** P is the share of the *time* that can run in parallel, and c is the number of cores.

```text
speedup = 1 / ((1 - P) + P / c)              limit for very many cores = 1 / (1 - P)
```

| Cores | P = 0.8 | P = 0.95 |
|---|---|---|
| 2 | 1.67 | 1.90 |
| 4 | 1 / (0.2 + 0.2) = 2.5 | 3.48 |
| 8 | 3.33 | 5.93 |
| no limit | **5** | **20** |

**Example, in minutes.** A program takes 12 minutes on one core, and P = 0.75.

1. The serial part is 3 minutes, the parallel part 9.
2. On 2 cores: 3 + 9 / 2 = **7.5 minutes**.
3. Now the serial part is improved to 1 minute: 1 + 9 / 2 = **5.5 minutes**.

**Watch out.** In step 3, do not use P = 0.75 again. The share has changed, but the 9 minutes have not. When a question gives minutes, calculate in minutes.

### What else limits the speedup

**Creating threads costs time.** Say 20 microseconds (µs) for each, one after the other. We use 4 threads.

- Small image, 100 µs of work: 4 × 20 + 100/4 = **105 µs**. Slower than without threads!
- Large image, 10 000 µs of work: 80 + 2500 = **2580 µs**. Speedup 3.9.

**More threads than cores.** 4 cores run 4 threads at a time. With 16 threads that only compute, the others wait for their turn, and you pay for creating and switching.

**One road to memory.** All cores share the way to RAM. What it can deliver per second is the **memory bandwidth**. If RAM delivers 20 GB per second, and one core running our loop uses 8, then 20 / 8 = 2.5 cores fill the road. Eight cores are still only about 2.5 times faster. So first improve the cache behaviour, *then* add threads.

**Load balance.** Everybody waits for the slowest thread. If three threads need 2, 2 and 6 ms, the join is done after 6 ms. In simple image loops each row costs the same, so equal bands are fine.

### False sharing

Two people write in one notebook, each on their own half of the page. There is only one notebook, so they pass it back and forth. The notebook is a cache line. Before a core can write to a line, the copies in the other cores must be made invalid. This always happens for the **whole line**.

**Rule.** **False sharing:** threads write to *different* variables that lie in the *same* line. The line moves back and forth between the cores. It costs **time**. It does **not** give wrong results.

**Example.** `int t[1024][16]` starts at a line boundary. A row has 16 × 4 = 64 bytes, exactly one line. Four threads change all elements, many times:

```text
4 columns each:   | 0 0 0 0 | 1 1 1 1 | 2 2 2 2 | 3 3 3 3 |     every line has 4 writers
256 rows each:    | 0 0 0 0   0 0 0 0   0 0 0 0   0 0 0 0 |     every line has 1 writer
```

We measured (every write forced to memory) about 3 ms by rows and 21 ms by columns. Was it really the sharing? When each thread used the same columns, but in an array of its own, it was 3 ms again. All results were correct.

**When does it show?** Only if several cores write to the same line *often* and *at the same time*. Another test makes this clear: four threads count in `long count[4]`, 32 bytes on one line.

- With atomic additions, this took about **15 times** as long as with 64 bytes between the counters.
- With ordinary `count[k]++`, we saw **no clear difference**. A core can collect many writes to the same place before it needs the line. The compiler may even keep the counter in a register.

So in an exam, name the risk: "different variables, same line, frequent writes". In practice, measure.

**What helps:**

- Give each thread whole *rows* of the **output**. Then at most the line at the border of two bands is shared. Wide bands of columns share only border lines too, but in *every* row.
- Count in a **local variable**, and store it once at the end.
- Leave unused bytes, so that each thread has lines of its own.

**Watch out.** False sharing is not a race, and a mutex does not help against it. Lines that are only *read* can be in all caches at once, without any problem.

### Check yourself

1. P = 0.9. What is the speedup with 3 cores, and what is the limit?
2. A program takes 20 minutes on one core, and 60% can run in parallel. How long does it take on 3 cores?
3. `long c[16]` starts at a line boundary. Thread A writes `c[7]` all the time, and thread B writes `c[8]`. Is there false sharing?

**Answers**

1. 1 / (0.1 + 0.3) = 2.5. The limit is 1 / 0.1 = 10.
2. 8 + 12 / 3 = 12 minutes.
3. No. A line holds 8 `long`s: `c[0]` to `c[7]`, then `c[8]` to `c[15]`.

---

## 9. SIMD: several values at once

### Lanes

A wide stamp prints on 8 letters with one movement. **SIMD** = **s**ingle **i**nstruction, **m**ultiple **d**ata: one instruction does the same operation on several values. They sit side by side in a wide register. Each place is called a **lane**.

```text
  a:   |  1 |  2 |  3 |  4 |
  b:   | 10 | 20 | 30 | 40 |
  a+b: | 11 | 22 | 33 | 44 |        one instruction, four additions
```

**Rule.** Number of lanes = register bits / bits per value.

| Type | Bits | `%xmm0`: 128 bits (SSE) | `%ymm0`: 256 bits (AVX) |
|---|---|---|---|
| `char` | 8 | 16 | 32 |
| `short` | 16 | 8 | 16 |
| `int`, `float` | 32 | 4 | 8 |
| `double` | 64 | 2 | 4 |
| our pixel | 64 | 2 | 4 |

Whole-number operations on 256 bits need **AVX2**.

### Reading the names

In C, you use **intrinsics**: they look like functions, but each becomes about one instruction.

**Rule.** The name has three parts: `_mm256` _ `add` _ `epi32`.

| Part | Examples |
|---|---|
| register size | `_mm` = 128 bits, `_mm256` = 256 bits |
| operation | `add`, `mul`, `loadu`, `storeu`, `set1`, `unpacklo` |
| kind of value | `epi8`, `epi16`, `epi32` = signed whole numbers; `epu8`, `epu16` = unsigned; `ps` = `float`; `pd` = `double`; `si256` = just 256 bits |

So `_mm256_mul_ps` multiplies 8 `float`s. The register types are `__m256i` (whole numbers), `__m256` (`float`) and `__m256d` (`double`).

### Load, compute, store, leftovers

Make a grey image brighter, one byte per pixel:

```c
#include <immintrin.h>

void brighten(unsigned char *p, int n, unsigned char k)
{
    __m256i add = _mm256_set1_epi8((char)k);              /* k in all 32 lanes */
    int i;
    for (i = 0; i + 31 < n; i += 32) {
        __m256i v = _mm256_loadu_si256((__m256i *)(p + i));
        v = _mm256_adds_epu8(v, add);                     /* 32 additions */
        _mm256_storeu_si256((__m256i *)(p + i), v);
    }
    for ( ; i < n; i++) {                                 /* leftovers, one by one */
        int s = p[i] + k;
        p[i] = s > 255 ? 255 : s;
    }
}
```

It has the same shape as unrolling. For n = 100: 3 rounds of 32, and 4 leftovers.

- **`set1`** puts one value into every lane.
- The **`u`** in `loadu` means **unaligned**: any address is allowed. `_mm256_load_si256`, without u, needs an address that is a multiple of 32. Otherwise the program can crash.
- The **`s`** in `adds` means **saturating**: 200 + 100 = 300 does not fit in a byte, so it stops at the largest value, **255**. Plain `_mm256_add_epi8` wraps around: 300 - 256 = **44**, and a bright pixel becomes dark. (A carry never goes to the next lane.)

### Widening with unpack

300 × 300 = 90 000 does not fit in 16 bits. So before calculating, we often need wider lanes. That costs lanes: 16 values of 16 bits become 2 registers with 8 values of 32 bits.

**Unpack** mixes two registers like a zip: one from the first, one from the second, and so on. **unpacklo** takes the low halves, **unpackhi** the high halves. `_mm_unpacklo_epi16`, with lane 0 on the left:

```text
a:            10  20  30  40  50  60  70  80
b:             1   2   3   4   5   6   7   8

unpacklo:     10   1  20   2  30   3  40   4
unpackhi:     50   5  60   6  70   7  80   8
```

Now take b = all zeros. Each value is followed by 16 zero bits. In little-endian order, that is the same number as a **32-bit** value:

```text
unpacklo(a, zero):    10 0 | 20 0 | 30 0 | 40 0      =   four 32-bit numbers: 10  20  30  40
```

**Rule.** Unpacking with zero as the *second* register makes *unsigned* values twice as wide.

**Example, from a past exam.** `VPUNPCKLBW ymm0, ymm1, ymm2` unpacks low **b**ytes into 16-bit **w**ords. ymm1 is all `AA`, ymm2 all `BB`. What are the last two bytes of ymm0, in hex?

1. This is Intel's order: the result is on the left. (In AT&T: `vpunpcklbw %ymm2, %ymm1, %ymm0`.)
2. The lowest byte comes from the *first* source, ymm1: `AA`. The next one comes from ymm2: `BB`.
3. In a hex number, the lowest byte stands on the **right**: `...BBAABBAA`.
4. The last two bytes are **`BBAA`**.

**Watch out.** With 256 bits, unpack works on each 128-bit half **separately**. For a = 0, 1, ... 15 and b = zero, `_mm256_unpacklo_epi16` gives 0 1 2 3 **8 9 10 11** as 32-bit values, not 0 to 7.

### Narrowing with pack

After calculating, the results must go back into small lanes. **Pack** takes two registers with wide values, and makes one with narrow values. It saturates:

| 32-bit value | `packus_epi32` (to unsigned 16) | `packs_epi32` (to signed 16) |
|---|---|---|
| 300 | 300 | 300 |
| 40 000 | 40 000 | **32 767** |
| 70 000 | **65 535** | **32 767** |
| -5 | **0** | -5 |

Colours that are `unsigned short` need `packus`. Pack also works on each half separately. So unpacklo and unpackhi, then pack, bring all 16 values back in the right order.

### Blending: the calculation

Lay a half-transparent picture S over a background B. **α** (alpha) says how strong S is: 0 = invisible, 1 = covers everything.

**Rule.** For each colour: D = α × S + (1 - α) × B.

**With `float`.** α = 0.25, S = 1000, B = 200: 0.25 × 1000 + 0.75 × 200 = 250 + 150 = **400**. In SIMD, 16-bit colours must first become 32-bit whole numbers and then `float`s. So only 8 colours fit in 256 bits (2 pixels), not 16.

**In fixed point.** Write α as a whole number of 256ths: 0.25 = **64** / 256. Then 1 - α is 192 / 256.

```text
D = (64 × 1000 + 192 × 200) / 256 = 102 400 / 256 = 400
```

Dividing by 256 is a shift: `>> 8`. No fractions are needed. But 102 400 does not fit in 16 bits, so this needs 32-bit lanes too. And not every α is exact: 0.3 × 256 = 76.8 becomes 77, so D can be slightly off.

**Watch out.** The rounding must stay the same as in the C code. A C cast from `float` to `int` cuts off: 2.7 becomes 2. `_mm256_cvttps_epi32` (with an extra **t**, *truncate*) does the same. `_mm256_cvtps_epi32` rounds: 2.7 becomes 3.

### Data side by side

SIMD loads *neighbours* from memory. So neighbours should need the same work. We want to change only the **red** values:

```text
array of structs (AoS):   r g b a  r g b a ...     struct { unsigned short r, g, b, a; } p[N];
struct of arrays (SoA):   r r r ... g g g ...      struct { unsigned short r[N], g[N], b[N], a[N]; } q;
```

| Changing only red | AoS | SoA |
|---|---|---|
| useful lanes of 16 | 4 | 16 |
| new cache lines per pixel | 8 / 64 = 1/8 | 2 / 64 = 1/32 |

**Watch out.** AoS is not always bad. If all four colours get the same operation, every lane is useful.

### The compiler, and threads

At `-O3`, gcc makes SIMD code for simple loops by itself (**auto-vectorization**). It did so for `sum_acc` from part 4. It did not for `sum_mem` (aliasing), nor for a product of `double`s (order). The blockers are the same.

A sum has a chain, but lanes must be independent. So keep one partial sum in each lane, and add the lanes at the end: "several accumulators" again.

**Threads and SIMD together.** SIMD works inside one core, and threads use several cores. So the gains multiply: 4 cores with 8 lanes are *at most* 4 × 8 = 32 times faster. In practice it is less, because of widening and packing, Amdahl's law and the shared memory.

### Check yourself

1. How many `float`s fit in 128 bits? How many `unsigned short`s in 256?
2. a = 1 2 3 4 5 6 7 8, b = 9 9 9 9 0 0 0 0 (16-bit lanes, lane 0 first). What is `_mm_unpackhi_epi16(a, b)`?
3. Unsigned bytes: 250 + 10, wrapping and saturating?
4. α = 0.75, S = 800, B = 400. Calculate D with fractions, and in fixed point with 256ths.

**Answers**

1. 4, and 16.
2. 5 0 6 0 7 0 8 0. (As 32-bit values: 5 6 7 8.)
3. 260 - 256 = 4. Saturating: 255.
4. 600 + 100 = 700. Fixed point: (192 × 800 + 64 × 400) / 256 = 179 200 / 256 = 700.

---

## 10. Putting it together

### Which cure for which problem?

| What makes it slow | What helps | What does not help |
|---|---|---|
| one array read by columns | swap the loops | more accumulators |
| one array by rows, the other by columns | blocking | swapping the loops |
| rows of a multiple of 4096 bytes (conflicts) | smaller tiles, padding | larger tiles |
| the same value computed in every round | code motion, common subexpressions | |
| a write in every round (aliasing) | local accumulator, `restrict` | `-O3` alone |
| overlapping windows added up again | sliding sum, keeping partial sums | |
| questions about edges for every pixel | separate code for edges and middle | |
| a chain of dependent operations | several accumulators, reassociation | unrolling alone |
| an `if` on random data | branch-free code | |
| one core is fully busy | SIMD, threads | |
| waiting for memory | better locality | more threads |
| small image, slow with threads | fewer threads, or none | a mutex |
| threads often write to the same line | whole rows of the output, local variables | a mutex |

**Method** for "why is this slow?". Go through the inner loop:

1. **Memory:** what is the stride of *every* array?
2. **Work:** what is computed again, although it does not change?
3. **Blockers:** pointers that might overlap, or calls?
4. **Chains and branches:** does a round need the last one? Can the `if` be guessed?
5. **Parallel:** are the parts independent?

After every change, measure, and check that the result is still **the same**.

### Mixed questions

1. A transpose with B = 16 is fast for N = 1000 and slow for N = 1024. The elements have 8 bytes, and L1 has 64 sets, 8 lines per set and 64-byte lines. Explain with numbers.
2. A loop runs over a large image of 4-byte `int`s: `for (j...) for (i...) s += m[i*n + j];`. Lines have 64 bytes. What is the miss rate? Name two improvements.
3. What is the CPE of an `int` sum and of a `double` sum on our example processor, with one accumulator and with 4?
4. A program takes 40 s, and 30 s of it is one loop. You make the loop 3 times faster with SIMD, and then run it on 2 cores. How long does the program take?
5. Two threads fill the left and the right half of an image of 1-byte pixels, with N = 100. Each pixel is written by only one thread. Is the result correct? What can be slow?
6. A program takes 100 ms, and 90 ms of it can run in parallel. You use 4 threads on 4 cores, and each thread costs 1 ms extra. What is the speedup?
7. True or false: (a) Blocking reduces the number of memory accesses. (b) SIMD needs several cores.

**Answers**

1. N = 1024: a row is 128 lines, and 128 mod 64 = 0. All 16 rows of a tile need the same set, which has only 8 places: conflict misses. N = 1000: 125 lines per row, and 125 mod 64 = 61, so the rows are spread out.
2. Each step jumps a whole row: miss rate 1. Swap the loops: 4/64 = 1/16. Then several accumulators, SIMD, or threads.
3. One: `int` 1, `double` 3. Four: `int` the larger one of 1/4 and 0.5 = 0.5, `double` the larger one of 3/4 and 1 = 1.
4. 10 s stay. The loop: 30 / 3 = 10, on 2 cores 5. Together 15 s.
5. It is correct: there is no race. But half a row has only 50 bytes, less than a line. So every line holds pixels of both halves, and false sharing is possible. Top and bottom halves are better.
6. 10 + 90 / 4 + 4 × 1 = 36.5 ms. The speedup is 100 / 36.5 = 2.7.
7. Both false. (a) It reduces misses. (b) It works inside one core.

---

## All the rules in short

**Measuring**

- CPE = cycles / N². Lower is better. Speedup = old / new. Higher is better.
- Geometric mean: n-th root of the product.
- Measure first. Results depend on N and on the machine.

**Naive rotate** (8-byte pixels, 64-byte lines, large image, aligned lines, no prefetching)

- src: spatial, 1/8. dst: neither, 1. Together 9/16 = 56.25%. `i`: temporal.
- `i = 0`: neither. `j++`: temporal. Loop body: both.
- Swapping the loops only moves the problem.

**Blocking**

- Finish one B × B tile before the next. The same accesses, fewer misses: each line is used completely.
- Two outer loops with step B, two inner loops inside the tile, with tests for the leftovers.
- Lines for one tile = 2 × B × (B × element size / line size). They must fit. Too small: half-used lines.
- (Lines per row) mod (number of sets) = 0: a column falls into one set, conflict misses. Smaller tiles or padding.

**The compiler**

- Same result in every possible case. Blockers: aliasing, function calls, floating point order.
- Aliasing: two pointers to the same memory. Cure: local accumulator, or `restrict` (a promise, not checked).
- A call may leave the loop if the arguments stay the same and the function is reentrant (touches no shared data).

**By hand**

| Name | Idea |
|---|---|
| code motion | compute it once, before the loop |
| strength reduction | cheap operation for an expensive one: `+ n` for `i * n` |
| common subexpression | compute it once, use it several times |
| inlining | the body in place of the call |
| unrolling | k elements per round: `i + k - 1 < n`, then a loop for the leftovers |
| accumulator | add up in a local variable, store once |
| unswitching | an `if` with a fixed answer goes outside the loop |

**Averages**

- Sliding sum: + what comes in, - what goes out. 3 × 3 squares side by side share 6 of 9.
- Edges and middle separately. Corner 4 pixels, edge 6, middle 9.
- The sum needs room: 9 × 65535 = 589 815. A constant divisor is cheaper than a variable.

**Inside one core**

- Pipeline: k + (n - 1) cycles. Latency = until the result is ready. Throughput = how often a new one starts.
- CPE = the larger one of latency / chains and throughput (cycles per operation). Useful chains = latency / throughput.
- `(x * a) * b`: one chain. `x * (a * b)`: half as long. Unrolling alone does not break a chain.
- `double`: another order can change the last digits, so the compiler does not do it.
- Too many variables: spilling to the stack.
- Branch: share of wrong guesses × cost. Branch-free: `x & -(condition)`, `cmov`.

**Threads**

- Rows from `k*n/T` to `(k+1)*n/T`. Input only read, each output pixel written by one thread: no lock.
- Amdahl: 1 / ((1 - P) + P / c). Limit 1 / (1 - P). In minutes: serial + parallel / c.
- Limits: creating threads, number of cores, memory bandwidth, the slowest thread.
- False sharing: different variables, same line, frequent writes. Right result, but slow. Race: wrong result.
- Cures: cut the output by rows, use local variables, leave space.

**SIMD**

- Lanes = register bits / value bits. 256 bits: 32 `char`, 16 `short`, 8 `int` or `float`, 4 `double`, 4 pixels.
- `_mm256_add_epi16`: size, operation, kind of value. `loadu` = any address. `set1` = the same value everywhere.
- unpacklo: a0 b0 a1 b1 ... from the low halves. With zero second: twice as wide (unsigned). AA and BB give ...`BBAA`.
- pack: narrow again, saturating. `packus` to unsigned. 256-bit unpack and pack work on each 128-bit half.
- `add` wraps around, `adds` saturates.
- Blend: D = α × S + (1 - α) × B. Fixed point: (A × S + (256 - A) × B) >> 8, with A = α × 256.
- Only one colour changes: SoA. All colours alike: AoS is fine. Cores × lanes is the upper limit.
