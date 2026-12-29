# Code optimization, explained from scratch

This text is about what an **optimizing compiler** does to make a correct program faster, where it stops, and the work it leaves for you. It builds on [C, and how C becomes assembly](02-c.md) ("the second text"), [Locality and caches](05-locality.md) ("the fifth text") and [Parallelism in hardware](06-parallelism.md) ("the sixth text"). The lab text [Making image code fast](lab-3-prflab.md) ("the prflab text") already does the *measuring* side in depth — cycles per element, blocking, accumulators, reassociation, SIMD, false sharing, Amdahl's law — so here we take the **compiler's** side: which rewrites are allowed, which it does for you, and which only you can do. Where an earlier text explains something, this one links and goes further.

All assembly is AT&T syntax, compiled with `gcc 13` and read back from the disassembly. Timings and sizes are rough and machine-dependent.

**Contents**

1. [The one law, and the optimization levels](#1-the-one-law-and-the-optimization-levels)
2. [The basic clean-ups](#2-the-basic-clean-ups)
3. [Moving code around](#3-moving-code-around)
4. [Loop transformations](#4-loop-transformations)
5. [Inlining](#5-inlining)
6. [What stops the compiler: the blockers](#6-what-stops-the-compiler-the-blockers)
7. [What compilers cannot do](#7-what-compilers-cannot-do)
8. [Branch-free code](#8-branch-free-code)
9. [Latency and throughput](#9-latency-and-throughput)
10. [Laying out data for speed](#10-laying-out-data-for-speed)
11. [Finding the hot code](#11-finding-the-hot-code)
12. [The order of work](#12-the-order-of-work)
13. [Worked exam questions](#13-worked-exam-questions)
14. [All the rules in short](#all-the-rules-in-short)

---

## 1. The one law, and the optimization levels

### The one law

You write C for people to read; the processor runs machine code. The compiler translates between them, and on the way it may **rewrite** your code so it runs faster or smaller — as long as the program still *behaves* the same. This is **optimization**: not magic, but a set of small, safe swaps applied again and again until nothing more changes. The prflab text pictures it as a cautious friend who leaves a jar alone when unsure it is empty ([What the compiler does](lab-3-prflab.md#4-what-the-compiler-does-and-what-stops-it)).

**Rule (the one law).** The compiler may make a change only if a correct program gives the **same observable result in every possible case**. If it cannot *prove* that, it keeps your code as it is.

"Observable" means what the outside world can see: the output, the values written to memory, the files touched. It does *not* include how many instructions ran or in what order, so those are free to change.

The word "prove" is the catch. *You* often know more than the compiler can prove: that two arrays never overlap, that a string's length does not change inside a loop. The compiler sees only the text in front of it and must assume the worst case the rules of C allow. Most of this text lives in that gap.

### The levels: -O0 to -O3

You turn optimization on with a flag to `gcc`.

| Flag | What gcc does, roughly |
|---|---|
| `-O0` (the default) | almost nothing. Every variable lives on the stack; every use reads and writes memory. Easy to debug. |
| `-O1` | the cheap wins: keep variables in registers, drop obviously repeated work. |
| `-O2` | most rewrites that do not make the program much bigger. The usual choice for release builds. |
| `-O3` | also the ones that *can* grow the code: more vectorization (SIMD), more loop copies. |

(There is also `-Os` for size and `-Ofast`; for this course know `-O0`, `-O2`, `-O3`.) The jump from `-O0` to `-O1` is the big one: for `s += a[i]`, the prflab text measured 11 instructions per round at `-O0` (7 touching memory) against 4 (1 memory access) at `-O2`. So hand-tidying helps enormously at `-O0` and much less at `-O2`.

### Undefined behaviour can change the answer per level

Here the one law bites back. C has **undefined behaviour** (UB): things a correct program must never do — **signed** integer overflow, reading past an array, using an uninitialised value (see [Undefined behaviour](02-c.md#undefined-behaviour) in the second text). The standard lets the compiler *assume UB never happens*. So it may reason "signed overflow is impossible, therefore `a + 1` is always greater than `a`," and replace the test with `1`.

```c
int check(int a) { return (a + 1) > a; }   /* UB when a == INT_MAX */
```

Because it is *allowed* to assume overflow cannot happen, it folds the body to `return 1`. That freedom — each compiler, level and flag may take it or not — is exactly why the answer can differ.

**What we actually measured.** The clean "0 at `-O0`, 1 at `-O2`" story is a myth here. On `gcc 13`, `check` folds to `1` at *every* level — even `-O0` emits `movl $1, %eax; ret`, returning 1 without ever adding. The only way to get `0` is to *forbid* the assumption: `-fwrapv` *defines* signed overflow as wrap-around, so the compiler must keep the real comparison:

```asm
check:                      # gcc -O2 -fwrapv:
    xorl    %eax, %eax
    cmpl    $2147483647, %edi   # a == INT_MAX ?
    setne   %al                 # return a != INT_MAX
    ret
```

So `check(INT_MAX)` printed `1` at every level, and `0` only with `-fwrapv`. Same source, different flag, different answer — and *neither is wrong*, because the program broke the rules, so any answer is "correct". The *unsigned* version `(a + 1u) > a` is **defined** to wrap, so there the compiler must keep the real comparison.

**Rule.** With UB the result can depend on the level or flags. The lesson is not "pick the right level"; it is **do not write UB**. If you need wrap-around, ask for it (`unsigned`, or `-fwrapv`). To test for overflow, compare *before* it happens: `a > INT_MAX - 1`, not `a + 1 > a`.

**Watch out.** A program that "works at `-O0` but breaks at `-O2`" almost always has UB. The bug was there all along; `-O2` only exposed it.

### Check yourself

1. Give the one-sentence law that decides every optimization.
2. Why does hand-optimizing a loop help far more at `-O0` than at `-O2`?
3. A program prints the right answer at `-O0` and the wrong one at `-O2`. Most likely cause, and is it the optimizer's fault?

**Answers**

1. A correct program must give the same observable result in every possible case; if the compiler cannot prove that, it leaves the code alone. 2. At `-O0` everything goes through memory and nothing is cleaned up; at `-O2` the compiler has already done it. 3. Undefined behaviour — not the optimizer's fault: UB lets it assume the bad case never happens, so the answer may change between levels or flags.

---

## 2. The basic clean-ups

The small, local swaps the compiler makes everywhere. Each has a name the exam expects, a rule, a before/after, and a slip students make.

### Macro expansion is not an optimization

Before the compiler proper starts, the **preprocessor** pastes text: `#define` means "wherever you wrote this name, read that." Blind copy-paste, no proving, at every level including `-O0`.

```c
#define SQ(x) ((x) * (x))
y = SQ(a + 1);        /* becomes */   y = ((a + 1) * (a + 1));
```

**Watch out.** It is listed only because students mix it up with constant folding — it is *not* an optimization. Drop the inner parentheses, `#define SQ(x) x*x`, and `SQ(a + 1)` expands to `a + 1*a + 1`: the macro does not understand precedence. It can even make code slower: `SQ(f())` becomes `f()*f()`, two calls.

### Constant folding: do the sums now

**Rule.** An expression built only of **constants** is computed at compile time and replaced by the result.

```c
int secs = 7 * 24 * 60 * 60;    /* becomes */   int secs = 604800;
```

Why make the machine multiply the same numbers every run when the compiler can do it once? **Watch out:** folding stops at anything that is not a constant — `60 * 60 * get()` cannot be folded, because `get()` is a call.

### Constant propagation: carry a known value forward

**Rule.** If a *variable* has a known fixed value at some point, the compiler substitutes that value there.

```c
int debug = 0;                  int debug = 0;
...                     ->      ...
if (debug) log(x);              if (0) log(x);
```

Propagation turns a *variable* into a constant, which lets folding fire, which may uncover another known value — the two take turns. **Watch out:** exams test the difference — `5 - 5 → 0` is **folding** (an expression of constants); `debug → 0` is **propagation** (a known variable).

### Dead-code elimination: remove what cannot matter

**Rule.** Code whose result is **never used**, and code that can **never run**, is removed (found by data-flow analysis).

```c
if (0) log(x);          /* unreachable: gone */
int t = a + 99;         /* t never read: gone */
```

If nobody will ever look at a value, computing it is wasted work. **Watch out:** a `volatile` variable can *not* be removed — `volatile` (see [the second text](02-c.md#volatile)) forces every read and write to really happen, so the compiler leaves device registers and flags alone.

### Strength reduction: cheaper operation, same result

**Rule.** Swap a slow operation for a fast one with the identical answer. On a typical processor add costs ~1 cycle, multiply ~3, divide ~20.

```c
2 * x      ->   x + x   or   x << 1
x * 8      ->   x << 3                /* multiply by a power of two -> shift */
```

So far so simple. But the single most common mistake here is **assuming a signed divide is a plain shift.** It is not: the valid swaps hold only for **unsigned** values by **powers of two** — compiled (gcc `-O2`) to clean one-instruction swaps:

```asm
udiv:   shrl  $3, %eax               # unsigned x / 8  -> logical shift right
umod:   andl  $7, %eax               # unsigned x % 8  -> mask low 3 bits
umul:   leal  0(,%rdi,8), %eax       # unsigned x * 8  -> shift via lea
```

For **signed** `int`, the two do *not* agree: C division truncates **toward zero** (`-7 / 8 == 0`), but an arithmetic right shift rounds **toward minus infinity** (`-7 >> 3 == -1`; we also checked `-5/2 = -2` but `-5>>1 = -3`). So for signed `x / 8` the compiler does **not** emit a bare shift; it first biases negatives, then shifts:

```asm
sdiv:                                # int x / 8, gcc -O2
    testl   %edi, %edi
    leal    7(%rdi), %eax            # tmp = x + 7
    cmovns  %edi, %eax               # if x >= 0, use x (no bias)
    sarl    $3, %eax                 # arithmetic shift right by 3
```

The `+ 7` nudges a negative number up so the toward-minus-infinity shift lands on the toward-zero answer; signed `x % 8` needs even more fix-up. The compiler still does the reduction — it just needs more instructions.

**Watch out.** "Divide by 8 is just shift right by 3" is true **only for unsigned** (or a provably non-negative value); on a signed `x`, `x >> 3` gives the wrong number for negatives. In an exam, say "unsigned, power of two."

### Common subexpression elimination (CSE): compute it once

**Rule.** If the same calculation appears more than once with unchanged inputs, do it once and reuse the result.

```c
s  = a[i*n + j] + a[i*n + j + 1];       int k = i*n + j;
                                 ->     s = a[k] + a[k + 1];
```

The compiler gives the shared part a hidden name; the neighbour-sum's two multiplications collapse to one.

**Watch out.** CSE cannot reuse a value across a write that *might* change its inputs — if a store in between could alias them, the compiler must recompute (Section 6).

### All of them together

Watch the passes cascade on one function. The source, and what `gcc -O2` actually produced:

```c
int basics(int x) {
    int days   = 7 * 24;        /* folding    -> 168            */
    int factor = days;          /* propagation -> 168           */
    int unused = x + 99;        /* dead code  -> gone           */
    int a = x * factor;         /* -> x * 168                   */
    int b = x * factor + 3;     /* CSE: reuse x * 168           */
    return a + b;
}
```

```asm
basics:
    imull   $168, %edi, %edi      # x * 168, computed ONCE (folding + propagation + CSE)
    leal    3(%rdi,%rdi), %eax    # (x*168) + (x*168) + 3
    ret
```

`unused` is gone (dead code); `7*24` became `168` (folding), copied into `factor` (propagation); `x*168` is computed once and shared by `a` and `b` (CSE). The whole thing is `2*(x*168) + 3` in two instructions. **Each step uncovers the next** — which is why the compiler runs them in a loop until the code stops changing.

### Check yourself

Name the optimization:

1. `len = strlen("hello")` becomes `len = 5`.
2. A variable set to `3` and never changed is replaced by `3` further down.
3. `y = x * 4` becomes `y = x << 2`.
4. `return 0; foo();` — the call to `foo` is removed.
5. `t = a*b; u = a*b + 1;` — `a*b` is computed once.
6. Is `-5 / 2` the same as `-5 >> 1`?

**Answers**

1. Constant folding. 2. Constant propagation. 3. Strength reduction. 4. Dead-code elimination. 5. Common subexpression elimination. 6. No: `-5 / 2 == -2` (toward zero), `-5 >> 1 == -3` (toward minus infinity).

---

## 3. Moving code around

The clean-ups above remove or cheapen work; **code motion** *moves* work to a better place. The code is the same; only where and how often it runs changes.

### Hoisting and sinking

**Hoisting** moves a computation *out and up* — above all, out of a loop — so it runs once instead of every round. **Sinking** moves it *down* into the one branch that needs it, so other paths do not pay for it.

```c
/* sink: only the 'then' path needs t */        if (cond) {
int t = expensive(x);                                int t = expensive(x);
if (cond) use(t);                     ->             use(t);
else      other();                               } else other();
```

Don't do work on a road nobody will drive down (sink); don't repeat unchanging work (hoist). Sinking is legal only if the moved work is not needed on the skipped path *and* has no side effect that path relies on.

### Code factoring

The mirror image of sinking: if **every** branch ends with the same code, pull it out after the branches.

```c
if (c) { g(); return 0; }            if (c) g(); else h();
else   { h(); return 0; }     ->     return 0;
```

**Watch out.** Factoring gains **size** (one copy, which can help the instruction cache), not usually speed, and is legal only if the shared code is truly identical on every path.

### Instruction scheduling

Dependent instructions cannot run back-to-back: the second waits for the first's result. **Scheduling** reorders instructions to put distance between a result and its use, so other work fills the gap:

```text
before:  r = a * b;  s = r + 1;   (s waits for the multiply)
after:   r = a * b;  t = c + d;   (do unrelated work while r brews)
         s = r + 1;
```

**Watch out.** Don't do this by hand: modern **out-of-order** CPUs reorder at run time anyway (see [Out of order](06-parallelism.md#8-more-than-one-instruction-per-cycle) in the sixth text), so the readable order is usually fine.

### Loop-invariant code motion (LICM)

Hoisting's most valuable case, and a favourite exam topic. A **loop-invariant** is a value that does not depend on the loop variable, so it is the same every round. Compute it **once, before the loop**.

```c
for (int i = 0; i < n; i++)          int t = y * z;      /* once */
    a[i] = y * z + i;         ->     for (int i = 0; i < n; i++)
                                         a[i] = t + i;
```

For `n` rounds this turns `n` multiplications into one, saving `n − 1`. We confirmed `gcc -O2` does it: `imull %ecx, %edx` appears **once, before** the loop label, and the body only stores and increments.

**Watch out.** The compiler can only hoist what it can *prove* invariant. `a[i*n + j]` is not invariant (it has `j`); only `i*n` is. And a *call* that looks invariant may be stuck in the loop — a blocker (Section 6).

### Check yourself

1. A value computed inside a loop never changes between rounds. Which optimization moves it, and how many evaluations does it save over `n` rounds?
2. Difference between hoisting and sinking?
3. Does code factoring mainly save time or size?

**Answers**

1. Loop-invariant code motion; saves `n − 1` evaluations (one stays before the loop). 2. Hoisting moves work out and up (out of a loop); sinking moves it down into the only branch that needs it. 3. Size — one copy instead of several.

---

## 4. Loop transformations

Loops are where programs spend their time, so compilers have a whole toolbox for them. Each transformation trades something for something.

### Interchange: swap inner and outer

Swapping a nested loop's order changes the **order of memory accesses**, hence locality (see [Row by row or column by column](05-locality.md#4-row-by-row-or-column-by-column) in the fifth text). The classic: make the inner loop walk *along a row*, stride 1, instead of down a column.

```c
for (j...) for (i...) s += m[i*n + j];     ->    for (i...) for (j...) s += m[i*n + j];
/* inner step jumps a whole row */               /* inner step is the next element: stride 1 */
```

- **Gains:** far fewer cache misses when the array is bigger than the cache.
- **Costs:** none, when legal — and it is legal only if reordering does not break a dependency between iterations.

**Watch out.** Interchange helps when a *single* array is walked the wrong way. If one array wants rows and another columns, swapping only moves the problem — then you need **blocking** instead (see [Blocking](lab-3-prflab.md#3-blocking-work-in-small-squares) in the prflab text).

### Fission: split one loop into two

```c
for (i...) { a[i] = f(i); b[i] = g(i); }   ->   for (i...) a[i] = f(i);
                                                for (i...) b[i] = g(i);
```

- **Gains:** each loop touches less data (may fit in cache); a simpler body is easier to vectorize.
- **Costs:** the loop overhead (counter, test, jump) is paid twice.

### Fusion: merge two loops into one

The opposite: two loops over the same range become one.

```c
for (i...) a[i] = f(i);                    for (i...) {
for (i...) b[i] = g(i);           ->           a[i] = f(i);
                                               b[i] = g(i);
                                           }
```

- **Gains:** the loop overhead is paid once, and data loaded for `f(i)` may still be warm for `g(i)`.
- **Costs:** the larger body touches two arrays at once, risking **cache contention**.

Fission wins when you are short of cache room; fusion when you pay too much loop overhead.

### Unrolling: do several rounds at once

**Unrolling** does `k` of the old iterations in one new iteration, with a small clean-up loop for the leftovers.

```c
for (i = 0; i + 3 < n; i += 4)                 /* four at a time */
    s = s + a[i] + a[i+1] + a[i+2] + a[i+3];
for ( ; i < n; i++) s += a[i];                 /* leftovers */
```

- **Gains:** fewer counter increments, tests and jumps; more independent instructions in flight.
- **Costs:** a bigger binary (can strain the instruction cache), and the leftover loop.

**Watch out.** Two slips. (1) `i < n` as the main-loop test reads past the end (`a[n]`, `a[n+1]`); use `i + k - 1 < n`. (2) Unrolling *alone* only removes loop overhead; it does **not** break a dependency chain — for that you need accumulators or reassociation (Section 9, and [Unrolling alone is not enough](lab-3-prflab.md#unrolling-alone-is-not-enough) in the prflab text).

### Unswitching: lift an invariant `if` out

If an `if` inside a loop tests something that does not change between rounds, test it **once** and make one loop per outcome.

```c
for (i...) {                       if (invert)
    if (invert) p[i] = 255-p[i];       for (i...) p[i] = 255 - p[i];
    else        p[i] = p[i] >> 1;  ->  else
}                                      for (i...) p[i] = p[i] >> 1;
```

- **Gains:** the branch is gone from the hot loop; each loop is simpler and easier to vectorize.
- **Costs:** longer code (two loop bodies).

We confirmed `gcc -O3` does this: the `invert` test runs **once** before two separate loop bodies, and it even vectorized both with SIMD. A condition that depends on `i`, such as `p[i] > 100`, cannot be lifted — its answer changes every round.

### Name that optimization

A common exam task is to read a before/after and name the transformation. Cover the right column and drill (the basic clean-ups are in the §2 table):

| Clue | Name |
|---|---|
| An operator got cheaper, same result (`x*16` → `x<<4`) | strength reduction |
| A repeated expression computed once | common subexpression elimination |
| Something moved to just before the loop | loop-invariant code motion |
| Inner and outer loop swapped | loop interchange |
| One loop became two / two became one | fission / fusion |
| The step grew and the body repeated k times | unrolling |
| An invariant `if` moved outside the loop | unswitching |
| A call body copied in, then simplified | inlining |

### Check yourself

1. You swap the two loops in a matrix sum and it speeds up a lot. Name the transformation and what it improved.
2. A loop is unrolled by 8 and `n = 45`. How many main rounds, and how many leftovers?
3. Which transformation pays the loop overhead once across two loops with the same bounds? Its risk?
4. Why can unrolling alone fail to speed up a chain like `x = x * a[i]`?

**Answers**

1. Loop interchange; locality (inner loop now stride 1, fewer misses). 2. `45/8 = 5` main rounds (i = 0,8,16,24,32), 5 leftovers (40..44). 3. Fusion; risk is cache contention (the arrays evict each other). 4. Each multiply waits for the previous `x` — one long chain; unrolling removes only loop overhead, not the wait.

---

## 5. Inlining

**Inlining** replaces a function *call* with a copy of the function's *body* — instead of sending a messenger to another room for a two-line job, you do the two lines where you stand.

```c
static int square(int x){ return x * x; }

int usev(int y){ return square(y) + 1; }   ->   int usev(int y){ return y*y + 1; }
```

The direct saving is the **call overhead**: argument setup, the `call` and `ret`, register saves (see [call and ret](02-c.md#call-and-ret-finding-the-way-back) in the second text). For a tiny function that is most of the cost. The bigger win is *indirect*: once the body is in place, folding, propagation, CSE and LICM reach through the wall the call used to be. We checked both at `-O2`:

```asm
use:                        # int use(void){ return square(4); }
    movl    $16, %eax        # square(4) inlined -> 4*4 -> folded -> 16
    ret
usev:                       # int usev(int y){ return square(y)+1; }
    imull   %edi, %edi       # y*y, no call at all
    leal    1(%rdi), %eax
    ret
```

**The cost.** Each inlined copy enlarges the code; too much bloats the binary and can push the hot loop out of the instruction cache. So compilers inline small, hot functions and leave big ones as calls.

**Watch out.** The `inline` keyword is only a hint; the compiler decides. A function in **another file** usually cannot be inlined — the compiler sees only its name there (`-flto` lifts this).

### Check yourself

1. Name the two benefits of inlining — the direct and the indirect.
2. Why might a function in a different source file not get inlined?
3. Can inlining ever make a program slower? How?

**Answers**

1. Direct: removes the call overhead. Indirect: lets other optimizations see through the old call boundary (folding, CSE, LICM). 2. Across files the compiler sees only the name, not the body (without `-flto`). 3. Yes — too many copies enlarge the code and can evict the hot loop from the instruction cache.

---

## 6. What stops the compiler: the blockers

Everything so far assumed the compiler could *prove* its rewrite safe. A **blocker** is a reason the proof fails, so it plays safe and leaves slow code in place. The remedy is almost always: *you* know more, so you do the move by hand. Safe-for-you is not safe-for-the-compiler — the theme of this whole part.

### Blocker 1: function calls

Why not hoist a loop-invariant-looking call?

```c
for (int i = 0; i < limit(n); i++)   /* is limit(n) the same every round? */
    s += i;
```

Because `limit` might not be as innocent as it looks:

```c
int calls = 0;
int limit(int n){ calls++; return n; }   /* a side effect! */
```

A **side effect** is any change the outside world can notice: writing a global, printing, touching a file. Call `limit` once instead of `n` times and `calls` ends at `1`, not `n + 1` — a different program. So the compiler must call it every round.

**When may a call be moved?** Only if its arguments do not change *and* the function is **pure**. The course uses three words for the same idea — **pure**, **referentially transparent**, **reentrant** — meaning it touches no shared state, so the same arguments always give the same answer (see [Reentrant functions](04-concurrency.md#reentrant-functions) in the fourth text). "It always terminates" is *not* enough: a terminating function can still have side effects. **Remedy:** read the function, see it is pure, and hoist it yourself (`int m = limit(n);` before the loop).

#### `strlen` in a loop condition, with step counts

The most common real case — looks fine, quietly O(n²):

```c
void lower(char *s) {
    for (int i = 0; i < (int)strlen(s); i++)       /* strlen runs EVERY round */
        if (s[i] >= 'A' && s[i] <= 'Z') s[i] += 32;
}
```

**Counting the cost.** A loop that runs its body `k` times tests its condition **k + 1** times (once before each round, plus the final check that ends it). Each test calls `strlen`, which scans the whole string — `O(len)`. For length `n`: the condition runs `n + 1` times, each scan up to `n` characters, so about `n·(n+1) ≈ n²` character reads. We measured a length-5 string with an interposed counter: **6** calls.

Why does gcc not hoist it? It *knows* `strlen` is pure, but the loop body **writes** to `s` (`s[i] += 32`), and a write could change what `strlen` returns, so it must re-scan. We confirmed the `call strlen` sits in the loop-condition block. Hoisting by hand moves it out:

```c
size_t n = strlen(s);                           /* once */
for (size_t i = 0; i < n; i++) ...
```

and the disassembly then shows `call strlen` exactly once, before the loop: O(n²) drops to O(n). (In a loop that never writes `s`, gcc hoists `strlen` itself — the write is what blocks it.)

| Version | `strlen` calls | character reads |
|---|---|---|
| in the condition | n + 1 | ~ n² |
| hoisted | 1 | ~ n |

### Blocker 2: pointer aliasing

**Aliasing** means two pointers might refer to the same memory. If they can, the compiler cannot merge or reorder reads and writes through them. The test: **try the operation with both pointers equal**; if the answer changes, the compiler will not do it. A worked case that actually differs:

```c
void two(int *a, int *b){ *a = *a * 10; *a += *b; }    /* two statements */
void one(int *a, int *b){ *a = *a * 10 + *b; }         /* merged */
```

For separate variables they are equal. But call them with `a == b`, both pointing at a cell holding `5`:

- `two`: `*a = 5*10 = 50`; then `*a += *b` — but `*b` *is* `*a`, now 50 — so `*a = 50 + 50 = 100`.
- `one`: `5*10 + 5 = 55`.

We ran it: **100** vs **55**. Because they differ, the compiler **may not** turn `two` into `one`; it must keep every memory write in order.

The same blocker stops a loop from keeping a running total in a register:

```c
void add(int *a, int n, int *res){
    *res = 0;
    for (int i = 0; i < n; i++) *res += a[i];
}
```

If `res` might point *into* `a`, each write to `*res` could change a later `a[i]`, so the compiler stores to memory every round (we confirmed `movl %eax, (%rdx)` **inside** the `-O2` loop). Two remedies:

1. A **local accumulator**: sum into a local variable — nobody can point at it — and store once at the end (this is `sum_acc` in [Aliasing](lab-3-prflab.md#blocker-1-aliasing) in the prflab text).

   ```c
   int s = 0;
   for (int i = 0; i < n; i++) s += a[i];
   *res = s;
   ```

2. The **`restrict`** keyword. `int *restrict a, int *restrict res` promises "what I reach through this pointer, no other pointer reaches." With it, gcc moved the store **out** of the loop.

**Watch out.** Nobody checks `restrict`. Lie, and the behaviour is undefined — wrong answers only under optimization, a miserable bug to find.

### Blocker 3: floating-point order

For whole numbers, `(a + b) + c == a + (b + c)`. For `float`/`double` it is not always equal, because every step rounds to the bits that fit (see [Fractions](01-assembly.md#4-fractions-floating-point) in the first text):

```text
(1e20 + -1e20) + 1.0   =   0 + 1.0      =  1
1e20 + (-1e20 + 1.0)   =   1e20 + -1e20 =  0    the 1.0 was too small to survive
```

So the compiler keeps *your* order for floating point and will not reassociate a sum to make it parallel (Section 9); `-ffast-math` lets it, at the price of the last digits. That is why the several-accumulators trick for `double` is yours by hand. For whole numbers, reassociation is always safe and the compiler does it freely.

### Check yourself

1. `*a = *a * 10; *a += *b;` with `a` and `b` both pointing at a cell holding `5`. Result, and why may the compiler not write `*a = *a*10 + *b;`?
2. `for (i = 0; i < count(n); i++)` — under what condition may `count(n)` be hoisted?
3. A loop makes 7 rounds. How many times is its condition evaluated?
4. Two ways to let the compiler keep a loop's running sum in a register.

**Answers**

1. `100` (after `*a = 50`, `*b` is the same cell: `50 + 50`); merged gives `55`, so the merge is unsafe when the pointers may alias. 2. If `n` is unchanged in the loop *and* `count` is reentrant / referentially transparent. Terminating is not enough. 3. 8 (k + 1 for k = 7). 4. A local accumulator, or `restrict`.

---

## 7. What compilers cannot do

The compiler's ceiling tells you what is left for you. It **cannot**:

- **Pick a better algorithm.** It faithfully optimizes your bubble sort; it never makes it quicksort. `O(n²)` → `O(n log n)` dwarfs any constant-factor rewrite, and that win is yours.
- **Know the runtime input.** It optimizes for all inputs at once; it cannot assume your array is usually sorted, or `n` small, unless you tell it.
- **See past its scope.** Mostly one function, one file; across files only names (without `-flto`), assumed impure.
- **Beat a blocker.** Aliasing, side effects and floating-point order leave safe-by-you rewrites undone (Section 6).
- **Restructure your memory.** It will not tile your loops (blocking) or turn array-of-structs into struct-of-arrays. Layout is yours (Section 10).

**Rule.** Use the compiler for the local, provable clean-ups — turn on `-O2` — and keep for yourself the three it cannot touch: the **algorithm**, the **memory layout**, and the moves a **blocker** forbids. "I used `-O3`, so it is as fast as it can be" is the mistake; measure first (Section 11).

### Check yourself

1. Name three things a compiler cannot do that you can.
2. True or false: at `-O3`, gcc will convert an `O(n²)` algorithm to `O(n log n)` if one exists.

**Answers**

1. Choose a better algorithm; restructure the memory layout (blocking, AoS→SoA); make a move a blocker forbids (you know the pointers don't alias or the call is pure). 2. False — it never changes your algorithm.

---

## 8. Branch-free code

### Why branches can be slow

A pipelined CPU **guesses** which way an `if` goes before it knows (branch prediction; see [Control hazards](06-parallelism.md#5-control-hazards) in the sixth text). A right guess is nearly free; a wrong one (misprediction) throws away ~15 cycles of started work. On **unpredictable** data half the guesses are wrong, so each test costs about `0.5 × 15 = 7.5` cycles.

### Computing instead of jumping

**Branch-free** code removes the jump by turning the choice into arithmetic. Two tools:

**A mask.** A comparison yields `1` or `0`; negate it to get `-1` (all bits one) or `0`, then AND:

```c
if (p[i] >= 128) s += p[i];          int keep = -(p[i] >= 128);   /* 0 or -1 */
                              ->      s += p[i] & keep;            /* p[i] or 0 */
```

`p[i] & keep` is `p[i]` when `keep` is all-ones, else `0` — no jump, no guess. We ran the branchy and masked sums over `{30, 200, 127, 128, 255}`: both give **583** (`200+128+255`).

**`cmov`.** The conditional-move instruction copies a value *only if* a flag is set, without branching (see [cmov](02-c.md#cmov-choose-without-a-jump) in the second text). `gcc -O2` compiles `return a > b ? a : b;` to a compare plus `cmovge` — no conditional jump:

```asm
maxv:
    cmpl    %edi, %esi
    movl    %edi, %eax
    cmovge  %esi, %eax      # no branch
    ret
```

gcc compiled the masked sum to a `cmov` too, leaving only the loop back-edge as a jump.

### When it helps and when not

**Watch out.** Branch-free always does *all* the work. If the branch is **predictable** (nearly always one way, or sorted data), the ordinary `if` is faster — the CPU guesses right and skips the unused side. The prflab text measured random data at ~13 cycles with a real branch and ~1 branch-free; sorted ~1 either way. Branch-free wins only when the branch is genuinely unpredictable; a 99%-predictable one costs `0.01 × 15 = 0.15` cycles, so leave it alone.

### Check yourself

1. A branch is mispredicted 20% of the time; a misprediction costs 15 cycles. Extra cost per element?
2. `keep = -(x > 0)`. What are the bits of `keep` when `x = 5`, and what does `y & keep` give?
3. When is a plain `if` better than the branch-free version?

**Answers**

1. 0.2 × 15 = 3 cycles. 2. `x > 0` is 1, so `keep = -1` = all ones; `y & keep = y`. 3. When the branch is predictable (nearly always one way, or sorted input) — the CPU guesses right and avoids the unused work.

---

## 9. Latency and throughput

This is worked fully in [Several instructions at once](lab-3-prflab.md#7-several-instructions-at-once) in the prflab text, with the pipeline background in [More than one instruction per cycle](06-parallelism.md#8-more-than-one-instruction-per-cycle) in the sixth text. Here is the compiler's-eye summary and one table.

**The two numbers.** **Latency** is cycles until *one* result is ready; **throughput** is how often a *new* one can start, as **cycles per operation** (0.5 = two per cycle). A superscalar, out-of-order core starts several independent instructions per cycle. Same processor as the prflab text:

| Operation | Latency | Throughput (cyc/op) |
|---|---|---|
| int `+` | 1 | 0.5 |
| int `×` | 3 | 1 |
| `double` `+` | 3 | 1 |
| `double` `×` | 5 | 0.5 |

**The limit.** A **dependency chain** — each step needing the previous result, `x = x OP a[i]` — cannot beat one result per latency: the **latency bound**. Break it into independent sub-chains and they run in parallel until the hardware is saturated: the **throughput bound**.

```text
CPE           = max( latency / number_of_chains ,  throughput )
useful_chains = latency / throughput
```

Two ways to get more chains, neither of which the compiler does for `double` (floating-point order, Section 6), so you do them by hand:

- **Reassociation:** `(x * a[i]) * a[i+1]` (one chain) → `x * (a[i] * a[i+1])` (the pair is off the critical path).
- **Separate accumulators:** `x0`, `x1`, ... as independent running totals, combined at the end.

One worked table for `double ×` (latency 5, throughput 0.5), so useful chains = `5 / 0.5 = 10`:

| Chains (accumulators) | latency / chains | throughput | CPE |
|---|---|---|---|
| 1 | 5 | 0.5 | **5** |
| 2 | 2.5 | 0.5 | **2.5** |
| 5 | 1 | 0.5 | **1** |
| 10 | 0.5 | 0.5 | **0.5** |
| 20 | 0.25 | 0.5 | **0.5** (throughput caps it) |

Beyond the throughput bound, more accumulators only **spill** registers to the stack (see [Too many variables](lab-3-prflab.md#too-many-variables-spilling)). **SIMD** pushes *below* the scalar throughput bound; at `-O3` gcc auto-vectorizes simple loops, but the same blockers switch it off (see [SIMD](lab-3-prflab.md#9-simd-several-values-at-once)).

### Check yourself

1. One accumulator summing `int` (add: latency 1, throughput 0.5): what is the CPE? With four accumulators?
2. Why does the compiler refuse to use several accumulators for a `double` sum?

**Answers**

1. One: max(1/1, 0.5) = 1. Four: max(1/4, 0.5) = 0.5 (throughput bound — useful chains = 1/0.5 = 2). 2. Reassociating can change the rounded result, so it would not be the "same result in every case" — the one law forbids it (unless `-ffast-math`).

---

## 10. Laying out data for speed

The compiler will not rearrange your data (Section 7). Two layout choices are yours. The alignment and padding rules are in [Alignment and padding](02-c.md#alignment-and-padding) in the second text: each field sits at a multiple of its size, with padding between, and the struct is rounded up to its strictest field.

### Field order in a struct

Order the fields badly and padding piles up; put the **largest-aligned fields first** and it shrinks.

```c
struct bad  { char a; int b; char c; };   /* a, 3 pad, b, c, 3 pad  = 12 bytes */
struct good { int b; char a; char c; };   /* b, a, c, 2 pad         =  8 bytes */
```

We compiled both: `sizeof(bad) = 12`, `sizeof(good) = 8` — same fields, 33% smaller, just from ordering. Smaller structs mean more per cache line and fewer misses when you stream an array of them. The compiler never reorders fields for you.

**Hot and cold fields.** If a few fields are touched constantly (hot) and many rarely (cold), keep the hot ones together and move the cold ones out (often into a separate struct reached by a pointer), so each hot cache line carries only useful bytes — the struct-level version of struct-of-arrays in [Data side by side](lab-3-prflab.md#data-side-by-side).

**Aligning to a cache line.** Forcing a struct to start at a 64-byte boundary — `struct { _Alignas(64) long counter; }`, verified `sizeof = _Alignof = 64` — is the standard cure for **false sharing**, two threads' separate variables landing on one line and bouncing it between cores (see [False sharing](lab-3-prflab.md#false-sharing)). This is padding *between* structs, a different job from the padding *inside* one.

### Prefetching

A hardware **prefetcher** loads a cache line *before* you ask for it — but only for a regular pattern like stride 1 (see [Real processors and prefetching](05-locality.md#12-real-processors-and-prefetching) in the fifth text). One more reason stride-1 code is fast; random or pointer-chasing access (a linked list) defeats it.

### Check yourself

1. `struct { char a; long b; int c; }` on a 64-bit machine. Its size, and the best order?
2. Why does aligning a per-thread counter to 64 bytes help?
3. What access pattern lets the hardware prefetcher help you?

**Answers**

1. `a` 0, `b` 8 (7 pad), `c` 16, end 20, round up to **24**. Best `long b; int c; char a;` → **16**. 2. Each counter gets its own line, so threads writing different counters no longer fight over one line (no false sharing). 3. A regular one, especially stride 1 — predictable addresses.

---

## 11. Finding the hot code

"Make it fast" starts with "find the slow part." Guessing is almost always wrong. **Hot code** is the small part where most of the time goes — usually the innermost loop. Optimize there, and **measure** first.

### By hand: count how often each line runs

Innermost loops and the lines in the most-called functions run the most. Recall from Section 6: **`k` rounds test the condition `k + 1` times**. Nested loops multiply — an inner loop of `n` inside an outer of `n` runs its body `n²` times — which is also why the `strlen`-in-condition loop is so costly: an `O(n)` condition runs `O(n)` times.

### `time`: the whole program

The shell's `time` splits a run into three numbers:

```text
real   0m2.104s     wall-clock time you actually waited
user   0m1.980s     CPU time spent in your code
sys    0m0.120s     CPU time spent in the kernel on your behalf (I/O, syscalls)
```

`real` far above `user + sys` means the program was **waiting** (disk, network, other processes), not computing — a faster loop barely helps. `user` dominating means **CPU-bound**. (On several cores `user` can exceed `real`.)

### `gettimeofday`: one chosen part

`time` measures everything, including start-up. To time *one region*, read the clock before and after it with `gettimeofday` (or `clock_gettime`) and subtract:

```c
struct timeval t0, t1;
gettimeofday(&t0, NULL);
hot_loop();
gettimeofday(&t1, NULL);
double us = (t1.tv_sec - t0.tv_sec) * 1e6 + (t1.tv_usec - t0.tv_usec);
```

The prflab text's [How fast is fast?](lab-3-prflab.md#1-how-fast-is-fast) turns such a time into cycles per element. **Watch out:** if the loop is so fast the clock's resolution swamps it, repeat many times and divide — and make the result escape, or optimization may delete the loop.

### The three valgrind tools

Compile with `-g`, then run one of:

| Tool | Answers | Read with |
|---|---|---|
| `callgrind` | which function/line runs the most **instructions** | `callgrind_annotate` |
| `cachegrind` | which function has the most **cache misses** | `cg_annotate` |
| `massif` | how **heap** memory grows over time, and its peak | `ms_print` |

**`callgrind`** counts instructions (`Ir`) per line and function. On a program whose hot function sums `sqrt(i)`:

```text
2,493,038 (100.0%)  PROGRAM TOTALS

Ir                  file:function
2,200,600 (88.27%)  prof.c:work      <- the hot function
```

**Share of work** is a function's instructions over the total — here `work` is ~88%, so it is where optimizing pays. (callgrind counts instructions, not time, but for compute-bound code the two track closely.)

**`cachegrind`** (`--cache-sim=yes`) reports reads, writes and misses. From a loop walking an array down the columns (stride `n` — bad locality):

```text
D1  misses:   1,531,728  (1,441,347 rd + 90,381 wr)
D1  miss rate:     52.0% (     96.5%  +    6.2% )
```

A read miss rate near 100% screams *locality problem* (wrong stride, no blocking) — fix that before touching instructions. (Counts are rough, and depend on the simulated cache.)

**`massif`** samples heap memory over the run and marks the peak. Our program allocating 64 blocks of 64 KiB peaked at exactly `4,194,304` useful-heap bytes (4 MiB). Use it when the worry is *how much memory*, not speed.

**Watch out.** Keep them straight: **instructions** → callgrind, **cache misses** → cachegrind, **memory** → massif.

### Amdahl's law: is it worth optimizing?

Before you speed up a part, ask how much it can help. If a part is share `s` of the time and you make it `k` times faster, the new time is `(1 - s) + s/k`: the part you *don't* touch sets a floor. This is **Amdahl's law**; the parallel version (`P` = parallel share, `c` = cores) is worked in the [prflab text](lab-3-prflab.md#amdahls-law) and [the sixth text](06-parallelism.md#13-amdahls-law):

```text
speedup = 1 / ((1 - P) + P / c)          limit for infinite cores = 1 / (1 - P)
```

A part that is only 20% of the time gives at most `1/0.8 = 1.25×` overall, however much you improve it — so aim at the big share.

**Watch out.** When a problem gives *minutes*, work in minutes; after changing one part, do not reuse the old fraction — the shares have shifted but the other minutes have not.

### Check yourself

1. `real 10s, user 1s, sys 0.5s`. Where did the time go, and will a faster loop help?
2. Callgrind shows `work` at 70% of instructions. You make `work` 2× faster. Whole-program speedup by Amdahl?
3. A program takes 20 minutes on one core; 60% is parallel. How long on 3 cores?
4. Which tool tells you a function misses the cache a lot?

**Answers**

1. `real` ≫ `user + sys`, so mostly *waiting* (I/O or blocked), not computing; a faster loop barely helps. 2. `1 / (0.3 + 0.7/2) ≈ 1.54×`. 3. Serial 8, parallel 12: `8 + 12/3 = 12` min. 4. `cachegrind`.

---

## 12. The order of work

A method ties the whole text together. Do it in this order; skipping a step wastes effort.

1. **Right algorithm and data structure first.** A better `O()` beats every constant-factor trick, and the compiler cannot do it for you.
2. **Measure, don't guess.** Profile (`callgrind`, `time`) to find the hot code; Amdahl says the untouched majority sets the floor, so a cold part is wasted effort.
3. **Change one thing at a time**, or you cannot tell which change helped (or hurt).
4. **Check the result is still correct** — the one law for *you* too. A fast wrong answer is worthless.
5. **Measure again** on real input and sizes: a trick that wins at `n = 10⁶` can lose at `n = 32`. Then repeat from step 2.

**Watch out: premature optimization.** Do not hand-tune before measuring. Most code is cold; turn on `-O2`, measure, and spend effort on the few hot lines the profiler points to.

### Check yourself

1. You have a slow program. What is the very first thing to improve, before any compiler trick?
2. Why change only one thing between measurements?
3. Your optimization makes the benchmark 2× faster but changes one output pixel. Keep it?

**Answers**

1. The algorithm and data structures — the biggest wins live there and the compiler cannot find them. 2. So you can tell which change caused the speedup (or slowdown). 3. No — it must give the same result; a faster but wrong program fails the one law.

---

## 13. Worked exam questions

Practise on the real shapes; each answer is the official one.

**Why follow the principle of locality? → B,** "it makes memory access predictable, thus maximally utilizing hardware caching and prefetching." Locality is what lets caches hold what you reuse and the prefetcher guess your next line (Section 10; [Locality](05-locality.md#2-locality)). Isolation, networking and fragmentation are distractors.

**When may a compiler move a loop-independent function call out of the loop? → B, "function is reentrant."** The Blocker-1 rule. "Never safe" is too strong; "terminating" is the classic trap; "unconditionally" is false.

**Miss rate of a sequential `int` scan, 16-byte blocks. → k = 4.** `int x[512]`, stride 1, empty cache, no prefetching. A block holds `16 / 4 = 4` ints; walking in order, the first int of each block **misses** and the next three **hit** — 1 miss per 4 reads, `k = 4`. (Direct-mapped or not makes no difference for a pure sequential scan.)

**Amdahl in minutes.** 10 min on 1 core, `F = 0.4`, so serial = 6, parallel = 4. On 2 cores: `6 + 4/2 = 8` min (**A = 8**). With the serial part cut to 2 min: `2 + 4/2 = 4` min (**B = 4**) — work in minutes; do not re-apply `F` after shrinking the serial part.

**Why does an optimizing C compiler not do code motion on function calls? → "Not all functions are referentially transparent."** The reentrancy rule the other way round: it cannot assume an arbitrary call is pure, so it cannot lift it. The other choices are distractors.

---

## All the rules in short

**The one law.** Rewrite allowed only if the observable result is the same in **every** possible case (observable excludes instruction count and order). Levels: `-O0` almost nothing, `-O2` the standard set, `-O3` also bigger code (SIMD, unrolling); the big jump is `-O0` → `-O1`. Undefined behaviour (signed overflow, out-of-bounds, uninitialised reads) lets the compiler assume the bad case never happens, so the answer can change between levels or flags — on gcc 13, `(a+1) > a` folds to `1` at *every* level, only `-fwrapv` gives `0`. Don't write UB; "works at `-O0`, breaks at `-O2`" means a latent UB bug.

**Basic clean-ups** (name them): **macro expansion** (preprocessor text paste — *not* an optimization); **constant folding** (`7*24` → `168`); **constant propagation** (`debug` → `0`); **dead-code elimination** (unreachable/unused, but not `volatile`); **strength reduction** (`x*8`→`x<<3`, `x%8`→`x&7`, **unsigned power-of-two only**); **common subexpression elimination** (compute a repeat once). Trap: signed `x / 8` is **not** `x >> 3` (toward zero vs toward −∞); the compiler adds a bias (`+7`, then `sar`). Shift by hand only for unsigned / non-negative values.

**Moving code:** hoist = out and up (out of a loop); sink = down into the only branch that needs it; factor = merge identical branch-tails (saves size); LICM = compute a loop-invariant once before the loop (saves `n − 1`); scheduling spaces out dependents (out-of-order CPUs do it anyway).

**Loop transformations:** interchange (stride-1 locality, only when legal); fission (split — fits cache; overhead twice); fusion (merge — overhead once; risks cache contention); unrolling (`k` per round, `i+k-1 < n`; removes overhead only, not a chain); unswitching (lift an invariant `if` out).

**Inlining:** body replaces the call; removes call overhead and opens folding/propagation/CSE/LICM across the boundary (`square(4)` → `16`). Cost: bigger code; `inline` is a hint; cross-file needs `-flto`.

**Blockers** (can't prove safe → do it by hand)

- Function calls: hoisted only if arguments are fixed *and* the function is pure / referentially transparent / reentrant. Terminating is not enough. `strlen` in a loop condition that writes the string → O(n²); hoist → O(n). A `k`-round loop tests the condition `k + 1` times.
- Aliasing: two pointers may hit the same memory, so writes can't be merged/reordered. Test with the pointers equal; if the result changes, the merge is illegal (`two`→100, `one`→55). Cure: local accumulator, or `restrict` (unchecked promise).
- Floating-point order: `(a+b)+c ≠ a+(b+c)` after rounding, so your order is kept (no reassociation, no vectorized reduction) unless `-ffast-math`.

**Compilers cannot** pick a better algorithm, know runtime input, see across files (without `-flto`), beat a blocker, or restructure your memory layout.

**Branch-free:** cost of a branch ≈ share wrong × penalty (0.5 × 15 = 7.5 on random data). Mask `x & -(cond)`, or `cmov`. Helps only when the branch is **unpredictable**; a predictable `if` skips the unused work and is cheaper.

**Latency vs throughput** (details in the prflab and sixth texts): one chain → CPE = latency; `CPE = max(latency/chains, throughput)`, useful chains = latency/throughput. Reassociation and separate accumulators break the chain (the compiler won't for `double`); SIMD goes below the scalar throughput bound. Example processor: int `+` 1/0.5, int `×` 3/1, `double` `+` 3/1, `double` `×` 5/0.5.

**Data layout:** largest-aligned fields first (12 → 8 bytes); hot fields together, cold out; align per-thread data to 64 bytes against false sharing; stride-1 feeds the prefetcher.

**Finding hot code:** `time` → real/user/sys (`real ≫ user+sys` ⇒ waiting); `gettimeofday` → one region; `callgrind` → instructions/share of work; `cachegrind` → cache misses; `massif` → heap peak. Amdahl: `speedup = 1/((1−P)+P/c)`, limit `1/(1−P)`; work in minutes when given, don't reuse the old fraction after changing a part.

**Order of work:** right algorithm → measure → change one thing → check the result is unchanged → measure again. No premature optimization.
