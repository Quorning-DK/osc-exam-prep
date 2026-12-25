# 11 - Monitors

20 November 2026 | Slides: [11-monitors.pdf](../slides/11-monitors.pdf) (72 pages, called "Lecture B: Monitoring" on p1) | [Course page 0B](https://github.itu.dk/pages/OSC/web26/monitors.html)

"Monitor" here means a **reference monitor** (access control in the kernel), not the monitor/condition-variable construct from concurrency. Page numbers below are PDF pages; the numbers printed on the slides themselves are different and jump around.

## Assigned reading

| Reading | Sections | Required or background |
|---|---|---|
| Jaeger, [Operating System Security](https://link.springer.com/book/10.1007/978-3-031-02333-0) ([course PDF](https://github.itu.dk/pages/OSC/web26/resources/operating_system_security_trent_jaeger.pdf)) | [Ch 2, from PDF p9](https://github.itu.dk/pages/OSC/web26/resources/operating_system_security_trent_jaeger.pdf#page=9): discretionary and mandatory access control, reference monitors | Required |
| Jaeger, same PDF | [§4.2, from PDF p22](https://github.itu.dk/pages/OSC/web26/resources/operating_system_security_trent_jaeger.pdf#page=22): access control in Linux | Required |
| Jaeger, same PDF | [Ch 9, from PDF p31](https://github.itu.dk/pages/OSC/web26/resources/operating_system_security_trent_jaeger.pdf#page=31): Linux Security Modules (LSM), SELinux | Required |
| Megahed, [Engineering Everything with eBPF: LSM](https://ebpf.hamza-megahed.com/docs/chapter5/2-lsm/) | whole page: attaching eBPF programs to LSM hooks | Required |
| [BPF_PROG_TYPE_LSM](https://docs.ebpf.io/linux/program-type/BPF_PROG_TYPE_LSM/) | whole page | Background (non-syllabus) |
| [bpfjailer](https://github.com/facebookincubator/bpfjailer/) | Meta's eBPF-based SELinux replacement | Background (non-syllabus) |
| [Exercise: access control](https://github.itu.dk/pages/OSC/web26/resources/exercise_access_control.pdf) | exercise sheet | Exercise |

No Dive into Systems section is assigned. The ones linked below are marked "(extra)". References to Jaeger name the assigned chapter only: the PDF itself was not checked while making this index.

## Where to find it

| Concept | Slides (page numbers) | Book section(s) | In short |
|---|---|---|---|
| Running adversary-controlled code | 2, 18 | slides only | A program you run has all your permissions, and can also change permissions on files you own. |
| Vulnerability (three elements) | 3-4 | slides only | Flaw + adversary can reach it + adversary can exploit it. All three are needed. |
| Buffer overflow exploit | 5 | [7.10](https://diveintosystems.org/singlepage/#_real_world_buffer_overflow) (extra) | Step 1: take over control flow (return address). Step 2: choose the code that runs. |
| Defenses, and evading them | 6-7 | [7.10.6](https://diveintosystems.org/singlepage/#_protecting_against_buffer_overflow) (extra) | Overwriting function pointers or heap data, and return-to-libc/ROP, get around stack-focused defenses without injecting code. |
| Confused deputy | 8, 18 | slides only | A legitimate program is tricked into using its own authority for the attacker, with no memory error (SQL injection, TOCTTOU races). |
| Goal of systems security | 9 | slides only | Assume compromise can happen; block or limit the damage. |
| Access request: subject, object, operation | 10-11 | Jaeger Ch 2 | Subject = process asking, object = resource, operation = action. The subject is already authenticated. |
| Mechanism vs. policy | 11 | Jaeger Ch 2 | The policy says what is allowed; the mechanism enforces it. |
| Access matrix (Lampson) | 12, 15, 29 | Jaeger Ch 2 | Rows = subjects, columns = objects, cell = allowed operations. |
| UNIX mode bits | 13-14 | Jaeger §4.2; [17.7](https://diveintosystems.org/singlepage/#fileperms), [17.7.1](https://diveintosystems.org/singlepage/#_chmod) (extra) | `rwx` for owner, group, other. A limited access matrix with discretionary changes. |
| ACLs (`getfacl`) | not on slides | Jaeger §4.2 or the exercise sheet (check) | Extra per-user/per-group entries; recipe below. Asked in the 2024 mock. |
| Why owner-only or read-only is not enough | 15-17 | Jaeger Ch 2 | Any process with your user id can read your private key, or `chmod` a read-only file back to writable. |
| Protection vs. security | 19-20, 27 | Jaeger Ch 2 | Protection holds against mistakes by benign processes; security holds even if the process is malicious. Classic OS access control gives only protection. |
| Secrecy | 21 | Jaeger Ch 2 | The process must not communicate with unauthorized parties. Danger sign: it can *write* to an adversary's file. |
| Integrity | 22 | Jaeger Ch 2 | The process must not depend on adversary input. Danger sign: it can *read* an adversary's file. |
| Trusted computing base, layered enforcement | 23-26 | slides only | Policy can sit in apps, OS, VM monitor and network; all layers must act consistently with the system's goals. |
| Protection system | 28-29 | Jaeger Ch 2 | Protection state (the current matrix) + protection state operations (ways to change it). |
| Discretionary access control (DAC) | 13, 29-30 | Jaeger Ch 2 | Owners change the state, so a compromised process can too. Future permissions cannot be predicted (safety problem). |
| Mandatory protection system (MPS, for MAC) | 31-32, 38 | Jaeger Ch 2 | Only trusted administration can modify it; user processes cannot. |
| - Mandatory protection state | 31-33, 36 | Jaeger Ch 2 | Fixed table: which *subject labels* may do what to which *object labels*. |
| - Labeling state | 31-32, 34-35 | Jaeger Ch 2 | Fixed rules that give processes and files their labels. |
| - Transition state | 31-32, 37 | Jaeger Ch 2 | Fixed rules for when a label changes, e.g. drop privileges after reading untrusted data. |
| Reference monitor: purpose | 39, 46 | Jaeger Ch 2 | The MPS defines the goals; the reference monitor enforces them. |
| Reference monitor: components | 40 | Jaeger Ch 2 | Interface (e.g. LSM hooks) + validation mechanism (e.g. SELinux) + policy store. |
| **Three guarantees** | 41, 45 | Jaeger Ch 2 | Complete mediation, tamperproof, verifiable. |
| - Complete mediation | 42 | Jaeger Ch 2 | Every security-sensitive operation is checked, on all resources, every time. |
| - Tamperproof | 43 | Jaeger Ch 2 | Untrusted entities cannot change monitor code or data, nor the rest of the TCB. |
| - Verifiable | 44 | Jaeger Ch 2 | Code and policy can be analyzed and tested, completely, for correctness. |
| Linux before/after LSM | 47-48, 64 | Jaeger Ch 9 | Before: each model was a kernel patch. After: one generic interface with models as modules. |
| LSM hooks | 49-52 | Jaeger Ch 9 | Calls placed just before the sensitive operation, e.g. `security_file_permission()` before the read in `vfs_read`. Hooks mainly *restrict*. |
| Order of checks on `open` | 54 | Jaeger Ch 9; [13.1.2](https://diveintosystems.org/singlepage/#_getting_the_os_to_do_something_interrupts_and_traps) (extra, system calls) | System call -> inode lookup -> DAC -> LSM hook -> access. Both DAC and LSM must allow. |
| Hook architecture, security fields | 53, 55 | Jaeger Ch 9 | Kernel objects carry an opaque security field where the module stores its label. |
| LSM: is complete mediation proven? | 56, 64 | Jaeger Ch 9 | No. A lead developer admitted they do not know. |
| LSM and tamperproofing | 57-59 | Jaeger Ch 9 | Hook targets were function pointers, i.e. modifiable data, so modules must now be compiled in. |
| Five kernel changes for LSM | 60 | Jaeger Ch 9 | Security fields, hook calls, generic security system call, (un)register function, capabilities logic moved to a module. |
| LSM vs. DAC detail; cost; users | 61; 62; 63 | Jaeger Ch 9 | 29 object types, finer operations. Worst case 5.1 % in LMBench, 0.3 % kernel build, up to 21 % Webstone (SMP). Modules: SELinux, AppArmor, capabilities, LIDS. |
| SELinux: role, history, goals | 65-68 | Jaeger Ch 9 | LSM = interface; SELinux = validation mechanism on top. Descends from DTMach, DTOS, Flask. Aims to confine root and give least privilege. |
| SELinux rules as an MPS | 69, 71-72 | Jaeger Ch 9 | `allow` = protection state; `type_transition` = labeling (at file create) or transition (at exec). |
| SELinux `passwd` example | 70 | Jaeger Ch 9 | `user_t` runs `passwd_exec_t`, becomes `passwd_t`, which alone may write `shadow_t`. |
| BPF LSM | not on slides | [Megahed, LSM](https://ebpf.hamza-megahed.com/docs/chapter5/2-lsm/) | An eBPF program attached to an LSM hook: return 0 to allow, a negative error (e.g. `-EPERM`) to deny. |

## Formulas and procedures

**Mode bits.** `-rwxr-x--x` = type, owner, group, other; r=4, w=2, x=1, so this is 751. Use only the *first* class that matches: an owner is judged by the owner bits, even if group or other would allow more.

**Who can access a file with an ACL?** (standard POSIX ACL rules, not on the slides). A `+` after the mode bits means there is an ACL. Stop at the first step that matches:

1. User is the owner: use `user::`. The mask does not apply.
2. A `user:NAME:` entry matches: use it AND `mask::`.
3. User is in the owning group (`group::`) or in a listed `group:NAME:`: allowed if *any* matching entry AND `mask::` grants it. If groups match but none grants it, access is denied; do not go on to step 4.
4. Otherwise use `other::`.

With an ACL, the middle three bits in `ls -l` show the *mask*, not the owning group's rights.

**Fill in an MPS matrix for secrecy levels** (T > S > C; subject = row, object = column). No read up, no write down:

- subject level = object level: `rw`
- subject level > object level: `r`
- subject level < object level: `w`

| | T | S | C |
|---|---|---|---|
| **T** | rw | r | r |
| **S** | w | rw | r |
| **C** | w | w | rw |

For *integrity* labels the directions flip: a trusted subject must not read less trusted objects, and an untrusted subject must not write more trusted ones (Biba, named on p43).

**Is it a reference monitor?** Ask the questions on p45: does the interface mediate, on all resources, and can that be shown? Are the monitor and the TCB protected? Is the code correct, and does the policy meet the goals?

**SELinux domain transition** (p70), rules needed for `user_t` to run `passwd` as `passwd_t`:

| Rule | Lets |
|---|---|
| `allow user_t passwd_exec_t:file execute` | the user execute the file |
| `allow user_t passwd_t:process transition` | the process change to the new label |
| `allow passwd_t passwd_exec_t:file entrypoint` | that file be the way into the new label |
| `type_transition user_t passwd_exec_t:process passwd_t` | the change happen by default at exec |
| `allow passwd_t shadow_t:file {read write}` | the new label edit `/etc/shadow` |

## Exam questions on this

| Exam | Question | Asks | Concept | Official answer |
|---|---|---|---|---|
| 2024 mock | monitors (a), [solution](../exams/osc24-mock-solution.pdf) p7 | Which of amy, bob, clo, dan can write a file, given `ls -l`, `getfacl`, `groups` | ACLs | **amy, clo** ("ACLs override standard permissions") |
| 2024 mock | monitors (b), solution p7 | Fill in the access matrix for levels T, S, C | MPS, secrecy lattice | The matrix above |
| 2025 exam | Question 13, [exam](../exams/osc25-exam.pdf) p6 | A necessary property of a reference monitor | Complete mediation, p41-42 | **C**: it must intercept all attempts to access objects |
| 2025 exam | Question 14, exam p6 | How kernel hooks can enforce security policies | LSM hooks, p40, 50 | **D**: they can be used to implement a reference monitor |

Working for monitors (a): amy is the owner (`user::rw-`). clo is in `osc24adm` (`rw-`, mask `rw-`). bob is only in the owning group `student` (`group::---`). dan is only in `faculty` (`r--`).

The 2025 re-exam (oral) topic list does not include this lecture. Question 11 of the 2025 exam has "in the monitor" as a wrong option; that question is about CPU mode (answer A, in the CPU).

## Easy to mix up

- **Reference monitor vs. monitor in concurrency.** Same word, unrelated. This lecture has nothing on condition variables.
- **DAC vs. MAC.** The question is who may change the policy: the owner (DAC) or only trusted administration (MAC). It is not about how strict the rules are.
- **Secrecy vs. integrity.** Secrecy worries about writing *out* to the adversary (p21); integrity about reading *in* from the adversary (p22).
- **Labeling vs. transition state.** Labeling gives the first label; transition changes an existing one. SELinux writes both as `type_transition` (create vs. exec, p69).
- **LSM vs. SELinux.** LSM is the interface (hooks). It needs a module such as SELinux to decide.
- **Tamperproof is not secret, and mediation is not logging.** The design may be public, and denied requests need not be logged. Both were wrong options in 2025 Question 13.

**Slide notes.** p32: the figure lets "untrusted" subjects *write* "trusted" objects, which does not fit integrity protection; read it as an illustration of the three states, not as a policy to copy, and compare with Jaeger Ch 2. p37: the slide on *transition* state asks how to use "labeling state"; it probably means transition state. p70: "can edit passwd file" refers to `/etc/shadow` (`shadow_t`).
