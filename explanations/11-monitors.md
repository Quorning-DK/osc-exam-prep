# Monitors: access control and reference monitors, explained from scratch

This text answers one question: **when a program tries to touch something — a file, a process, a key — who decides whether it is allowed, and can that decision be trusted even against a hostile program?** The kernel component that makes and enforces that decision is a **reference monitor** — what "monitor" means here.

It builds on earlier texts and does not repeat them. From [Optimism](08-optimism.md) ("the eighth text") it takes the security goals [confidentiality, integrity, availability](08-optimism.md#what-we-protect-the-cia-goals) and the [trusted computing base](08-optimism.md#10-trusted-computing-base-and-the-thompson-hack) (TCB). From [The kernel](09-kernel.md) ("the ninth text") it takes the [system call](09-kernel.md#the-system-call-interface), the walk from a path name down to an [inode](09-kernel.md#5-file-systems-in-layers), and the [open/read/write path](09-kernel.md#7-open-read-and-write). The eBPF machinery is in [Hooks](10-hooks.md) ("the tenth text"); we reuse only its [security hooks](10-hooks.md#from-a-hook-to-a-reference-monitor). The buffer-overflow family that lets an attacker run code is [the seclab text](lab-4-seclab.md) — a *cause* here, not a topic.

**One word, cleared up first.** The *monitor* here is the **reference monitor**, kernel code that checks every access. It has **nothing** to do with the concurrency *monitor* (data + lock + condition variables, one thread active inside) from [the fourth text](04-concurrency.md#monitor) — same word, unrelated idea.

Every example is a tiny toy of our own. The mode-bit and ACL results are **real output**, run on 64-bit Linux with real test users and the `acl` tools; the lattice matrices came from a small checker.

**Contents**

1. [A program runs with all your rights](#1-a-program-runs-with-all-your-rights)
2. [Subject, object, operation; the access matrix](#2-subject-object-operation-the-access-matrix)
3. [UNIX mode bits](#3-unix-mode-bits)
4. [Access control lists (ACLs)](#4-access-control-lists-acls)
5. [Discretionary versus mandatory; protection versus security](#5-discretionary-versus-mandatory-protection-versus-security)
6. [Secrecy and integrity: information flow](#6-secrecy-and-integrity-information-flow)
7. [The mandatory protection system](#7-the-mandatory-protection-system)
8. [The reference monitor](#8-the-reference-monitor)
9. [Linux Security Modules (LSM)](#9-linux-security-modules-lsm)
10. [SELinux, AppArmor, and BPF LSM](#10-selinux-apparmor-and-bpf-lsm)
11. [Mixed exam-like questions](#11-mixed-exam-like-questions)
12. [All the rules in short](#all-the-rules-in-short)

---

## 1. A program runs with all your rights

### The uncomfortable fact

When you run a program, it does **not** get its own small set of permissions. It runs **as you** — with *all* your rights. The kernel sees a process with *your* user id and grants it everything you may do: read every file you can read, write every file you can write, read your private key, and — the sting — **change the permissions on files you own**. A program is not a smaller version of you; by default it is you.

So an adversary's program (a Trojan horse) can do **anything you can do**. A *benign* program you trust is no safer once an attacker takes it over: trusted programs are written to do a job on well-behaved input, **not** to defend themselves; feed one hostile input, and if it has a flaw, the attacker borrows its authority. A flaw usable this way is a **vulnerability**.

> **Rule.** Classic Unix gives a process the full authority of the user who started it. Least privilege is not the default; you have to arrange it.

### A vulnerability needs three things

A vulnerability is not just a bug. It is:

| Element | Plain meaning |
|---|---|
| **a flaw** | a mistake in the code (a missing bounds check, a careless `system()` call) |
| **reach** | the adversary can actually get input to that flaw |
| **exploitability** | the adversary can turn reaching it into something useful |

**All three must hold.** A flaw no attacker can reach is not (yet) a vulnerability; a reachable flaw nobody can exploit is a bug waiting to become one. Fixing any one closes the hole. How a flaw becomes a running attack is [the seclab text](lab-4-seclab.md); the point here is the **result**: the attacker runs code of their choosing **with the victim program's privileges**. If the program was yours, they are now you.

### The confused deputy: no memory bug at all

An attacker can abuse a program's authority **with no memory error** by **tricking a privileged program into misusing its own legitimate power**. Such a program is a **confused deputy**. A small story: a shared compiler service may write one special file, its billing record `/var/billing`, which ordinary users cannot touch, and it also lets each user name an output file:

```text
user says:      compile my program, and put the output in <FILE>
attacker says:  ... put the output in /var/billing
```

The compiler opens `/var/billing` and overwrites it — it *is* allowed to — and the record is destroyed. The attacker never had write permission there; the **deputy** did, and was confused into using it. **SQL injection** is the same shape: a database front-end with the right to run queries is tricked into running the attacker's.

### Time-of-check to time-of-use (TOCTTOU)

A confused deputy that turns on **timing**. A privileged program **checks** whether the *real* user may use a file, then **uses** it — but the world can change *in between*:

```c
if (access("/tmp/job", W_OK) == 0)   /* 1. CHECK: may the real user write it? */
    fd = open("/tmp/job", O_WRONLY); /* 2. USE: open it (as root) */
```

The flaw is the **gap** between check and use. If the attacker re-points the name in that gap, check and use look at **different objects**:

```text
time ->
  program:   access("/tmp/job")  ............  open("/tmp/job")
             (name -> attacker's own file)      (name -> /etc/shadow)
  attacker:                      rm /tmp/job; ln -s /etc/shadow /tmp/job
                                 ^ swap the name in the gap
```

The check passed on the harmless file; the open hit `/etc/shadow`, with the program's privilege. This is a **race condition** — the attack wins only if it slips into the window.

> **Watch out.** TOCTTOU is not a memory error, and no single line is wrong — the gap between two correct lines is the flaw. The fix is to remove the gap: open **once** and operate on the open file descriptor, never re-resolving the name. **A name checked is not the object used.**

### Self-check

1. You run a program a stranger wrote. In the worst case, what can it do, and why?
2. Name the three elements of a vulnerability. If only two hold, is it a vulnerability?
3. In the TOCTTOU timeline, what exactly changed between the check and the use, and what is the fix?

**Answers**

1. Anything you can do — it runs with all your rights, including changing permissions on your files.
2. A flaw, reach, exploitability. No — all three are required.
3. The name was re-pointed (via a symlink) to a different object, so the second lookup resolved elsewhere. Fix: open once and operate on the file descriptor, never re-resolve the name.

---

## 2. Subject, object, operation; the access matrix

### The three nouns of every access

Strip any access decision down and it is always the same shape — *may this **subject** perform this **operation** on this **object**?*

| Term | What it is | Example |
|---|---|---|
| **Subject** | the active party making the request — a process, acting for a user | the process running your editor |
| **Object** | the resource being acted on | a file, a directory, a socket, a process |
| **Operation** | the action requested | read, write, execute, delete |

One assumption is free: the subject is **already authenticated**. Access control is not about *proving who you are* (that is authentication — logging in) but *what an already-known subject may do*: "amy is logged in" is settled; "may amy's process write this file" is the question.

### Policy versus mechanism

Keep these two apart; exams test it directly.

- The **policy** says *what is allowed*: "only amy may write this file."
- The **mechanism** *enforces* it: the kernel code that checks the request and says yes or no.

> **Rule.** One mechanism can enforce many policies, as one lock can be set to many combinations. Good design keeps the mechanism fixed and small and lets the policy change without touching it. "UNIX permissions" are a mechanism; "amy keeps this private" is a policy expressed with it.

### The access matrix

The cleanest way to write a policy down is a table, the **access matrix** (Lampson): **rows are subjects, columns are objects, each cell lists the operations that subject may do to that object.** Suppose user `amy` has a private key, a public key, and a shared scratch file:

```text
             keyfile    public.pem   /tmp/shared
   amy        rw           rw            rw
   bob        -            r             rw
   svc        -            r             rw
```

`amy` reads and writes all three; others may read the public key and the scratch file but not the private key. That table **is** the policy. Its catch is size — |subjects|·|objects| cells, far too many to store whole — so real systems store it **sliced**, one of two ways:

| Sliced by | Stored with | Called |
|---|---|---|
| **column** (per object: who may do what to *it*) | the object | an **access control list (ACL)** |
| **row** (per subject: what *it* may do to everything) | the subject | a **capability list** |

Unix mode bits and POSIX ACLs are both **by column** — permission travels *with the object*. A **capability** is the dual: a ticket the subject carries, where possessing it *is* the permission. (Open file descriptors from [the ninth text](09-kernel.md#2-file-descriptors-fork-dup-and-pipes) behave a little like capabilities.) This text is about the **column** view.

### Self-check

1. In "process `svc` reads `/etc/hosts`", name the subject, object and operation, and which one is already settled.
2. Policy or mechanism: (a) "the file is readable only by its owner"; (b) "the kernel compares the request against the mode bits".
3. In the access matrix, what is a row, and a column? Which is an ACL?

**Answers**

1. Subject = the process `svc`; object = `/etc/hosts`; operation = read. The subject's identity is already authenticated.
2. (a) policy; (b) mechanism.
3. Row = one subject's rights over all objects (a capability list); column = all subjects' rights over one object. The **column** is the ACL.

---

## 3. UNIX mode bits

### Reading the ten characters

Every file carries an owner, an owning group, and **nine permission bits** in three triples — for three **classes** of subject: the **owner**, the owning **group**, and **other** (everyone else). `ls -l` prints them as ten characters:

```text
   -  rwx  r-x  --x
   ^  ^^^  ^^^  ^^^
   |  |    |    other  (everyone else)
   |  |    group (members of the file's group)
   |  owner (the file's owning user)
   type (- file, d directory, l symlink)
```

Each triple has three bits: **r** (read, value 4), **w** (write, value 2), **x** (execute, value 1). Add the values within each class to get one octal digit per class:

```text
   rwx = 4+2+1 = 7
   r-x = 4+0+1 = 5
   --x = 0+0+1 = 1      so  -rwxr-x--x  =  751
```

Going back, split the octal and expand each digit: `640` → `rw- r-- ---`, `466` → `r-- rw- rw-`, `755` → `rwx r-x r-x`.

> **Watch out.** A leading fourth digit is the *special* bits (setuid/setgid/sticky), not a class: `0644` and `644` are the same ordinary permissions; `4644` adds setuid (below).

### The one rule people get wrong: first matching class only

To decide an operation the kernel uses the **first class that matches the requester, and only that class**:

```text
1. if the process's user id == the file's owner           -> use the OWNER triple; STOP.
2. else if the file's group is among the process's groups -> use the GROUP triple; STOP.
3. else                                                   -> use the OTHER triple.
Then: allow iff the chosen triple has the operation's bit set.
```

It stops at the first match — it does **not** OR the classes together — so **the owner is judged by the owner bits even when group or other would give more**. An owner can be *locked out* of their own file while strangers get in. Real demonstration, file `466` owned by `ula`, group `staff`:

```text
-r--rw-rw- 1 ula staff  mode.txt

ula (owner, also in staff):  read=OK  write=DENIED
tom (in staff, not owner):   read=OK  write=OK
sam (other):                 read=OK  write=OK
```

`ula` owns the file, so the **owner** triple `r--` decides — write denied — *even though* `ula` is also in `staff` (which has `w`) and everyone else can write it. The owner class matched first and we stopped. The same effect bites the owning group: with `0604` (`-rw----r--`), a group member is **denied** while a stranger reads via *other*, because the group class matched `---` first and we never reached *other*.

### Directories: r, w, x mean different things

A directory is a file whose contents are (name → inode) pairs ([the layers](09-kernel.md#the-layers-from-the-bottom-up)), so its bits mean something else:

| Bit | On a directory means |
|---|---|
| **r** | you may **list** the names in it (`ls`) |
| **w** | you may **add or remove** entries (create, rename, **delete** files) |
| **x** | you may **traverse** it — use a name inside it, `cd` into it |

You need `x` on **every** directory along a path to reach the file; `x` without `r` lets you open names you already know but not list them.

### Who may delete a file?

Not who you think. **Deleting a file removes its entry from a directory, so it needs `w` + `x` on the *directory* — not any permission on the file itself.** Real demonstration, a world-writable directory holding a `root`-owned file, mode `644`:

```text
drwxrwxrwx  box/
-rw-r--r--  root root  box/victim.txt

bob writes to the file?   NO  (file is root:root 0644)
bob deletes the file?     YES (dir is writable+traversable by bob)
```

`bob` cannot change one byte *inside* the file, yet deletes it outright, because deletion is a directory operation. The cure is the **sticky bit** (`chmod +t`, the `t` in `/tmp`'s `drwxrwxrwt`): on a sticky directory you may delete only files **you own**. Same demonstration with the directory at `1777`:

```text
drwxrwxrwt  sbox/        (sticky)
-rw-rw-rw-  amy  sbox/amy-file.txt

bob deletes amy's file?   NO  "Operation not permitted"  (sticky protects it)
```

> **Watch out.** "I made the file read-only (or `000`) so nobody can delete it" is false. "Can X delete this file?" is answered by the **directory's** bits (and the sticky bit), never the file's.

### setuid: borrowing the owner's identity on purpose

How can an ordinary user change their password when the password file is writable only by root? Through a **setuid** program. The setuid bit on an executable says: **when run, the process takes the identity of the file's *owner*, not of whoever launched it.** It prints as `s` in the owner's execute slot and adds `4000` octal:

```text
-rwsr-xr-x  1 root root  /usr/bin/passwd      (octal 4755)
    ^ s = setuid: runs as root whoever starts it
```

`passwd` is owned by root and setuid, so when *you* run it, it runs **as root**, edits the file, and exits — the privilege lives in the program, not the user. A classic attack surface: a setuid-root program *is* a confused deputy waiting to happen, since any flaw in it runs as root. (`setgid` is the group version.)

### Worked exercises

**(a)** File `740` owned by `amy`, group `staff`; `tom ∈ staff`, not `amy`. May `tom` read? write?
> `tom` is not owner but is in `staff`, so **group** bits decide and stop: `740` group digit `0` = `---`. **No read, no write** — the owner's `7` never applies to `tom`.

**(b)** Directory `733`: can a stranger `ls` it? delete a file whose name they know?
> Other digit `3` = `-wx`. `ls` needs `r` → **cannot list**. Delete needs `w`+`x` on the directory → **can delete** a known name without being able to list it.

### Self-check

1. Convert `rw-r-----` to octal, and `0750` to `rwx` form.
2. A file is `-r--rwxrwx`, owner `kim`. Can `kim` execute it? Why?
3. Which permissions, on *what*, let you delete a file? What does the sticky bit change?

**Answers**

1. `rw-r-----` = `640`; `0750` = `rwxr-x---`.
2. No. `kim` is the owner, so only the owner triple `r--` applies — no `x` — even though group and other have it. First matching class only.
3. Write **and** execute on the **directory** (not the file). The sticky bit restricts deletion to the file's owner.

---

## 4. Access control lists (ACLs)

### Why mode bits are not enough

Three classes — owner, one group, everyone else — cannot express "amy and clo may write, dan may only read, nobody else anything," nor grant a *single named user* an exception. **POSIX ACLs** fix this by adding **named-user and named-group entries** to a file, while keeping the mode bits working.

A `+` after the mode bits in `ls -l` means the file has an ACL; `getfacl` prints the entries:

```text
-rw-rw----+ 1 amy student  report.md
# file: report.md
# owner: amy
# group: authors
user::rw-            <- the owner  (user:: with no name)
user:raj:rwx         <- a NAMED user
group::r--           <- the owning group
group:editors:rw-    <- a NAMED group
mask::rw-            <- the ceiling on named users/groups and the owning group
other::rw-           <- everyone else
```

### The mask: a ceiling

The `mask::` entry trips people. **It is the maximum permission that named users, named groups, and the owning group can actually get:** each such entry's *effective* permission is **its bits AND the mask**. The owner (`user::`) and `other::` are **not** limited by it.

> **Watch out.** With an ACL present, the **middle triple in `ls -l` is the mask, not the owning group's permission.** In `-rw-rw----+` above the middle `rw-` is `mask::rw-`; the real owning-group permission is `group::r--`. Reading the middle bits as "group" is the most common ACL mistake.

### The algorithm, step by step

POSIX rules; **stop at the first step that matches**:

```text
1. User is the OWNER?              -> use user::              (mask does NOT apply); STOP.
2. A user:NAME: entry matches?     -> use that entry AND mask::; STOP.
3. Owning group (group::) or any named group:NAME: matches?
       -> ALLOW iff SOME matching entry, ANDed with mask::, grants the op.
       -> if group entries match but none grants it -> DENY (do NOT fall through to other).
4. Otherwise                       -> use other::            (mask does NOT apply).
```

Step 3 is the subtle one: matching a group *commits* you to the group decision, so a user who matches a denying group is **denied** even when `other::` would allow it.

### Worked example — the mask clamps everything

File `report.md`, owner `amy`, with a tight mask `r--`:

```text
user::rw-   user:raj:rwx   group::---   group:faculty:rw-   mask::r--   other::r--
```

Who can **write**? Work each user, then compare with what the system did:

| User | Step | Granted | AND mask `r--` | **Write?** |
|---|---|---|---|---|
| amy (owner) | 1, `user::rw-` | rw- | (mask n/a) | **yes** |
| raj (named) | 2, `user:raj:rwx` | rwx | → `r--` | no |
| dan (in faculty) | 3, `group:faculty:rw-` | rw- | → `r--` | no |
| sam (stranger) | 4, `other::r--` | r-- | (mask n/a) | no |

Real result: `amy` write=yes; `raj`, `dan`, `sam` write=no. One edit to the mask revoked write for **every** named user, named group and the owning group at once — while the owner kept writing. That is what the mask is for.

### Worked example — a matching group denies, and `other` is *not* reached

This feels wrong until you trust the rule. File `data.csv`, owner `amy`, owning group `osc24adm`:

```text
-rw-rw-rw-+ 1 amy osc24adm  data.csv
user::rw-   group::---   group:student:r--   mask::rw-   other::rw-
```

Membership: `bob ∈ student`; `clo ∈ osc24adm`; `dan ∈ faculty` only.

| User | Step | Decision |
|---|---|---|
| amy | 1, owner `rw-` | read + write |
| bob | 3, `student` → `r--`, a group matched, no write → **deny, no fall-through** | read only |
| clo | 3, owning `osc24adm` → `---`, a group matched, nothing → **deny, no fall-through** | **nothing** |
| dan | no group matches → 4, `other::rw-` | read + write |

So `clo`, in the *owning* group, gets **nothing**, while the stranger `dan` gets **read and write** via `other::`: `clo`'s group matched a denying entry, so the generous `other::rw-` was never consulted. **A matching group that denies beats a permissive `other`.**

### The exam-style question, done for real

The canonical exam shape (like the 2024 mock): given `ls -l`, `getfacl` and `groups`, say which users can write.

```text
-rw-rw----+ 1 amy student  exam-solution.pdf
user::rw-   group::---   group:osc24adm:rw-   group:faculty:r--   mask::rw-   other::---

amy : amy faculty        bob : bob student
clo : clo osc24adm       dan : dan faculty
```

- **amy** — owner → `user::rw-` → **write** (mask does not apply).
- **bob** — not owner, not named; in `student`, the owning group → `group::---` → a group matched and grants nothing → deny. **no write.**
- **clo** — in `osc24adm` → `group:osc24adm:rw-` AND mask `rw-` → `rw-` → **write.**
- **dan** — in `faculty` → `group:faculty:r--` AND mask `rw-` → `r--` → read only. **no write.**

Answer: **amy and clo.** Built with real users and ACLs, the write test printed exactly `amy: WRITE`, `clo: WRITE`, `bob: deny`, `dan: deny`. (On a *read* test, amy, clo and dan can read but bob cannot — his only matching class `group::---` denies him before `other` is reached.)

### Self-check

1. With an ACL present, what do the middle three bits of `ls -l` show? Is the *owner* limited by the mask?
2. A user is in a listed group that grants nothing, but `other::rw-`. May they write? Why?
3. Owner `amy`; `user:bob:rw-`, `mask::r--`, `other::rw-`. Can `bob` write? Can a stranger write?

**Answers**

1. The **mask**, not the owning group's permission. No — owner (`user::`) and `other::` are never clamped by the mask.
2. No. A matching group commits the decision; it denies, so `other::` is never reached (being in the group makes them worse off than a stranger).
3. `bob`: `rw-` AND mask `r--` = `r--` → **no write**. Stranger: `other::rw-`, unclamped → **can write** — the named user gets *less* than a stranger.

---

## 5. Discretionary versus mandatory; protection versus security

### Who is allowed to change the policy?

Mode bits and ACLs share one property: **the owner may change the permissions at will** (`chmod`, `setfacl`). This is **discretionary access control (DAC)** — permission is at the *discretion of the owner*. The opposite is **mandatory access control (MAC)**: the policy is set by **trusted administration**, and **ordinary users and their processes cannot change it**, not even on files they "own."

| | Discretionary (DAC) | Mandatory (MAC) |
|---|---|---|
| Who sets a resource's policy | its **owner**, at their discretion | only **trusted administration**; owners (and their processes) cannot |
| Example | Unix mode bits, POSIX ACLs | SELinux, AppArmor |
| Can a user process relabel / `chmod`? | yes | no |

> **Watch out.** The question is *who may change the policy*, not how strict it is. A very strict `chmod 000` is still DAC (the owner can loosen it); a very permissive MAC policy is still MAC (users cannot touch it). Never answer "DAC vs MAC" with "strict vs permissive."

### Why DAC cannot stop a hostile program

Here is the whole problem in one line: **a compromised process runs with your identity, so it can change your policy.** Setting your public key read-only even to yourself (`chmod 400`) is no defence: your own process just does `chmod 600` first, then tampers. It can `setfacl` your private key readable by a group the attacker controls, or simply read and leak anything you can read. The permission system faithfully allows all of this, because to the kernel the malicious process *is* you, exercising *your* discretion. (Because owners keep changing permissions, which accesses a DAC system will allow cannot be predicted — the classic **safety problem**.)

### Protection versus security

This gives the sharpest distinction in the whole topic:

| | Protection | Security |
|---|---|---|
| Holds against | honest **mistakes** by a **benign** process | a deliberate **adversary** in full control of a process |
| Example guarantee | "a careful program won't accidentally overwrite the log" | "even a hijacked program cannot overwrite the log" |
| Classic Unix DAC gives | **this** | **not this** |

> **Rule.** Conventional OS access control (mode bits, ACLs) gives **protection, not security.** The moment the program is hostile, DAC folds: the attacker inherits the owner's discretion and rewrites the very permissions meant to contain them. To get *security* you must take the "change the policy" power away from the process — which is what MAC does, and the rest of this text builds it.

### Self-check

1. A system has an extremely strict policy that only the owner may change. DAC or MAC?
2. Why does setting your public key file read-only not protect it from a Trojan running as you?
3. Protection or security: "the file system stops a buggy backup script from overwriting the wrong directory"? "the system keeps a fully attacker-controlled process from leaking a secret"?

**Answers**

1. DAC — the owner can still change it, which is what makes it discretionary, however strict it is.
2. The Trojan runs as you, so it can `chmod` the file writable again before tampering — it holds the same discretion you do.
3. First is **protection** (a benign mistake); second is **security** (an active adversary).

---

## 6. Secrecy and integrity: information flow

### Two goals, two directions

Once we stop trusting the process, we care where *information* flows, not just single reads and writes. Two goals, each with a tell-tale danger sign:

- **Secrecy** (confidentiality): the process must **not send secrets to unauthorized parties.** Danger sign: it can **write** a file an adversary can read — a leak *out*.
- **Integrity**: the process must **not depend on untrusted input.** Danger sign: it can **read** a file an adversary can write — bad data *in*.

The mirror, and the most common error to avoid: **secrecy watches writing *out*; integrity watches reading *in*.**

### A lattice of levels

Label every subject and object with a **level** from an ordered set. The classic secrecy levels (US Department of Defense):

```text
   T  (top secret)     high
   |
   S  (secret)
   |
   C  (confidential)   low
```

### Secrecy: no read up, no write down (Bell–LaPadula)

- **No read up.** A subject may read only objects **at or below** its level (a `C` subject is not cleared for `S` or `T`).
- **No write down.** A subject may write only objects **at or above** its level (a `T` subject writing a `C` file would leak the secret down).

As a rule for the (subject row, object column) cell:

- subject level **=** object level → `rw`
- subject level **>** object level → `r` (may read down, must not write down)
- subject level **<** object level → `w` (may write up, must not read up)

Filled in (produced by a small checker, and matching the standard answer):

| subject \ object | T | S | C |
|---|---|---|---|
| **T** | rw | r | r |
| **S** | w | rw | r |
| **C** | w | w | rw |

Read a row: a `T` subject reads everything (nothing is above it) but writes only `T`; a `C` subject writes everything (pushing data *up* is safe for secrecy) but reads only `C`. Information only ever moves **up**, never down.

### Integrity: the arrows turn around (Biba)

The mirror image. Now "high" means **trusted/clean**, "low" means **untrusted**, and we keep dirty data from flowing *up* into trusted places:

- **No read down.** A trusted subject must not read a less-trusted object (no depending on untrusted input).
- **No write up.** An untrusted subject must not write a more-trusted object (no letting dirty data in).

With levels ordered by trust (`hi` > `mid` > `lo`), every `r` and `w` swaps:

| subject \ object | hi | mid | lo |
|---|---|---|---|
| **hi** | rw | w | w |
| **mid** | r | rw | w |
| **lo** | r | r | rw |

A `hi` subject reads only `hi` but writes down to `mid`/`lo`; a `lo` subject reads anything but writes only `lo`. Information moves **down** in trust.

> **Watch out.** The two tables are a flip of direction, but the **goals are opposite**: secrecy pushes data **up** a clearance order, integrity **down** a trust order. Decide which goal you enforce *before* filling a cell.

### Enforce both at once → only equal levels

Use the same labels for both goals and intersect the rules. A **read** needs secrecy (subject ≥ object) **and** integrity (subject ≤ object) → **subject = object**. A **write** needs secrecy (subject ≤ object) **and** integrity (subject ≥ object) → **subject = object**. So a subject may touch **only objects at its own level**:

| subject \ object | T | S | C |
|---|---|---|---|
| **T** | rw | - | - |
| **S** | - | rw | - |
| **C** | - | - | rw |

The levels become sealed boxes — complete isolation. That is why real systems do **not** enforce both on one lattice: they would lose all sharing.

### Worked questions

**(a)** Secrecy `T>S>C`. May an `S` subject read a `T` file? Write a `C` file?
> Read `T` = read **up** → **no**. Write `C` = write **down** → **no** (would leak down). An `S` subject can read `S`/`C` and write `S`/`T`.

**(b)** Integrity, `hi` trusted. May a `hi` subject read a `lo` file? Write it?
> Read `lo` = read **down** → **no** (would depend on untrusted data). Write `lo` = write **down** → **yes**.

**(c)** A `C` process writes a file a `T` analyst reads — secrecy violation?
> No — writing **up** (C→T) only moves data to a higher clearance; secrecy forbids only writing *down*.

### Self-check

1. Secrecy watches writes or reads? Integrity watches which?
2. State "no read up, no write down" — and which goal it serves.
3. If you enforce secrecy and integrity with one lattice, which objects can a subject touch?

**Answers**

1. Secrecy watches **writing out** (danger: writing to an adversary-readable file). Integrity watches **reading in** (danger: reading an adversary-writable file).
2. A subject may not read objects above its level nor write objects below it. It serves **secrecy** (Bell–LaPadula) — it stops secrets flowing down.
3. Only objects at **its own level** — reads and writes both require subject = object.

---

## 7. The mandatory protection system

### From "owner decides" to "administration decides"

For MAC we need a protection system whose policy **user processes cannot change.** A **protection system** is the **protection state** (the matrix — who may do what) *plus* the **operations** that change it; under DAC those operations are open to owners — the whole problem.

A **mandatory protection system (MPS)** locks it down: **only trusted administration may modify it; user-space processes cannot.** To stay manageable it does not label each process and file individually but works with **labels** (also called **types**), in **three fixed, immutable parts**:

| Part | What it fixes | Mutable by users? |
|---|---|---|
| **Mandatory protection state** | which **subject labels** may do which operations to which **object labels** (a matrix over labels, not individuals) | no |
| **Labeling state** | which label each new subject and object **gets** | no |
| **Transition state** | the legal ways a label may **change** later | no |

The set of labels is itself fixed. A process cannot relabel itself to something stronger, nor rewrite the rulebook — that is what makes the system *mandatory*.

### Walk one example through all three

Goal: a network-facing service may edit its config file — but **not after** it has handled untrusted network data, so a hijacked service cannot rewrite its own config.

1. **Mandatory protection state (the rulebook).** Subject labels `trusted_t`, `tainted_t`; object label `config_t`. The table: `trusted_t` **may write** `config_t`; `tainted_t` **may not**. Fixed — no process may add a rule.
2. **Labeling state (the initial badge).** The service process starts labeled `trusted_t`; files holding incoming network data are labeled `net_t` (untrusted).
3. **Transition state (the badge change).** **If a `trusted_t` process reads a `net_t` object, it becomes `tainted_t`** — automatically, by the fixed rule.

A run: the service starts `trusted_t` and may edit `config_t`; it reads a hostile request (`net_t`); the transition rule flips it to `tainted_t`, and the table now forbids writing `config_t`. A buffer overflow in the handler now lands in a `tainted_t` process with no authority to rewrite the config — *the policy, not the program's caution, took the privilege away* — and the process cannot relabel itself back, because the MPS is immutable to user space.

> **Watch out — labeling vs transition.** *Labeling* gives the **first** label (at creation); *transition* changes an **existing** one. "New file gets a type" is labeling; "running process changes type" is transition. SELinux writes both with one keyword (`type_transition`) — part 10.

### Self-check

1. What makes a protection system *mandatory* rather than discretionary?
2. Name the three parts of an MPS, and which one says "a process that reads untrusted data loses its privileges."
3. Why can a compromised user process not escape an MPS the way it escapes DAC?

**Answers**

1. Only trusted administration can change it; user processes (even privileged ones) cannot.
2. Mandatory protection state (label-to-label rules), labeling state (initial labels), transition state (legal relabelings). The **transition state** relabels on the untrusted read.
3. All three parts are immutable to user space; the process cannot relabel itself or rewrite the rules, so it cannot grant itself the access it lacks.

---

## 8. The reference monitor

### The guard at the one door

An MPS **defines** the goals; the **reference monitor** **enforces** them at run time, on every access. Picture **one locked building with a single door and a guard who checks everyone**: a second unwatched door, a guard who can be bribed or replaced, or no way to tell whether the guard is doing the job — those three worries are exactly the three guarantees below.

### Three components

| Component | Job | Linux example |
|---|---|---|
| **Interface** | the hooks where requests are intercepted | LSM hooks (part 9) |
| **Validation mechanism** | the code that decides allow/deny | SELinux (part 10) |
| **Policy store** | where the rules live | the loaded SELinux policy |

That is: *where* you check, *how* you decide, *what* you decide against.

### The three guarantees

A component is a reference monitor only if it meets **all three**, each with a failure you can picture:

1. **Complete mediation.** The validation mechanism is **always invoked** — every security-sensitive operation, every object, every time. *Counterexample:* `read` is checked but a memory-mapping call reaches the data unchecked — a request through an unwatched door.
2. **Tamperproof.** Untrusted parties **cannot modify** the monitor's code or data, nor the rest of the [TCB](08-optimism.md#10-trusted-computing-base-and-the-thompson-hack) it rests on. *Counterexample:* a world-writable policy file, or function pointers the monitor calls that an attacker can overwrite — the checks still "run," but on the attacker's rules.
3. **Verifiable.** The code and policy are **small enough to analyze and test for correctness, completely.** *Counterexample:* a monitor tangled through a million un-auditable lines might be right, but you cannot *show* it. Hence a small TCB.

> **Rule.** Complete mediation + tamperproof + verifiable: *always runs, cannot be touched, can be checked.* Miss any one — an unchecked path, a modifiable rule set, or un-analyzable code — and it is not a reference monitor.

### What is *not* required — the exam trap

Two plausible properties are **not** requirements, and both are classic wrong exam options:

- **The design need not be secret.** The monitor's code and policy may be fully public (Kerckhoffs's principle); security rests on the three guarantees. "The implementation must be unknown to the attacker" is **wrong** — that is security through obscurity.
- **It need not log denied requests.** Auditing is useful, but a monitor that silently denies is still correct. Mediation means *checking*, not *recording*.

Nor does a monitor track every pointer dereference inside a program — it mediates **access to objects** (files, processes, sockets), not internal memory operations.

### Self-check

1. What defines the goals, and what enforces them? Name the three components of a reference monitor.
2. A monitor's policy file can be edited by any user. Which guarantee fails?
3. Which of these is NOT a reference-monitor requirement: (a) every access is checked; (b) the design is secret; (c) the monitor cannot be modified by attackers; (d) denied requests are logged?

**Answers**

1. The MPS defines the goals; the reference monitor enforces them. Its components: interface (LSM hooks), validation mechanism (SELinux), policy store (the policy database).
2. Tamperproof — an untrusted party can change the data the monitor depends on.
3. **(b) and (d)** are not requirements; only (a) complete mediation and (c) tamperproof are, together with verifiable.

---

## 9. Linux Security Modules (LSM)

### Before LSM: a patch per model

Many groups wanted MAC in Linux — SELinux, AppArmor, Smack — and each shipped its **own kernel patch**, none combinable. The fix was **Linux Security Modules**: **one generic interface of hooks in the kernel, with the policy models plugged in as modules.** LSM is the reference monitor's **interface** (part 8); it decides nothing itself — it provides the infrastructure, not security.

### Where a hook sits: the order of checks on `open`

Trace an `open` (building on [the open path](09-kernel.md#7-open-read-and-write)). The LSM hook sits **after** the ordinary checks, **just before** the operation happens:

```text
   user process:  open("/etc/shadow", O_RDWR)
          |  system call (trap into the kernel)
          v
   1. resolve the path -> inode
          |
   2. DAC checks         (mode bits / ACL)        <- must ALLOW
          |  if DAC denies -> fail here
          v
   3. LSM hook           security_file_open()  -> the module (e.g. SELinux) decides  <- must ALSO ALLOW
          |  if the hook denies -> fail here
          v
   4. access the inode   (the open actually proceeds)
```

Two facts fall out:

- **Both DAC and the LSM hook must allow** — they are **AND**ed. DAC runs first; if it denies, the request fails (the hook may not even be consulted). If DAC allows, the hook still gets its say.
- **Hooks restrict; they do not grant.** A module can turn an otherwise-allowed access into a **denial**, but cannot add permission DAC refused. LSM makes a system **stricter**, never looser.

### Security fields: where a module keeps its labels

A module needs somewhere to store each object's label. The kernel gives every security-sensitive object an **opaque security field** — a `void *` "blob" the module owns — on the key structures: `task_struct`/`cred` (process), `super_block` (file system), `inode`/`file` (files, pipes, sockets). The kernel never interprets it; only the module does. This is how SELinux attaches a type to each file and process without the generic kernel knowing what a "type" is.

### Is LSM a complete reference monitor?

Hold LSM up to the three guarantees:

- **Complete mediation?** *Not proven.* The hooks were placed by hand; asked whether LSM checks every security-sensitive operation, a lead developer admitted, in effect, that they do not know. A missed hook is an unwatched door.
- **Tamperproof?** This needed a fix. The hook targets were first **function pointers** — modifiable data — so an attacker overwriting one could redirect the guard. The response: require modules to be **compiled into the kernel**, not loaded at run time.
- **Verifiable?** Only partly — the kernel is large.

So LSM is the **interface** and supplies mediation plumbing; a module like SELinux plus a tamperproof configuration supplies the other two guarantees.

### Self-check

1. In the `open` path, does the LSM hook run before or after the DAC check? Which must allow?
2. Can an LSM module grant access that mode bits denied? What can it do?
3. Is LSM proven to have complete mediation, and where does a module store an object's label?

**Answers**

1. **After** the DAC check. **Both** DAC and the hook must allow (ANDed).
2. No — hooks only **restrict**: deny an otherwise-allowed access, never add permission.
3. Not proven (hooks were placed by hand); the label lives in the object's opaque **security field** (a `void *` blob on `inode`, `file`, `task_struct`), which only the module interprets.

---

## 10. SELinux, AppArmor, and BPF LSM

### SELinux: the validation mechanism on top of LSM

If LSM is the *interface*, **SELinux** is a full **validation mechanism** plugged into it. Its goals: **confine even root** and give every program **least privilege**. It expresses policy as an MPS (part 7) using **types** — every process and object has a type label, and rules talk only about types.

Three kinds of SELinux rule map onto the three MPS parts:

| SELinux rule | MPS part | Meaning |
|---|---|---|
| `allow` | protection state | a subject type may do operations to an object type |
| `type_transition` (at **create**) | labeling state | what type a newly created **object** gets |
| `type_transition` (at **exec**) | transition state | what type a **process** becomes when it executes a file |

> **Watch out.** The *same keyword* `type_transition` does both labeling (new file's type at **create**) and transition (process's new type at **exec**). Tell them apart by *what* changes and *when*: an **object at create** versus a **process at exec**.

### The `passwd` example, rule by rule

Goal: an ordinary user (`user_t`) may edit `/etc/shadow` (`shadow_t`) **only by running `passwd`** — never directly. The file `/usr/bin/passwd` has type `passwd_exec_t`; running as the password-changer it is `passwd_t`. Five rules, each doing one job:

```text
allow user_t passwd_exec_t : file execute
      -> user_t may execute the passwd program file
allow user_t passwd_t : process transition
      -> user_t's process is permitted to change into the passwd_t type
allow passwd_t passwd_exec_t : file entrypoint
      -> passwd_exec_t is a legal ENTRY POINT into passwd_t
         (you may only *become* passwd_t by running this file)
type_transition user_t passwd_exec_t : process passwd_t
      -> BY DEFAULT, when user_t execs passwd_exec_t, the process becomes passwd_t
allow passwd_t shadow_t : file { read write }
      -> only the passwd_t type may read and write /etc/shadow
```

The chain: the user may **execute** the file (1) and **transition** to `passwd_t` (2); `passwd_t` is entered **only via** `passwd_exec_t` (3), so nothing can masquerade as it; the transition is **automatic** at exec (4); and only `passwd_t` may touch `shadow_t` (5). A user writing `/etc/shadow` directly is still `user_t`, which has no `allow` to `shadow_t`, so SELinux denies it. This is the setuid idea (part 3) as mandatory policy instead of DAC trust: the power to edit the password file lives in a type reachable only by running one program.

### AppArmor, in a line

**AppArmor** is another LSM module doing MAC by **path-based profiles**: each confined program gets a profile listing the files (by path) and capabilities it may use. A program with **no profile runs unconfined** (ordinary DAC). Simpler to write than SELinux's type system, but path-based rather than label-based.

### BPF LSM: attach a tiny program to a hook

Writing a whole kernel module is heavy. **BPF LSM** lets a privileged user attach a small **eBPF program** directly to an LSM hook at run time. (The eBPF machinery is in [the tenth text](10-hooks.md); here we care only about the *decision*.) The contract is simple:

> **Rule.** A BPF LSM program returns **`0` to allow**, or a **negative error (such as `-EPERM`) to deny.** The sign of the return value *is* the decision.

A real example on the `file_mprotect` hook (which fires when a process changes memory protection), line by line:

```c
SEC("lsm/file_mprotect")                    // attach to the file_mprotect LSM hook
int BPF_PROG(mprotect_audit,
             struct vm_area_struct *vma,     // the memory region being changed
             unsigned long reqprot,
             unsigned long prot, int ret)
{
    if (ret != 0)                            // an earlier program in the chain already decided?
        return ret;                          //   respect its verdict, pass it through unchanged

    int is_heap;                             // is this region the process heap?
    is_heap = (vma->vm_start >= vma->vm_mm->start_brk &&
               vma->vm_end   <= vma->vm_mm->brk);

    if (is_heap)
        return -EPERM;                       // DENY changing protections on the heap
    return 0;                                // otherwise ALLOW
}
```

Because hooks are chained, `ret` carries any earlier program's verdict, honoured first; the program then checks whether the region is the process's **heap** (between `start_brk` and `brk`) and returns **`-EPERM`** to **deny** (blocking a common exploit step — making the heap executable), else **`0`** to allow. A few lines of verified code add a mandatory check at run time with no kernel patch or reboot — a programmable validation mechanism on the LSM interface.

> **Watch out.** The final `return 0;` matters: a C function that falls off the end returns an undefined value, which the kernel could read as a nonzero (denying) verdict. Always end an allow path with an explicit `return 0;`.

### Self-check

1. Map `allow`, `type_transition` at create, and `type_transition` at exec onto the three MPS parts.
2. In the `passwd` example, why can't a user edit `/etc/shadow` directly even though they can run `passwd`?
3. A BPF LSM program returns `-EPERM`; what happens, and what does `0` mean? How does AppArmor name what a program may touch, differently from SELinux?

**Answers**

1. `allow` = protection state; `type_transition` at **create** = labeling state (new object's type); `type_transition` at **exec** = transition state (process's new type).
2. Editing directly keeps them as `user_t`, which has no `allow` rule to `shadow_t`; only `passwd_t` may write `shadow_t`, and `passwd_t` is reachable only by exec-ing `passwd_exec_t`.
3. `-EPERM` → the kernel **denies**; `0` → **allow**. AppArmor uses **path-based profiles**; SELinux uses **type labels** on every subject and object (unprofiled AppArmor programs run unconfined, DAC only).

---

## 11. Mixed exam-like questions

These follow the style of past exams; answers are visible.

**1. (Multiple choice)** Which is a **necessary** property of a reference monitor?
A. it tracks all pointer references in user programs.
B. its implementation is unknown to the attacker.
C. it intercepts all attempts to access objects.
D. it logs all denied requests.
> **C** — complete mediation. A is about internal memory, not object access; B is security through obscurity (not required); D (logging) is useful but not a guarantee.

**2. (Multiple choice)** How can kernel hooks be used to enforce security policies?
A. they prove a program meets its specification.
B. they enable tracing program behaviour.
C. they let you observe information flow inside a program.
D. they can be used to implement a reference monitor.
> **D.** Tracing and observing (B, C) are things hooks *can* help with but do not **enforce** anything. A hook whose verdict allows or denies the operation is a reference-monitor interface.

**3. (Multiple choice)** Which of these is **mandatory** access control?
A. UNIX mode bits  B. POSIX ACLs  C. SELinux types  D. the sticky bit
> **C.** Mode bits and ACLs (and the sticky bit) are DAC — the owner may change them; SELinux policy is set by administration and user processes cannot change it.

**4. (Mode bits)** File `-r-xrw---x`, owner `jo` (also in the owning group `dev`). May `jo` write it? May a `dev` member who is not `jo`? May a stranger execute it?
> `jo` is the **owner** → owner triple `r-x` → **no write** (group's `w` is irrelevant to `jo`). A non-`jo` `dev` member → group `rw-` → **may write**. A stranger → other `--x` → **may execute**. (`-r-xrw---x` = `561`.)

**5. (ACL)** `report.md`: `user::rw-`, `user:ann:rwx`, `group::r--`, `group:ops:rw-`, `mask::r--`, `other::rw-`. May `ann` (only in her own group) write? May a stranger write?
> `ann` matches `user:ann:rwx`, clamped by mask `r--` → effective `r--` → **no write**. A stranger → `other::rw-`, which the mask does **not** touch → **may write**. A listed user can end up worse off than a stranger.

**6. (Lattices)** Secrecy `T>S>C`: fill (subject `S`, object `T`). Integrity `hi>mid>lo`, `hi` trusted: may a `hi` subject read a `lo` object? write it?
> Secrecy (S, T): subject < object → **`w`** (write up allowed, read up forbidden). Integrity: read `lo` = read down → **no**; write `lo` = write down → **yes**.

**7. (DAC vs MAC)** A Trojan running as you sets your read-only key file back to writable, then edits it. Which property of DAC made this possible, and what would stop it?
> DAC lets the **owner change the policy**, and the Trojan runs as the owner, so it can `chmod` the file writable. **MAC** (an immutable policy user processes cannot change) would stop it.

**8. (SELinux)** Why is `allow passwd_t passwd_exec_t:file entrypoint` needed?
> It makes `passwd_exec_t` the **only entry point** into `passwd_t`, so a process becomes `passwd_t` only by executing the real `passwd` binary — nothing else gains its power to write `shadow_t`.

**9. (TOCTTOU)** A setuid-root program does `if (access(path, W_OK)) open(path)`. Name the bug class and the fix.
> **TOCTTOU** (a time-of-check-to-time-of-use race, a confused-deputy attack). The attacker swaps what `path` points to between the `access` check and the `open`. Fix: use one opened object (open first, then check the fd), never the name twice.

---

## All the rules in short

*(For printing. Toy examples only; attack nothing you do not own. "Monitor" here = reference monitor, unrelated to the concurrency monitor in [04-concurrency.md](04-concurrency.md#monitor).)*

- **All your rights.** A program you run has **all your permissions**, including the power to change permissions on your files. A **vulnerability** = flaw + reach + exploitability (all three). A **confused deputy** abuses a privileged program's own authority with no memory bug (SQL injection; TOCTTOU = check a *name*, then use it, attacker swaps it in the gap — fix: operate on one opened fd).
- **Three nouns.** Access = **subject** (process, already authenticated) + **operation** + **object**. **Policy** = what is allowed; **mechanism** = what enforces it. **Access matrix** (Lampson): rows = subjects, columns = objects. A **column** = an **ACL**; a **row** = a **capability** list.
- **Mode bits.** `r`=4 `w`=2 `x`=1 per class owner/group/other; `-rwxr-x--x`=751. **First matching class only** (owner, else group, else other) — never ORed, so an owner can have *fewer* rights than a stranger. Directory: `r`=list, `w`=add/remove (→ **delete**), `x`=traverse. **Delete needs `w`+`x` on the directory**, not the file; the **sticky bit** limits deletion to the file's owner. **setuid** (octal `4000`, `passwd`=`4755`) runs as the file's owner.
- **ACLs.** `+` in `ls -l` = an ACL; **middle triple is the mask**, not the owning group. Stop at first match: (1) owner → `user::`, **mask n/a**; (2) `user:NAME:` → entry **AND mask**; (3) owning or named group → allow if **any** matching entry AND mask grants it, else **deny, do NOT fall to `other`**; (4) else `other::` (mask n/a). The mask is a **ceiling** on named users/groups and the owning group only; a denying matching group beats a permissive `other::`. (Mock → write = **amy, clo**.)
- **DAC vs MAC.** The question is **who may change the policy** — the owner (**DAC**) or only trusted administration (**MAC**), *not* how strict it is. DAC gives **protection** (against honest mistakes), never **security** (against a malicious process), because the attacker inherits the owner's discretion and rewrites the policy.
- **Secrecy vs integrity.** **Secrecy** watches **writing out**; **integrity** watches **reading in**. Secrecy (Bell–LaPadula): **no read up, no write down** — subject=object→`rw`, subject>object→`r`, subject<object→`w`; data flows **up**. Integrity (Biba): **no read down, no write up** — directions flip, data flows **down** in trust. Both on one lattice → touch **only your own level**.

```text
   SECRECY (T>S>C)          INTEGRITY (hi>mid>lo, hi=trusted)
         T   S   C                    hi  mid  lo
     T   rw  r   r              hi    rw  w    w
     S   w   rw  r              mid   r   rw   w
     C   w   w   rw             lo    r   r    rw
```

- **MPS (for MAC).** A **mandatory protection system** = protection **state** + operations, locked so **only administration may change it**. Three immutable parts: **mandatory protection state** (which subject *labels* may act on which object *labels*), **labeling state** (initial labels, at create), **transition state** (legal relabelings, e.g. at exec). Labeling = **first** label; transition = **change** an existing one.
- **Reference monitor.** Enforces the MPS's goals — the **guard at the one door**. Components: **interface** (LSM hooks) + **validation mechanism** (SELinux) + **policy store**. Three guarantees: **complete mediation** (always invoked, every object, every time), **tamperproof** (attacker cannot change it or the TCB), **verifiable** (small enough to analyze fully). **NOT** required: secret design, logging, tracking user-program pointers.
- **LSM.** One generic **hook interface**; models (SELinux, AppArmor) are modules. In `open`: syscall → inode lookup → **DAC** → **LSM hook** → access; **both must allow** (ANDed), DAC first. **Hooks only restrict**, never grant. Modules store labels in each object's **opaque security field** (`inode`, `file`, `task_struct`, …). Complete mediation is **not proven**; tamperproofing forced modules to be **compiled in** (hook targets were modifiable function pointers).
- **SELinux / AppArmor / BPF LSM.** SELinux uses **types**: `allow` (protection state), `type_transition` at **create** (labeling) / at **exec** (transition). `passwd` chain: `user_t` may execute `passwd_exec_t` and transition to `passwd_t`, entered **only** via `passwd_exec_t` (entrypoint), automatically at exec; `passwd_t` alone may write `shadow_t`. **AppArmor** = path-based profiles; no profile = unconfined. **BPF LSM** = eBPF program on a hook: **`0` = allow, negative (`-EPERM`) = deny**; restricts only.
- **Exam reflexes.** Necessary reference-monitor property = **complete mediation**. Kernel hooks enforce policy by **implementing a reference monitor**. "Who can write?" with an ACL: run the four-step algorithm (mask clamps groups/named users; a denying group does not fall through to `other`). "Who can delete?" look at the **directory**. DAC vs MAC = **who may change the policy**.
