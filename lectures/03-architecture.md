# 03 - Architecture

11 September 2026 · Slides: [03-architecture.pdf](../slides/03-architecture.pdf) (134 pages) · [Course page](https://github.itu.dk/pages/OSC/web26/arch.html)

## Assigned reading

DiS = Dive into Systems.

| Reading | Sections | Required or background |
|---|---|---|
| CPU, RAM (von Neumann): DiS 5.2-5.5 | [5.2 The von Neumann Architecture](https://diveintosystems.org/singlepage/#_the_von_neumann_architecture)<br>[5.2.1 The CPU](https://diveintosystems.org/singlepage/#_the_cpu)<br>[5.2.2 The Processing Unit](https://diveintosystems.org/singlepage/#_the_processing_unit)<br>[5.2.3 The Control Unit](https://diveintosystems.org/singlepage/#_the_control_unit)<br>[5.2.4 The Memory Unit](https://diveintosystems.org/singlepage/#_the_memory_unit)<br>[5.2.5 The Input and Output (I/O) Units](https://diveintosystems.org/singlepage/#_the_input_and_output_io_units)<br>[5.2.6 The von Neumann Machine in Action: Executing a Program](https://diveintosystems.org/singlepage/#_the_von_neumann_machine_in_action_executing_a_program)<br>[5.3 Logic Gates](https://diveintosystems.org/singlepage/#_logic_gates)<br>[5.3.1 Basic Logic Gates](https://diveintosystems.org/singlepage/#_basic_logic_gates)<br>[5.3.2 Other Logic Gates](https://diveintosystems.org/singlepage/#_other_logic_gates)<br>[5.4 Circuits](https://diveintosystems.org/singlepage/#_circuits)<br>[5.4.1 Arithmetic and Logic Circuits](https://diveintosystems.org/singlepage/#_arithmetic_and_logic_circuits)<br>[5.4.2 Control Circuits](https://diveintosystems.org/singlepage/#_control_circuits)<br>[5.4.3 Storage Circuits](https://diveintosystems.org/singlepage/#_storage_circuits)<br>[5.5 Building a Processor: Putting It All Together](https://diveintosystems.org/singlepage/#_building_a_processor_putting_it_all_together)<br>[5.5.1 The ALU](https://diveintosystems.org/singlepage/#_the_alu)<br>[5.5.2 The Register File](https://diveintosystems.org/singlepage/#_the_register_file)<br>[5.5.3 The CPU](https://diveintosystems.org/singlepage/#_the_cpu_2) | Required |
| OS (booting, interrupts): DiS 13-13.1 | [13 The Operating System](https://diveintosystems.org/singlepage/#_the_operating_system)<br>[13.1 How the OS Works and How It Runs](https://diveintosystems.org/singlepage/#_how_the_os_works_and_how_it_runs)<br>[13.1.1 OS Booting](https://diveintosystems.org/singlepage/#_os_booting)<br>[13.1.2 Getting the OS to Do Something: Interrupts and Traps](https://diveintosystems.org/singlepage/#_getting_the_os_to_do_something_interrupts_and_traps) | Required |
| MMU (virtual memory): DiS 13.3-13.3.3 (stop before 13.3.4) | [13.3 Virtual Memory](https://diveintosystems.org/singlepage/#_virtual_memory)<br>[13.3.1 Memory Addresses](https://diveintosystems.org/singlepage/#_memory_addresses)<br>[13.3.2 Virtual Address to Physical Address Translation](https://diveintosystems.org/singlepage/#_virtual_address_to_physical_address_translation)<br>[13.3.3 Paging](https://diveintosystems.org/singlepage/#_paging) | Required |
| DiS 5-5.1 | [5 What von Neumann Knew: Computer Architecture](https://diveintosystems.org/singlepage/#_what_von_neumann_knew_computer_architecture)<br>[5.1 The Origin of Modern Computing Architectures](https://diveintosystems.org/singlepage/#_the_origin_of_modern_computing_architectures)<br>[5.1.1 The Turing Machine](https://diveintosystems.org/singlepage/#_the_turing_machine)<br>[5.1.2 Early Electronic Computers](https://diveintosystems.org/singlepage/#_early_electronic_computers)<br>[5.1.3 So What Did von Neumann Know?](https://diveintosystems.org/singlepage/#_so_what_did_von_neumann_know) | Background (lecture source, non-syllabus) |
| DiS 5.6 | [5.6 The Processor’s Execution of Program Instructions](https://diveintosystems.org/singlepage/#_the_processors_execution_of_program_instructions)<br>[5.6.1 Clock-Driven Execution](https://diveintosystems.org/singlepage/#_clock_driven_execution)<br>[5.6.2 Putting It All Together: The CPU in a Full Computer](https://diveintosystems.org/singlepage/#_putting_it_all_together_the_cpu_in_a_full_computer) | Background (lecture source, non-syllabus) |
| [Trap vs. interrupt](https://stackoverflow.com/a/37558741) (Stack Overflow) | whole answer | Background (lecture source, non-syllabus) |
| [DMA vs. MMIO](https://stackoverflow.com/a/3851690) (Stack Overflow) | whole answer | Background (lecture source, non-syllabus) |
| [X86 Interrupt System](https://alex.dzyoba.com/blog/os-interrupts/) (Dzyoba) | focus: IDTR, IDT, ISR, the handling process | Background (lecture source, non-syllabus) |
| [System Initialization of Intel x86 with BIOS Firmware](https://wiki.gentoo.org/wiki/System_Initialization_of_Intel_x86_with_BIOS_Firmware) (Gentoo wiki) | focus: reset vector, the booting process | Background (lecture source, non-syllabus) |

The course page also has an optional "More" list (videos, CS:APP 4.1-4.3, Digital Design and Computer Architecture ch. 1-3, and others); none of it is syllabus.

Exercises named on the course page: [5.1.1 circuit to truth table](https://diveintosystems.org/exercises/section-computerarchitecture.html#test_circuittruth), [5.1.2 draw a circuit](https://diveintosystems.org/exercises/section-computerarchitecture.html#drawCircuit), [13.1.2 VM sizes](https://diveintosystems.org/exercises/section-vmdemo.html#test-vminfo), [13.1.3 address bits](https://diveintosystems.org/exercises/section-vmdemo.html#test-vmpartition), [13.1.4 page table](https://diveintosystems.org/exercises/section-vmdemo.html#test-vmtable).

## Where to find it

| Concept | Slides (page numbers) | Book section(s) | In short |
|---|---|---|---|
| History: abacus to EDVAC | 2-9 | [5.1 The Origin of Modern Computing Architectures](https://diveintosystems.org/singlepage/#_the_origin_of_modern_computing_architectures) (extra), [5.1.2 Early Electronic Computers](https://diveintosystems.org/singlepage/#_early_electronic_computers) (extra) | Von Neumann's leaked 1945 EDVAC notes gave the stored-program architecture its name. |
| Digital signal; switches as logic | 11-17 | [5.3 Logic Gates](https://diveintosystems.org/singlepage/#_logic_gates) | Voltage above a threshold is 1, below is 0. Switches in series act as AND, in parallel as OR. |
| Relay; relay vs. triode vs. transistor | 18-26, 42 | slides only | Relay: electromagnet moves a switch. Switching time: relay ms (kHz), triode µs (MHz), transistor ps (THz). |
| Vacuum tube: diode, triode | 27-36 | slides only | A diode conducts one way only; a triode's grid voltage turns the current on (+) or off (-). |
| Semiconductor, doping, MOSFET | 37-41 | [5.3 Logic Gates](https://diveintosystems.org/singlepage/#_logic_gates) | A positive gate voltage opens a channel from source to drain; without it no current flows. |
| Moore's law | 44 | [5.9 Looking Ahead: CPUs Today](https://diveintosystems.org/singlepage/#_looking_ahead_cpus_today) (extra) | Transistors per chip double roughly every two years; slowed in the 2010s. |
| NOT, NAND, NOR, XOR; gates from transistors | 46-49, 57 | [5.3.1 Basic Logic Gates](https://diveintosystems.org/singlepage/#_basic_logic_gates), [5.3.2 Other Logic Gates](https://diveintosystems.org/singlepage/#_other_logic_gates) | NAND is 0 only when both inputs are 1; XOR is 1 when inputs differ; NAND then NOT is AND. |
| AND, OR, NOT symbols and delay | 50 | [5.3.1 Basic Logic Gates](https://diveintosystems.org/singlepage/#_basic_logic_gates) | Output follows the inputs continuously, after a small rising or falling delay. |
| Combinational circuit | 51-52, 68 | [5.4 Circuits](https://diveintosystems.org/singlepage/#_circuits), [5.4.1 Arithmetic and Logic Circuits](https://diveintosystems.org/singlepage/#_arithmetic_and_logic_circuits) | Acyclic network of gates: output depends only on the current inputs, no memory. |
| Equality, bit and word | 53-54 | [5.4.1 Arithmetic and Logic Circuits](https://diveintosystems.org/singlepage/#_arithmetic_and_logic_circuits) | Bit: `(a&&b)\|\|(!a&&!b)`; word: AND together all the bit results. |
| Multiplexer (MUX), demultiplexer (DMUX) | 55-56 | [5.4.2 Control Circuits](https://diveintosystems.org/singlepage/#_control_circuits) | MUX: `s` picks one of many inputs (`s=1` gives `a`); DMUX: picks which output gets the value. |
| Half adder | 57 | [5.4.1, Arithmetic Circuits](https://diveintosystems.org/singlepage/#_arithmetic_circuits) | `sum = a^b`, `carry = a&b`. |
| Full adder, word (ripple-carry) adder | 58-59 | [5.4.1, Arithmetic Circuits](https://diveintosystems.org/singlepage/#_arithmetic_circuits) | Each bit's carry-out is the next bit's carry-in, so the carry ripples from low to high. |
| ALU and condition codes | 60 | [5.5.1 The ALU](https://diveintosystems.org/singlepage/#_the_alu) | Combinational; a control signal picks the operation (0 add, 1 sub, 2 and, 3 xor on the slide); also sets OF, ZF, CF. |
| Sequential circuit, R-S latch | 61-62 | [5.4.3, RS Latch](https://diveintosystems.org/singlepage/#_rs_latch) | Feedback stores 1 bit. Slide version: R=1 resets, S=1 sets, both 0 holds. |
| D latch | 63 | [5.4.3, Gated D Latch](https://diveintosystems.org/singlepage/#_gated_d_latch) | C=1: output follows D; C=0: keeps the old value whatever D is. |
| Register, clock edge | 64-65 | [5.4.3, CPU Register](https://diveintosystems.org/singlepage/#_cpu_register), [5.6.1, The Clock Circuit](https://diveintosystems.org/singlepage/#_the_clock_circuit) (extra) | Loads its input at the rising clock edge; holds its output the rest of the cycle. |
| State machine: accumulator | 66 | slides only | Load=1 stores the input; Load=0 stores old output + input; changes at each rising edge. |
| Register file, random-access memory | 67-68 | [5.5.2 The Register File](https://diveintosystems.org/singlepage/#_the_register_file) | Register number is the address; reads react at once, writes happen as the clock rises. |
| von Neumann components, buses | 69-71 | [5.2 The von Neumann Architecture](https://diveintosystems.org/singlepage/#_the_von_neumann_architecture), [5.2.1 The CPU](https://diveintosystems.org/singlepage/#_the_cpu), [5.2.4 The Memory Unit](https://diveintosystems.org/singlepage/#_the_memory_unit), [5.2.5 The Input and Output (I/O) Units](https://diveintosystems.org/singlepage/#_the_input_and_output_io_units) | Processing, control, memory, input, output; joined by address, control and data buses. |
| PC, IR, ALU: what sits where | 71 | [5.2.2 The Processing Unit](https://diveintosystems.org/singlepage/#_the_processing_unit), [5.2.3 The Control Unit](https://diveintosystems.org/singlepage/#_the_control_unit), [5.5.2, Special-Purpose Registers](https://diveintosystems.org/singlepage/#_special_purpose_registers) | Control unit has PC (next instruction's address) and IR (current instruction); processing unit has ALU and registers. |
| Instruction format | 72 | [5.6 The Processor’s Execution of Program Instructions](https://diveintosystems.org/singlepage/#_the_processors_execution_of_program_instructions) (extra) | Example, 4 bits each: opcode, source 1, source 2, destination. |
| Instruction cycle (F, D, E, W) | 72-81 | [5.2.6 The von Neumann Machine in Action: Executing a Program](https://diveintosystems.org/singlepage/#_the_von_neumann_machine_in_action_executing_a_program), [5.5.3 The CPU](https://diveintosystems.org/singlepage/#_the_cpu_2), [5.6 The Processor’s Execution of Program Instructions](https://diveintosystems.org/singlepage/#_the_processors_execution_of_program_instructions) (extra) | Fetch from PC into IR and advance PC; decode operands; ALU executes; write the result back. |
| Virtual address space, MMU | 82-86 | [13.3 Virtual Memory](https://diveintosystems.org/singlepage/#_virtual_memory), [13.3.1 Memory Addresses](https://diveintosystems.org/singlepage/#_memory_addresses), [13.3.2 Virtual Address to Physical Address Translation](https://diveintosystems.org/singlepage/#_virtual_address_to_physical_address_translation) | Each process has its own addresses; the MMU hardware turns each virtual address into a physical one. |
| Pages and frames | 87-88 | [13.3.3 Paging](https://diveintosystems.org/singlepage/#_paging) | Virtual pages and physical frames have the same size; any page fits in any frame. |
| Splitting an address into bits | 89-90 | [13.3.3, Virtual and Physical Addresses in Paged Systems](https://diveintosystems.org/singlepage/#_virtual_and_physical_addresses_in_paged_systems) | Page of 2^k bytes: low k bits are the offset (unchanged), the rest is the page or frame number. |
| Page table, PTE, valid bit | 91-92 | [13.3.3, Page Tables](https://diveintosystems.org/singlepage/#_page_tables_for_virtual_to_physical_page_mapping) | One table per process, in RAM, one entry per virtual page: valid bit + frame number. |
| Translation, PTBR, page fault | 93 | [13.3.3, Using a Page Table](https://diveintosystems.org/singlepage/#_using_a_page_table_to_map_virtual_to_physical_addresses), [13.3.3, Paging Implementation](https://diveintosystems.org/singlepage/#_paging_implementation) | PTBR locates the running process's table; valid bit 0 raises a page fault. |
| Page replacement, dirty bit, LRU | none | [13.3.4, Page Replacement](https://diveintosystems.org/singlepage/#_implementing_virtual_memory_using_ram_disk_and_page_replacement) (extra) | No free frame: evict a page, writing it to disk only if dirty. Asked in the 2025 exam. |
| TLB | none here (lecture 05, p71-82) | [13.3.4, Making Page Accesses Faster](https://diveintosystems.org/singlepage/#_making_page_accesses_faster) (extra) | Small hardware cache of page-to-frame mappings; a hit avoids reading the page table in RAM. |
| x86 interrupt path: IRQ, PIC, INTn, idtr, IDT, ISR | 95 | [13.1.2 Getting the OS to Do Something: Interrupts and Traps](https://diveintosystems.org/singlepage/#_getting_the_os_to_do_something_interrupts_and_traps); details in [Dzyoba](https://alex.dzyoba.com/blog/os-interrupts/) | Device raises IRQ, PIC signals the CPU, CPU finds the ISR through the IDT that `idtr` points to. |
| Keystroke example, MMIO | 96-97 | [DMA vs. MMIO](https://stackoverflow.com/a/3851690) | PS/2 keyboard uses IRQ1; MMIO means a physical address refers to a device register. |
| Disk read, DMA | 98-100 | [13.1.2 Getting the OS to Do Something: Interrupts and Traps](https://diveintosystems.org/singlepage/#_getting_the_os_to_do_something_interrupts_and_traps); [DMA vs. MMIO](https://stackoverflow.com/a/3851690) | CPU issues the command, controller copies data to RAM without the CPU, then interrupts. |
| Asynchronous events (interrupts) | 101-103, 108 | [13.1.2 Getting the OS to Do Something: Interrupts and Traps](https://diveintosystems.org/singlepage/#_getting_the_os_to_do_something_interrupts_and_traps) | Come from outside the running instruction; handler returns to the next instruction. |
| Synchronous events: trap, fault, abort | 104-108 | [13.1.2 Getting the OS to Do Something: Interrupts and Traps](https://diveintosystems.org/singlepage/#_getting_the_os_to_do_something_interrupts_and_traps); [trap vs. interrupt](https://stackoverflow.com/a/37558741) | Trap: intended, returns to next. Fault: maybe recoverable, re-runs the current one. Abort: ends the program. |
| System call | 105 | [13.1.2 Getting the OS to Do Something: Interrupts and Traps](https://diveintosystems.org/singlepage/#_getting_the_os_to_do_something_interrupts_and_traps) | Put the call number in a register and execute a trap instruction (`int 0x80` or `syscall`). |
| User mode vs. kernel (supervisor) mode | 110-111 | [13.1.2 Getting the OS to Do Something: Interrupts and Traps](https://diveintosystems.org/singlepage/#_getting_the_os_to_do_something_interrupts_and_traps) | The current privilege level is held in the CPU's CS register; user code can change it only through e.g. `syscall` or `int`. |
| Page permission bits | 110 | slides only | PTE bits SUP, READ, WRITE; the MMU checks them, and a violation ends in SIGSEGV. |
| Boot sequence | 112-134 | [13.1.1 OS Booting](https://diveintosystems.org/singlepage/#_os_booting); details in [Gentoo wiki](https://wiki.gentoo.org/wiki/System_Initialization_of_Intel_x86_with_BIOS_Firmware) | Power good, BIOS/UEFI, POST, boot device, boot loader, kernel, then systemd. |
| Boot loader (GRUB2, LILO), MBR | 125-131 | [13.1.1 OS Booting](https://diveintosystems.org/singlepage/#_os_booting); [Gentoo wiki](https://wiki.gentoo.org/wiki/System_Initialization_of_Intel_x86_with_BIOS_Firmware) | Loader puts the kernel in RAM and starts it. MBR, 512 bytes: 446 code + 64 partition table + 2 signature (0x55 0xAA). |

## Formulas and procedures

**Gate truth table**

| a | b | AND | OR | XOR | NAND | NOR | a==b |
|---|---|---|---|---|---|---|---|
| 0 | 0 | 0 | 0 | 0 | 1 | 1 | 1 |
| 0 | 1 | 0 | 1 | 1 | 1 | 0 | 0 |
| 1 | 0 | 0 | 1 | 1 | 1 | 0 | 0 |
| 1 | 1 | 1 | 1 | 0 | 0 | 0 | 1 |

**Circuit to truth table or expression**

1. Name every wire between gates. Write each as an expression of the wires to its left.
2. Fill one column per wire, for all 2^n input rows.
3. Simplify if asked. Useful rules: `X | X&Y = X`, `X & (X|Y) = X`, `!(X&Y) = !X|!Y`, `!(X|Y) = !X&!Y`.
4. To test a proposed expression, compare it with the output column; one differing row rules it out.

**Adders.** Half: `sum = a^b`, `carry = a&b`. Full: `sum = a^b^cin`, `cout = (a&b) | (cin&(a^b))`.

**Latches as drawn on slides 62-63 (OR + NOT)**

| R | S | Q+ | | C | Q+ |
|---|---|---|---|---|---|
| 1 | 0 | 0 (reset) | | 1 | D |
| 0 | 1 | 1 (set) | | 0 | old value |
| 0 | 0 | old value | | | |

**Paging sizes.** Virtual address n bits, physical address m bits, page 2^k bytes:

| Quantity | Value |
|---|---|
| Offset (VPO = PPO) | k = log2(page size) bits |
| Virtual page number (VPN) | n - k bits |
| Frame number (PPN) | m - k bits |
| Entries in one page table | 2^(n-k) |
| Frames in physical memory | 2^(m-k) |
| Minimum PTE size | 1 valid bit + (m - k) bits, plus any other flag bits |
| Address of the PTE for page p | PTBR + p × PTE size |

**Translate a virtual address**

1. Write it in binary. Split off the low k bits as the offset.
2. The rest is page number p. Look up entry p in the page table of the *running* process.
3. Valid bit 0: page fault. Stop.
4. Valid bit 1: physical address = frame number followed by the unchanged offset.

Slide 90 example: 16-bit virtual, 14-bit physical, 8-byte pages. Offset 3 bits (`101` = 5), page 5419, frame 43, physical address `00000101011 101`.

Hex shortcut: with 256-byte pages the offset is the last two hex digits; with 4 KiB pages, the last three.

**With a TLB of 2^i sets.** TLB index = low i bits of the VPN; TLB tag = the remaining VPN bits. Hit needs a matching tag in that set *and* valid = 1. On a miss, use the page table.

**Simulate page hits and faults with LRU**

1. Reduce each address to its page number (drop the offset bits).
2. Page in RAM: hit. Move it to the most-recent end of the queue.
3. Not in RAM: fault. Evict the page at the front, add the new page at the most-recent end.
4. Reads and writes both count as use. A write also sets the dirty bit, which does not affect hit or fault.

**Which event is it?**

| Kind | Cause | Synchronous? | Continues at | Examples |
|---|---|---|---|---|
| Interrupt | device, timer | no | next instruction | key press, network packet, DMA done |
| Trap | intended by the program | yes | next instruction | system call, breakpoint |
| Fault | unintended, maybe recoverable | yes | same instruction again, or program ends | page fault, protection fault |
| Abort | unintended, unrecoverable | yes | does not continue | parity error, machine check |

**Boot order.** Power supply reports "power good" → BIOS/UEFI starts → POST checks devices → boot device chosen by priority → boot loader read from it → loader puts kernel in RAM → kernel runs, loads drivers → systemd.

## Exam questions on this

Files: [2025 exam](../exams/osc25-exam.pdf), [2025 solution](../exams/osc25-exam-solution.pdf), [2024 mock](../exams/osc24-mock.pdf), [2024 mock solution](../exams/osc24-mock-solution.pdf), [2025 re-exam](../exams/osc25-re-exam.pdf).

| Exam | Question | Asks | Concept | Official answer |
|---|---|---|---|---|
| 2025 | Q1 | What normally transfers the OS to RAM? | Boot loader | D, boot loader |
| 2025 | Q2 | What does the CPU do on a hardware interrupt? | Interrupt handling | B, transfers control to a handler at once |
| 2025 | Q3 | Minimum hardware support for context switching | Interrupts, saving state (more in [04](04-concurrency.md)) | D, save the PC on interrupt |
| 2025 | Q5 | Which memory do processes share by default? | Private address spaces | D, none of it |
| 2025 | Q11 | Where is user/kernel mode stored? | Privilege level, CS register | A, in the CPU |
| 2025 | Q12 | Which hardware keeps user code off kernel memory? | MMU, permission bits | B, the MMU |
| 2025 | Q16 | Fill in a truth table for a circuit (rows with A=0) | Gates | Output 1, 0, 1, 0 for BC = 00, 01, 10, 11 |
| 2025 | Q17 | Equivalent expression for the same circuit | Simplification | A, `!C` |
| 2025 | Q27 | Page hit or fault for nine accesses; 8-bit addresses, 16-byte pages, LRU | Paging, LRU (LRU is in unassigned 13.3.4) | A-I: H M M H H H M H H |
| 2024 mock | logic (a) | Which expressions equal the circuit's Q? | Simplification | All except `A&B&C`; Q = `B&(A\|C)` |
| 2024 mock | logic (b) | Which rows belong to the truth table? | Truth table | First three; not A=1, B=1, C=0, Q=0 |
| 2024 mock | memory (a) | What is a segmentation fault? | Memory protection | Access to a region the process may not access |
| 2024 mock | memory (b) | Gain from mapping shared libraries | Pages of several processes on one frame | Faster (locality) and less memory (one copy) |
| 2024 mock | virtual memory (a) | Bit widths: 256-byte pages, 14-bit virtual, 12-bit physical | Splitting addresses | VPO 8, PPO 8, VPN 6, PPN 4 |
| 2024 mock | virtual memory (b) | Translate 0x11f2 with a 3-way, 4-set TLB | TLB, page table | VPN 11, index 1, tag 4, TLB hit Y, page fault N, PPN 6 |
| 2024 mock | i/o (a) | What happens when a program reads a file from disk? | System call, DMA, interrupt | INT/SYSCALL executed; context switch; disk interrupts when done |
| 2024 mock | miscellaneous (b) | P2 reads an address where P1 stored data | Private address spaces | Reads its own mapped page, or gets a segmentation fault |
| 2024 mock | assembly semantics (a) | Stage-by-stage values for a Y86 `CALL` on SEQ | Instruction cycle | Older format; see solution |
| 2025 re-exam (oral) | Topic 2, Architecture | von Neumann cycle; IRQ, PIC, INTn, idtr, IDT, ISRn; traps, faults, aborts; MMU and paging | All of the above | No written solution |

Why Q27 comes out that way: pages accessed are 7, 2, 4, 2, 9, 9, B, 2, 4. Page 2 evicts 3, page 4 evicts B, and B later evicts 7.

## Easy to mix up

- **Trap vs. interrupt.** A trap comes from an instruction the program executed (synchronous); an interrupt comes from hardware (asynchronous). Slide 108 warns that the words are often mixed, and calls code for both "interrupt handlers".
- **Page fault vs. segmentation fault.** A page fault on a legal address is repaired and the instruction runs again. Only an illegal access ends in SIGSEGV.
- **"Abort" on slide 107.** The slide titles an invalid memory reference an *abort* example, while slide 104 lists protection faults under *faults* (unrecoverable). By the slide 104 definitions it is a fault whose outcome is that the program is ended.
- **R-S latch polarity.** Slides (62): both inputs 0 holds, a 1 changes the value. The book builds it from NAND gates: both inputs 1 holds, and a 0 changes the value. Check which gates the drawing uses.
- **Boot firmware vs. boot loader.** BIOS/UEFI runs POST and starts the boot loader; the boot loader is what puts the kernel in RAM (2025 Q1).
- **Writeback target.** The generic machine on slide 76 stores the result in memory; the detailed CPU on slide 81 writes it to the register file.
- **Program register vs. hardware register.** `%rax` is a slot in the register file (67); the "register" on slide 64 is the clocked storage circuit.

Slide typos: "train" on 39-40 means *drain*; "CPR" on 111 means *CPL*.
