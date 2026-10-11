# cupid-os Wiki

Welcome to the **cupid-os** wiki! cupid-os is a modern, 32-bit operating system written in C and x86 Assembly, combining clean design with nostalgic aesthetics. It runs entirely in ring 0 with no security boundaries — inspired by TempleOS and OsakaOS.

---

## Pages

| Page | Description |
|------|-------------|
| [Toolchain Bootstrap](Toolchain-Bootstrap) | Cupid tool ownership, checked seeds, tests and remaining self-hosting work |
| [Getting Started](Getting-Started) | Build requirements, compiling, booting in QEMU |
| [Architecture](Architecture) | System overview, memory layout, boot sequence, component diagram |
| [Shell Commands](Shell-Commands) | Full reference for all 24 built-in shell commands |
| [CupidScript](CupidScript) | Scripting language guide — variables, loops, functions, examples |
| [CupidC Compiler](CupidC-Compiler) | HolyC-inspired C compiler — JIT/AOT, inline assembly, kernel bindings |
| [CupidC 2D Graphics Library](CupidC-2D-Graphics-Library) | Full API reference for the hardware-accelerated 2D graphics library |
| [User Programs](User-Programs) | Writing and deploying CupidC programs in /bin/ and /home/bin/ |
| [Ed Editor](Ed-Editor) | How to use the built-in ed(1) line editor |
| [Desktop Environment](Desktop-Environment) | VBE 640×480 32bpp graphics, window manager, mouse, terminal app |
| [Process Management](Process-Management) | Scheduler, context switching, process API |
| [Filesystem](Filesystem) | VFS, RamFS, DevFS, FAT16, disk I/O, program loader |
| [Disk Setup](Disk-Setup) | Creating and formatting FAT16 disk images for QEMU |
| [ELF Programs](ELF-Programs) | Compiling, loading, and running ELF32 executables, syscall table API |
| [Debugging](Debugging) | Serial console, memory safety, crash testing, assertions |

---

## Toolchain bootstrap

