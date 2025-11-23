# Usage Examples

This guide provides practical examples for common Homeshell workflows. Perfect for getting started!

## Quick Start

### Your First Session

```bash
# Run Homeshell
./homeshell-linux

# You'll see a welcome message
Welcome to Homeshell!
Type 'help' for available commands.

✨ Emoji support detected!

# Get help
homeshell> help
Available commands:
  cd, pwd, ls, cat, mkdir, touch, rm, ...
  
# Check version
homeshell> version
Homeshell v1.0.0

# List files
homeshell> ls
build/  config/  src/  README.md

# Change directory
homeshell> cd src
homeshell> pwd
/home/user/projects/homeshell/src
```

## File Operations

### Basic File Management

```bash
# Create directories
homeshell> mkdir projects
homeshell> mkdir -p nested/deep/directory

# Create files
homeshell> touch newfile.txt
homeshell> touch file1.txt file2.txt file3.txt

# List with details
homeshell> ls -l
drwxrwxr-x     0 B  projects/
-rw-rw-r--     0 B  newfile.txt

# Human-readable sizes
homeshell> ls -lh
drwxrwxr-x     4.0 KB  projects/
-rw-rw-r--     1.5 MB  largefile.dat
```

### Viewing Files

```bash
# Display file contents
homeshell> cat myfile.txt
Hello, World!
This is a test file.

# Edit files with built-in editor
homeshell> edit myfile.txt
# Opens nano-style editor
# Ctrl+O to save, Ctrl+X to exit

# Check file type
homeshell> file document.pdf
document.pdf: PDF document, version 1.4
```

### Searching Files

```bash
# Find files by name
homeshell> find /home/user -name "*.txt"
/home/user/documents/notes.txt
/home/user/projects/readme.txt

# Find directories
homeshell> find . -type d -name "config"
./projects/myapp/config
./backup/old_config

# Update file database (runs in background on large directories)
homeshell> updatedb --path /home/user
Scanning /home/user...
Database update complete!
Files indexed:       12,345
Directories indexed:  1,234
Total size:          45.67 MB
Time taken:           2.34 seconds
Database:            ~/.homeshell/locate.db

# Quick file search
homeshell> locate README
/home/user/projects/app1/README.md
/home/user/projects/app2/README.md
/home/user/documents/README.txt

# Case-sensitive search
homeshell> locate -c readme
/home/user/lowercase/readme.md

# Limit results
homeshell> locate -l 10 config
# Shows only first 10 matches
```

### Directory Trees

```bash
# Display directory tree
homeshell> tree
.
├── build/
│   ├── homeshell-linux
│   └── tests/
├── config/
│   └── homeshell.json
└── src/
    ├── commands/
    └── main.cpp

# Limit depth
homeshell> tree -d 2
# Only shows 2 levels deep

# Show hidden files
homeshell> tree -a
```

## Archive Operations

### Creating Archives

```bash
# Archive single file
homeshell> zip backup.zip important.txt
Created archive: backup.zip
  important.txt (compressed)

# Archive multiple files
homeshell> zip documents.zip *.txt *.pdf
Created archive: documents.zip
  file1.txt (compressed)
  file2.txt (compressed)
  document.pdf (compressed)

# Archive directory (recursive)
homeshell> zip -r project-backup.zip myproject/
Created archive: project-backup.zip
  myproject/ (stored)
  myproject/src/ (stored)
  myproject/src/main.cpp (compressed)
  myproject/README.md (compressed)
```

### Extracting Archives

```bash
# Extract to current directory
homeshell> unzip backup.zip
Extracting: important.txt
Extraction complete: 1 file(s)

# Extract to specific directory
homeshell> unzip backup.zip -o extracted/
Extracting to: extracted/
  important.txt
Done!

# Extract without directory structure (flatten)
homeshell> unzip backup.zip -j -o flat/
Extracting to: flat/ (junk paths)
  file1.txt
  file2.txt
```

### Inspecting Archives

```bash
# List archive contents
homeshell> zipinfo backup.zip
Archive: backup.zip
  Name                    Size    Compressed
  ─────────────────────────────────────────
  important.txt          1.5 KB    856 B
  document.pdf         124.3 KB   98.1 KB
  ─────────────────────────────────────────
  Total: 2 files      125.8 KB   98.9 KB
  Compression ratio: 21.4%
```

