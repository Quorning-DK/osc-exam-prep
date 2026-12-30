# Operating Systems and C – exam prep (ITU, autumn 2026)

Slides, past exams, and an index from each lecture to the relevant parts of [Dive into Systems](https://diveintosystems.org/singlepage/).

- **Know the concept?** Look it up in the [A–Z index](INDEX.md).
- **New to the topic?** Read a full explanation written from scratch: [1 Assembly](explanations/01-assembly.md), [2 C](explanations/02-c.md), [3 Architecture](explanations/03-architecture.md), [4 Concurrency](explanations/04-concurrency.md), [5 Locality](explanations/05-locality.md), [6 Parallelism](explanations/06-parallelism.md), [7 Optimization](explanations/07-optimization.md), [8 Optimism (security)](explanations/08-optimism.md), [9 Kernel](explanations/09-kernel.md), [10 Hooks (eBPF)](explanations/10-hooks.md), [11 Monitors](explanations/11-monitors.md), [12 Isolation](explanations/12-isolation.md). For the labs: [syslab](explanations/lab-1-syslab.md), [oslab](explanations/lab-2-oslab.md), [prflab](explanations/lab-3-prflab.md), [seclab](explanations/lab-4-seclab.md).
- **Know the lecture?** Open its page below. Each one maps concepts to slide pages and book sections.
- **Lab theory questions?** 40 of the 100 exam points. See [the labs](labs/README.md): [syslab](labs/01-syslab.md), [oslab](labs/02-oslab.md), [prflab](labs/03-prflab.md), [seclab](labs/04-seclab.md).
- **Want to practise?** Start with the [exam overview](exams/README.md).

> [!IMPORTANT]
> The exam allows printed material only, no digital aids. Print what you want to bring.

## Lectures

| # | Lecture page | Slides | Book chapters assigned |
|---|---|---|---|
| 1 | [Assembly](lectures/01-assembly.md) | [PDF](slides/01-assembly.pdf) | 4, 7 |
| 2 | [C](lectures/02-c.md) | [PDF](slides/02-c.pdf) | 7 (1–3 as background) |
| 3 | [Architecture](lectures/03-architecture.md) | [PDF](slides/03-architecture.pdf) | 5, 13 |
| 4 | [Concurrency](lectures/04-concurrency.md) | [PDF](slides/04-concurrency.pdf) | 13, 14 |
| 5 | [Locality](lectures/05-locality.md) | [PDF](slides/05-locality.pdf) | 11, 13 |
| 6 | [Parallelism](lectures/06-parallelism.md) | [PDF](slides/06-parallelism.pdf) | 5, 11, 14, 15 |
| 7 | [Optimization](lectures/07-optimization.md) | [PDF](slides/07-optimization.pdf) | 12, 14 |
| 8 | [Optimism](lectures/08-optimism.md) | [PDF](slides/08-optimism.pdf) | None, other readings |
| 9 | [Kernel](lectures/09-kernel.md) | [OS organization](slides/09-kernel-os-organization.txt), [page tables](slides/09-kernel-page-tables.txt), [file systems](slides/09-kernel-file-systems.pdf) | None, xv6 book |
| 10 (0A) | [Hooks](lectures/10-hooks.md) | Not published ("TBA" on the course page) | None, eBPF paper |
| 11 (0B) | [Monitors](lectures/11-monitors.md) | [PDF](slides/11-monitors.pdf) | None, other readings |
| 12 (0C) | [Isolation](lectures/12-isolation.md) | [cgroups](slides/12-isolation-0-cgroups.pdf), [namespaces](slides/12-isolation-1-namespaces.pdf), [capabilities](slides/12-isolation-2-capabilities.pdf), [containers](slides/12-isolation-3-containers.pdf), [hardening 1](slides/12-isolation-4-containers-hardening-0.pdf), [hardening 2](slides/12-isolation-5-containers-hardening-1.pdf) | None, other readings |

"(extra)" in a lecture page marks a book section that is relevant but not assigned.

## About the files

- Downloaded from the [course site](https://github.itu.dk/pages/OSC/web26/schedule.html) on 25 December 2026. Slides may have been edited since.
- Lectures 1 and 2 are web slides on the course site and were converted to PDF. Page numbers refer to these PDFs.
- Slides and exams belong to their authors. **Keep this repository private.**
- The lecture and lab pages are AI-generated study notes. The likely exam questions in the lab pages are guesses. Check anything important against the slides or the book.