The held retained-file group API passes both complete repository replays,
3,060 API outcomes and 87 strict checks. Group capture preserves per-file
parent, metadata and payload checks, with complete observer validation at both
boundaries. Callback bytes remain provisional until success. The fresh complete
input owner still exceeds sixty seconds on both Windows UNC callers and remains
outside acceptance. [The group record](https://github.com/cupidthecat/cupid-os/blob/c2eabb95a088f938a66ec779fc4e94b1ce04844d/docs/bootstrap/NATIVE-RETAINED-STREAM-GROUP.md) includes complete evidence and
replay instructions at `c2eabb95`.

Cupid OS builds its active source with checked Cupid tools. The normal graph
contains 449 CupidBuild actions and three Python coordinators across 452
transforms. The installed `1d852023` seed pair carries the shared hosted heap
after paired cold builds, complete product comparisons and strict boots.
Normal-root build, seed-reader/release-operation and strict boot checks also
pass. The held optional source-file owner passes both complete repository
replays, preserving 382 new contracts and that packet's 1,742 API outcomes.
The held shared-selection packet passes both complete repository replays,
preserving all 2,916 current API outcomes and 83 strict checks. Temporary
selectors reject publication borrowing; complete retained observers own
custody. Full input-owner acceptance remains open after the final Windows
UNC phase timeouts.
The current 74,594-byte manual documents the held file, image-stage and
source selection interfaces after paired and normal-root builds and six strict
boots. The raw kernel is 9,303,840 bytes; only its exact policy row changes.
The 939-byte manual growth adds 940 raw-kernel bytes after layout alignment.
Source selection replays retain `4dab700c` for their original manual/policy guards.
The separate image-stage owner preserves the command's complete missing-path
rules and passes all 312 new calls plus both full repository replays. Complete
image discovery, retained root sharing and native publication remain open.
[The bootstrap record](Toolchain-Bootstrap)
contains reproduction commands, whole-product comparisons and remaining work.
TempleOS remains read-only reference material and is excluded from progress counts.

## System at a Glance

```
┌─────────────────────────────────────────────────────┐
│                   cupid-os                          │
├──────────┬──────────┬───────────┬───────────────────┤
│  Desktop │ Terminal │  Notepad  │   User Scripts    │
│  (GUI)   │  (Shell) │  (Editor) │   (.cup files)    │
├──────────┴──────────┴───────────┴───────────────────┤
│              Shell + CupidScript + CupidC           │
│   40+ commands │ bash-like scripting │ C compiler   │
│   colors │ pipes │ redirects │ jobs │ JIT + AOT     │
├─────────────────────────────────────────────────────┤
│       Virtual File System (VFS)                     │
│   RamFS (/) │ DevFS (/dev) │ FAT16 (/home)          │
├─────────────────────────────────────────────────────┤
│              Process Scheduler                      │
│   Round-robin │ 10ms slices │ 32 kernel threads     │
├─────────────────────────────────────────────────────┤
│              Window Manager (GUI)                   │
│   16 windows │ z-order │ drag │ focus │ taskbar     │
├──────────┬──────────┬───────────┬───────────────────┤
│ Keyboard │  Mouse   │   VBE     │    Serial         │
│  (IRQ1)  │ (IRQ12)  │640×480    │   (COM1)          │
├──────────┴──────────┴───────────┴───────────────────┤
│              FAT16 + Block Cache + ATA              │
│   Block cache │ ATA/IDE PIO │ MBR partitions        │
├─────────────────────────────────────────────────────┤
│              Memory Management                      │
│   PMM bitmap │ Paging │ Heap + canaries │ Tracking  │
├─────────────────────────────────────────────────────┤
│              IDT / IRQ / PIC / PIT                  │
│   Interrupts │ Exceptions │ Timer (100Hz)           │
├─────────────────────────────────────────────────────┤
│              Bootloader (boot.asm)                  │
│   Real mode → Protected mode │ GDT │ Load kernel    │
└─────────────────────────────────────────────────────┘
```

---

## Philosophy

cupid-os embraces complete user empowerment:

- **No security boundaries** — all code runs in ring 0
- **Direct hardware access** — no abstraction hiding the metal
- **Full memory visibility** — no virtual memory restrictions
- **Transparency** — every byte of the system is inspectable

This makes cupid-os ideal for learning how computers really work at the lowest level.

---

## Quick Start

```bash
# Install dependencies (Ubuntu/Debian)
sudo apt-get install nasm gcc make qemu-system-x86 dosfstools

# Build
make

# Run (with serial output)
make run

# Run with FAT16 disk
make run-disk
```

---

## Project Structure

```
cupid-os/
├── boot/
│   └── boot.asm              # Bootloader (real → protected mode)
├── kernel/
│   ├── kernel.c/h             # Main kernel, VGA init, entry point
│   ├── shell.c/h              # Shell with 38 commands + CWD
│   ├── vfs.c/h                # Virtual File System core
│   ├── ramfs.c/h              # In-memory filesystem (RamFS)
│   ├── devfs.c/h              # Device filesystem (DevFS)
│   ├── fat16_vfs.c/h          # FAT16 VFS wrapper
│   ├── exec.c/h               # CUPD program loader
│   ├── cupidscript*.c/h       # CupidScript scripting language
│   ├── cupidc.h/c             # CupidC compiler (JIT/AOT driver)
│   ├── cupidc_lex.c           # CupidC lexer (tokenizer)
│   ├── cupidc_parse.c         # CupidC parser + x86 code gen
│   ├── cupidc_elf.c           # CupidC ELF32 binary writer
│   ├── cupidscript_streams.c/h # Stream system (pipes, fd table)
│   ├── cupidscript_strings.c  # Advanced string operations
│   ├── cupidscript_arrays.c/h # Arrays & associative arrays
│   ├── cupidscript_jobs.c/h   # Background job management
│   ├── terminal_ansi.c/h      # ANSI escape sequence parser
│   ├── ed.c/h                 # Ed line editor
│   ├── process.c/h            # Process scheduler
│   ├── context_switch.asm     # Assembly context switch
│   ├── memory.c/h             # Heap, PMM, canaries
│   ├── fat16.c/h              # FAT16 filesystem driver
│   ├── gui.c/h                # Window manager
│   ├── desktop.c/h            # Desktop environment
│   ├── graphics.c/h           # Drawing primitives
│   ├── terminal_app.c/h       # GUI terminal
│   ├── notepad.c/h            # Notepad application (VFS file dialog)
│   └── ...                    # IDT, IRQ, PIC, panic, etc.
├── drivers/
│   ├── keyboard.c/h           # PS/2 keyboard (IRQ1)
│   ├── mouse.c/h              # PS/2 mouse (IRQ12)
│   ├── vga.c/h                # VBE 640×480 32bpp
│   ├── ata.c/h                # ATA/IDE disk
│   ├── serial.c/h             # COM1 serial port
│   ├── timer.c/h + pit.c/h    # PIT timer
│   └── speaker.c/h            # PC speaker
├── docs/plans/                # Design documents
├── link.ld                    # Linker script
├── Makefile                   # Build system
└── LICENSE                    # GPLv3
```

---

## License

cupid-os is released under the **GNU General Public License v3**.