## Encrypted Storage

### Setting Up Encrypted Storage

```bash
# Mount encrypted storage
homeshell> mount /secure mypassword
Mounted encrypted storage at: /secure
Quota: 100 MB
Password stored in session (unmount to clear)

# The mount point now works like a regular directory!
homeshell> cd /secure
homeshell> pwd
/secure

# Create encrypted files
homeshell> edit passwords.txt
# Save your sensitive data
# Ctrl+O, Ctrl+X

homeshell> ls -lh
-rw-rw-r--   512 B  passwords.txt
```

### Working with Encrypted Files

```bash
# All normal commands work
homeshell> cat passwords.txt
My secret passwords

homeshell> mkdir documents
homeshell> cd documents
homeshell> touch secret-notes.txt
homeshell> edit secret-notes.txt

# Copy files into encrypted storage
homeshell> cd /secure
homeshell> cat /home/user/sensitive.txt > encrypted-copy.txt

# Create archives of encrypted files
homeshell> zip backup.zip /secure/*
# Archive is also encrypted!
```

### Managing Encrypted Storage

```bash
# View storage status
homeshell> vfs
Virtual Filesystem Mounts:
  /secure
    Database: ~/.homeshell/secure.db
    Size: 2.5 MB / 100 MB (2.5% used)
    Files: 15
    Quota: 100 MB

# Unmount (clears password from memory)
homeshell> unmount /secure
Unmounted: /secure

# Remount when needed
homeshell> mount /secure mypassword
```

### Auto-mounting on Startup

Configure in `~/.homeshell/config.json`:

```json
{
  "encrypted_mounts": [
    {
      "path": "/secure",
      "database": "~/.homeshell/secure.db",
      "quota_mb": 100,
      "auto_mount": false
    }
  ]
}
```

**Note:** `auto_mount: false` means you enter the password manually. This is more secure than storing passwords in the config file.

## Python Scripts

### Interactive Python (REPL)

```bash
# Start Python REPL
homeshell> python
MicroPython v1.20.0
>>> print("Hello from Python!")
Hello from Python!

>>> import math
>>> math.sqrt(16)
4.0

>>> [x**2 for x in range(10)]
[0, 1, 4, 9, 16, 25, 36, 49, 64, 81]

# Multi-line editing works
>>> def factorial(n):
...     if n <= 1:
...         return 1
...     return n * factorial(n-1)
... 
>>> factorial(5)
120

>>> exit()
homeshell>
```

### Running Python Scripts

Create `calculate.py`:
```python
#!/usr/bin/env python3
import math

def circle_area(radius):
    return math.pi * radius ** 2

print(f"Area of circle (r=5): {circle_area(5):.2f}")
```

Run it:
```bash
# Method 1: Using python command
homeshell> python calculate.py
Area of circle (r=5): 78.54

# Method 2: Make it executable
homeshell> chmod +x calculate.py
homeshell> ./calculate.py
Area of circle (r=5): 78.54
```

### Python Modules Available

```python
>>> import sys
>>> sys.version
'3.4.0'

# Available modules:
>>> import math       # Mathematical functions
>>> import json       # JSON encoding/decoding
>>> import re         # Regular expressions
>>> import hashlib    # Cryptographic hashes
>>> import time       # Time functions
>>> import collections  # Container datatypes
>>> import binascii   # Binary/ASCII conversions
>>> import struct     # Binary data packing
```

## System Information

### Hardware Detection

```bash
# List USB devices
homeshell> lsusb
Bus 001 Device 002: Kingston DataTraveler 3.0
Bus 001 Device 001: Linux Foundation USB 3.0 Root Hub
Bus 002 Device 003: Logitech USB Mouse
...

# List PCI devices
homeshell> lspci
00:00.0 Host bridge: Intel Corporation
00:02.0 VGA compatible controller: Intel Corporation HD Graphics
00:14.0 USB controller: Intel Corporation Sunrise Point-LP USB 3.0
00:1f.2 SATA controller: Intel Corporation Sunrise Point-LP SATA Controller
...

# List block devices
homeshell> lsblk
sda           8:0    0 238.5G  0 disk
├─sda1        8:1    0   512M  0 part /boot/efi
├─sda2        8:2    0   234G  0 part /
└─sda3        8:3    0     4G  0 part [SWAP]
sdb           8:16   1  14.9G  0 disk
└─sdb1        8:17   1  14.9G  0 part /media/usb
```

