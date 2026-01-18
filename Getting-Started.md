# Getting Started with cupid-os

Welcome! This guide will help you get cupid-os running on your system in just a few minutes.

## Prerequisites

### System Requirements
- **Operating System**: Linux, macOS, or Windows (with WSL)
- **RAM**: At least 512MB (1GB recommended)
- **Storage**: 50MB free space
- **Tools**: Git, terminal access

### Required Software
- **NASM** (Netwide Assembler) - for assembling the bootloader
- **GCC** (32-bit support required) - for compiling the kernel
- **GNU Make** - for building the project
- **QEMU** - for testing the OS

## Installation

### Ubuntu/Debian
```bash
sudo apt-get update
sudo apt-get install nasm gcc make qemu-system-x86
```

### Fedora/RHEL/CentOS
```bash
sudo dnf install nasm gcc make qemu-system-x86
```

### macOS (with Homebrew)
```bash
brew install nasm gcc make qemu
```

### Windows (with WSL)
```bash
# Install WSL if not already installed
wsl --install

# In WSL terminal
sudo apt-get update
sudo apt-get install nasm gcc make qemu-system-x86
```

## Running cupid-os

### Step 1: Clone the Repository
```bash
git clone https://github.com/yourusername/cupid-os.git
cd cupid-os
```

### Step 2: Build the OS
```bash
make
```
This will:
- Assemble the bootloader (`boot.asm`)
- Compile all kernel and driver code
- Link everything into a bootable image (`cupidos.img`)

### Step 3: Run in QEMU
```bash
make run
```

You should see QEMU start and boot into cupid-os. The system will display:
- Boot messages
- Memory information
- A welcome message
- Shell prompt: `cupid-os shell`

## 🎮 Using the Shell

Once booted, you'll see the cupid-os shell prompt. Here are some commands to try:

### Basic Commands
```bash
help          # Show all available commands
clear         # Clear the screen
echo Hello!   # Echo text back
time          # Show system uptime
ls            # List files in the in-memory filesystem
cat filename  # Display file contents
```

### Command Features
- **History**: Use ↑/↓ arrow keys to browse command history
- **Tab Completion**: Press Tab to auto-complete commands
- **Backspace**: Works as expected for editing

## 🧪 Testing Features

### Test the Page Fault Handler
```bash
testpf
```

This intentionally triggers a page fault and drops you into the **fault shell**:

```
PAGE FAULT
CR2: 0xDEADBEEF
ERR: 0x00000000  (not-present read kernel )
EIP: 0x0010ABCD  CS: 0x0008  EFLAGS: 0x00000202

Type: continue | reboot | info | help
pf>
```

**Fault Shell Commands:**
- `continue` or `c` - Try to continue execution (may fault again)
- `reboot` or `r` - Reboot the system
- `info` - Redisplay fault information
- `help` - Show available commands

## 🔧 Troubleshooting

### Build Issues

**"nasm: command not found"**
```bash
# Ubuntu/Debian
sudo apt-get install nasm

# macOS
brew install nasm
```

**"gcc: command not found"**
```bash
# Ubuntu/Debian
sudo apt-get install gcc

# macOS
brew install gcc
```

**"make: command not found"**
```bash
# Ubuntu/Debian
sudo apt-get install make

# macOS
brew install make
```

### Runtime Issues

**QEMU window doesn't appear**
- Make sure you have a graphical environment
- Try running with different display options:
```bash
qemu-system-i386 -drive file=cupidos.img,format=raw,index=0,media=disk -display sdl
```

**System hangs during boot**
- Check the terminal output for error messages
- Try rebuilding: `make clean && make`

**Keyboard input not working**
- Make sure QEMU window has focus
- Try clicking in the QEMU window first

### Common Problems

**"Permission denied" on make**
- Make sure you have write permissions in the directory
- Check if files are read-only: `ls -la`

**QEMU complains about missing SDL**
```bash
# Ubuntu/Debian
sudo apt-get install libsdl2-dev

# macOS
brew install sdl2
```

## 🎯 What Next?

Now that you have cupid-os running, here are some suggested next steps:

### Explore Features
- Try all shell commands listed in `help`
- Experiment with the page fault handler using `testpf`
- Check system information and timing

### Learn More
- Check out [[Development Guide]] for detailed technical documentation
- Read [[Bootloader]] to understand how the system starts
- Look at [[Interrupts and Exceptions]] for system architecture details

### Experiment
- Try modifying simple things like shell messages
- Add your own basic commands
- Explore the codebase structure

## 📞 Getting Help

If you run into issues:

1. Check this guide again for common solutions
2. Check [[Page Fault Handler]] for debugging techniques
3. Check existing GitHub issues
4. Open a new issue with:
   - Your OS and versions
   - Exact error messages
   - Steps to reproduce

## Congratulations!

You've successfully booted your first operating system! 🎊

cupid-os is designed to be both educational and experimental. Feel free to explore, modify, and learn how operating systems work at the lowest level.

**Happy hacking!**
