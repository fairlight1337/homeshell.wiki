# Homeshell Wiki

Welcome to the Homeshell wiki! This documentation provides comprehensive guides, tutorials, and reference materials for using and extending Homeshell.

## What is Homeshell?

Homeshell is a portable, self-contained command-line toolkit designed to be carried with you on USB drives or portable media. It's a modern C++20 shell with built-in Python interpreter, encrypted storage, and a rich set of system utilities—all in a single statically-linked binary ([size stats](https://fairlight1337.github.io/homeshell/stats/)).

## Getting Started

- 🚀 **[Installation Guide](Installation-Guide)** - Build from source with detailed instructions
- 📖 **[Usage Examples](Usage-Examples)** - Common workflows and practical examples
- ⚡ **[Quick Start Tutorial](Usage-Examples#quick-start)** - Get up and running in minutes
- 💾 **[Portable Usage](Portable-Usage)** - Set up Homeshell on a USB drive

## Core Features

### ⌨️ Interactive Shell
- **Tab Completion** - Smart command completion with prefix matching
- **Command History** - Persistent history with ↑/↓ navigation (1000 commands)
- **Syntax Highlighting** - Real-time command highlighting
- **Emacs Keybindings** - Ctrl+A, Ctrl+E, Ctrl+W, and more
- **Color Support** - Auto-detects terminal capabilities (8/16/256/TrueColor)
- **UTF-8 & Emoji** - Full Unicode support with automatic detection

### 🔐 Encrypted Storage
- **SQLCipher Integration** - AES-256 block-level encryption
- **Virtual Filesystem** - Mount encrypted storage as virtual paths
- **Password Protection** - Secure key derivation from passwords
- **Dynamic Growth** - Storage grows automatically up to quota
- **Auto-mounting** - Configure mounts to load on startup
- **Transparent Operations** - All commands work with encrypted files

[**Learn more →**](Encrypted-Storage)

### 🐍 Embedded Python
- **MicroPython Integration** - Full Python interpreter embedded
- **No Dependencies** - Python runtime statically linked
- **Interactive REPL** - Full-featured REPL with history and multiline editing
- **Script Execution** - Run `.py` files directly
- **Core Modules** - math, collections, json, re, hashlib, time, and more
- **Secure by Default** - File I/O disabled for safety

### 📝 Text Editor
- **Built-in Editor** - nano-style text editor using ncurses
- **Full-screen Editing** - Comfortable editing experience
- **Keyboard Shortcuts** - Ctrl+O (save), Ctrl+X (exit), Ctrl+K (cut), Ctrl+U (paste)
- **Line Navigation** - Ctrl+A (line start), Ctrl+E (line end)
- **Works Everywhere** - Edits both regular and encrypted virtual filesystem files

### 🖥️ System Tools
- **Hardware Detection** - `lsusb`, `lspci`, `lsblk` for device enumeration
- **System Information** - `sysinfo` for comprehensive system reports
- **Process Monitoring** - `top` with CPU and memory usage
- **Network Utilities** - `ping` with ICMP support
- **File Information** - `file` command for file type detection

### 📦 Archive Support
- **ZIP Operations** - Create, extract, and inspect ZIP archives
- **Directory Preservation** - Full directory structure support
- **Compression** - Efficient deflate compression
- **Multiple Modes** - Recursive archiving, flat extraction, and more

### 🔍 Fast File Search
- **SQLite-backed Database** - `updatedb` for indexing files
- **Instant Search** - `locate` for lightning-fast file searches
- **Pattern Matching** - Wildcard and regex pattern support
- **Case-Sensitive Options** - Flexible search modes
- **Custom Paths** - Index specific directories

### 🔗 Pipes and Pagers
- **Pipe Operator (`|`)** - Connect commands with Unix-style pipes
- **Built-in Pager** - `less` for comfortable file viewing
- **Log Monitoring** - `tail -f` for following log files in real-time
- **Command Chaining** - Build powerful pipelines like `cat file | grep pattern | less`
- **Stdin Support** - All commands work seamlessly in pipelines
- **Process Management** - Proper subprocess handling and cleanup

## Documentation Sections

### User Guides
- **[Command Reference](Command-Reference)** - Complete reference for all built-in commands
- **[Usage Examples](Usage-Examples)** - Practical examples and workflows
- **[Configuration](Configuration)** - Customize Homeshell with JSON config files
- **[Encrypted Storage](Encrypted-Storage)** - Set up and use encrypted virtual filesystems
- **[Portable Usage](Portable-Usage)** - Run Homeshell from USB drives

### Developer Guides
- **[Installation Guide](Installation-Guide)** - Build from source with all dependencies
- **[Extending Homeshell](Extending-Homeshell)** - Create custom commands
- **[Architecture](Architecture)** - Technical architecture and design patterns
- **[Development Guide](Development-Guide)** - Build targets, testing, and CI/CD

## Key Concepts

### Portability
Homeshell is designed to run anywhere without installation:
- **Statically Linked** - Single binary includes all dependencies
- **Minimal Requirements** - Only needs glibc 2.17+ and libm (standard on Linux since ~2013)
- **USB Drive Ready** - Copy and run immediately on any compatible system
- **Cross-Distribution** - Works on Ubuntu, Debian, RHEL, Arch, Alpine, etc.

### Self-Contained Environment
Everything you need in one place:
- **Encrypted Storage** - Keep your files secure and portable
- **Python Interpreter** - Run scripts without system Python
- **Text Editor** - Edit files without external tools
- **System Utilities** - Hardware info, process monitoring, networking
- **Archive Tools** - Create and extract archives

### Command Architecture
- **Registry Pattern** - Commands registered at startup
- **Sync/Async Support** - Commands can run synchronously or asynchronously
- **Cancellation Support** - CTRL-C gracefully cancels commands
- **Type-safe Context** - Structured command arguments and options

## Quick Reference

### Common Commands
```bash
# Navigation
cd /path/to/directory
pwd
ls -lh

# File Operations
mkdir newdir
touch newfile.txt
cat file.txt
edit file.txt

# Search
updatedb --path /home/user
locate config.json
find /path -name "*.txt"

# Archives
zip backup.zip files/
unzip backup.zip -o extracted/
zipinfo archive.zip

# Encrypted Storage
mount /secure mypassword
cd /secure
edit secrets.txt
unmount /secure

# Python
python script.py
python  # Interactive REPL

# System Info
sysinfo
top
lsusb
ping google.com
```

### Configuration File
Default location: `~/.homeshell/config.json`

```json
{
  "shell": {
    "prompt": "[{cyan}{user}{reset}@{yellow}{host}{reset} {blue}{cwd}{reset}]$ ",
    "history_file": "~/.homeshell_history"
  },
  "terminal": {
    "color_mode": "auto"
  }
}
```

## Getting Help

- 💬 [**GitHub Discussions**](https://github.com/fairlight1337/homeshell/discussions) - Ask questions and share ideas
- 🐛 [**Issue Tracker**](https://github.com/fairlight1337/homeshell/issues) - Report bugs or request features
- 📧 **In-shell help** - Type `help` or `<command> --help`
- 🔧 [**API Documentation**](https://fairlight1337.github.io/homeshell/docs/) - Doxygen-generated API reference

## Contributing

Interested in contributing? See our [Contributing Guidelines](https://github.com/fairlight1337/homeshell#contributing) and [Development Guide](Development-Guide).

---

**Quick Links:** [Installation](Installation-Guide) | [Examples](Usage-Examples) | [Commands](Command-Reference) | [Config](Configuration) | [Development](Development-Guide)