### System Status

```bash
# Comprehensive system information
homeshell> sysinfo
┌─────────────────────────────────────┐
│         System Information          │
└─────────────────────────────────────┘

🖥️  Hostname:    my-laptop
👤  User:        john
🏠  Home:        /home/john

💻  CPU:
   Model:       Intel Core i7-8550U @ 1.80GHz
   Cores:       4 (8 threads)
   ...

# Process monitoring
homeshell> top
PID    USER     CPU%   MEM%   COMMAND
1234   john      45.2   2.3   firefox
5678   john      12.1   1.8   code
...

# Kill a process
homeshell> kill 1234
Process 1234 terminated

# Kill with specific signal
homeshell> kill -s TERM 5678
homeshell> kill -9 5678  # Force kill
```

### Network Utilities

```bash
# Ping (requires CAP_NET_RAW capability)
homeshell> ping google.com 5
PING google.com (172.217.16.174):
Reply from 172.217.16.174: seq=1 time=15.3ms
Reply from 172.217.16.174: seq=2 time=14.8ms
Reply from 172.217.16.174: seq=3 time=16.1ms
Reply from 172.217.16.174: seq=4 time=15.0ms
Reply from 172.217.16.174: seq=5 time=14.9ms

--- google.com ping statistics ---
5 packets transmitted, 5 received, 0% packet loss
rtt min/avg/max = 14.8/15.2/16.1 ms

# Continuous ping (Ctrl+C to stop)
homeshell> ping 192.168.1.1
```

## Output Redirection

### Redirecting to Files

```bash
# Redirect stdout
homeshell> ls -l > filelist.txt

# Append stdout
homeshell> pwd >> filelist.txt

# Redirect stderr
homeshell> command-that-errors 2> errors.log

# Append stderr
homeshell> another-error 2>> errors.log

# Redirect both stdout and stderr
homeshell> risky-command &> output.log

# Append both
homeshell> another-command &>> output.log
```

### Redirecting to Encrypted Storage

```bash
# Works seamlessly with encrypted mounts!
homeshell> mount /secure mypassword
homeshell> ls -l > /secure/directory-listing.txt
homeshell> cat /secure/directory-listing.txt
# Shows the directory listing
```

### Color Stripping

```bash
# Colors are automatically stripped when redirecting to files
homeshell> ls --color=always
# Shows colorful output

homeshell> ls --color=always > output.txt
homeshell> cat output.txt
# No color codes in the file!
```

## File Permissions

### Using chmod

```bash
# Octal mode
homeshell> chmod 755 script.sh
homeshell> chmod 644 document.txt

# Symbolic mode
homeshell> chmod +x script.sh          # Add execute permission
homeshell> chmod u+w file.txt          # Add write for user
homeshell> chmod go-r private.txt      # Remove read for group/others
homeshell> chmod a+r public.txt        # Add read for all

# Complex permissions
homeshell> chmod u=rwx,go=rx script.sh
homeshell> chmod u+x,g+x,o-rwx private-script.sh
```

## Command History

### Using History

```bash
# Show recent commands
homeshell> history
  1  ls -l
  2  cd /home/user
  3  cat myfile.txt
  ...
  998  python calculate.py
  999  updatedb
 1000  history

# Navigate with arrow keys
# Press ↑ to go back in history
# Press ↓ to go forward
```

### History Features

- Persistent across sessions (saved to `~/.homeshell_history`)
- Last 1000 commands stored
- ↑/↓ arrow keys for navigation
- Automatically saves on exit

## Using Pipes and Pagers

### Viewing Large Files

```bash
# Page through a large file
homeshell> less README.md

# View last 50 lines
homeshell> tail -n 50 largefile.txt

# Last 20 lines with pager
homeshell> tail -n 20 file.txt | less
```

### Log File Monitoring

```bash
# Follow a log file in real-time
homeshell> tail -f /var/log/syslog

# Filter and follow
homeshell> tail -f app.log | grep ERROR

# Last 100 lines, then follow
homeshell> tail -n 100 -f application.log
```

### Combining Commands with Pipes

