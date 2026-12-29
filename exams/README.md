# Past exams and exam format

| Set | Questions | Solution | Form |
|---|---|---|---|
| 2024 mock (based on the 2023 exam) | [osc24-mock.pdf](osc24-mock.pdf) | [solution](osc24-mock-solution.pdf) | Multi-part questions, often "pick all that apply" |
| 2025 exam | [osc25-exam.pdf](osc25-exam.pdf) | [solution](osc25-exam-solution.pdf) | 32 questions on a one-page answer sheet, 5 hours |
| 2025 re-exam | [osc25-re-exam.pdf](osc25-re-exam.pdf) | none | Oral, 20 minutes, topic drawn at random |

The 2025 exam is probably the best guide to question style: it is the most recent written exam.

## This year's format

From the course's [exam form page](https://github.itu.dk/pages/OSC/web26/examform.html):

- **Written, on premises, 3 hours.** Earlier sets were 5 hours, so expect a shorter paper.
- Multiple-choice and values-in-fields questions.
- **Aids: printed material and a pen. No digital aids.** This repo only helps in the room if you print it.
- 100 points, of which **40 are theory questions about the labs**. How many of those you can earn depends on the lab work you handed in.

| Lab | Points available |
|---|---|
| syslab | 10 |
| oslab | 15 |
| prflab | 7.5 |
| seclab | 7.5 |

- Exceeding expectations in the labs, and answering their questions correctly, can add up to 10 points. The total is capped at 100.
- The labs are handed in before the written exam. See the [hand-in instructions](https://github.itu.dk/pages/OSC/web26/handin.html). Both dates are on LearnIT.
- The re-exam has the same format, or is oral if few people sign up.

The past sets have no separate lab section, so they don't show what the 40 lab points will look like. Review your own lab code as well. The [lab pages](../labs/README.md) cover the theory, with likely questions (guesses).

## Multiple-choice scoring in 2025

Each question had four options and one correct answer. You could tick several to show partial knowledge.

| Boxes ticked | 0 | 1 | 2 | 3 | 4 |
|---|---|---|---|---|---|
| Correct one is among them | – | 1 | 0.5 | 0.21 | 0 |
| Correct one is not among them | 0 | -0.33 | -0.5 | -0.62 | – |

A blind guess averages about zero. Ruling out even one option makes guessing worthwhile. Values-in-fields questions could not go negative. Check that this year's paper uses the same rules.

## 2025 exam by lecture

| Q | Asks about | Official answer | Lecture |
|---|---|---|---|
| 1 | What loads the OS into RAM | D | [3](../lectures/03-architecture.md) |
| 2 | CPU reaction to a hardware interrupt | B | [3](../lectures/03-architecture.md) |
| 3 | Minimum hardware support for context switching | D | [4](../lectures/04-concurrency.md) |
| 4 | Process state after a timer interrupt | B | [4](../lectures/04-concurrency.md) |
| 5 | Memory shared between processes by default | D | [4](../lectures/04-concurrency.md) |
| 6 | What is private to a thread | A | [4](../lectures/04-concurrency.md) |
| 7 | Atomic read-modify-write and races | D | [4](../lectures/04-concurrency.md) |
| 8 | Why locality matters | B | [5](../lectures/05-locality.md) |
| 9 | How an OS uses multiple cores | C | [6](../lectures/06-parallelism.md) |
| 10 | When a function call can be moved out of a loop | B | [7](../lectures/07-optimization.md) |
| 11 | Where the user/kernel mode is stored | A | [9](../lectures/09-kernel.md) |
| 12 | What protects kernel memory from user code | B | [9](../lectures/09-kernel.md), [3](../lectures/03-architecture.md) |
| 13 | Required property of a reference monitor | C | [11](../lectures/11-monitors.md) |
| 14 | Kernel hooks for security policies | D | [10](../lectures/10-hooks.md), [11](../lectures/11-monitors.md) |
| 15 | Why VMs isolate better than containers | C | [12](../lectures/12-isolation.md) |
| 16 | Truth table of a circuit | 1, 0, 1, 0 | [3](../lectures/03-architecture.md) |
| 17 | Boolean expression for the circuit | A | [3](../lectures/03-architecture.md) |
| 18 | Trace an x86-64 loop | 4; 7FFFFFFF; S; U | [1](../lectures/01-assembly.md), [2](../lectures/02-c.md) |
| 19 | What the function computes | C | [1](../lectures/01-assembly.md), [2](../lectures/02-c.md) |
| 20 | Cycle of the first pipeline bubble | 8 | [6](../lectures/06-parallelism.md) |
| 21 | Type of that hazard | A | [6](../lectures/06-parallelism.md) |
| 22 | Little-endian loads and `push` | 07060504; 44556677 | [1](../lectures/01-assembly.md) |
| 23 | Counting output after `fork` | A 2, B 4, C 4, D 8 | [4](../lectures/04-concurrency.md) |
| 24 | `fork` in an endless loop | B | [4](../lectures/04-concurrency.md) |
| 25 | Impossible outcome of a race | D | [4](../lectures/04-concurrency.md) |
| 26 | Finding the critical sections | C | [4](../lectures/04-concurrency.md) |
| 27 | Page hits and faults with LRU | H M M H H H M H H | [3](../lectures/03-architecture.md), [5](../lectures/05-locality.md) |
| 28 | Direct-mapped cache simulation | H M M M H M H M M | [5](../lectures/05-locality.md) |
| 29 | 2-way set-associative cache simulation | M M H H H H H H H | [5](../lectures/05-locality.md) |
| 30 | Miss rate of an array scan | k = 4 | [5](../lectures/05-locality.md) |
| 31 | Amdahl's law | 8; 4 | [7](../lectures/07-optimization.md), [6](../lectures/06-parallelism.md) |
| 32 | Bytes needed to reach the return address | 24 | [8](../lectures/08-optimism.md) |

Fifteen questions test knowledge and seventeen are hands-on. Cache, paging, pipeline, `fork` and assembly tracing are the ones to practise with pen and paper.

## 2024 mock by lecture

| Section | Points | Lecture | Note |
|---|---|---|---|
| Logic | 6 | [3](../lectures/03-architecture.md) | |
| Assembly semantics | 9 | [1](../lectures/01-assembly.md), [6](../lectures/06-parallelism.md) | Uses Y86-64 and SEQ, an older format |
| Assembly program execution | 9 | [6](../lectures/06-parallelism.md) | Uses Y86-64 and PIPE, an older format |
| Locality | 6 | [5](../lectures/05-locality.md) | |
| Caching | 6 | [5](../lectures/05-locality.md), [6](../lectures/06-parallelism.md) | |
| Memory | 6 | [3](../lectures/03-architecture.md) | |
| Virtual memory | 8 | [3](../lectures/03-architecture.md), [5](../lectures/05-locality.md) | Address translation with a TLB |
| I/O | 6 | [3](../lectures/03-architecture.md), [9](../lectures/09-kernel.md) | |
| Threads | 6 | [4](../lectures/04-concurrency.md) | |
| Processes | 3 | [4](../lectures/04-concurrency.md) | |
| Monitors | 8 | [11](../lectures/11-monitors.md) | ACLs and mandatory access control |
| CUDA | 9 | [6](../lectures/06-parallelism.md) | |
| Miscellaneous | 18 | Several | Code motion, address spaces, scheduling, atomics, files, namespaces |

## Oral re-exam topics (2025)

Programs, architecture, concurrency, locality, parallelism and optimization. These match lectures 1–7. The [paper](osc25-re-exam.pdf) lists the concepts under each, which makes it a handy checklist.
