# 12 - Isolation

27 November 2026 | Slides: six printed articles, listed below | [Course page 0C](https://github.itu.dk/pages/OSC/web26/isolation.html)

| Short name used here | File |
|---|---|
| **cgroups** | [12-isolation-0-cgroups.pdf](../slides/12-isolation-0-cgroups.pdf) |
| **namespaces** | [12-isolation-1-namespaces.pdf](../slides/12-isolation-1-namespaces.pdf) |
| **capabilities** | [12-isolation-2-capabilities.pdf](../slides/12-isolation-2-capabilities.pdf) |
| **containers** | [12-isolation-3-containers.pdf](../slides/12-isolation-3-containers.pdf) |
| **hardening-0** | [12-isolation-4-containers-hardening-0.pdf](../slides/12-isolation-4-containers-hardening-0.pdf) |
| **hardening-1** | [12-isolation-5-containers-hardening-1.pdf](../slides/12-isolation-5-containers-hardening-1.pdf) |

The PDFs are marked up in green. Those passages are a good guess at what was stressed in the lecture. A double green stroke seems to mark where to stop: cgroups p8, namespaces p9, capabilities p5, containers p4, hardening-0 p4, hardening-1 p11.

## Assigned reading

| Reading | Sections | Required or background |
|---|---|---|
| Robert, [Cgroups](https://www.stephane-robert.info/en/docs/linux/going-deeper/cgroups/) | whole page = deck cgroups | Required |
| Robert, [Namespaces](https://www.stephane-robert.info/en/docs/linux/going-deeper/namespaces/) | whole page = deck namespaces | Required |
| Robert, [Capabilities](https://www.stephane-robert.info/en/docs/linux/going-deeper/capabilities/) | whole page = deck capabilities | Required |
| Evans, [Overlay file system](https://jvns.ca/blog/2019/11/18/how-containers-work--overlayfs/) | whole post, **no slides, print it** | Required |
| Robert, [Containers (vs. virtual machines)](https://www.stephane-robert.info/en/docs/docker/containers-or-virtual-machines/) | whole page = deck containers | Required |
| Robert, [Container hardening: capabilities](https://www.stephane-robert.info/en/docs/devsecops/containers-iac/docker-security/) | whole page = deck hardening-0 | Required |
| Robert, [Container hardening: seccomp, AppArmor](https://www.stephane-robert.info/en/docs/docker/seccomp-and-apparmor-profiles-for-docker-containers/) | whole page = deck hardening-1 | Required |
| Robert, [What is a virtual machine](https://github.itu.dk/pages/OSC/web26/resources/what-is-a-virtual-machine_stephane-robert.pdf) ([French original](https://www.stephane-robert.info/docs/virtualiser/fondamentaux/quest-ce-quune-vm/)) | whole PDF, **no slides, print it** | Required |
| Robert, [VMs vs. containers vs. microVMs](https://github.itu.dk/pages/OSC/web26/resources/virtual-machine-container-microvm_stephane-robert.pdf) ([French original](https://www.stephane-robert.info/docs/cloud/fondamentaux/mutualisation-isolation-virtualisation-conteneurs/)) | whole PDF, **no slides, print it** | Required |
| Dixon, [Linux containers in 500 lines of code](https://blog.lizzie.io/linux-containers-in-500-loc.html) | whole post | Background (non-syllabus) |
| Red Hat, [Containers the Hard Way](https://redhatgov.io/workshops/containers_the_hard_way/) | tutorial | Exercise (alternative to following Robert's tutorials) |

No Dive into Systems section is assigned, and the book does not cover containers. The few useful sections are marked "(extra)". The overlay post and the two VM PDFs were not checked while making this index; the rows that point to them rest on general knowledge.

## Where to find it

"slides only" also means the matching online article, since the decks are printouts of the articles.

| Concept | Slides (deck and page) | Book section(s) | In short |
|---|---|---|---|
| **See / consume / may do** | namespaces p8 | slides only | Namespaces decide what a process *sees*, cgroups what it *consumes*, capabilities what it *may do*. A container uses all three. |
| cgroup: what it is; v1 vs. v2 | cgroups p1, p8 | slides only | A group of processes with resource caps; a directory under `/sys/fs/cgroup`. v2 has one unified hierarchy (`stat -fc %T` prints `cgroup2fs`). |
| Put a process in a cgroup | cgroups p2 | slides only | Write its PID to `cgroup.procs`. A process is in exactly one cgroup, and limits apply at once. |
| CPU limit `cpu.max` | cgroups p2 | slides only | "quota period" in microseconds: `20000 100000` = 20 % of one core. The process is throttled, not killed; it can overrun by a few ms, deducted from the next quota. |
| `cgroup.subtree_control` | cgroups p3 | slides only | Enables controllers for *children*. Such a cgroup cannot also hold processes ("Device or resource busy"). |
| Memory limit `memory.max` | cgroups p3-4 | slides only | Going over leads to an OOM kill, exit code 137 = 128 + 9 (SIGKILL). `CONSTRAINT_MEMCG` in the log means a cgroup limit, not a full machine. |
| Disk limit `io.max` | cgroups p4 | slides only | `major:minor rbps=...`. Enforced in the block layer, below the page cache, so cached reads are not slowed. |
| Process limit `pids.max` | cgroups p4-5 | [13.2.3](https://diveintosystems.org/singlepage/#_creating_and_destroying_processes) (extra, `fork`) | `fork` fails when the limit is reached; stops fork bombs. |
| What cgroups cannot do | cgroups p5 | slides only | No network bandwidth limit. Use `tc` or eBPF. |
| systemd owns cgroups | cgroups p5-6 | slides only | Hand-written values are overwritten at `daemon-reload` and lost at reboot. Use `systemctl set-property`. |
| cgroups in Docker and Kubernetes | cgroups p6-7 | slides only | `--cpus=0.5` becomes `cpu.max` 50000 100000. A CPU request becomes a weight; a memory request sets nothing. |
| Namespace: what it is, eight types | namespaces p1-2 | slides only | A private view of one resource, on the same kernel: PID, mount, network, UTS (host name), IPC, user, cgroup, time. |
| Same namespace or not? | namespaces p2; containers p2-3 | [17.16.2](https://diveintosystems.org/singlepage/#_proc_and_sys) (extra, `/proc`) | Compare the inode numbers in `/proc/PID/ns/`: equal number = shared. `lsns` lists them. |
| `unshare` | namespaces p3-5 | slides only | Creates *only* the namespaces you ask for. No `--net` means the host's network. |
| `--fork` with `--pid` | namespaces p3, p8 | [13.2.3](https://diveintosystems.org/singlepage/#_creating_and_destroying_processes) (extra) | The caller stays in the old PID namespace; only its children enter the new one. The first is PID 1. |
| `ps` still shows host processes | namespaces p3-4 | [17.16.2](https://diveintosystems.org/singlepage/#_proc_and_sys) (extra) | `ps` reads the inherited `/proc`. Remount it, or use `--mount-proc`. |
| User namespace, rootless | namespaces p4-6 | slides only | Maps UIDs: root inside = ordinary user outside. `/proc/self/uid_map` shows inside, outside, size. |
| Persistent network namespace | namespaces p5-6 | slides only | A namespace dies with its last process, unless anchored, as `ip netns` does in `/run/netns/`. |
| What default Docker isolates | namespaces p6 | slides only | Six of eight. *User* and *time* are shared, so root in the container is root on the host. |
| `nsenter` | namespaces p7 | slides only | Joins existing namespaces. `--net` alone lets you debug a container's network with host tools. |
| cgroup namespace limits nothing | namespaces p7-8 | slides only | It only hides the real cgroup path; the controllers set limits. |
| System calls behind it | namespaces p9 | [13.1.2](https://diveintosystems.org/singlepage/#_getting_the_os_to_do_something_interrupts_and_traps) (extra, system calls) | `clone`, `unshare`, `setns`. |
| Capability: what it is | capabilities p1 | slides only | One slice of root's power; 41 on the test kernel. Replaces "all or nothing". |
| Five sets, reading masks | capabilities p1-2; hardening-0 p1 | slides only | Permitted, Effective, Inheritable, Bounding, Ambient. One bit per capability in `/proc/PID/status`; decode with `capsh --decode=`. |
| File capabilities | capabilities p2-3 | [17.7](https://diveintosystems.org/singlepage/#fileperms) (extra, permissions) | `setcap ...=+ep file`, an alternative to setuid root. Lost when an update replaces the file. Never on `python3` and the like: every user's script would get it. |
| Capability through systemd | capabilities p3-4 | slides only | `AmbientCapabilities=` gives it to one service only, and survives package updates. |
| Dangerous capabilities | capabilities p5 | slides only | `CAP_SYS_ADMIN` (nearly root), `CAP_DAC_OVERRIDE` (ignores file permissions), `CAP_SYS_PTRACE` (reads others' memory). |
| Container = isolated process | containers p1, p3 | slides only | An ordinary host process with new namespaces and cgroup limits. No kernel of its own. |
| **Container vs. VM** | containers p1-2, p4 | [15.3.1](https://diveintosystems.org/singlepage/#_cloud_computing) (extra, VMs in the cloud) | A VM has its own kernel on a hypervisor; containers share the host kernel. VM = stronger boundary, higher cost. |
| Images and portability | containers p3 | slides only | An image has program and libraries, not the kernel, and is tied to a CPU architecture. |
| Overlay file system | none | [Evans](https://jvns.ca/blog/2019/11/18/how-containers-work--overlayfs/) | Stacks read-only lower layers under one writable upper layer. Changing a lower file first copies it up. |
| Hypervisor, microVM | containers p1-2 (hypervisor only) | [VM](https://github.itu.dk/pages/OSC/web26/resources/what-is-a-virtual-machine_stephane-robert.pdf), [microVM](https://github.itu.dk/pages/OSC/web26/resources/virtual-machine-container-microvm_stephane-robert.pdf) | A microVM is a stripped-down VM: own kernel, but much faster to start than a full VM. |
| Drop all capabilities, add back | hardening-0 p1-3 | slides only | Docker gives 14 by default (mask `a80425fb`). `--cap-drop ALL`, then add only what an error proves necessary. |
| `no-new-privileges` | hardening-0 p3-4 | slides only | Blocks *gaining* rights through setuid or file capabilities. Removes nothing already held. |
| `--device` vs. `--privileged` | hardening-0 p4 | slides only | `--device` opens one device with r/w/m. `--privileged` gives all capabilities and devices, and removes seccomp and AppArmor. |
| Capabilities vs. seccomp vs. AppArmor | hardening-1 p1-2 | slides only | Privileged operation? / system call allowed? / this path, network, mount allowed? All three must agree. |
| Active profiles; which layer refused? | hardening-1 p2-4 | [17.16.2](https://diveintosystems.org/singlepage/#_proc_and_sys) (extra) | `Seccomp: 2` in `/proc/1/status` = filter on, 0 = off; `/proc/1/attr/current` = AppArmor profile. To find the layer, remove one at a time on a test container. |
| seccomp profile | hardening-1 p4-6 | slides only | JSON: `defaultAction` + `syscalls` rules (`names`, `action`, `args`). Harden by *removing* a call from the allow rule. |
| AppArmor profile | hardening-1 p7-10 | slides only | Not allowed anywhere = implicit denial. `deny` wins over broader allows, and applies even in `complain` mode. |
| Limits of the profiles | hardening-1 p11 | slides only | seccomp cannot check paths, because it does not follow pointers. AppArmor profiles must be loaded on every host. |

## Formulas and procedures

**CPU limit.** Share of one core = quota / period. `cpu.max` = `50000 100000` is 0.5 core. For `--cpus=x` with a 100000 period: quota = x * 100000.

**Memory limit.** K, M, G are powers of 1024: 64M = 67108864, 128M = 134217728, 256M = 268435456, 512M = 536870912 bytes.

**What happens at the limit** (cgroups p2-5, summary p8)

| File | Effect | Sign |
|---|---|---|
| `cpu.max` | process is paused | `nr_throttled` in `cpu.stat` |
| `memory.max` | process is killed | `oom_kill` in `memory.events`, exit code 137 |
| `io.max` | I/O is slowed | measure it, with direct I/O |
| `pids.max` | `fork` fails | `max` in `pids.events` |

**`unshare` flags.** The slides mostly use the long forms, but the 2024 mock used the short ones (from the `unshare` manual):

| Long | Short | Creates a namespace? |
|---|---|---|
| `--mount` | `-m` | yes |
| `--uts` | `-u` | yes |
| `--ipc` | `-i` | yes |
| `--net` | `-n` | yes |
| `--pid` | `-p` | yes |
| `--user` | `-U` | yes |
| `--cgroup` | `-C` | yes |
| `--time` | `-T` | yes |
| `--fork` | `-f` | **no**, forks before running the command |
| `--map-root-user` | `-r` | **not a type of its own**: maps you to root in a user namespace (implies `--user`) |

**Isolated shell by hand** (namespaces p4): `sudo unshare --pid --net --fork --mount-proc bash`. Check with `echo $$` (prints 1), `ps aux` (only your processes) and `ip -brief addr` (only `lo`, down).

**Read `uid_map`.** `0 1000 1` = UID 0 inside is UID 1000 outside, for 1 UID. `1 100000 65536` = UID 1 inside is 100000 outside, 2 is 100001, and so on.

**Capability sets** (capabilities p2)

| Set | Line | Meaning |
|---|---|---|
| Permitted | `CapPrm` | what the process may switch on |
| Effective | `CapEff` | what the kernel checks now |
| Inheritable | `CapInh` | kept over `execve`, only together with the file's capabilities |
| Bounding | `CapBnd` | hard ceiling; once removed, never regained, also not by descendants |
| Ambient | `CapAmb` | kept when running an ordinary unprivileged program |

**Decode a mask by hand.** Write each hex digit as four bits and count from bit 0 on the right. Bits seen in the decks: 0 = CHOWN, 6 = SETGID, 7 = SETUID, 10 = NET_BIND_SERVICE, 13 = NET_RAW. So `c1` = 1100 0001 = CHOWN + SETGID + SETUID; `0x400` = NET_BIND_SERVICE; `0x2000` = NET_RAW.

**Which layer refused `mount`?** (hardening-1 p3)

| Container options | Refused by |
|---|---|
| none | seccomp |
| `seccomp=unconfined` | AppArmor |
| `--cap-add SYS_ADMIN` | AppArmor |
| `seccomp=unconfined` + `apparmor=unconfined` | missing capability |
| `--cap-add SYS_ADMIN` + `apparmor=unconfined` | nothing, it works |

**Container or VM?** (containers p4) Same app shipped everywhere, or many small services: container. Another kernel or OS, or tenants that do not trust each other: VM. Both together is common in the cloud.

## Exam questions on this

| Exam | Question | Asks | Concept | Official answer |
|---|---|---|---|---|
| 2024 mock | miscellaneous (f), [solution](../exams/osc24-mock-solution.pdf) p8-9 | Which namespaces `unshare -mipfnuUr /bin/bash` creates: mount, fork, network, root | `unshare` flags; namespaces p1, p3-4 | **mount, network** |
| 2025 exam | Question 15, [exam](../exams/osc25-exam.pdf) p6 | Why VMs isolate better than containers | Shared kernel; containers p1-2, p4 | **C**: containers share the same kernel |

In the mock command, `-f` (fork) and `-r` (map to root) are not namespaces. It also creates ipc, pid, uts and user namespaces, which were not among the options.

Nearby question, covered by another lecture: 2025 Question 12 (hardware that keeps user code out of kernel memory: **B**, the MMU). The 2025 re-exam (oral) topic list does not include this lecture.

## Easy to mix up

- **Namespace vs. cgroup.** View vs. consumption. The *cgroup namespace* is still only a view and limits nothing.
- **Root in a container.** Default Docker: UID 0 is the host's root, though with fewer capabilities. Rootless or user namespace: root inside, ordinary user outside.
- **UID 0 vs. capabilities.** Being root and holding capabilities are separate. With `--cap-drop ALL`, UID 0 fails at `chown`.
- **UTS vs. time namespace.** UTS is the host name. The time namespace shifts uptime clocks, not `date`.
- **`--cap-drop` vs. `no-new-privileges`.** The first removes what the process has; the second stops it from getting more. Use both.
- **EPERM vs. EACCES.** seccomp and missing capabilities usually give "Operation not permitted", AppArmor usually "Permission denied", but the message is only a hint: a seccomp profile can return EACCES, and AppArmor gives EPERM when it refuses a capability.

**Slide notes.** capabilities p2 says a capability missing from Permitted is out of reach for good, but the same page explains that a setuid or file-capability program can still grant it. The final ceiling is the bounding set. hardening-0 p7 is blank; the quiz and feedback boxes at the end of each deck can be skipped, but the "Key points" lists there are good summaries.
