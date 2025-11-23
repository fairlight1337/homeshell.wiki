# Portable Usage Guide

Homeshell is designed to run from USB drives, portable SSDs, or any removable media. This guide shows you how to create a complete portable environment.

## Why Portable?

- 🔌 **Plug and Play** - No installation needed on target systems
- 🔒 **Secure** - Your encrypted data travels with you
- ⚙️ **Consistent** - Same environment everywhere
- 🚀 **Fast** - Everything runs locally, no network needed
- 💼 **Professional** - Perfect for consultants, sysadmins, developers

## Quick Setup

### 1. Build or Download Binary

```bash
# Option A: Build from source (see Installation Guide)
cd build
make -j$(nproc)

# Option B: Download pre-built release
wget https://github.com/fairlight1337/homeshell/releases/latest/download/homeshell-linux
chmod +x homeshell-linux
```

### 2. Copy to USB Drive

```bash
# Mount your USB drive (usually auto-mounted)
# Common locations: /media/username/DRIVENAME or /mnt

# Create directory structure
mkdir -p /media/usb/homeshell
cp homeshell-linux /media/usb/homeshell/

# Make executable
chmod +x /media/usb/homeshell/homeshell-linux
```

### 3. Done!

```bash
# On any Linux system
/media/usb/homeshell/homeshell-linux
```

## Complete Portable Environment

### Recommended Directory Structure

```
USB Drive/
├── homeshell-linux              # The binary (see size stats)
├── .homeshell/
│   ├── config.json              # Your configuration
│   ├── history                  # Command history
│   ├── locate.db                # File search database
│   └── secure.db                # Encrypted storage
├── scripts/
│   ├── backup.py                # Your Python scripts
│   ├── analyze.py
│   └── tools.py
└── data/
    └── files/                   # Regular files (if needed)
```

### Create the Structure

```bash
cd /media/usb/homeshell

# Create directories
mkdir -p .homeshell scripts data/files

# Copy binary
cp ~/homeshell/build/homeshell-linux ./

# Make executable
chmod +x homeshell-linux

# Create default config
cat > .homeshell/config.json << 'EOF'
{
  "shell": {
    "prompt": "[{cyan}{user}{reset}@{yellow}{host}{reset} {blue}{cwd}{reset}]$ ",
    "history_file": "./.homeshell/history",
    "history_size": 1000
  },
  "encrypted_mounts": [
    {
      "path": "/secure",
      "database": "./.homeshell/secure.db",
      "quota_mb": 100,
      "auto_mount": false
    }
  ]
}
EOF
```

## Using Relative Paths

**Critical for portability:** Use relative paths in your config so it works regardless of where the USB is mounted.

```json
{
  "shell": {
    "history_file": "./.homeshell/history"
  },
  "encrypted_mounts": [
    {
      "path": "/secure",
      "database": "./.homeshell/secure.db",
      "quota_mb": 100
    }
  ]
}
```

## Running on Different Systems

### Basic Usage

```bash
# 1. Plug in USB drive
# 2. Find mount point
df -h | grep media
# /dev/sdb1  15G  /media/username/MYUSB

# 3. Navigate to Homeshell
cd /media/username/MYUSB/homeshell

# 4. Run with config
./homeshell-linux --config .homeshell/config.json
```

### Create a Launcher Script

Create `run.sh` on the USB drive:

```bash
#!/bin/bash
# Find the directory where this script is located
SCRIPT_DIR="$( cd "$( dirname "${BASH_SOURCE[0]}" )" && pwd )"

# Change to that directory
cd "$SCRIPT_DIR"

# Run homeshell with local config
./homeshell-linux --config .homeshell/config.json
```

Make it executable:
```bash
chmod +x run.sh
```

Now you can run:
```bash
/media/usb/homeshell/run.sh
```

## Compatibility

### System Requirements

**Works on any Linux system with:**
- glibc 2.17+ (all major distributions since ~2013)
- x86_64 architecture
- No other dependencies required!

**Tested on:**
- ✅ Ubuntu 18.04+ / Debian 10+
- ✅ RHEL/CentOS 7+ / Fedora 30+
- ✅ Arch Linux
- ✅ openSUSE Leap 15+
- ✅ Alpine Linux 3.12+
- ✅ Linux Mint 19+

### Verify Compatibility

```bash
# Check glibc version on target system
ldd --version
# Should show 2.17 or higher

# Check if binary works
./homeshell-linux --version
```

## Portable Workflows

### Secure Document Storage

```bash
# Mount encrypted storage
./homeshell-linux
homeshell> mount /secure mypassword

# Work with documents
homeshell> cd /secure/documents
homeshell> edit confidential.txt
homeshell> ls -lh

# Backup before unmounting
homeshell> zip ../backups/backup-$(datetime).zip .
homeshell> unmount /secure
```

### Development Environment

