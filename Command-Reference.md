# Command Reference

Complete reference for all Homeshell built-in commands.

## Command Categories

- [Filesystem](#filesystem-commands)
- [Archives](#archive-commands)
- [Text Editing](#text-editing)
- [Pipes and Pagers](#pipes-and-pagers)
- [Encrypted Storage](#encrypted-storage-commands)
- [System Information](#system-information-commands)
- [Process Management](#process-management)
- [Network](#network-commands)
- [Python](#python)
- [Shell](#shell-commands)

## Filesystem Commands

### `cd [directory]`
Change the current working directory.

**Examples:**
```bash
cd /home/user
cd ..
cd             # Go to home directory
cd /secure     # Works with encrypted mounts
```

### `pwd`
Print the current working directory.

**Examples:**
```bash
pwd
/home/user/projects
```

### `ls [options] [path]`
List directory contents with color-coded output.

**Options:**
- `-l, --long` - Detailed listing with permissions and sizes
- `-h` - Human-readable file sizes (use with `-l`)
- `--help` - Show help

**Examples:**
```bash
ls
ls -l
ls -lh /home/user
```

### `mkdir <directory>`
Create a new directory.

**Examples:**
```bash
mkdir newdir
mkdir /secure/projects
```

### `rm <path>`
Remove files or directories recursively.

**⚠️ Warning:** Permanent deletion!

**Examples:**
```bash
rm oldfile.txt
rm -r olddir/
```

### `touch <file>`
Create an empty file or update timestamp.

**Examples:**
```bash
touch newfile.txt
touch /secure/notes.txt
```

### `df [options] [path]`
Display disk filesystem usage information.

**Shows:**
- Filesystem device/source
- Total size
- Used space
- Available space
- Usage percentage
- Mount point

**Options:**
- `-h, --human-readable` - Display sizes in human-readable format (K, M, G)
- `-a, --all` - Include pseudo-filesystems (proc, sysfs, tmpfs, etc.)
- `--help` - Show help message

**Examples:**
```bash
df                # Show all filesystems
df -h             # Human-readable sizes (1.5G instead of 1572864)
df -a             # Show all including pseudo-filesystems
df -ha            # Combined options
df /              # Show filesystem for root
df /home /tmp     # Show specific mount points
```

**Sample Output:**
```
Filesystem               1K-blocks        Used      Available Use% Mounted on
/dev/sda1                 61203696    45678912      12345678  78%  /
/dev/sda2                102400000    56789012      40123456  58%  /home

Homeshell Virtual Filesystems:
Filesystem               Size    Used    Avail Use% Mounted on
secure                   100.0M  2.5M    97.5M   2% /secure
docs                     50.0M   1.2M    48.8M   2% /docs
```

**Notes:**
- Reads from `/proc/mounts` and uses `statvfs()` for statistics
- By default, excludes pseudo-filesystems (proc, sysfs, tmpfs, etc.)
- Use `-a` to show all filesystems including virtual ones
- Also displays homeshell encrypted virtual filesystems
- Sizes shown in 1K blocks by default, or human-readable with `-h`

### `du [options] [path]`
Display disk usage for files and directories.

**Shows:**
- Disk space used by files and directories
- Recursive size calculations
- Per-directory and per-file usage

**Options:**
- `-h, --human-readable` - Display sizes in human-readable format (K, M, G)
- `-s, --summarize` - Display only a total for each argument
- `-a, --all` - Show counts for all files, not just directories
- `-c, --total` - Produce a grand total
- `-d N` - Print total only if N or fewer levels deep
- `--max-depth=N` - Same as `-d N`
- `--help` - Show help message

**Examples:**
```bash
du                   # Show usage for current directory
du -h                # Human-readable sizes (1.5K, 234M, 2.1G)
du -s /home          # Summary only for /home
du --max-depth=2     # Limit recursion to 2 levels
du -d 1              # Same as --max-depth=1
du -a                # Show all files, not just directories
du -c dir1 dir2      # Show total for multiple directories
du -hsc *            # Human-readable summary with total
```

**Sample Output:**
```
Regular format (sizes in KB):
4       ./subdir1/nested
8       ./subdir1
12      ./subdir2
28      .

Human-readable format (du -h):
4.0K    ./subdir1/nested
8.0K    ./subdir1
12K     ./subdir2
28K     .

With --max-depth=1 (du -d 1):
8       ./subdir1
12      ./subdir2
28      .

All files (du -a):
1       ./file1.txt
2       ./file2.txt
4       ./subdir1/file3.txt
4       ./subdir1/nested
8       ./subdir1
8       ./subdir2/file4.txt
12      ./subdir2
28      .

Summary with total (du -sc dir1 dir2):
8       dir1
12      dir2
20      total
```

**Notes:**
- Sizes are shown in 1K blocks by default, or human-readable with `-h`
- Works with both regular filesystem and homeshell encrypted virtual filesystems
- Recursively sums sizes of all files in directories
- Can limit recursion depth with `--max-depth` or `-d`
- Use `-s` for just the total of each argument
- Use `-c` to show a grand total when checking multiple paths

### `cat <file>`
Display file contents.

**Examples:**
```bash
cat myfile.txt
cat /secure/document.txt
```

### `grep [options] <pattern> [files]`
Search for patterns in files.

**Options:**
- `-i`, `--ignore-case` - Case-insensitive search
- `-r`, `--recursive` - Search directories recursively
- `-n`, `--line-number` - Show line numbers
- `-H`, `--with-filename` - Show filename for each match
- `-h`, `--no-filename` - Hide filename prefix
- `--color` - Highlight matches
- `--help` - Show help

**Examples:**
```bash
grep "error" log.txt          # Basic search
grep -i "warning" *.log       # Case-insensitive
grep -r "TODO" src/           # Recursive search
grep -rn "bug" .              # With line numbers
cat file.txt | grep "pattern" # Pipe input
grep -i "error" /secure/logs  # In encrypted storage
```

### `chmod <mode> <file>`
Change file permissions.

**Modes:**
- Octal: `755`, `644`, etc.
- Symbolic: `+x`, `u+w`, `go-r`, etc.

**Examples:**
```bash
chmod 755 script.sh
chmod +x executable
chmod u=rwx,go=rx script.sh
chmod u+w,g+w file.txt
```

### `cp <source> <destination>`
Copy files or directories.

**Examples:**
```bash
cp file.txt backup.txt
cp /home/user/doc.txt /secure/
```

### `mv <source> <destination>`
Move or rename files.

**Examples:**
```bash
mv oldname.txt newname.txt
mv file.txt /secure/
```

### `tree [options] [path]`
Display directory tree structure.

**Options:**
- `-d <n>` - Limit depth to n levels
- `-a` - Show hidden files

**Examples:**
```bash
tree
tree -d 2
tree /secure
```

### `find [path] [options]`
Search for files and directories.

**Options:**
- `-name <pattern>` - Match name (case-sensitive)
- `-iname <pattern>` - Match name (case-insensitive)
- `-type <f|d>` - Filter by type (f=file, d=directory)
- `-maxdepth <n>` - Limit search depth

**Examples:**
```bash
find . -name "*.txt"
find /home -type d -name config
find . -iname readme.md
find . -maxdepth 2 -type f
```

### `updatedb [options]`
Build database for fast file searching.

**Options:**
- `--path <dir>` - Add directory to scan
- `--exclude <dir>` - Exclude directory
- `--help` - Show help

**Examples:**
```bash
updatedb
updatedb --path /home/user
updatedb --path /usr --exclude /usr/share/doc
```

### `locate [options] <pattern>`
Find files using database (very fast).

**Options:**
- `-i` - Case-insensitive (default)
- `-c` - Case-sensitive
- `-l <n>` - Limit results to n

**Examples:**
```bash
locate config.json
locate *.cpp
locate -c README.md
locate -l 50 test
```

### `file <path> [...]`
Determine file type using magic detection.

**Examples:**
```bash
file document.pdf image.png
file *
```

## Archive Commands

### `zip <archive.zip> <file1> [file2 ...]`
Create ZIP archive.

**Options:**
- `-r` - Recursive (include subdirectories)

**Examples:**
```bash
zip backup.zip file1.txt file2.txt
zip -r project.zip myproject/
zip docs.zip *.txt *.pdf
```

### `unzip <archive.zip> [options]`
Extract ZIP archive.

**Options:**
- `-o <dir>` - Extract to directory
- `-j` - Junk paths (flatten structure)

**Examples:**
```bash
unzip backup.zip
unzip backup.zip -o extracted/
unzip backup.zip -j -o flat/
```

### `zipinfo <archive.zip>`
List ZIP archive contents.

**Examples:**
```bash
zipinfo backup.zip
```

## Text Editing

### `edit <filename>`
Interactive text editor (nano-style).

**Keyboard Shortcuts:**
- `Ctrl+X` - Exit
- `Ctrl+O` - Save
- `Ctrl+K` - Cut line
- `Ctrl+U` - Paste line
- `Ctrl+A` - Line start
- `Ctrl+E` - Line end
- Arrow keys - Navigate
- Page Up/Down - Scroll

**Examples:**
```bash
edit myfile.txt
edit /secure/notes.txt
```

## Pipes and Pagers

### `tail [options] <file>`
Display the last part of files.

**Options:**
- `-n <num>` - Show last N lines (default: 10)
- `-f` - Follow mode: output appended data as file grows
- `--help` - Show help

**Examples:**
```bash
tail file.txt              # Last 10 lines
tail -n 20 file.txt        # Last 20 lines
tail -f /var/log/syslog    # Follow log file
tail -n 50 -f app.log      # Last 50 lines, then follow
cat file.txt | tail -n 5   # Piped input
```

### `less [file]`
File pager for viewing files one screen at a time.

**Keyboard Controls:**
- `Space`, `PageDown`, `f` - Next page
- `b`, `PageUp` - Previous page
- `↓`, `j` - Down one line
- `↑`, `k` - Up one line
- `g`, `Home` - Go to beginning
- `G`, `End` - Go to end
- `q` - Quit
- `h` - Help

**Examples:**
```bash
less largefile.txt       # View file
cat file.txt | less      # Pipe input
ls -l | less             # Page command output
tail -f app.log | less   # View followed log with pager
```

### Pipe Operator (`|`)

Connect commands to create powerful data processing pipelines. See the [Pipes](#pipes) section below for detailed documentation.

## Encrypted Storage Commands

### `mount <path> [password]`
Mount encrypted virtual filesystem.

**Examples:**
```bash
mount /secure mypassword
mount /docs secretpass
```

### `unmount <path>`
Unmount encrypted filesystem.

**Examples:**
```bash
unmount /secure
unmount /docs
```

### `vfs`
Show virtual filesystem mount status.

**Examples:**
```bash
vfs
Virtual Filesystem Mounts:
  /secure
    Database: ~/.homeshell/secure.db
    Size: 2.5 MB / 100 MB (2.5%)
    Files: 15
```

## System Information Commands

### `sysinfo`
Show comprehensive system information.

**Displays:**
- Hostname, user, OS details
- CPU model, cores, speed
- Memory usage
- GPU information
- Disk usage
- Network interfaces

**Examples:**
```bash
sysinfo
sysinfo > system-report.txt
```

### `lsusb`
List USB devices (Linux only).

**Examples:**
```bash
lsusb
```

### `lspci`
List PCI devices (Linux only).

**Examples:**
```bash
lspci
```

### `lsblk`
List block devices and partitions (Linux only).

**Examples:**
```bash
lsblk
```

### `acpi-info [options]`
Display ACPI (Advanced Configuration and Power Interface) information for the host system.

**Shows:**
- Battery status (capacity, charge state, health, voltage, current, power)
- AC adapter status (online/offline)
- Thermal zones (temperatures, trip points)

**Options:**
- `-b, --battery` - Show only battery information
- `-a, --adapter` - Show only AC adapter information
- `-t, --thermal` - Show only thermal information
- `-h, --help` - Show help message

**Examples:**
```bash
acpi-info              # Show all ACPI information
acpi-info -b           # Show only battery info
acpi-info -a           # Show only AC adapter status
acpi-info -t           # Show thermal zones
```

**Sample Output:**
```
=== Battery Information ===

Battery: BAT0
  Status: Discharging
  Capacity: 75%
  Energy: 45.20 / 60.00 Wh
  Voltage: 12.00 V
  Current: 2000.00 mA
  Power: 24.00 W
  Technology: Li-ion
  Cycle Count: 125
  Health: 95.5%

=== AC Adapter Information ===

Adapter: AC (Mains)
  Status: Online

=== Thermal Information ===

Thermal Zone: thermal_zone0 (acpitz)
  Temperature: 45.0 °C
  Trip Points:
    critical: 90.0 °C
```

**Notes:**
- Available on Linux systems with ACPI support
- Virtual machines and desktop systems may not have battery/thermal info
- Requires access to `/sys/class/power_supply/` and `/sys/class/thermal/`

### `cpu-info [options]`
Display detailed CPU information and current status.

**Shows:**
- CPU model, vendor, architecture
- Number of physical and logical cores
- Current, minimum, and maximum frequencies
- CPU cache sizes (L1, L2, L3)
- CPU flags and features (SSE, AVX, virtualization, etc.)
- CPU governor and scaling driver
- Current CPU usage per core

**Options:**
- `-f, --frequency` - Show only frequency information
- `-c, --cache` - Show only cache information
- `-u, --usage` - Show only usage information
- `-h, --help` - Show help message

**Examples:**
```bash
cpu-info              # Show all CPU information
cpu-info -f           # Show only frequency info
cpu-info -c           # Show only cache info
cpu-info -u           # Show only CPU usage
```

**Sample Output:**
```
=== CPU Information ===

Model: Intel(R) Core(TM) i7-9750H CPU @ 2.60GHz
Vendor: GenuineIntel
Family: 6, Model: 158, Stepping: 10
Logical Cores: 12
Physical CPUs: 1
Cores per Socket: 6
CPU Flags: 215 features (sse, sse2, sse3, sse4_1, sse4_2, avx, avx2, aes)
Virtualization: VT-x (Intel)

=== CPU Frequency ===

Current: 2600.00 MHz
Minimum: 800.00 MHz
Maximum: 4500.00 MHz
Governor: powersave
Driver: intel_pstate
Available Governors: performance powersave

=== CPU Cache ===

L1 Data: 192K
L1 Instruction: 192K
L2 Unified: 1536K
L3 Unified: 12288K

=== CPU Usage ===

Overall: 15.3%
Core 0:  18.2%
Core 1:  12.4%
Core 2:  16.8%
Core 3:  14.1%
...

Note: Usage is instantaneous snapshot from /proc/stat
```

**Notes:**
- Available on Linux systems
- Reads from `/proc/cpuinfo`, `/sys/devices/system/cpu/`, and `/proc/stat`
- Frequency and governor info may not be available in VMs or containers
- Usage values are instantaneous snapshots, not averages

## Process Management

### `top`
Display running processes (Linux only).

**Shows:**
- PID, state, CPU%, memory%
- Top 25 processes
- Color-coded by CPU usage

**Examples:**
```bash
top
```

### `kill [-s SIGNAL] <pid> [...]`
Send signal to process(es).

**Signals:**
- `TERM` - Graceful termination (default)
- `KILL` - Force kill
- `HUP`, `INT`, `QUIT`, `STOP`, `CONT`

**Examples:**
```bash
kill 1234
kill -9 1234
kill -s TERM 5678
kill 1234 5678 9012
```

## Network Commands

### `ping <host> [count]`
Ping a host (requires `CAP_NET_RAW` capability).

**Examples:**
```bash
ping google.com
ping 192.168.1.1 5
ping 127.0.0.1
```

### `datetime`
Show current date and time in ISO 8601 format.

**Examples:**
```bash
datetime
2024-11-23T15:30:45Z
```

## Python

### `python [script.py]`
MicroPython interpreter and script executor.

**Interactive REPL:**
```bash
python
>>> print("Hello!")
Hello!
>>> import math
>>> math.sqrt(16)
4.0
```

**Run Script:**
```bash
python script.py
python /secure/tools/analyze.py
```

**Available Modules:**
- `math`, `json`, `re`, `hashlib`, `time`
- `collections`, `binascii`, `struct`

## Shell Commands

### `help`
Display available commands.

**Examples:**
```bash
help
```

### `history`
Show command history.

**Examples:**
```bash
history
```

### `clear`
Clear the terminal screen.

**Examples:**
```bash
clear
```

### `version`
Show Homeshell version and build information.

**Examples:**
```bash
version
Homeshell v1.0.0
```

### `exit`
Exit the shell.

**Examples:**
```bash
exit
```

### `echo <args...>`
Echo arguments to stdout.

**Examples:**
```bash
echo Hello World
echo "Test" > file.txt
```

## Output Redirection

All commands support Bash-compatible output redirection:

**Operators:**
- `>` - Redirect stdout (overwrite)
- `>>` - Redirect stdout (append)
- `2>` - Redirect stderr (overwrite)
- `2>>` - Redirect stderr (append)
- `&>` - Redirect both (overwrite)
- `&>>` - Redirect both (append)

**Examples:**
```bash
ls > files.txt
ls >> files.txt
command 2> errors.log
command &> output.log
```

## Pipes

Connect multiple commands using the pipe operator (`|`). The output (stdout) of one command becomes the input (stdin) of the next.

**Syntax:**
```bash
command1 | command2 | command3
```

**How it works:**
- Each command's stdout is connected to the next command's stdin
- Commands run in parallel (as subprocesses)
- Supports both built-in commands and external executables
- Can chain multiple commands together

**Examples:**

**Basic pipes:**
```bash
# View last 20 lines with pager
cat file.txt | tail -n 20 | less

# List and page output
ls -l | less

# Find and count
find . -name "*.cpp" | wc -l
```

**With text processing:**
```bash
# Filter and view
cat log.txt | grep ERROR | less

# Sort and display last 10
ls -l | sort -k5 -n | tail -n 10

# Count specific files
find . -name "*.txt" | wc -l
```

**With encrypted storage:**
```bash
# View encrypted file
cat /secure/document.txt | less

# Search encrypted logs
cat /secure/app.log | grep "error" | tail -n 50
```

**Complex pipelines:**
```bash
# Multi-stage filtering
cat data.txt | grep pattern | sort | uniq | tail -n 20

# Search, filter, and page
find . -type f | grep ".cpp" | sort | less

# Log analysis
tail -f /var/log/syslog | grep "error"
```

**Notes:**
- Built-in commands automatically handle stdin when piped
- External commands (grep, sort, wc, etc.) work seamlessly
- Colors are disabled when piping to maintain clean output
- Use Ctrl+C to interrupt pipeline execution

## External Executables

Homeshell can execute any file path:

**Examples:**
```bash
./script.sh
/usr/bin/python3 script.py
../tools/mytool
```

**Requirements:**
- Path must contain `/`
- File must be executable (`chmod +x`)
- Shebang support for scripts

## See Also

- [Usage Examples](Usage-Examples) - Practical examples
- [Configuration](Configuration) - Customize behavior
- [Encrypted Storage](Encrypted-Storage) - Advanced encryption
- [API Documentation](https://fairlight1337.github.io/homeshell/docs/) - C++ API reference

---

**Need help with a command?** Type `<command> --help` or see [Usage Examples](Usage-Examples)