```bash
# List files and page the output
homeshell> ls -l | less

# Find files and view results
homeshell> find . -name "*.cpp" | less

# Search and display last 10 matches
homeshell> cat file.txt | grep pattern | tail -n 10

# Directory tree with pager
homeshell> tree | less

# Count lines in C++ files
homeshell> find . -name "*.cpp" | wc -l

# Sort files by name and view
homeshell> ls -1 | sort | less
```

### Working with Encrypted Storage

```bash
# Page encrypted document
homeshell> less /secure/document.txt

# View last entries in encrypted log
homeshell> tail -n 50 /secure/application.log

# Search encrypted files
homeshell> cat /secure/data.txt | grep "keyword" | less

# Monitor encrypted log
homeshell> tail -f /secure/app.log
```

### Text Processing Pipelines

```bash
# Filter, sort, and display unique entries
homeshell> cat data.txt | grep ERROR | sort | uniq | less

# Search for errors in log files
homeshell> grep -i "error" application.log

# Recursive search in source code
homeshell> grep -rn "TODO" src/

# Case-insensitive recursive search
homeshell> grep -ri "bug" .

# Search with line numbers
homeshell> grep -n "function" script.py

# Filter command output
homeshell> ls -l | grep "\.cpp"

# Complex pipeline with grep
homeshell> cat log.txt | grep WARNING | tail -n 50 | less

# Find and grep combination
homeshell> find . -name "*.log" | grep "error"

# Multiple file search
homeshell> grep "import" *.py

# Search in encrypted storage
homeshell> grep -r "password" /secure/
```

### System Administration

```bash
# View system info with pager
homeshell> sysinfo | less

# Monitor processes and page
homeshell> top | less

# USB devices with pager
homeshell> lsusb | less

# Find large files
homeshell> find . -type f -size +1M | less

# Log analysis
homeshell> tail -n 1000 /var/log/syslog | grep error | less
```

## Advanced Workflows

### Portable Development Environment

```bash
# On USB drive: /media/usb/dev/
homeshell> cd /media/usb/dev
homeshell> mount /secure mypassword

# Edit code
homeshell> edit /secure/project/main.cpp

# Run Python tools
homeshell> python build-script.py

# Create backups
homeshell> zip backup-$(datetime).zip /secure/project/

# Search codebase
homeshell> find /secure/project -name "*.cpp"
homeshell> updatedb --path /secure/project
homeshell> locate "Config.hpp"
```

### Secure Note-Taking

```bash
# Mount encrypted notes
homeshell> mount /notes password123

# Quick note
homeshell> edit /notes/meeting-$(datetime).txt

# Search notes
homeshell> updatedb --path /notes
homeshell> locate "budget"
homeshell> cat /notes/budget-2024.txt

# Backup all notes
homeshell> zip notes-backup.zip /notes/
```

### System Administration from USB

```bash
# Run Homeshell from USB on target system
/media/usb/homeshell-linux

# Gather system information
homeshell> sysinfo > system-report.txt
homeshell> lsusb >> system-report.txt
homeshell> lspci >> system-report.txt

# Monitor processes
homeshell> top

# Save to USB drive for later analysis
homeshell> cp system-report.txt /media/usb/reports/
```

## Tips and Tricks

### Tab Completion

- Press **TAB** to complete commands
- Press **TAB** after partial filenames to complete
- Works with encrypted virtual filesystem paths
- Directories show trailing `/`

### Keyboard Shortcuts

- **Ctrl+C** - Cancel current command
- **Ctrl+D** - Exit shell (same as `exit`)
- **Ctrl+A** - Go to beginning of line
- **Ctrl+E** - Go to end of line
- **Ctrl+W** - Delete previous word
- **Ctrl+U** - Clear line
- **↑/↓** - Navigate command history

### In the Built-in Editor

- **Ctrl+O** - Save file
- **Ctrl+X** - Exit editor
- **Ctrl+K** - Cut line
- **Ctrl+U** - Paste line
- **Ctrl+A** - Go to line start
- **Ctrl+E** - Go to line end

## Next Steps

- 📦 [Command Reference](Command-Reference) - Complete command documentation
- ⚙️ [Configuration](Configuration) - Customize your shell
- 🔐 [Encrypted Storage](Encrypted-Storage) - Advanced encryption features
- 💾 [Portable Usage](Portable-Usage) - USB drive setup

---

**Have a useful workflow?** [Share it in Discussions](https://github.com/fairlight1337/homeshell/discussions)!
