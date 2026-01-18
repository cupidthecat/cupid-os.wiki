# cupid-os Wiki

Welcome to **cupid-os** - a modern, 32-bit x86 operating system written in **C** and **x86 assembly**, built as a transparent playground for learning low-level systems and experimenting with OS ideas.

It boots on bare metal style rules (no "userland" separation right now): the system is intentionally simple, readable, and hackable.

---

## What is cupid-os?

**cupid-os** is currently a **VGA text-mode**, **interrupt-driven** kernel with a small interactive shell, basic timing, keyboard input, early memory management, and a tiny in-memory filesystem.

If you like the "open the hood and touch everything" vibe (TempleOS-style transparency mixed with classic UNIX/Linux sensibilities), you'll feel at home.

---

## Quick Start

### Requirements
- **NASM**
- **GCC** (with 32-bit support)
- **GNU Make**
- **QEMU** (`qemu-system-i386`)

### Build
From the repo root:
```bash
make
```

### Run (QEMU)

```bash
make run
# or:
make run-noaudio
```

> Tip: If you're adding features and want tight feedback loops, keep QEMU + a terminal open side-by-side and iterate fast.

---

## Using cupid-os

### The Shell

When the kernel finishes init, it drops into an interactive shell.

**Built-in commands (current):**

* `help` - list commands
* `clear` - clear the screen
* `echo <text>` - print text
* `time` - show uptime
* `reboot` - hard reboot via keyboard controller
* `history` - show recent commands
* `ls` - list files in the in-memory filesystem
* `cat <file>` - print a file
* `testpf` - intentionally trigger a page fault (for testing)

### Keyboard features

* Basic typing (US layout)
* Backspace handling
* Command history navigation (uses arrow keys)
* Tab completion for command names

  * Special-case completion for `cat ` to complete filenames from the in-memory FS

---

## Current Features

### Boot & CPU mode

* Custom bootloader (BIOS load @ `0x7C00`)
* Loads kernel to `0x1000`
* Switches from **16-bit real mode** to **32-bit protected mode**
* Minimal GDT setup

### VGA text console

* 80x25 VGA text mode output
* Scrolling
* Hardware cursor updates
* `print()`, `putchar()`, integer printing, hex printing

### Interrupts & exceptions

* IDT installed with exception + IRQ handlers
* PIC remapped (IRQs 0-15 mapped to interrupts 32-47)
* Basic exception reporting (EIP/CS/EFLAGS + error code)
* **Interactive page-fault handling** (see below)

### Interactive Page-Fault Handler (fault shell)

Instead of halting forever on a page fault, cupid-os can drop into a page-fault prompt that:

* shows **CR2** (faulting address)
* shows decoded fault flags (present/not-present, read/write, user/kernel)
* lets you choose actions like:

  * **continue** (retry the faulting instruction)
  * **reboot** (hard reset)
  * **info/help** (re-display details / list options)

To test it:

```text
> testpf
```

### Keyboard driver (PS/2)

* IRQ-driven keyboard input
* Scancode - ASCII mapping (US layout)
* Shift + Caps Lock tracking
* Extended scancodes supported (arrows, delete)

### Timers

* PIT configuration and tick-based timing
* CPU frequency calibration using `RDTSC` (TSC-based measurement)
* Uptime reporting (shell `time`)

### Memory foundations

* Bitmap-backed **physical page allocator** (targets the first **32MB**)
* **Identity-mapped paging** (4KB pages, stable addresses in ring 0)
* Simple kernel heap: `kmalloc()` / `kfree()` with splitting and merge

### Minimal filesystem (in-memory, read-only)

Exposed via `ls` / `cat`:

* `LICENSE.txt`
* `MOTD.txt`

---

## Architecture at a Glance

**Boot flow**

1. BIOS loads boot sector to `0x7C00`
2. Bootloader prints status, reads kernel sectors into memory @ `0x1000`
3. Bootloader enables protected mode, sets segments, jumps to kernel
4. Kernel initializes VGA, paging/memory, IDT/PIC, keyboard, timer, FS
5. Shell runs and handles user input

---

## Contributing / Hacking Guide (high level)

The codebase is intentionally approachable:

* Bootloader: loads kernel + enters protected mode
* Kernel: init + drivers + shell loop
* Drivers: keyboard, timer/PIT, speaker, etc.
* Memory: PMM + paging + heap

If you're making changes:

* Keep changes small and test in QEMU often
* Prefer clarity over cleverness
* When adding a subsystem, add a minimal "visible proof" command in the shell (ex: `meminfo`, `ticks`, `beep`, etc.)

---

## Roadmap (living)

Some natural next steps:

* Better memory stats + diagnostics commands (`meminfo`, heap dump)
* Safer/cleaner paging tools (map/unmap helpers, guard pages, etc.)
* More shell commands and scripting-like ergonomics
* File loading beyond in-memory static tables
* Basic process/scheduling experiments

---

## Wiki Navigation

Suggested pages (to be written next):

* [[Getting Started]] (toolchain, build, run, debug, common issues)
* [[Shell Guide]] (commands, key bindings, completion, adding commands)
* [[Development Guide]] (coding conventions, layout, adding a driver)
* [[Bootloader]] (real mode - protected mode, GDT, kernel load)
* [[Interrupts and Exceptions]] (IDT, PIC, IRQ routing)
* [[Page Fault Handler]] (fault shell, CR2, error decoding, testing)
* [[Memory Management]] (PMM bitmap, paging, heap allocator)
* [[Drivers]] (keyboard, PIT/timer, speaker)

---

## License

cupid-os is licensed under **GPLv3**.
