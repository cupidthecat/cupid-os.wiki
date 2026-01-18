# Shell Guide

The cupid-os shell is a basic interactive command-line interface that provides access to system functions and utilities. This guide covers all shell features, commands, and usage patterns.

## Getting Started

When cupid-os boots successfully, you'll see:

```
cupid-os shell
>
```

The shell prompt (`>`) indicates it's ready to accept commands. Type a command and press Enter to execute it.

## Basic Usage

### Command Syntax

Commands follow a simple format:
```
command [arguments...]
```

- Commands are case-sensitive
- Arguments are separated by spaces
- Use quotes if arguments contain spaces (not currently supported - arguments are treated as single strings)

### Special Keys

| Key | Function |
|-----|----------|
| `Enter` | Execute the current command |
| `Backspace` | Delete the character before the cursor |
| `Tab` | Auto-complete commands or filenames |
| `↑` | Browse command history (previous command) |
| `↓` | Browse command history (next command) |

## Built-in Commands

### help
Displays a list of all available commands.

```bash
help
```

**Output:**
```
Available commands:
  help - Show available commands
  clear - Clear the screen
  echo - Echo text back
  time - Show system uptime
  reboot - Reboot the machine
  history - Show recent commands
  ls - List files in the in-memory filesystem
  cat - Show a file from the in-memory filesystem
  testpf - Test page fault handler (access invalid memory)
```

### clear
Clears the screen and moves the cursor to the top-left.

```bash
clear
```

### echo
Prints the provided text back to the screen, followed by a newline.

```bash
echo Hello, World!
echo This is a test message
```

**Arguments:**
- `text`: The text to display (can contain spaces)

### time
Displays the system uptime since boot.

```bash
time
```

**Output:**
```
Uptime: 45.123s (45123 ms)
```

Shows uptime in both seconds (with millisecond precision) and total milliseconds.

### reboot
Performs a hard reboot of the system via the keyboard controller.

```bash
reboot
```

**Warning:** This will immediately restart the system without saving any state.

### history
Displays the command history, showing recently executed commands with line numbers.

```bash
history
```

**Output:**
```
1: help
2: time
3: ls
4: cat LICENSE.txt
```

- Shows the most recent commands first
- Maximum of 16 commands are stored
- Commands are numbered starting from 1

### ls
Lists all files in the in-memory filesystem with their sizes.

```bash
ls
```

**Output:**
```
LICENSE.txt  35123 bytes
MOTD.txt  234 bytes
```

### cat
Displays the contents of a file from the in-memory filesystem.

```bash
cat LICENSE.txt
cat MOTD.txt
```

**Arguments:**
- `filename`: Name of the file to display

**Error handling:**
- If the file doesn't exist: `File not found: filename`
- If no filename provided: `Usage: cat <filename>`

### testpf
Intentionally triggers a page fault by attempting to access invalid memory. This demonstrates the interactive page fault handler.

```bash
testpf
```

**Output:**
```
Testing page fault handler...
Attempting to access invalid memory address 0xDEADBEEF
```

This will trigger a page fault and drop you into the page fault shell (see below).

## Advanced Features

### Command History

The shell maintains a history of executed commands that can be browsed using arrow keys:

- **↑ (Up Arrow)**: Navigate to previous command in history
- **↓ (Down Arrow)**: Navigate to next command in history

**Usage:**
1. Type a few commands
2. Press ↑ to see previous commands
3. Press ↓ to return to newer commands or empty line
4. Press Enter to execute the recalled command

**Notes:**
- History is preserved across commands
- Maximum 16 commands stored (oldest are discarded)
- Editing recalled commands resets history browsing

### Tab Completion

The shell supports intelligent tab completion for commands and filenames.

#### Command Completion

When typing a command, press Tab to auto-complete:

```bash
hel<Tab>  # Completes to "help"
t<Tab>    # Shows "time testpf" options
```

If multiple matches exist, it displays all options.

#### Filename Completion

Special completion for the `cat` command:

```bash
cat LIC<Tab>  # Completes to "cat LICENSE.txt"
```

If multiple files match the prefix, it displays all matching filenames.

