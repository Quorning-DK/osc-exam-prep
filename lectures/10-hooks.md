# 10 - Hooks

13 November 2026 | Slides: none (the course page says "TBA") | [Course page](https://github.itu.dk/pages/OSC/web26/hooks.html), where this lecture is shown as "0A" (10 in hexadecimal)

**There are no slides for this lecture.** This page is built from the assigned paper. `§` numbers are sections of that paper, version 1, so print it and bring it. Rows marked "background" are general knowledge that the paper does not cover.

## Assigned reading

| Reading | Sections | Required or background |
|---|---|---|
| [The eBPF Runtime in the Linux Kernel](https://arxiv.org/pdf/2410.00026v1), Gbadamosi et al. ([abstract](https://arxiv.org/abs/2410.00026)) | Whole paper | Required |
| [Learning eBPF](https://isovalent.com/books/learning-ebpf/), Rice | §3, §4 and §6 | Background |
| [Rethinking the Linux Kernel](https://docs.google.com/presentation/d/1AcB4x7JCWET0ysDr0gsX-EIdQSTyBtmi6OAW7bE0jm0), Graf (slides) | All | Background |

Exercise links from the course page:

- [libbpf-bootstrap](https://github.com/libbpf/libbpf-bootstrap): example code, to skim
- [eBPF party](https://ebpf.party/): hands-on
- [eBPF beginner skill path](https://labs.iximiuz.com/skill-paths/ebpf-beginner-skill-path-aa16c6e8): more hands-on; the interactive part needs a newsletter sign-up
- [eBPF tutorial at eunomia.dev](https://eunomia.dev/tutorials/): in depth

No Dive into Systems sections are assigned. The book does not mention eBPF; the closest sections are marked "(extra)".

## Where to find it

| Concept | Slides | Paper / book section(s) | In short |
|---|---|---|---|
| What eBPF is | None | Abstract, §1 | A way to load programs into the running kernel and run them at hooks, after a verifier has checked that they are safe. |
| Why not change the kernel itself | None | §2.1; [13.5](https://diveintosystems.org/singlepage/#_summary_and_other_os_functionality) (extra: loadable modules) | Kernel changes are hard to test and maintain, and rolling out a new kernel can take weeks or months. |
| Alternatives: kernel bypass, library OS | None | §2.2 | They take over hardware for one application, giving up the kernel's sharing and services. |
| Design goals | None | §2.3 | Safe customization, fast load and unload at runtime, and integration with existing kernel state. |
| Hook | None | §3.1 | A point in the kernel where an attached program runs, such as a system call, function entry or exit, network event or tracepoint. |
| kprobe and uprobe | None | §3.1, §10.3 | Custom hooks at almost any kernel function (kprobe) or user program location (uprobe). |
| Program type | None | §3.1 | Decides the input a program gets, what it may do, which helpers it may call and where it can attach. |
| Bytecode and subprograms | None | §3.1, §3.3 | Programs are bytecode for a virtual machine, made of function-like subprograms; execution starts in the main one. |
| Registers | None | §3.3, §7.2 | Eleven 64-bit registers, r0-r10: r0 return value (background), r1-r5 arguments, r6-r9 callee-saved, r10 read-only, points to the top of the stack. |
| Helpers | None | §3.1 | Kernel-provided functions an eBPF program may call; the allowed set depends on the program type. |
| Maps | None | §3.1; [13.4.3](https://diveintosystems.org/singlepage/#_shared_memory) (extra: comparison) | Data structures such as arrays and hash maps, for sharing data between the program and user space. |
| Loader | None | §3.1, §4 | User-space tool or library (libbpf, BCC, bpftrace) that loads programs through the `bpf` system call. |
| Links | None | §3.2 | Object for one attachment of a program to a hook; closing its last reference detaches the program. |
| Lifetime and pinning | None | §3.2 | Objects live while something refers to them; pinning in the bpffs file system keeps them alive after the loader exits. |
| BTF and CO-RE | None | §3.4 | BTF is compact type information; CO-RE uses it to adjust field offsets at load time so one binary runs on several kernel versions. |
| Verifier | None | §5.2 | Static analysis inside the kernel at load time; a program that cannot be shown safe is rejected. |
| Safety properties | None | §5.1 | Memory, type, resource and information-leak safety, no data races on kernel state, termination, no deadlock, context rules kept. |
| Control flow check | None | §6, app. B | Depth-first search that rejects unreachable code and control running off the end of a subprogram. |
| Symbolic execution | None | §7, §7.1, §7.2 | Follows the possible paths, tracking for each register whether it is a scalar or pointer and its value range. |
| Loops and termination | None | §5.1, §7.3 | Bounded loops are explored iteration by iteration; exceeding the limit on explored instructions means rejection. |
| Resources and locks | None | §7.4 | Everything acquired must be released before exit, and only one lock may be held at a time. |
| State pruning | None | §6, §7.3 | Skips a path if an equivalent state was already verified, which keeps the analysis feasible. |
| JIT compilation | None | §9; [5.6](https://diveintosystems.org/singlepage/#_the_processors_execution_of_program_instructions) (extra: native execution) | Translates verified bytecode to native machine code, so it need not be interpreted. |
| Networking hooks: XDP and TC | None | §10.1 | XDP runs in the network driver, before the normal network stack; the paper's example drops IPv4 UDP packets there. |
| Observing: profiling and tracing | None | §10.2, §10.3; [12.1](https://diveintosystems.org/singlepage/#_code_optimization_first_steps_code_profiling) (extra) | Collects counters, stack traces and function arguments from a running system. |
| Security hooks: LSM | [Lecture 11 slides](../slides/11-monitors.pdf) p49-59 | §10.4 | Programs attached to Linux Security Module hooks can enforce policy, not only observe. |
| New uses | None | §10.5 | Input device drivers, CPU scheduling (sched_ext, ghOSt) and storage (XRP). |
| Open problems | None | §11 | Hard to use, verifier rejects valid programs or may contain bugs, limited code reuse. |
| Who may load programs | None | §11.5 | Unprivileged use is off by default after past exploits; `CAP_BPF` (Linux 5.8) grants part of the privilege. |

## Formulas and procedures

### Life of an eBPF program (§4)

1. Write the program in restricted C and choose its hook.
2. Compile with clang to eBPF bytecode.
3. Load with the `bpf` system call (`BPF_PROG_LOAD`).
4. The kernel verifies it, then compiles it to native code, and returns a file descriptor.
5. Attach it to the hook by creating a link (`BPF_LINK_CREATE`).
6. It runs each time the hook is reached, and shares data through maps.
7. Closing the link detaches it; closing the program descriptor frees it.

### Would the verifier accept it? (§5.1, §6, §7)

Reject if any answer is yes:

- Could a memory access be out of bounds, or a pointer be invalid?
- Is uninitialized stack memory read, or could a kernel pointer leak to user space?
- Is there a loop whose end cannot be shown within the instruction limit?
- Is there unreachable code?
- Is a lock or reference still held at exit, or a second lock taken while one is held?
- Does it call a helper that its program type does not allow?

### Hooks as a security mechanism

An access request reaches the hook, the attached policy decides, and the kernel allows or denies it. A hook gives a *place* to intercept. To be a reference monitor, the whole must also intercept every access, resist tampering and be verifiable (see lecture 11).

## Exam questions on this

| Exam | Question | What it asks | Concept | Official answer |
|---|---|---|---|---|
| Autumn 2025 | Q14 | How kernel hooks can enforce security policies | Hooks, §10.4 | D: they can be used to implement a reference monitor |
| Autumn 2025 | Q13 | A necessary property of a reference monitor | Complete mediation (lecture 11) | C: it must intercept all attempts to access objects |

These are the only past questions here that touch on hooks. The 2024 mock and the 2025 re-exam topic list do not mention them.

## Easy to mix up

- **Enforcing and observing.** In Q14, the options about tracing and observing describe things hooks can help with, but they do not *enforce* a policy. Read what the question asks for.
- **Verifier and JIT.** The verifier decides whether a program may run; the JIT makes it fast. Verification happens once, at load time, not at every run.
- **eBPF program and kernel module.** Both run in kernel mode (background). A module is not verified for safety and can crash the kernel (background; compare §2.3); an eBPF program must pass the verifier.
- **Hook, program and link.** The hook is the place, the program is the code, and the link is the attachment between them.
- **Helper and system call.** Helpers are called by eBPF programs inside the kernel; user space uses the `bpf` system call.
- **Map and local variable.** Data that must survive between runs or reach user space belongs in a map; the stack is gone when the program exits (background).
