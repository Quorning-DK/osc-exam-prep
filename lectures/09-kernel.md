# 09 - Kernel

6 November 2026 | Slides: [OS organization (notes)](../slides/09-kernel-os-organization.txt), [Page tables (notes)](../slides/09-kernel-page-tables.txt), [File systems (deck)](../slides/09-kernel-file-systems.pdf) | [Course page](https://github.itu.dk/pages/OSC/web26/kernel.html)

**How to read the references.** `OS L258` = line 258 of the OS organization notes; `PT L95` = line 95 of the page table notes (both are plain text without pages, so print them with line numbers); `FS p12` = PDF page 12 of the file systems deck. `xv6 ch. 1` = a chapter of the assigned xv6 book, rev 11.

> **Two different machines.** The assigned xv6 book (rev 11) and source are the **32-bit x86** version. The page table notes come from MIT's 2026 course and describe the **64-bit RISC-V** version. The ideas match, but registers, bit widths and constants do not. See [the comparison](#x86-and-risc-v-side-by-side).

## Assigned reading

| Reading | Sections | Required or background |
|---|---|---|
| [xv6: a simple, Unix-like teaching operating system, rev 11](https://pdos.csail.mit.edu/6.828/2018/xv6/book-rev11.pdf), Cox et al. | ch. 1 Operating System Organization; ch. 2 Page Tables; ch. 6 File System | Required |
| xv6 source code: [repository](https://github.com/mit-pdos/xv6-public), [printable](https://pdos.csail.mit.edu/6.828/2018/xv6/xv6-rev11.pdf) | All source referenced in chapters 1, 2 and 6 | Required |
| [xv6 book](https://pdos.csail.mit.edu/6.828/2018/xv6/book-rev11.pdf) | Remaining chapters | Background |
| [The Design of the UNIX Operating System](https://github.com/giorgio84/ITebooks/blob/master/(Prentice-Hall%20Software%20Series)%20Maurice%20J.%20Bach%20-%20The%20Design%20of%20the%20UNIX%20Operating%20System%20(Prentice-Hall%20Software%20Series)%20%20-Prentice%20Hall%20(1986).pdf), Bach | Not specified | Background |
| [The Linux Kernel](https://cmp.felk.cvut.cz/~pisa/linux/tlk-0.8-3.pdf), Rusling | Not specified | Background |
| [Linux Kernel Development](https://www.cse.iitd.ac.in/~rijurekha/col788_2023/linux_kernel_development.pdf), Love | Not specified | Background |

No Dive into Systems sections are assigned for this lecture. The ones linked below are marked "(extra)".

The first part of the OS notes (L32-171) covers OS interfaces, which is the xv6 book's ch. 0 and so background reading.

## Where to find it

### OS interfaces and organization

| Concept | Slides | Book section(s) | In short |
|---|---|---|---|
| System call interface | OS L44-65 | xv6 ch. 0, ch. 1; [13.1.2](https://diveintosystems.org/singlepage/#_getting_the_os_to_do_something_interrupts_and_traps) (extra) | The set of system calls *is* the kernel's interface; a call enters the kernel, is served, and returns to user space. |
| File descriptors | OS L81-113; FS p18 | xv6 ch. 0, ch. 6 | Small per-process integer indexing the process's table; 0 stdin, 1 stdout, 2 stderr; a new one is always the lowest unused number. |
| `fork` and `dup` on descriptors | OS L108-113; FS p18 | xv6 ch. 0; [13.2.3](https://diveintosystems.org/singlepage/#_creating_and_destroying_processes) (extra) | The child gets a copy of the descriptor table; copies refer to the same open file, so they share its offset. |
| Pipes | OS L115-126 | xv6 ch. 0; [13.4.2](https://diveintosystems.org/singlepage/#_message_passing), [17.13](https://diveintosystems.org/singlepage/#pipes) (extra) | Kernel buffer with a read and a write descriptor; `read` blocks until data arrives, and returns 0 once all write ends are closed. |
| POSIX, Plan 9, limits of "everything is a file" | OS L145-171; FS p21-23 | xv6 ch. 0 | xv6 is not POSIX compliant (no `lseek`, for example); file I/O fits complex devices such as GPUs badly. |
| Three OS requirements | OS L177-189 | xv6 ch. 1 | Multiplexing, isolation and interaction. |
| Why not just a library? | OS L193-205 | xv6 ch. 1 | Direct hardware access works only if apps cooperate; strong isolation needs the OS in between. |
| User mode and kernel mode | OS L207-234 | xv6 ch. 1; [13.1.2](https://diveintosystems.org/singlepage/#_getting_the_os_to_do_something_interrupts_and_traps) (extra) | Privileged instructions run only in kernel mode; an app enters the kernel through a special instruction (`int` on x86). |
| Monolithic kernel and microkernel | OS L236-256 | xv6 ch. 1 | Monolithic: all system calls run in kernel mode. Microkernel: services are user processes, costing message passing. xv6 is monolithic. |
| Process abstraction | OS L258-298 | xv6 ch. 1; [13.2](https://diveintosystems.org/singlepage/#_processes) (extra) | Unit of isolation, built from an address space, the user/kernel mode flag and time slicing. |
| `struct proc` and `ptable` | OS L286-320 | xv6 ch. 1 | `ptable` holds every process; each has `pgdir` (page table), `kstack` (kernel stack), `state`, `tf`, `context`. |
| Two stacks per process | OS L296-310 | xv6 ch. 1 | User stack and kernel stack; the kernel stack is empty while user code runs. |
| What a system call does in hardware | OS L300-310 | xv6 ch. 1; [13.1.2](https://diveintosystems.org/singlepage/#_getting_the_os_to_do_something_interrupts_and_traps) (extra) | Raise privilege, switch to kernel stack, run kernel code; undo all three on return. |
| Boot | OS L322-353 | xv6 ch. 1, app. B; [13.1.1](https://diveintosystems.org/singlepage/#_os_booting) (extra) | Boot loader copies the kernel to physical 0x100000; `entry` turns on paging and jumps to `main` at a high address. |
| Creating the first process | OS L355-408 | xv6 ch. 1 | `userinit` = `allocproc` (slot, pid, kernel stack) + `setupkvm` + trap frame + state `RUNNABLE`. |
| Running the first process | OS L410-448 | xv6 ch. 1; [Context Switching](https://diveintosystems.org/singlepage/#_context_switching) (extra) | `scheduler` -> `switchuvm` -> `swtch` -> `forkret` -> `trapret` -> `iret` -> `initcode.S`, which calls `exec("/init")`. |

### Memory and page tables

| Concept | Slides | Book section(s) | In short |
|---|---|---|---|
| Virtual address, physical address, MMU | PT L8-50 | xv6 ch. 2; [13.3.2](https://diveintosystems.org/singlepage/#_virtual_address_to_physical_address_translation) (extra) | Programs use only virtual addresses; the MMU translates them using a table the kernel writes in memory. |
| One page table per process | PT L42-50, L172-177; OS L277-284 | xv6 ch. 2; [Page Tables](https://diveintosystems.org/singlepage/#_page_tables_for_virtual_to_physical_page_mapping) (extra) | A process switch also switches page table by loading its physical address into `satp` (RISC-V) or `%cr3` (x86). |
| Page size and offset | PT L57-69 | xv6 ch. 2; [13.3.3](https://diveintosystems.org/singlepage/#_paging) (extra) | 4 KB page = 12 offset bits, copied unchanged from virtual to physical address. |
| Page table entry (PTE) | PT L71-80, L118-119 | xv6 ch. 2; [Page Tables](https://diveintosystems.org/singlepage/#_page_tables_for_virtual_to_physical_page_mapping) (extra) | Physical page number plus flags. RISC-V: 44-bit PPN, 10 flag bits including V, R, W, X, U. |
| Why not one flat table | PT L82-93 | xv6 ch. 2 | 2^27 entries x 8 bytes = 1 GB per process, nearly all unused. |
| Multi-level page table | PT L95-110 | xv6 ch. 2 | A tree: subtrees for unmapped ranges are never allocated. RISC-V has 3 levels of 9 bits; 512 x 8 B = exactly one page. |
| TLB | PT L112-116, L276-288 | [Making Page Accesses Faster](https://diveintosystems.org/singlepage/#_making_page_accesses_faster) (extra) | Caches translations; must be flushed (`sfence.vma` on RISC-V) when mappings change. Super pages cover more memory per entry. |
| Page fault | PT L121-132 | [Page Replacement](https://diveintosystems.org/singlepage/#_implementing_virtual_memory_using_ram_disk_and_page_replacement) (extra) | Invalid PTE or forbidden access traps to the kernel, which either fixes the mapping (lazy allocation) or kills the process. |
| No paging to disk in xv6 | OS L18, L319 | [Page Replacement](https://diveintosystems.org/singlepage/#_implementing_virtual_memory_using_ram_disk_and_page_replacement) (extra) | Page tables are used, but pages are never swapped out: every running process is entirely in RAM. |
| Kernel address space | PT L136-170; OS L280-284 | xv6 ch. 2 | x86: kernel mapped above `KERNBASE` in every process. RISC-V: separate, mostly direct-mapped kernel page table. |
| Trampoline page (RISC-V) | PT L161-164, L185-187 | Slides only | Mapped at the same virtual address in kernel and user tables, so code keeps running while the page table is switched; U bit is off. |
| User address space | PT L179-190, L290-302 | xv6 ch. 2; [13.3.1](https://diveintosystems.org/singlepage/#_memory_addresses) (extra) | Starts at 0 and is contiguous virtually, though not physically; a guard page sits below the stack. |
| `mappages` and `walk` | PT L244-270 | xv6 ch. 2 | `walk` returns the *address* of the PTE for a virtual address, allocating table pages if asked; `mappages` fills PTEs page by page. (`walkpgdir` in x86 xv6.) |
| `kalloc` | OS L15-18, L454; PT L207, L267 | xv6 ch. 2; source `kalloc.c` | Allocates one whole physical page from a free list; `kfree` puts it back. No smaller sizes. |
| `exec` | OS L444-448; PT L290-302 | xv6 ch. 1, ch. 2; [13.2.4](https://diveintosystems.org/singlepage/#_exec) (extra) | Builds a new user address space from an ELF file, with checks so a bad file cannot make it overwrite the kernel. |

### File systems

| Concept | Slides | Book section(s) | In short |
|---|---|---|---|
| File | FS p3-4 | xv6 ch. 6; [17.1.1](https://diveintosystems.org/singlepage/#_unix_file_system) (extra) | An array of bytes behind a small interface: create/delete, open/close, read/write. |
| Block layer | FS p5 | xv6 ch. 6; [Modern Secondary Storage](https://diveintosystems.org/singlepage/#_modern_secondary_storage) (extra) | A block device is an array of numbered blocks (LBA), typically 4 KB, formerly 512 B; the block is the unit of transfer. |
| Inode and file layer | FS p6, p17 | xv6 ch. 6 | An inode lists the file's block numbers and its size; blocks need not be consecutive. It does not contain the file's name. |
| Inode number layer | FS p7 | xv6 ch. 6 | The inode table maps inode number to inode. |
| Directories | FS p8-9 | xv6 ch. 6 | A directory is an inode of type directory whose blocks hold (filename, inode number) pairs; lookup scans them. |
| Path names | FS p10-11 | xv6 ch. 6; [File Pathnames](https://diveintosystems.org/singlepage/#_file_pathnames_and_navigating_the_file_system) (extra) | Resolve one component at a time; start at inode 1 (root) if the path begins with `/`, otherwise at the working directory `wd`. |
| Disk layout | FS p12 | xv6 ch. 6 | Slide order: boot block, super block, free-block bitmap, inode table, file blocks. |
| Hard links and reference count | FS p13; OS L142-143 | xv6 ch. 0, ch. 6 | Several names can point to one inode; `unlink` decrements the count, and at zero the inode can be reclaimed. |
| Mounting | FS p14 | Slides only | Makes the root of another file system appear at a directory, the mount point. |
| Naming layer summary | FS p15 | xv6 ch. 6 (its own layer list) | One table from symbolic links down to blocks, with the mapping procedure of each layer. Worth printing large. |
| Linux I/O system calls | FS p16, p31 | [2.8.2](https://diveintosystems.org/singlepage/#_file_inputoutput) (extra, library calls) | List of calls, including `fsync`, `link`/`unlink`, `stat`, `ioctl`. |
| Inode metadata | FS p17 | xv6 ch. 6; [17.7](https://diveintosystems.org/singlepage/#fileperms) (extra) | Type, reference count, owner, group, permissions, and access, modification and inode-change times. |
| `file_table` and `fd_table` | FS p18 | xv6 ch. 6 | `file_table`: system-wide, holds inode number and cursor. `fd_table`: per process, maps descriptor to a `file_table` entry. |
| `open` | FS p19 | xv6 ch. 6 | Resolve path, check permission, add `file_table` entry, return an unused descriptor. |
| `read` | FS p20 | xv6 ch. 6 | Copies min(size - cursor, n) bytes, then advances the cursor by that amount. |
| "Everything is a file" | FS p22-23 | Slides only | Everything is a byte stream, and the file system is a universal namespace. |
| Virtual file system (VFS) | FS p24 | Slides only | Kernel layer giving user programs one file interface over many file systems. Path: system call, VFS, block layer, driver, device. |
| Pseudo file systems | FS p25 | Slides only | `/proc` exposes kernel and process data, `/dev` devices, tmpfs a memory-backed store lost at reboot. |
| FUSE | FS p26-29 | Slides only | A kernel driver forwards requests through `/dev/fuse` to a user-space daemon that implements the file system. |
| I/O with system calls | FS p31-33 | [13.1.2](https://diveintosystems.org/singlepage/#_getting_the_os_to_do_something_interrupts_and_traps) (extra) | `write` may write fewer bytes than asked, so loop; `read` returning 0 means end of file. |
| I/O with library calls | FS p34-36 | [2.8](https://diveintosystems.org/singlepage/#_io_in_c), [2.8.4](https://diveintosystems.org/singlepage/#_standard_and_file_io_functions_in_stdio_h) (extra) | `fopen`/`fread`/`fwrite` use a `FILE *` and buffer in user space, so they make fewer system calls. |
| Buffer cache | Not on slides | xv6 ch. 6 | Keeps recently used disk blocks in RAM and ensures only one copy of each, used by one kernel thread at a time. |
| Logging and crash recovery | Not on slides | xv6 ch. 6 | Writes go to a log first; after a crash, committed transactions are replayed and uncommitted ones are ignored. |

## Formulas and procedures

### x86 and RISC-V side by side

The x86 column is standard xv6 rev 11 / 32-bit x86 background, not from the lecture notes except where a line is given. Check it against your printed xv6 book.

| | x86 (assigned book) | RISC-V Sv39 (PT notes) |
|---|---|---|
| Virtual address split | 10 + 10 + 12 bits | 9 + 9 + 9 + 12 bits (L63-64, L95-103) |
| Levels | 2 | 3 |
| Entries per table page | 1024 x 4 bytes | 512 x 8 bytes (L109) |
| PTE | 20-bit PPN + 12 flag bits | 44-bit PPN + 10 flag bits (L73) |
| Page table register | `%cr3` (OS L351) | `satp` (L44-48) |
| Enter the kernel | `int` (OS L231) | `ecall` |
| Kernel mapping | In every process, above 0x80000000 (OS L280-284, L345) | Own page table (L136-164) |

### Split a virtual address

1. Offset bits = log2(page size). The rest is the virtual page number (VPN).
2. Multi-level: cut the VPN into equal index fields, most significant first.
3. Physical address = PPN from the last PTE, followed by the unchanged offset.

RISC-V example (PT L209-224), va = 0x10000000: offset = va & 0xfff = 0; L0 = (va >> 12) & 0x1ff = 0; L1 = (va >> 21) & 0x1ff = 0x80; L2 = (va >> 30) & 0x1ff = 0.

x86 example, va = 0x80100000 (where the kernel starts): directory index = va >> 22 = 0x200; table index = (va >> 12) & 0x3ff = 0x100; offset = 0.

PTE to physical page on RISC-V: `(pte >> 10) << 12` (PT L228).

### Page table size

- Flat table: 2^(VA bits - offset bits) x PTE size. Example: 2^(39-12) x 8 B = 1 GB.
- Index bits that make one table fit one page: log2(page size / PTE size). Example: log2(4096 / 8) = 9.

### Boot mapping in xv6 on x86 (OS L340-349)

- Virtual [0, 4 MB) and [KERNBASE, KERNBASE + 4 MB) both map to physical [0, 4 MB); KERNBASE = 0x80000000.
- For kernel addresses: physical = virtual - KERNBASE. So 0x80100000 maps to 0x00100000.
- The kernel starts at 1 MB, leaving about 3 MB for it inside the 4 MB mapping.

### Find the block holding a byte of a file (FS p6)

1. Index in the inode's list = offset / block size (integer division).
2. Position inside that block = offset mod block size.
3. Disk block = `block_numbers[index]`.

xv6 variant (from the xv6 source; not on slides): 512-byte blocks, 12 direct block numbers, then one indirect block with 128 more. Largest file = 140 x 512 = 71,680 bytes.

### Resolve a path (FS p9-12)

For each component: read the current directory's inode, scan its blocks for the name, take the inode number beside it, repeat. Example from the drawing on p12, `/programs/pong.c`: inode 1 (root) -> block 14 -> `programs` = inode 7 -> block 23 -> `pong.c` = inode 9 -> block 61 (data).

### Descriptors and cursors

- Two `open` calls on the same file: two `file_table` entries, two independent cursors.
- `fork` or `dup`: another descriptor for the same entry, one shared cursor.

## Exam questions on this

The kernel lecture shares much with the architecture and concurrency lectures, so many of these also appear on those pages.

| Exam | Question | What it asks | Concept | Official answer |
|---|---|---|---|---|
| Autumn 2025 | Q3 | Minimum hardware support for context switching | Interrupts, context switch | D: save the PC of the running process |
| Autumn 2025 | Q4 | State after a timer interrupt | Scheduler, process state | B: ready |
| Autumn 2025 | Q5 | Process memory shared by default | Address space isolation | D: none of it |
| Autumn 2025 | Q9 | How multiple cores are used | Each core runs the kernel (OS L413-420) | C: each core's kernel picks from a shared pool of tasks |
| Autumn 2025 | Q11 | Where the current mode is stored | User and kernel mode | A: in the CPU |
| Autumn 2025 | Q12 | Hardware that keeps user code out of kernel memory | MMU, page tables | B: the MMU |
| Autumn 2025 | Q23 | Count the letters printed after several `fork` calls | `fork` | A 2, B 4, C 4, D 8 |
| Autumn 2025 | Q24 | Behaviour of a `fork` loop | `fork`, zombies | B: infinitely many zombies |
| Autumn 2025 | Q27 | Page hit or fault, with LRU replacement | Page tables, page faults (paging to disk is not in xv6) | A-I: H M M H H H M H H |
| Mock 2024 | memory (a) | What a segmentation fault is | Memory protection | Accessing memory the process has no privilege for |
| Mock 2024 | virtual memory (a) | Sizes of VPO, PPO, VPN, PPN | Address split | 8, 8, 6, 4 bits |
| Mock 2024 | virtual memory (b) | Translate 0x11f2 with TLB and page table | Translation, TLB | VPN 11, TLB index 1, tag 4, hit, no page fault, PPN 6 |
| Mock 2024 | i/o (a) | What happens when a program reads a file from disk | System call, interrupt | `INT`/`SYSCALL`; context switch; disk interrupts the CPU when done |
| Mock 2024 | i/o (b) | Why close file descriptors | Descriptors | Not closing them leaks memory |
| Mock 2024 | miscellaneous (b) | Two processes use the same virtual address | One page table per process | P2 reads its own physical page, or gets a segmentation fault |
| Mock 2024 | miscellaneous (c) | How other processes get to run | Timer interrupt | An interrupt forces a switch to the kernel at regular intervals |
| Mock 2024 | miscellaneous (e) | Benefit of "everything is a file" | UNIX design (FS p22-23) | One API for I/O on all kinds of resources |
| Re-exam 2025 (oral) | Topics 2 and 3 | Interrupt system, virtual memory, context switch, schedulers | Architecture, concurrency | Topic list only |

No past exam here asks about inodes, disk layout or xv6 code directly.

## Easy to mix up

- **RISC-V or x86.** `satp`, `sfence.vma`, trampoline and three levels belong to the PT notes; `%cr3`, `int`, `KERNBASE` and two levels to the assigned book.
- **Page tables and paging to disk.** xv6 uses page tables for isolation but never evicts pages to disk.
- **Page fault and TLB miss.** A TLB miss only means looking in the page table; a page fault means the page table has no usable mapping.
- **Trap frame and context.** `p->tf` holds the *user* registers saved on kernel entry; `p->context` holds the *kernel* registers saved by `swtch`.
- **Hard link and symbolic link.** A hard link is another directory entry for the same inode and raises its count. A symbolic link is its own file containing a path. FS p13 is titled "Symbolic Link Layer" but shows hard links.
- **`file_table` and `fd_table`.** The cursor is in `file_table`, not in the descriptor table, which is why it is shared after `fork`.

### Possible errors in the slides

- FS p19: as printed, `open` returns FAILURE for any file that already exists, because the `else` also covers the successful lookup. It should fail only when the lookup failed and `O_CREATE` was not given.
- FS p20: as printed, `read` fetches blocks from offset `i`, not `cursor + i`, so the cursor has no effect on what is read. The buffer position is not advanced either.
- FS p18 says `fd_table` is shared after `fork`; OS L108 says it is copied. The copy is right: what is shared is the `file_table` entry and its cursor.
- OS L348 puts devices at physical 0x00a00000; L337 says 0xa0000 to 0x100000, which is the correct PC range.
- FS p12 puts the bitmap before the inode table. xv6's own layout is boot, super block, log, inodes, bitmap, data.