### Page Fault Handler

When a page fault occurs (either naturally or via `testpf`), the system drops into an interactive page fault shell:

```
PAGE FAULT
CR2: 0xDEADBEEF
ERR: 0x00000000  (not-present read kernel )
EIP: 0x0010ABCD  CS: 0x0008  EFLAGS: 0x00000202

Type: continue | reboot | info | help
pf>
```

#### Page Fault Information

- **CR2**: The memory address that caused the fault
- **ERR**: Error code with decoded flags:
  - `not-present/present`: Whether the page table entry exists
  - `read/write`: Whether it was a read or write operation
  - `kernel/user`: Privilege level of the operation
  - `reserved`: Reserved bit was set
  - `instruction-fetch`: Fault occurred during instruction fetch

#### Page Fault Commands

| Command | Alias | Description |
|---------|-------|-------------|
| `continue` | `c` | Return from fault handler and retry the instruction |
| `reboot` | `r` | Perform a hard reboot |
| `info` | | Redisplay fault information |
| `help` | | Show available commands |

**Usage:**
```bash
pf> continue    # Try to continue execution
pf> info        # Show fault details again
pf> reboot      # Restart the system
```

## Shell Internals

### Input Processing

- **Maximum input length**: 80 characters
- **Character encoding**: ASCII
- **Special character handling**: Backspace, tab, enter, arrows

### History Implementation

- **Storage**: Circular buffer of 16 commands
- **Maximum command length**: 80 characters
- **Navigation**: Stack-based browsing (most recent first)

### Completion Logic

- **Commands**: Exact prefix matching against command table
- **Files**: Only works for `cat` command, matches against filesystem entries
- **Multiple matches**: Displays all options, requires manual completion

## Troubleshooting

### Common Issues

#### Command not found
- Check spelling and case sensitivity
- Use `help` to see available commands
- Try tab completion

#### Tab completion not working
- Ensure you're typing at the beginning of a command
- For file completion, only `cat` supports it currently

#### History navigation not working
- Make sure you have executed some commands first
- History is cleared on reboot

#### Page fault shell not responding
- The page fault shell only accepts basic input
- No history or tab completion in fault shell

### Error Messages

| Message | Cause | Solution |
|---------|-------|----------|
| `Unknown command: xyz` | Command doesn't exist | Check spelling or use `help` |
| `File not found: xyz` | File doesn't exist in filesystem | Use `ls` to see available files |
| `Usage: cat <filename>` | Missing filename argument | Provide a filename |

## Extending the Shell

### Adding New Commands

To add a new command (for developers):

1. Add a function: `static void shell_newcmd(const char* args)`
2. Add to command table: `{"newcmd", "Description", shell_newcmd}`
3. Implement the command logic

### Command Categories

Current commands fall into these categories:

- **Information**: `help`, `time`, `history`
- **System control**: `clear`, `reboot`
- **Filesystem**: `ls`, `cat`
- **Testing**: `testpf`
- **Utility**: `echo`

## Examples

### Basic Session
```
cupid-os shell
> help
Available commands:
  help - Show available commands
  clear - Clear the screen
  echo - Echo text back
  time - Show system uptime
  reboot - Reboot the machine
  history - Show recent commands
  ls - List files in the in-memory filesystem
  cat - Show a file from the in-memory filesystem
  testpf - Test page fault handler (access invalid memory)
> time
Uptime: 12.345s (12345 ms)
> ls
LICENSE.txt  35123 bytes
MOTD.txt  234 bytes
> cat MOTD.txt
Welcome to cupid-os!
>
```

### Using History and Completion
```
> echo hello<Tab>  # No completion (echo takes any text)
> hist<Tab>        # Completes to "history"
> history
1: help
2: time
3: ls
4: cat MOTD.txt
5: history
> <↑><↑><↑><Enter>  # Execute "ls" again
LICENSE.txt  35123 bytes
MOTD.txt  234 bytes
>
```

---

For more information about cupid-os internals, see:
- [Home](Home.md) - Overview and quick start
- [Development Guide](Development-Guide.md) - Contributing and extending the system
