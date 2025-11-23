# Command Reference

Complete reference for all Homeshell built-in commands.

## Command Categories

- [Filesystem](#filesystem-commands)
- [Archives](#archive-commands)
- [Text Editing](#text-editing)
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

### `cat <file>`
Display file contents.

**Examples:**
```bash
cat myfile.txt
cat /secure/document.txt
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
