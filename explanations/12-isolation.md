# Isolation and containers, explained from scratch

This text builds on five earlier ones. From [Computer architecture](03-architecture.md) ("the third text") it reuses [user and kernel mode](03-architecture.md#10-user-mode-and-kernel-mode), [system calls](03-architecture.md#system-calls) and [virtual memory](03-architecture.md#7-virtual-memory). From [Concurrency](04-concurrency.md) ("the fourth text") it reuses [`fork`](04-concurrency.md#4-fork-making-a-process), [processes](04-concurrency.md#2-process-states) and [signals](04-concurrency.md#signals). From [The kernel](09-kernel.md) ("the ninth text") it reuses [file descriptors](09-kernel.md#2-file-descriptors-fork-dup-and-pipes), [the `/proc` file system](09-kernel.md#9-vfs-proc-and-fuse) and [mounting](09-kernel.md#mounting). From [Hooks](10-hooks.md) and [Monitors](11-monitors.md) it reuses the [reference monitor](11-monitors.md#8-the-reference-monitor) and the [Linux Security Module (LSM)](11-monitors.md#9-linux-security-modules-lsm) framework. Those are links to follow, not reading to repeat.

The question of this text is: **how do you run a program on one ordinary Linux machine, with one kernel, so that it cannot see, use up, or damage the rest of the machine — even if it is broken into?** The answer is not one big feature called "container". It is three smaller kernel features — **namespaces**, **cgroups** and **capabilities** (with **seccomp** and **AppArmor** on top) — bolted onto an ordinary process. A **container** *is* an ordinary process with those bolts tightened; understand the three features and it stops being magic.

**Contents**

1. [The three questions](#1-the-three-questions)
2. [Containers versus virtual machines](#2-containers-versus-virtual-machines)
3. [Namespaces: what a process may *see*](#3-namespaces-what-a-process-may-see)
4. [Cgroups: what a process may *consume*](#4-cgroups-what-a-process-may-consume)
5. [Capabilities: what a process may *do*](#5-capabilities-what-a-process-may-do)
6. [seccomp and AppArmor: two more gates](#6-seccomp-and-apparmor-two-more-gates)
7. [Images and the overlay file system](#7-images-and-the-overlay-file-system)
8. [Starting a container, step by step](#8-starting-a-container-step-by-step)
9. [Least privilege and defence in depth](#9-least-privilege-and-defence-in-depth)
10. [Mixed exam-like questions](#10-mixed-exam-like-questions)
11. [All the rules in short](#all-the-rules-in-short)

---

## 1. The three questions

Think of a program as a guest you have let into your house. To keep it from causing trouble you ask three questions, and the kernel has a separate mechanism to answer each:

| Question | Plain words | Kernel mechanism | What it controls |
|---|---|---|---|
| What may it **see**? | which rooms it can look into | **namespaces** | processes, files, network, host name… |
| What may it **consume**? | how much food, water, power | **cgroups** | CPU, memory, disk I/O, process count |
| What may it **do**? | which privileged actions | **capabilities**, **seccomp**, **AppArmor** | system calls and privileged operations |

```
            a process
         /      |       \
    SEE       CONSUME     DO
 namespaces   cgroups   capabilities + seccomp + AppArmor
 (a view)     (a quota)  (a permission)
```

These are three *independent* axes. A process can see very little but still eat all the memory; it can see everything but be forbidden every privileged action. You set each one on its own.

A **container** is nothing more than a normal host process that has been given:

- new **namespaces**, so it sees a small private world instead of the whole machine;
- a **cgroup** with limits, so it cannot consume more than its share;
- a trimmed set of **capabilities** (plus a seccomp filter and usually an AppArmor profile), so it may do only a little.

There is **no "container" object in the kernel**. Run `ps` on the host and the container's processes show up as ordinary processes, because that is all they are. "Container" is just a word for *a process dressed in these three kinds of restriction*; Docker, Podman and Kubernetes set them up for you. And the process runs on the **same kernel** as everything else — the one fact that separates a container from a virtual machine, and the most-asked exam point, so we start there.

**Watch out.** Keep the three verbs apart; the exam leans on it. A namespace never limits how much you use (that is cgroups), and a cgroup never hides anything (that is namespaces).

### Check yourself

1. Name the three questions and the mechanism that answers each.
2. Is there a "container" data structure in the Linux kernel?

**Answers.** 1. See → namespaces; consume → cgroups; do → capabilities (with seccomp and AppArmor). 2. No. A container is an ordinary process wearing new namespaces, cgroup limits and reduced capabilities.

---

## 2. Containers versus virtual machines

Both run several workloads on one physical computer, but they draw the boundary in different places.

A **virtual machine (VM)** is a whole fake computer. A program called a **hypervisor** pretends to be hardware — CPU, memory, disk, network card — and on that fake hardware runs a *complete separate operating system* with **its own kernel**. The guest kernel thinks it owns the machine.

A **container** shares the host's **one** kernel. The processes inside call the *same* kernel as everything else; they are only fenced off with namespaces and cgroups. It has no kernel of its own.

```
   CONTAINERS                         VIRTUAL MACHINES
  +------+ +------+ +------+         +--------+ +--------+
  | app  | | app  | | app  |         | app    | | app    |
  | libs | | libs | | libs |         | libs   | | libs   |
  +------+ +------+ +------+         | guest  | | guest  |
  |  namespaces + cgroups  |         | kernel | | kernel |
  +------------------------+         +--------+ +--------+
  |   one shared  KERNEL   |         |     hypervisor     |
  +------------------------+         +--------------------+
  |       hardware         |         |     hardware       |
  +------------------------+         +--------------------+
```

### Hypervisor types, in a line

A **type 1 (bare-metal)** hypervisor runs directly on the hardware with no host OS under it (Xen, ESXi; the usual data-centre and cloud choice). A **type 2 (hosted)** hypervisor runs as a program *inside* an ordinary OS (a VM app on a laptop); convenient, a little slower because of the host OS in the middle.

A **microVM** sits between: a real VM with its **own kernel** (so it keeps the strong boundary) but stripped down — no fake graphics, no legacy devices, a minimal kernel — so it boots in tens of milliseconds, fast enough to start one per request. Firecracker (behind AWS Lambda) is the example: VM-strength isolation at close to container speed.

### Security and cost

| | Container | Virtual machine |
|---|---|---|
| Kernel | **shared** with the host | **its own**, separate |
| Boundary to escape | the whole kernel (namespaces/cgroups/caps) | the hypervisor |
| Attack surface | the *whole* kernel system-call interface | a small hypervisor interface |
| Start-up | milliseconds | seconds (microVM: tens of ms) |
| Size | MBs (no kernel, no OS) | GBs (full OS) |
| Density | hundreds per host | tens per host |

Because a container shares the kernel, **one kernel bug reached through a system call can let a process break out onto the host or its neighbours**; a VM guest would first have to break the *much smaller* hypervisor interface. That smaller surface is exactly why a VM is the stronger boundary — not because "a VM has more memory" or "a container has no OS" (it has one — the *host's*); being heavier is a consequence of the second kernel, not the reason it is safer. (Start-up times and sizes above are rough orders of magnitude, depending on image, kernel and machine.)

> **This is the 2025 exam question (Q15).** "When isolating processes from one another, why do virtual machines offer a stronger security boundary than containers?"
> A. VMs track all memory references of processes, thus preventing interaction.
> B. VMs virtualize hardware-level capability mechanisms.
> C. containers share the same kernel.
> D. containers do not provide any kind of process isolation.
>
> **Answer: C.** The VM guest has its own kernel behind a small hypervisor; containers all run on the one host kernel, so a kernel-level escape in one threatens the rest. A and B are inventions; D is false — containers *do* isolate (namespaces, cgroups), just less strongly.

### When to choose which

- **Container:** the same application shipped to many places, or many small trusted services (microservices), where you want speed and density.
- **VM (or microVM):** a different kernel or OS (Windows on a Linux host), or tenants who do not trust one another's kernel bugs.
- **Both:** common in the cloud — containers running *inside* VMs, so one tenant's containers share a kernel but different tenants are separated by a hypervisor.

### Check yourself

1. In one sentence, the core difference between a container and a VM.
2. A cloud provider runs untrusted customer code. Container or VM, and why?
3. What is a microVM for?

**Answers.** 1. A VM has its own kernel on a hypervisor; a container shares the host's one kernel. 2. VM — the hypervisor boundary is far smaller than the whole kernel, so a kernel bug does not let one customer reach another. 3. VM-strength isolation (own kernel) with near-container start-up speed.

---

## 3. Namespaces: what a process may *see*

### The idea

A **namespace** is a **private view of one kind of system resource**. Normally every process shares one global view: one list of process IDs, one set of mount points, one network, one host name. A namespace splits one of these into independent copies — two processes in different namespaces of the same type look at the same kernel but see different things. The resource underneath is still one shared kernel; only the *view* is split. This is why containers are cheap: no second kernel, just a different label on some kernel tables.

### The eight types

There are **eight** kinds. Each makes exactly *one* thing private:

| Namespace | Short flag | What becomes private |
|---|---|---|
| **mount** (`mnt`) | `-m` | the set of mount points — which file systems are visible and where |
| **PID** | `-p` | process IDs — its own tree, its own PID 1 |
| **network** (`net`) | `-n` | network interfaces, addresses, routes, ports, firewall |
| **UTS** | `-u` | the host name and domain name |
| **IPC** | `-i` | System V / POSIX shared memory, semaphores, message queues |
| **user** | `-U` | user and group ID mappings (who is "root") |
| **cgroup** | `-C` | the cgroup directory a process *thinks* it is in |
| **time** | `-T` | the offset of the boot and monotonic clocks (uptime), **not** wall-clock `date` |

(UTS is a historical name — "UNIX Time-sharing System" — but today it just means the host name.)

### Same namespace or not? The inode test

Each namespace the kernel owns has a number, like a serial number. For a process you find it under `/proc/PID/ns/`, where each file is a symlink naming its namespace as `type:[number]`. **Two processes are in the same namespace exactly when the number matches.** That one test answers every "are these two in the same X namespace?" question.

Here are the host's numbers, then the effect of asking for **one** new namespace. `unshare` runs a command with new namespaces of the types you ask for — and *only* those types:

```
$ for n in uts net; do readlink /proc/self/ns/$n; done   # the host
uts:[4026531838]
net:[4026531833]
$ unshare --uts --fork bash -c 'readlink /proc/self/ns/uts; readlink /proc/self/ns/net'
uts:[4026532304]      <- NEW number: a fresh UTS namespace (its own host name)
net:[4026531833]      <- SAME as the host: network still shared
```

The UTS number changed, the network number did not: we asked only for a new UTS namespace, so everything else is still shared. A new number means a new, isolated view; the same number means still shared. The tool `lsns` lists every namespace on the machine. (These are real readings from the environment this text was prepared in; the numbers are just identifiers — only *equal vs. not equal* matters.)

### The PID namespace in detail

The PID namespace is the clearest to study because it has an inside and an outside view of the *same* process.

- Inside a new PID namespace, numbering restarts: the first process is **PID 1**.
- The host still sees that process under its real, larger PID.
- So one process has **two** PIDs: a small one inside, a big one outside. A process inside **cannot see** any process outside its namespace.

PID 1 is special in UNIX: it reaps orphans, and if it exits the whole namespace is torn down. In a container PID 1 is your program (or a small init helper). Making one by hand:

```
$ unshare --pid --fork --mount-proc bash -c 'ps -e -o pid,comm --no-headers; true'
      1 bash
      2 ps
```

`bash` is PID 1 inside, and `ps` sees only this little world's own processes. Two flags make it work, and both are classic exam traps:

- **`--fork` (`-f`).** `unshare` itself does *not* enter the new PID namespace; a PID namespace only takes effect for **new children**. So `unshare` must fork a child to be the first process inside — that child becomes PID 1. Without `--fork`, the shell keeps its **host** PID:

  ```
  $ unshare --pid --mount-proc bash -c 'echo $$'
  8954                 <- NOT 1: the shell stayed in the old PID namespace
  ```

  The rule to memorise: **the caller stays in the old PID namespace; only its children enter the new one.**

- **`--mount-proc`.** `ps` reads the [`/proc`](09-kernel.md#9-vfs-proc-and-fuse) file system, and a fresh PID namespace does **not** get a fresh `/proc` — you inherit the host's, so `ps` would still list host processes. `--mount-proc` gives you a new mount namespace and mounts a fresh `/proc` that reflects the new PID namespace, so `ps` shows the truth.

**Watch out.** "I made a PID namespace but `ps` still shows everything" has two causes: you forgot `--fork` (shell still outside), or you forgot to remount `/proc` (`ps` reads the old one). Namespacing PIDs and *showing* them are two different jobs.

### The other namespaces, briefly

- **mount (`-m`)** — its own list of mounts; mounting inside does not touch the host. A container uses this for its own root file system: it mounts the image and `pivot_root`s into it, so `/` inside is the image.
- **network (`-n`)** — its own interfaces. A brand-new network namespace has **only `lo`, and it is down**: no connectivity until you add a virtual cable (a `veth` pair) to the host. No `--net` means the container shares the *host's* network.
- **UTS (`-u`)** — its own host name, so `hostname mybox` inside does not rename the host.
- **IPC (`-i`)** — its own shared-memory segments and message queues.
- **time (`-T`)** — shifts the **uptime/monotonic** clocks (`/proc/uptime`, `CLOCK_MONOTONIC`); it does **not** change the wall clock, so `date` is unaffected. (UTS = *name* of the host, time = *uptime* clock — do not swap them.)
- **cgroup (`-C`)** — changes only the cgroup *path* a process sees under `/proc/self/cgroup`. **It limits nothing** — limiting is done by cgroup *controllers* (part 4).

**Watch out.** The cgroup *namespace* and *cgroups* are different things with similar names. The namespace hides the path (a *see* thing); cgroups set the limits (a *consume* thing).

### The user namespace and `uid_map`

The **user namespace** makes **rootless** containers possible. It maps user and group IDs between inside and outside, so a process can be **root (UID 0) inside** while being an **ordinary unprivileged user outside** — that "root" is powerless on the host, able to touch only what its real outside UID owns. The mapping lives in `/proc/PID/uid_map` (and `gid_map`), three numbers per line:

```
   <first ID inside>   <first ID outside>   <count>
```

Read it as: "ID *inside* maps to ID *outside*, for *count* IDs in a row." The formula for a single ID *n*, valid while `first_in ≤ n < first_in + count`, is:

```
   outside = first_out + (n − first_in)
```

**Example A — `0 1000 1`.** One ID mapped: inside 0 → outside 1000, so root inside *is* user 1000 outside. The typical rootless line; nothing else is mapped.

**Example B — `1 100000 65536`.** Inside UID 1 → outside 100000, for 65536 IDs. By hand:

```
   inside 1      -> 100000 + (1-1)      = 100000
   inside 5      -> 100000 + (5-1)      = 100004
   inside 65536  -> 100000 + (65536-1)  = 165535
```

Big container systems hand each container its own 65536-wide block so no two containers' "root" map to the same host user.

Making one with `--map-root-user` (short `-r`), which creates a user namespace and maps your current ID to 0 inside:

```
$ unshare -Ur bash -c 'id; cat /proc/self/uid_map'
uid=0(root) gid=0(root) groups=0(root)
         0          0          1
```

Here `uid_map` reads `0 0 1` because this environment already runs as outside-UID 0; a normal login (outside UID 1000) would read `0 1000 1`. Either way: inside you are root, outside you are whoever you already were. A user namespace with **no** map at all leaves you as `nobody`:

```
$ unshare -U bash -c 'id'
uid=65534(nobody) gid=65534(nogroup) groups=65534(nogroup)
```

**Watch out.** The column order is **inside, outside, length** — the first number is always what you are *called inside*. Reading `0 1000 1` as "root maps to 1000 users" or getting the order backwards is the usual slip.

### `unshare` flags, long and short, and the exam exercise

Both long and short forms exist, and exam questions tend to use the short ones bundled together, so know the table cold:

| Long | Short | Makes a namespace? |
|---|---|---|
| `--mount` | `-m` | yes (mount) |
| `--uts` | `-u` | yes (UTS) |
| `--ipc` | `-i` | yes (IPC) |
| `--net` | `-n` | yes (network) |
| `--pid` | `-p` | yes (PID) |
| `--user` | `-U` | yes (user) |
| `--cgroup` | `-C` | yes (cgroup) |
| `--time` | `-T` | yes (time) |
| `--fork` | `-f` | **no** — it `fork`s before running the command |
| `--map-root-user` | `-r` | **no type of its own** — maps you to root *inside* a user namespace (implies `--user`) |

The trap is `-f` and `-r`: they sit right next to the namespace flags but are **not** namespaces. `-f` only controls forking; `-r` only sets up a mapping inside the *user* namespace that `-U` (or `-r` itself) already made.

> **Worked exam exercise (2024 mock, part f).** *Which namespaces get created when `unshare -mipfnuUr /bin/bash` is run?* Options given: mount, fork, network, root (pick all that apply).
>
> Split the bundled flags: `-m -i -p -f -n -u -U -r`.
> - `-m` → mount, `-i` → IPC, `-p` → PID, `-n` → network, `-u` → UTS, `-U` → user.
> - `-f` → **fork**: not a namespace. `-r` → **map-root-user**: not a namespace of its own.
>
> From the four options, the namespaces actually created are **mount and network**. (The command also makes IPC, PID, UTS and user namespaces, but those were not among the options; it makes **no** cgroup or time namespace, because `-C` and `-T` were not given.)
>
> Checked for real by reading `/proc/self/ns/*` inside that exact command. The six — `mnt`, `ipc`, `pid`, `net`, `uts`, `user` — all showed fresh numbers; `cgroup` and `time` kept the host's:
>
> ```
> inside unshare -mipfnuUr:
>   mnt ipc pid net uts user  -> all NEW numbers (≠ host)
>   cgroup -> 4026531835   (SAME as host)
>   time   -> 4026531834   (SAME as host)
> ```

### clone, unshare, setns, nsenter — and when a namespace dies

Three [system calls](03-architecture.md#system-calls) do all the work:

| Call | What it does |
|---|---|
| `clone` | create a *new process* already in new namespaces, in one step (how a runtime really starts a container) |
| `unshare` | move the *calling* process into new namespaces (what the `unshare` tool uses) |
| `setns` | **join** an existing namespace (how `nsenter` steps into a running container) |

`nsenter` is the user tool over `setns`. A handy trick: `nsenter --target PID --net` enters only the *network* namespace, so you can debug a container's networking with host tools while leaving everything else alone.

**When does a namespace die?** A namespace exists as long as something refers to it — a process in it, an open file descriptor, or a bind-mount of its `/proc/PID/ns/` file. A plain namespace with one process disappears the moment that process exits. That is why `ip netns add` **anchors** a network namespace by bind-mounting it under `/run/netns/`: the mount is a reference, so the namespace outlives any process and you can re-enter it later.

### Check yourself

1. You run `unshare --pid bash` and `echo $$` prints 9000, not 1. What did you forget, and why does it matter?
2. `uid_map` reads `0 100000 65536`. What outside UID is inside UID 7?
3. Does the **cgroup namespace** limit how much CPU a process gets?

**Answers.** 1. `--fork`: without it the shell stays in the old PID namespace and keeps its host PID; only a forked child becomes PID 1. 2. 100000 + (7 − 0) = **100007**. 3. No — it only hides the cgroup path; CPU limits come from cgroup controllers (part 4).

---

## 4. Cgroups: what a process may *consume*

### Directories as a control panel

A **control group (cgroup)** is a set of processes with limits on the resources they may consume: CPU time, memory, disk I/O, number of processes. The version to know is **cgroups v2**, a single **unified hierarchy**: one tree of directories under `/sys/fs/cgroup`. You do not call a special API; you **make directories and write to files**. `stat -fc %T /sys/fs/cgroup` prints `cgroup2fs` when it is mounted. (v1 had a separate tree per controller; v2 unified them.)

```
/sys/fs/cgroup/                 <- the root cgroup
    cgroup.controllers          which controllers exist here
    cgroup.subtree_control      which controllers the children may use
    mygroup/                    <- a child cgroup you made with mkdir
        cgroup.procs            PIDs in this cgroup (write a PID to add it)
        cpu.max                 CPU limit
        memory.max              memory limit
        pids.max                process-count limit
        io.max                  disk-I/O limit
        cpu.stat, memory.events counters that show enforcement
```

- Make a cgroup: `mkdir /sys/fs/cgroup/mygroup`. The kernel fills it with control files automatically.
- Put a process in it: `echo 1234 > /sys/fs/cgroup/mygroup/cgroup.procs`.
- A process is in **exactly one** cgroup, and the limits apply **immediately**.

> This environment exposes `/sys/fs/cgroup` as a stub with no controllers delegated, so the control-file contents below follow the standard v2 interface and the arithmetic is worked by hand; the only live run shown is the exit-code demo, which needs no cgroup.

**Enabling controllers for children: `subtree_control`.** A controller (`cpu`, `memory`, `io`, `pids`) must be turned on *for a cgroup's children* before you can set that resource on them, by writing to the parent's `cgroup.subtree_control`:

```
# echo "+cpu +memory" > /sys/fs/cgroup/cgroup.subtree_control
```

A cgroup that enables controllers for its children **may not also hold processes of its own** (except the root) — the **no-internal-process rule** (adding a process to such a node gives `Device or resource busy`). So processes live on the **leaves**; inner cgroups just organise and distribute.

```
          root
           |  subtree_control: +cpu +memory
        +--+--+
       svcA   svcB      <- processes live HERE, on the leaves
   (not in the middle node that distributes the resource)
```

### CPU limit: `cpu.max`

`cpu.max` holds two numbers, **quota** and **period**, in microseconds; the default is `max 100000` (no limit):

```
   cpu.max:  <quota> <period>
```

In each `period`, the group may use at most `quota` microseconds of CPU time. The share of **one** core is simply `quota / period`:

- `20000 100000` → 20000/100000 = **0.2 of one core**.
- `50000 100000` → 50000/100000 = **0.5 of one core**.

Going the other way, Docker's `--cpus=X` becomes quota = X × 100000, period 100000: `--cpus=0.5` → `50000 100000`, `--cpus=1.5` → `150000 100000` (more than one core; fine on a multi-core host).

**What throttling looks like.** The process is **not killed** — it is *paused*. When it has used its quota for the current period, the kernel stops scheduling it until the next period starts:

```
   period = 100 ms, quota = 20 ms  (0.2 core)
   |#### . . . . . . . .|#### . . . . . . . .|#### . . .
    ^runs 20ms          ^new period, runs again
    ^-------paused the rest of the period-------^
```

A task may overrun by a couple of milliseconds; that debt is taken off the next quota. The sign is `nr_throttled` rising in `cpu.stat`. **The usual mistake** is expecting the process to be killed when it is busy — it is not, it just runs slower, in bursts. CPU limits throttle; only memory limits kill.

### Memory limit: `memory.max` and the OOM kill

`memory.max` is a single number of **bytes** — a hard ceiling. The suffixes K, M, G are **powers of 1024** (not 1000):

| You write | Bytes |
|---|---|
| 64M | 64 × 1024² = **67108864** |
| 128M | **134217728** |
| 256M | **268435456** |
| 512M | **536870912** |

When the group's usage reaches the limit and cannot be reclaimed, the kernel invokes the **OOM (out-of-memory) killer** *inside that cgroup* — it kills a process in the group, not a random one elsewhere, by **SIGKILL** (signal 9).

**The magic number 137.** A shell reports a process killed by signal *n* as exit status **128 + n**. SIGKILL is signal 9, so an OOM kill shows up as **137 = 128 + 9** — provable without any cgroup, just by sending SIGKILL and reading the code:

```
$ bash -c 'sleep 30 & p=$!; kill -9 $p; wait $p; echo "exit code = $?"'
bash: line 1: 9041 Killed   sleep 30
exit code = 137
```

So **exit code 137 almost always means "killed, probably OOM"**. The kernel log says *which* OOM it was: `constraint=CONSTRAINT_MEMCG` means a **cgroup** limit was hit — *your* limit — not the whole machine running dry (that would be `CONSTRAINT_NONE`); in the cgroup's files, `oom_kill` rising in `memory.events` is the sign. This is the commonest container puzzle: a program dies with 137 and the fix is a bigger `memory.max` or a smaller program, not more host RAM.

**The usual mistake** is reporting bytes as powers of 1000 ("128M = 128000000" — wrong, it is 134217728), or reading exit 137 as "error 137" instead of "killed by signal 9".

### Disk I/O: `io.max`, and process count: `pids.max`

- **`io.max`** limits disk bandwidth per device, keyed by its `MAJOR:MINOR` numbers: `8:0 rbps=1048576 wbps=1048576` (bytes/s read/write). It is enforced in the **block layer, below the page cache**, so a read already cached in memory is **not** slowed — only real trips to disk are (to test it, use direct, uncached I/O). Over the limit, I/O is **delayed**, not failed.
- **`pids.max`** caps how many processes/threads the group may have. At the limit, [`fork`](04-concurrency.md#4-fork-making-a-process) **fails** — the standard defence against a **fork bomb**: the bomb hits its own ceiling and the rest of the machine keeps running. The sign is `max` climbing in `pids.events`.

### What happens at each limit — a summary

| File | At the limit the process is… | Killed? | Sign |
|---|---|---|---|
| `cpu.max` | **paused** (throttled) | no | `nr_throttled` in `cpu.stat` |
| `memory.max` | **killed** (OOM, SIGKILL), exit **137** | **yes** | `oom_kill` in `memory.events` |
| `io.max` | **slowed** (I/O delayed) | no | measure with direct I/O |
| `pids.max` | blocked: **`fork` fails** | no | `max` in `pids.events` |

**What cgroups cannot do.** There is **no network-bandwidth** controller in cgroup v2. To shape network traffic you use `tc` (traffic control) or an eBPF program (the [tenth text](10-hooks.md)), not a cgroup file.

### Limits in a tree, the runtimes, and systemd

Cgroups form a tree, and **a child can never exceed its parent**: if the parent's `memory.max` is 256M and a child writes `512M`, the child is still held to 256M, because all the child's memory is also charged to the parent. The **tightest** limit along the path to the root wins.

```
   parent  memory.max = 256M
      |
   child   memory.max = 512M   -> effectively 256M (parent caps it)
```

- **Docker** translates its flags into these files: `--cpus=0.5` → `cpu.max 50000 100000`, `--memory=256m` → `memory.max 268435456`, `--pids-limit=100` → `pids.max 100`.
- **Kubernetes:** a CPU **limit** becomes a `cpu.max` quota (a hard cap); a CPU **request** becomes a *weight* (`cpu.weight`, a share only when the CPU is busy); a memory **request** sets *nothing* on `memory.max`, while a memory **limit** sets it.
- **systemd** owns the cgroup tree on a modern Linux: a hand-edited cgroup file is overwritten at `daemon-reload` and lost at reboot, so use `systemctl set-property name.service MemoryMax=256M` instead.

### Check yourself

1. A container has `memory.max = 268435456`. How many MiB, and what exit code appears if it is OOM-killed?
2. A fork bomb runs in a cgroup with `pids.max = 100`. What stops it?
3. Why does a cached read ignore `io.max`?

**Answers.** 1. 268435456 / 1024² = **256 MiB**; exit **137** (128 + 9, SIGKILL). 2. `fork` starts failing once 100 processes exist, so the bomb cannot grow. 3. `io.max` is enforced in the block layer, below the page cache, so reads served from cache never reach it.

---

## 5. Capabilities: what a process may *do*

### Root, cut into slices

Classic UNIX is **all-or-nothing**: **root** (UID 0) may do *everything*, everyone else is checked against file permissions. Too coarse — a program that only needs to bind port 80 must run as full root, and if broken into hands the attacker the whole machine.

**Capabilities** cut root's power into about **forty** independent slices (the course's reference kernel counts 41), so a process can hold just the one or two it needs. A few:

| Capability | Lets the process… |
|---|---|
| `CAP_CHOWN` | change the owner of files |
| `CAP_DAC_OVERRIDE` | **ignore** file read/write/execute permission bits |
| `CAP_NET_BIND_SERVICE` | bind to a privileged port (< 1024) |
| `CAP_NET_RAW` | use raw sockets (e.g. `ping`) |
| `CAP_SYS_PTRACE` | read/write other processes' memory |
| `CAP_SYS_ADMIN` | a huge grab-bag — mount and many admin ops; "nearly root" |

So "root" really means "UID 0 **and** a full capability set." Strip the capabilities and UID 0 can do very little — the separation at the heart of container hardening. A web server, for instance, can hold just `CAP_NET_BIND_SERVICE` and have *none* of root's other powers.

### The five sets

Each process carries **five** capability sets. Each is a bitmask with one bit per capability; you read them in `/proc/PID/status`:

| Set | `/proc` line | Meaning |
|---|---|---|
| **Permitted** | `CapPrm` | the capabilities the process *may* switch on |
| **Effective** | `CapEff` | the ones the kernel checks **right now** |
| **Inheritable** | `CapInh` | kept across `execve`, but only together with the new file's capabilities |
| **Bounding** | `CapBnd` | a hard ceiling; once a capability is dropped from here it can **never** be regained, not even by children |
| **Ambient** | `CapAmb` | kept when running an ordinary (non-privileged) program, so a launcher can pass a capability through `exec` |

For everyday reasoning two matter most: **Effective** (what counts at the moment of the check) and **Bounding** (the ceiling you can never climb back over — the real tool for hardening).

### Reading a mask bit by bit

A capability mask is printed in **hexadecimal**. To decode it: write each hex digit as **four bits**, then number the bits **from 0 on the right**; bit *k* set means capability number *k* is present. The low numbers you meet most:

| Bit | Capability | Bit | Capability |
|---|---|---|---|
| 0 | `CAP_CHOWN` | 10 | `CAP_NET_BIND_SERVICE` |
| 1 | `CAP_DAC_OVERRIDE` | 12 | `CAP_NET_ADMIN` |
| 6 | `CAP_SETGID` | 13 | `CAP_NET_RAW` |
| 7 | `CAP_SETUID` | 19 | `CAP_SYS_PTRACE` |
| | | 21 | `CAP_SYS_ADMIN` |

**Worked example — `0xc1`.** Expand each hex digit to four bits and number from the right:

```
   0x c    1
      1100 0001
 bit: 7654 3210      <- bit numbers (right = 0)
   set bits: 0, 6, 7
```

So `0xc1` = `CAP_CHOWN` (0) + `CAP_SETGID` (6) + `CAP_SETUID` (7). Check: 1 + 2⁶ + 2⁷ = 1 + 64 + 128 = 193 = 0xc1. ✓ Confirmed with the standard decoder:

```
$ capsh --decode=c1
0x00000000000000c1=cap_chown,cap_setgid,cap_setuid
```

A few more, all checked against `capsh` in this environment:

```
   0x400    = bit 10         -> cap_net_bind_service
   0x2000   = bit 13         -> cap_net_raw
   0x3000   = bits 12,13     -> cap_net_admin, cap_net_raw
   0x440    = bits 6,10      -> cap_setgid, cap_net_bind_service
   0x80000  = bit 19         -> cap_sys_ptrace
   0x200000 = bit 21         -> cap_sys_admin
```

To read your own live sets: `grep Cap /proc/self/status`, then `capsh --decode=<value>`. Here `CapEff` read `000001fffeffffff`, which `capsh` expands to 40 capabilities — nearly the full set, as befits a root shell.

**The usual mistake** is numbering bits from the left, or from 1. Bits are numbered **from 0, from the right**, and a hex digit is exactly **four** bits — so `0xc1` is 8 bits (`1100 0001`), not two.

### File capabilities versus setuid

How does a program *get* a capability? Two ways:

- **setuid root** (the old way): a file marked setuid runs as its owner. If the owner is root, the program runs as **full root** — all ~40 capabilities. A single bug is a whole-machine compromise.
- **file capabilities** (the modern way): mark the file with *only* the capabilities it needs. `setcap cap_net_bind_service=+ep ./server` lets `./server` bind low ports as a normal user, with exactly **one** capability (bit 10) in its permitted+effective sets and nothing more. A bug leaks only that one slice.

```
   setuid root   ->  program runs with ALL ~40 capabilities
   file cap +ep  ->  program runs with the ONE capability you set
```

**Watch out.** File capabilities are stored on the file, so a package update that *replaces* the binary loses them. For a long-lived service, systemd's `AmbientCapabilities=` is steadier — it gives the capability to that one service and survives updates. And **never** put a capability on a shared interpreter like `python3`: *every* script any user runs would then start with that power.

### UID 0 is not the same as "has capabilities"

Being root (UID 0) and holding capabilities are **separate**. In a `--cap-drop ALL` container you can be UID 0 but hold nothing — then even `chown` fails with *Operation not permitted*, because the kernel checks the *capability* (`CAP_CHOWN`), not the UID. "Root" there is a hollow title. The hardening recipe uses this directly — **drop all, add back only what is proven necessary**:

```
   docker run --cap-drop ALL ...                      # keep no capability
   docker run --cap-drop ALL --cap-add NET_BIND_SERVICE ...   # add back exactly one
```

By default Docker already drops most of root's power and keeps only **14** capabilities, the mask `a80425fb`. Decoding it (checked with `capsh`) gives exactly these fourteen — bits 0,1,3,4,5,6,7,8,10,13,18,27,29,31:

```
$ capsh --decode=00000000a80425fb
...=cap_chown,cap_dac_override,cap_fowner,cap_fsetid,cap_kill,cap_setgid,
    cap_setuid,cap_setpcap,cap_net_bind_service,cap_net_raw,cap_sys_chroot,
    cap_mknod,cap_audit_write,cap_setfcap
```

Notice what is *absent*: `CAP_SYS_ADMIN` (21), `CAP_NET_ADMIN` (12), `CAP_SYS_PTRACE` (19), `CAP_SYS_MODULE` — the dangerous ones are left out on purpose. Harden further by dropping even those you do not use; `capsh --drop=cap_chown` really removes it — checked live, the bounding set afterwards no longer lists `cap_chown`.

The three capabilities that come closest to full root: **`CAP_SYS_ADMIN`** (mount and many admin calls — "nearly root"; avoid it), **`CAP_DAC_OVERRIDE`** (ignores *all* file permission bits, so reads or writes any file), and **`CAP_SYS_PTRACE`** (reads and writes other processes' memory, so it can steal their secrets).

### Check yourself

1. Decode `0x440` by hand.
2. A process is UID 0 but its `CapEff` is `0`. Can it `chown` a file?
3. Why prefer `setcap cap_net_bind_service=+ep` over making a server setuid root?

**Answers.** 1. `0x440` = `0100 0100 0000` → bits 6 and 10 → `CAP_SETGID` and `CAP_NET_BIND_SERVICE`. 2. **No** — `chown` needs `CAP_CHOWN` in the effective set; being UID 0 is not enough. 3. setuid root grants all ~40 capabilities; `setcap` grants only the one needed, so a bug leaks far less.

---

## 6. seccomp and AppArmor: two more gates

Capabilities answer "is this *privileged operation* allowed?" Two more gates sit alongside, each answering a *different* question; for an action to go through, **all three that apply must say yes**.

| Gate | Question it answers | Granularity |
|---|---|---|
| **capabilities** | Is this *privileged operation* allowed? | ~40 slices of root |
| **seccomp** | Is this *system call* (by number and register args) allowed? | per system call |
| **AppArmor** | Is this *path / network / mount* allowed for this program? | per resource (file paths, etc.) |

```
   a system call from the container
        |
   [ seccomp ]      is this syscall number allowed?       --no--> blocked
        |yes
   [ capabilities ] does it hold the needed capability?   --no--> blocked
        |yes
   [ AppArmor ]     is THIS path/mount/network allowed?    --no--> blocked
        |yes
   the kernel carries it out
```

Three fences in a row: a gap in one does not help if the next is shut, and closing any one stops the action.

### seccomp: filter system calls

**seccomp** ("secure computing") attaches a small **BPF filter** to a process that inspects each **system call** — its number and its *register* arguments — and returns an action: allow, return an error, kill, and so on. A Docker seccomp profile is JSON: a `defaultAction` plus `syscalls` rules (`names`, `action`, optional `args`). The default profile allows most calls and blocks a few dozen dangerous ones; you **harden by removing** a call from the allow list. The line `Seccomp:` in `/proc/PID/status` tells you the mode: **0** = none, **1** = strict, **2** = filter installed.

```
$ grep Seccomp /proc/self/status
Seccomp:        0        <- 0 = none; a confined container would show 2
```

Two facts the exam likes:

- **A seccomp filter needs `no_new_privs`** (below) to be installed by an unprivileged process, so it cannot be used to trick a *more* privileged setuid child.
- **seccomp cannot check a file path.** A path is a *pointer* to a string in the process's memory, and a seccomp BPF program **may not dereference pointers** — it sees only the syscall number and register values. The reason is safety against **time-of-check-to-time-of-use (TOCTOU)** races: if seccomp read the string, the process could change it after the check. So seccomp can say "no `mount` syscall at all" but never "no `mount` of `/etc` specifically". **Paths are AppArmor's job.**

### AppArmor: filter by path, network, mount

**AppArmor** is a [Linux Security Module (LSM)](11-monitors.md#9-linux-security-modules-lsm) — it plugs into the LSM hooks the [hooks](10-hooks.md#from-a-hook-to-a-reference-monitor) and [monitors](11-monitors.md#8-the-reference-monitor) texts describe, which the kernel calls just before sensitive operations. An AppArmor **profile** lists, per program, which **paths**, **network** operations and **mounts** are allowed. Because it can follow the kernel's own resolved path, it *can* say "this binary may read `/etc/passwd` but not `/etc/shadow`" — exactly what seccomp cannot. It is the reference-monitor idea in practice. Rules to remember:

- **Anything not allowed anywhere is denied** (implicit denial).
- A `deny` rule **beats** a broader allow.
- A `deny` rule applies **even in `complain` mode** (the learning mode that otherwise only logs).

The active profile shows up in `/proc/PID/attr/current`. (In this environment `Seccomp:` read `0` and no AppArmor profile was loaded — isolation layers are off unless something turns them on.)

### no-new-privileges

The **`no_new_privs`** bit (set with `prctl`, exposed as `--security-opt no-new-privileges` in Docker, shown as `NoNewPrivs` in `/proc/PID/status`) makes one promise: after it is set, **`execve` can never grant more privilege than the process already had.** Setuid/setgid bits stop raising the UID, and file capabilities add nothing. Once set, it is **inherited across fork/clone/execve and cannot be unset.**

**Watch out — the exam contrast.** `--cap-drop` *removes* power the process has **now**; `no-new-privileges` stops it from *gaining* power **later** (through a setuid helper or file capability inside the container). They are complementary — a hardened container uses **both**. `no-new-privileges` removes nothing already held, and it only blocks gains via `execve`.

### `--device` versus `--privileged`

- **`--device /dev/foo`** opens exactly *one* device to the container, with chosen read/write/mknod rights. Narrow and safe.
- **`--privileged`** is the opposite of hardening: it gives the container **all capabilities and all devices** and **turns off seccomp and AppArmor** — almost a direct line to the host. Never reach for it to fix one permission error; find the single `--device` or `--cap-add` you actually need instead.

### Which gate refused? A worked table

A classic exercise: a container tries to `mount`, and depending on what you relaxed, a *different* gate refuses. The method is to **relax the gates one at a time** and see when the error changes:

| Container is run with… | `mount` refused by |
|---|---|
| default settings | **seccomp** (the default profile blocks `mount`) |
| `--security-opt seccomp=unconfined` | **AppArmor** (seccomp is off, but the path rule denies it) |
| `--cap-add SYS_ADMIN` only | **AppArmor** (capability held, but AppArmor still refuses) |
| `seccomp=unconfined` + `apparmor=unconfined` | the **missing capability** (`CAP_SYS_ADMIN` not held) |
| `--cap-add SYS_ADMIN` + `apparmor=unconfined` | **nothing — it works** (syscall allowed, capability held, no path rule) |

Read it downward: each line lifts the gate that blocked the previous one, exposing the next underneath. Only when **all three** agree does `mount` succeed — relaxing one just moves the refusal to the next gate.

**Watch out — error messages are only a hint.** seccomp and a missing capability usually give `EPERM` ("Operation not permitted"); AppArmor usually gives `EACCES` ("Permission denied"). But a seccomp profile *can* be set to return `EACCES`, and AppArmor gives `EPERM` when it refuses a *capability*. Do not decide the layer from the message alone; diagnose by relaxing layers.

### Check yourself

1. Why can seccomp block the `open` system call entirely but not block opening `/etc/shadow` specifically?
2. A container with default settings cannot `mount`. You add `--cap-add SYS_ADMIN` and it still cannot. Which gate is now refusing?
3. What does `no-new-privileges` stop, and what does it *not* undo?

**Answers.** 1. A path is a pointer into process memory; a seccomp BPF filter may not dereference pointers (to avoid TOCTOU races), so it sees only the syscall number and register values. 2. **AppArmor** — the capability is now held and the syscall allowed, but the profile still forbids the mount. 3. It stops `execve` from granting new privilege (setuid, file capabilities); it does **not** remove any capability already held.

---

## 7. Images and the overlay file system

### What an image is

A container needs a root file system: a `/` with its program, libraries and config. That comes from an **image** — a packaged file tree with the application and its libraries, but **not a kernel** (it borrows the host's). So an image is small (MBs) and portable *across machines*, but still tied to a **CPU architecture**, because the compiled binaries inside are (an `x86-64` image will not run on an `arm64` host without emulation). An image is built in **layers**: each build step adds one; layers are **read-only** and **shared** between images with the same base, which is why pulling a second such image is fast.

### Layers and the overlay file system

A running container needs a writable file system, but the image layers are read-only and shared. The **overlay file system (OverlayFS)** solves this by **stacking** directories:

- one or more **lower** directories — read-only (the image layers), and
- one **upper** directory — writable (this container's private changes),

presented as a single **merged** view. Reads come from the upper layer if present, else the lower; **writes always go to the upper.** The lower layers are never modified, so many containers can share them.

```
   merged view (what the container sees)
   +------------------------------------+
   |   upper  (writable, per container) |   <- all changes land here
   +------------------------------------+
   |   lower  (read-only image layers)  |   <- shared, never changed
   +------------------------------------+
```

Two behaviours are the whole point, and both were run for real with `mount -t overlay` while preparing this text.

**(1) Changing a lower file "copies it up".** The lower layer holds `config.txt` = "config v1". A read sees it straight from the lower layer. The moment the container *writes*, OverlayFS first **copies the whole file up** into the writable upper layer, then edits the copy:

```
   $ cat merged/config.txt
   config v1
   $ echo "config v2" > merged/config.txt
   $ cat lower/config.txt      # UNCHANGED, still shared
   config v1
   $ cat upper/config.txt      # the copy, edited
   config v2
   $ cat merged/config.txt     # merged shows the upper copy
   config v2
```

The shared image is untouched; only this container's upper layer changed. The first write to a *big* file is slow, because the whole file is copied up first.

**(2) Deleting a lower file leaves a "whiteout".** You cannot remove a file from a read-only lower layer. Instead OverlayFS writes a special marker — a **whiteout**, a character device with device number `0, 0` — into the upper layer. The merged view then hides the file, but the lower layer still has it:

```
   $ rm merged/greeting.txt
   $ ls -l upper/greeting.txt
   c--------- 2 root root 0, 0 ...   <- WHITEOUT: a char device 0,0
   $ ls lower                        # lower still has it
   config.txt  greeting.txt
   $ ls merged                       # gone from the view
   config.txt
```

So a container never "edits the image": every change lands in the upper layer, which is why ten containers from one image cost barely more than one. Deleting a file does not reclaim its space in the lower layer either — it only adds a whiteout on top.

### Check yourself

1. Does a container image contain a kernel? What is it tied to, and why?
2. You append to a 1 GB file that lives in a lower layer. What happens first, and why might the first write be slow?
3. A file is "deleted" in a container but the lower layer is read-only. How is the deletion recorded?

**Answers.** 1. No kernel (it uses the host's); it is tied to a CPU architecture, because the compiled binaries inside are. 2. OverlayFS copies the whole file up into the writable upper layer before editing — copying 1 GB takes time. 3. By writing a **whiteout** (a `0, 0` character device of the same name) in the upper layer, which hides the still-present lower file from the merged view.

---

## 8. Starting a container, step by step

A container starts as a sequence of the ordinary kernel operations from parts 3–7, in order:

```
   1. UNPACK the image and build an OverlayFS
         read-only image layers = lower,  fresh writable layer = upper
   2. clone(...NEW NAMESPACES...)   a process in new mount, PID, net,
                                     UTS, IPC (and cgroup; user if rootless)
   3. set up the root fs            inside the mount namespace, pivot_root into
                                     the overlay, and mount a fresh /proc
   4. configure the network ns      create a veth pair, give it an IP, bring it up
   5. put the process in a cgroup   echo PID > .../cgroup.procs; set cpu.max,
                                     memory.max, pids.max
   6. drop capabilities             --cap-drop ALL, add back only what is needed
   7. set no_new_privs; load        install the seccomp filter; apply the
      seccomp + AppArmor             AppArmor profile
   8. execve the program            it starts as PID 1 inside, in its small world
```

Steps 2–3 answer *see* (namespaces), step 5 answers *consume* (cgroups), steps 6–7 answer *do* (capabilities, seccomp, AppArmor). The process that comes out is an ordinary host process — visible from the host under its real (large) PID — that simply has a very narrow view of the world.

### What "root in a container" means

This is the most important subtlety, and a favourite exam point.

- **Default Docker (no user namespace).** Docker gives each container **six of the eight** namespaces (mount, PID, network, UTS, IPC, cgroup); **user** and **time** are **shared** with the host. Because the user namespace is shared, the container's UID 0 **is the host's real root**, just with fewer capabilities (the 14 above) and the seccomp/AppArmor gates. So a process that escapes the namespaces — a kernel bug, or `--privileged` — is root **on the host**.
- **Rootless / user namespace.** With a [user namespace](#the-user-namespace-and-uid_map), the container's UID 0 maps to an **unprivileged host user** (the `0 1000 1` case), so even a full escape lands the attacker as user 1000 — a far smaller blast radius. This is the direction modern tooling is moving.

```
   default Docker:   container root  ==  host root        (fewer caps)
   user namespace:   container root  ->  host uid 1000     (a nobody)
```

**Watch out.** "I'm root in the container" tells you nothing by itself. Always ask: *is there a user namespace?* Without one, that root is the host's root minus some capabilities — a thin wall.

### Check yourself

1. In which step is the *consume* question answered, and with which files?
2. Default Docker shares two of the eight namespaces. Which two, and what does sharing the user namespace mean for "root"?
3. What single change turns an escaped container root into a harmless host user?

**Answers.** 1. Step 5 — put the PID in a cgroup and set `cpu.max`, `memory.max`, `pids.max`. 2. User and time are shared; sharing the user namespace means the container's UID 0 is the host's real root (with fewer capabilities). 3. Run with a **user namespace** (rootless), so container UID 0 maps to an unprivileged host UID.

---

## 9. Least privilege and defence in depth

Two security principles, stated in full in the [monitors text](11-monitors.md#5-discretionary-versus-mandatory-protection-versus-security), run through everything above.

- **Least privilege.** Give each process the *smallest* set of powers it needs. Every mechanism here takes something away: namespaces hide, cgroups cap, `--cap-drop` removes, seccomp narrows syscalls, AppArmor narrows paths.
- **Defence in depth.** Stack *independent* gates so that defeating one is not a breach — an attacker must beat them all. This is also why containers-inside-VMs is popular: two unrelated boundaries.

A practical hardening checklist, each item mapped to a gate:

| Do this | Gate | Why |
|---|---|---|
| Run as a **non-root** UID, or use a **user namespace** | namespaces | in-container root ≠ host root |
| `--cap-drop ALL`, then `--cap-add` only what an error proves you need | capabilities | least privilege on powers |
| `--security-opt no-new-privileges` | seccomp/exec | cannot pick up privilege via `execve` |
| Keep the **default seccomp** profile (never `seccomp=unconfined`) | seccomp | blocks dangerous syscalls |
| Keep an **AppArmor** (or SELinux) profile (never `apparmor=unconfined`) | AppArmor | path/mount/network limits |
| Set `memory.max`, `cpu.max`, `pids.max` | cgroups | survive OOM, fork bombs, runaway CPU |
| Make the root file system **read-only** where possible | overlay | writes confined, nothing persists |
| `--device` for the one device you need; **never** `--privileged` | all | `--privileged` drops every gate |

Each line removes one way out; none is sufficient alone. **The usual mistake** is relying on a single gate ("it runs as non-root, so it's safe"), or punching a `--privileged` hole "just to make it work" — which removes seccomp, AppArmor and every capability limit at once. Defence in depth means *keeping all the gates up*.

### Check yourself

1. Give the least-privilege reading of `--cap-drop ALL --cap-add NET_BIND_SERVICE`.
2. Why keep *both* seccomp and AppArmor rather than relying on one?
3. Which checklist item most directly limits a fork bomb?

**Answers.** 1. Start with no capability, then grant exactly the one the program needs (binding a low port) — the smallest necessary set. 2. Defence in depth: they answer different questions (syscall vs. path), so each catches what the other cannot, and defeating one leaves the other standing. 3. `pids.max` — once the process count hits the cap, further `fork`s fail.

---

## 10. Mixed exam-like questions

**Q1 (multiple choice).** When isolating processes, why do virtual machines offer a stronger security boundary than containers?
A. VMs track every memory reference of their processes.
B. VMs virtualize hardware capability mechanisms.
C. Containers share the same kernel.
D. Containers provide no process isolation.

> **Answer: C.** Containers share the host's single kernel, so the whole system-call interface is attack surface; a VM guest has its own kernel behind a small hypervisor. A and B are inventions; D is false (containers isolate, just less).

**Q2 (which namespaces?).** Which namespaces does `unshare -Urn /bin/sh` create?

> `-U` → user, `-r` → map-root-user (**not** a namespace; implies `-U`), `-n` → network. So **user and network** — two namespaces. `-r` adds none of its own.

**Q3 (cgroup arithmetic).** A cgroup has `cpu.max = 25000 100000` and `memory.max = 134217728`. (a) What CPU share? (b) How many MiB of memory? (c) A process in it spins in an infinite loop — killed or throttled? (d) It then tries to allocate 200 MiB and dies — what exit code?

> (a) 25000/100000 = **0.25 of one core**. (b) 134217728 / 1024² = **128 MiB**. (c) CPU over-limit → **throttled** (paused), not killed. (d) OOM-killed by SIGKILL → exit **137** (128 + 9).

**Q4 (capability decode).** A process has `CapEff = 0x3000`. (a) Which capabilities? (b) It is UID 0 but `CapEff = 0` — can it change a file's owner?

> (a) `0x3000` = bits 12 and 13 → `CAP_NET_ADMIN` and `CAP_NET_RAW`. (Check: 2¹² + 2¹³ = 4096 + 8192 = 12288 = 0x3000.) (b) **No** — `chown` needs `CAP_CHOWN` in the effective set; UID 0 alone does not help.

**Q5 (multiple choice).** A container started with `--cap-drop ALL` runs `chown root /tmp/f`; it fails with "Operation not permitted," though `id` prints `uid=0(root)`. Why?
A. The file is on a read-only overlay lower layer.
B. `CAP_CHOWN` was dropped, so UID 0 no longer has the power to change ownership.
C. seccomp blocked the `chown` system call.
D. The user namespace maps root to `nobody`.

> **Answer: B.** Root's power is split into capabilities; with `--cap-drop ALL` the process is UID 0 but holds no `CAP_CHOWN`. (A would give EROFS; C is wrong — `chown` is in the default seccomp allow list; D would make `id` print a non-zero UID, but it prints 0.)

**Q6 (which gate refused?).** A default container cannot run `mount`. You add `--security-opt seccomp=unconfined` and it still cannot. Which gate refuses now, and what would you relax next to narrow it down?

> With seccomp off, **AppArmor** now refuses the mount. Next add `apparmor=unconfined`; if it *then* fails it is a **missing capability** (`CAP_SYS_ADMIN`), and `--cap-add SYS_ADMIN` would make it work.

**Q7 (which mechanism?).** You must stop a container from opening the path `/host/secrets` while still allowing it to open other files. Which mechanism — a seccomp rule on `openat`, dropping `CAP_DAC_OVERRIDE`, an AppArmor path rule, or an `io.max` limit?

> **An AppArmor path rule.** Only AppArmor filters by path. A seccomp rule on `openat` would block *all* opens (seccomp cannot single out a path — it cannot follow the pointer); dropping `CAP_DAC_OVERRIDE` only matters if permission bits already denied it; `io.max` limits bandwidth, not access.

**Q8 (overlay).** In a running container you `rm /etc/hosts`, which came from a read-only image layer. Does the file leave the image, and what does the container see?

> The image's lower layer is **unchanged**; OverlayFS writes a **whiteout** in the upper layer, so the container no longer sees `/etc/hosts`, but the original still exists in the shared lower layer.

**Q9 (concept match).** Match each to *see / consume / do*: (a) `memory.max`, (b) PID namespace, (c) `--cap-drop`, (d) seccomp profile, (e) network namespace.

> (a) consume, (b) see, (c) do, (d) do, (e) see.

---

## All the rules in short

**The three questions.** *See* = **namespaces**, *consume* = **cgroups**, *do* = **capabilities** (+ **seccomp** + **AppArmor**). A **container** is an ordinary host process wearing new namespaces, cgroup limits and reduced capabilities, **on the host's kernel** — there is no container object in the kernel.

**Container vs. VM.** A VM has its **own kernel** on a **hypervisor** (type 1 = bare metal, type 2 = inside a host OS; a **microVM** is a slim VM that boots in ms). A container shares the host's **one kernel** → smaller cost but weaker boundary. **2025 Q15: VMs are stronger because containers share the same kernel (C).** Containers for the same app or many small services; VMs for another kernel/OS or untrusted tenants; often both together.

**Namespaces.** A private view of one resource, same kernel. Eight: mount `-m`, PID `-p`, network `-n`, UTS `-u`, IPC `-i`, user `-U`, cgroup `-C`, time `-T`. Same namespace ⇔ equal number in `/proc/PID/ns/` (`lsns` lists them). **PID:** inside PID 1, host sees a bigger PID; `--fork` makes the child (not the caller) enter; `--mount-proc` remounts `/proc` so `ps` is right. New **net** ns = only a down `lo`. **time** = uptime, not `date`. The **cgroup namespace limits nothing** — hides the path only. **user ns:** root inside = unprivileged outside; `uid_map` is `inside outside count`, so outside = first_out + (inside − first_in). **`-f` and `-r` are NOT namespaces.** Calls: `clone` (new process + ns), `unshare` (move caller), `setns` (join; `nsenter`). A namespace dies with its last reference unless anchored (`ip netns`). **2024 mock:** `unshare -mipfnuUr` → from {mount, fork, network, root} the answer is **mount, network** (also makes ipc, pid, uts, user; not cgroup or time).

**Cgroups v2.** Directory tree under `/sys/fs/cgroup` (`stat -fc %T` → `cgroup2fs`); add a PID to `cgroup.procs`; one cgroup per process; immediate. `cgroup.subtree_control` (`+cpu +memory`) enables controllers for children; such a node **holds no processes** (no-internal-process rule). **`cpu.max` = quota period** (µs), share = quota/period; over → **throttled** (paused), never killed. **`memory.max`** bytes (M = 1024²; 64M=67108864, 128M=134217728, 256M=268435456, 512M=536870912); over → **OOM kill**, SIGKILL 9, exit **128+9 = 137**, log `CONSTRAINT_MEMCG`. **`io.max`** per device, below the page cache (cached reads not slowed). **`pids.max`** → `fork` fails (fork-bomb guard). No network-bandwidth controller (use `tc`/eBPF). Child never exceeds parent; tightest wins. Docker `--cpus=0.5` → `50000 100000`; systemd owns the tree (`systemctl set-property`).

**Capabilities.** Root cut into ~40 slices (41 on the reference kernel). Five sets: **Permitted** (may switch on), **Effective** (checked now), **Inheritable** (across `execve` with file caps), **Bounding** (hard ceiling, once dropped never regained), **Ambient**. Decode a hex mask: 4 bits per digit, bit 0 on the right; 0 CHOWN, 1 DAC_OVERRIDE, 6 SETGID, 7 SETUID, 10 NET_BIND_SERVICE, 12 NET_ADMIN, 13 NET_RAW, 19 SYS_PTRACE, 21 SYS_ADMIN. `0xc1` = CHOWN+SETGID+SETUID; `0x3000` = NET_ADMIN+NET_RAW. **File caps** (`setcap ...=+ep`) grant only what is set, unlike **setuid root** (all caps); lost on package update; never on `python3`. **UID 0 ≠ capabilities** — `--cap-drop ALL` root fails at `chown`. Dangerous: SYS_ADMIN, DAC_OVERRIDE, SYS_PTRACE. Docker keeps **14** by default (`a80425fb`); harden with `--cap-drop ALL` then add back.

**seccomp & AppArmor.** Three gates, all must agree: **capabilities** (privileged op?), **seccomp** (syscall number + register args?), **AppArmor** (path/mount/network?). seccomp = BPF filter, JSON `defaultAction` + `syscalls`; **cannot check a path** (BPF may not dereference pointers → TOCTOU), needs `no_new_privs`; `Seccomp: 2` = on. **AppArmor** = an LSM; profile per program; not-allowed = denied; `deny` beats allow, even in `complain` mode. **`no-new-privileges`**: `execve` grants no new privilege, inherited, cannot be unset; removes nothing already held — pair with `--cap-drop`. **`--device`** opens one device; **`--privileged`** gives all caps + all devices and disables seccomp + AppArmor. Which gate refused `mount`? default→seccomp; `seccomp=unconfined`→AppArmor; `+SYS_ADMIN`→AppArmor; both unconfined→missing capability; `+SYS_ADMIN`+`apparmor=unconfined`→works. `EPERM`/`EACCES` are only hints.

**Images & overlay.** An image = program + libraries, **no kernel**, tied to a CPU architecture, built in read-only shared **layers**. **OverlayFS** stacks read-only **lower** layers under one writable **upper** layer, shown as a **merged** view; writes go to upper. Writing a lower file **copies it up** first (the lower stays unchanged; first write of a big file is slow). Deleting a lower file writes a **whiteout** (a `0, 0` char device) in the upper layer; the lower file survives.

**Starting a container & root.** Build overlay → `clone` new namespaces → `pivot_root` + fresh `/proc` → network → cgroup limits → drop capabilities → `no_new_privs` + seccomp + AppArmor → `execve` as PID 1. **Default Docker: six of eight namespaces, user and time shared, so container root = host root** (fewer caps); **user namespace: container root = an unprivileged host user.**

**Least privilege & defence in depth.** Smallest powers needed; stack independent gates. Checklist: user namespace, `--cap-drop ALL` + add back, `no-new-privileges`, keep seccomp and AppArmor, set `memory.max`/`cpu.max`/`pids.max`, read-only root fs, `--device` not `--privileged`, non-root UID inside. `--privileged` undoes most of these at once.