```bash
# Your portable dev environment
homeshell> cd /media/usb/homeshell/projects
homeshell> mount /secure devpassword

# Edit code
homeshell> edit /secure/myproject/main.cpp

# Run Python build scripts
homeshell> python scripts/build.py

# Search codebase
homeshell> updatedb --path /secure/myproject
homeshell> locate "Config.hpp"

# Create release archive
homeshell> zip release.zip /secure/myproject/build/*
```

### System Administration

```bash
# Run diagnostics on any system
homeshell> sysinfo > reports/system-$(datetime).txt
homeshell> lsusb >> reports/hardware.txt
homeshell> lspci >> reports/hardware.txt
homeshell> lsblk >> reports/storage.txt

# Monitor processes
homeshell> top

# Network diagnostics
homeshell> ping gateway 10

# Save encrypted reports
homeshell> mount /secure password
homeshell> cp reports/* /secure/diagnostics/
homeshell> unmount /secure
```

## Security Considerations

### Password Management

**Never store passwords in config files!** Use `auto_mount: false`:

```json
{
  "encrypted_mounts": [
    {
      "path": "/secure",
      "database": "./.homeshell/secure.db",
      "quota_mb": 100,
      "auto_mount": false
    }
  ]
}
```

You'll be prompted to enter the password each time you mount.

### Physical Security

- 🔒 Encrypt sensitive data in virtual filesystem
- 🔑 Use strong passwords for encrypted mounts
- 💾 Keep backups on separate media
- 🗑️ Always unmount before removing USB drive
- 🔐 Consider hardware-encrypted USB drives for extra security

### Best Practices

1. **Always unmount encrypted storage before ejecting:**
   ```bash
   homeshell> unmount /secure
   homeshell> exit
   # Now safe to eject USB
   ```

2. **Use strong passwords:**
   - At least 12 characters
   - Mix of letters, numbers, symbols
   - Don't reuse passwords

3. **Regular backups:**
   ```bash
   # Backup encrypted database
   cp .homeshell/secure.db backups/secure-$(date +%Y%m%d).db
   ```

4. **Test on multiple systems:**
   - Verify compatibility before relying on it
   - Test your workflows end-to-end

## Troubleshooting

### USB Drive Not Detected

```bash
# Check if drive is mounted
df -h | grep media

# Manual mount if needed
sudo mkdir -p /mnt/usb
sudo mount /dev/sdb1 /mnt/usb

# Check mount point
ls /mnt/usb
```

### Permission Denied

```bash
# Make binary executable
chmod +x homeshell-linux

# If USB is mounted read-only, remount:
sudo mount -o remount,rw /media/usb
```

### Binary Won't Run

```bash
# Check glibc version
ldd --version

# Check dependencies
ldd ./homeshell-linux
# Should only show libc.so.6 and libm.so.6

# If many dependencies, you may have a dynamic build
# Rebuild with static linking (see Installation Guide)
```

### Encrypted Storage Issues

```bash
# Can't mount
# Check if database file exists
ls -lh .homeshell/secure.db

# Wrong password
# Try mounting again with correct password
homeshell> mount /secure correctpassword

# Database corrupted
# Restore from backup
cp backups/secure-20231120.db .homeshell/secure.db
```

## Advanced Tips

### Multiple USB Drives

Keep identical setups on multiple USB drives for redundancy:

```bash
# Sync from primary to backup USB
rsync -av /media/usb1/homeshell/ /media/usb2/homeshell/

# Or use zip for backup
cd /media/usb1
zip -r backup.zip homeshell/
cp backup.zip /media/usb2/
```

### Custom Prompt for Portability

Show which USB drive you're running from:

```json
{
  "shell": {
    "prompt": "[USB:{yellow}{cwd}{reset}]$ "
  }
}
```

### Ping Capability

If you need ping, set capability once per system:

```bash
# On each system (requires sudo)
sudo setcap cap_net_raw+ep ./homeshell-linux

# Verify
getcap ./homeshell-linux
```

**Note:** This persists on the USB drive but must be run once per target system due to security policies.

### Filesystem Performance

For best performance on USB drives:

1. **Use USB 3.0+ drives** - Much faster than USB 2.0
2. **Format as ext4** (Linux) or exFAT (cross-platform)
3. **Defragment FAT32/exFAT** periodically if used
4. **Use encrypted DB for sensitive data** - Encrypts in blocks, good performance

## Cross-Platform Future

**Current:** Linux x86_64

**Planned:**
- Windows (.exe build)
- macOS (Intel and Apple Silicon)
- Single USB with binaries for all platforms

The goal: One USB drive, runs anywhere!

## Next Steps

- 📖 [Usage Examples](Usage-Examples) - Common workflows
- 🔐 [Encrypted Storage](Encrypted-Storage) - Advanced encryption
- ⚙️ [Configuration](Configuration) - Customize your setup
- 🛠️ [Installation Guide](Installation-Guide) - Build your own

---

**Share your portable setup!** [GitHub Discussions](https://github.com/fairlight1337/homeshell/discussions)
