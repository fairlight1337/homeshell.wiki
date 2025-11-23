# Encrypted Storage Guide

Complete guide to Homeshell's SQLCipher-based encrypted virtual filesystem.

## Overview

Homeshell provides secure, encrypted storage using SQLCipher (AES-256 encryption). Files are stored in an encrypted database and accessed through virtual mount points.

**Key Features:**
- 🔒 AES-256 block-level encryption
- 🔑 Password-based key derivation
- 📦 Dynamic growth up to quota
- 🚀 Transparent file operations
- 💾 Portable encrypted databases

## Quick Start

```bash
# Mount encrypted storage
homeshell> mount /secure mypassword

# Use like a regular directory
homeshell> cd /secure
homeshell> edit secrets.txt
homeshell> mkdir documents
homeshell> ls -lh

# Unmount when done
homeshell> unmount /secure
```

## Configuration

Configure mounts in `~/.homeshell/config.json`:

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

**⚠️ Security Best Practice:** Always use `auto_mount: false` to manually enter passwords.

## Commands

### mount

```bash
mount <path> <password>
```

Mounts encrypted storage at the specified virtual path.

**Examples:**
```bash
mount /secure mypassword
mount /docs secretpass123
```

### unmount

```bash
unmount <path>
```

Unmounts encrypted storage and clears password from memory.

**Examples:**
```bash
unmount /secure
unmount /docs
```

### vfs

```bash
vfs
```

Shows status of all virtual filesystem mounts.

**Output:**
```
Virtual Filesystem Mounts:
  /secure
    Database: ~/.homeshell/secure.db
    Size: 2.5 MB / 100 MB (2.5% used)
    Files: 15
    Quota: 100 MB
```

## File Operations

All standard file operations work transparently:

```bash
# Navigate
cd /secure
pwd

# Create files/directories
touch newfile.txt
mkdir documents
edit notes.txt

# View files
ls -lh
cat myfile.txt
tree

# Copy/move
cp /home/user/doc.txt /secure/
mv file1.txt file2.txt

# Search
find /secure -name "*.txt"
updatedb --path /secure
locate config

# Archives
zip backup.zip /secure/*
unzip backup.zip -o /secure/extracted/

# Remove
rm oldfile.txt
```

## Security Features

### Encryption Details

- **Algorithm:** AES-256-CBC
- **Key Derivation:** PBKDF2 with SHA-256
- **Iterations:** 64,000 (SQLCipher default)
- **Salt:** Randomly generated per database
- **Block Size:** 4096 bytes

### Password Management

**Strong Passwords:**
- Minimum 12 characters
- Mix of letters, numbers, symbols
- Avoid dictionary words
- Never reuse passwords

**Password Entry:**
```bash
# Interactive (secure)
mount /secure
Password: ********

# Command line (visible in history)
mount /secure mypassword  # Less secure
```

### Data Protection

1. **Password in Memory:**
   - Stored only while mounted
   - Cleared on unmount
   - Cleared on shell exit

2. **Database Encryption:**
   - All data encrypted at rest
   - Metadata encrypted
   - Filenames encrypted

3. **Unmount Safety:**
   ```bash
   # Always unmount before exiting
   unmount /secure
   exit
   ```

## Storage Quotas

Databases grow dynamically up to configured quota:

```json
{
  "path": "/secure",
  "quota_mb": 100  // Maximum 100 MB
}
```

**Check Usage:**
```bash
vfs
# Shows: Size: 2.5 MB / 100 MB (2.5% used)
```

**What happens at quota:**
- Write operations fail
- Existing files remain accessible
- Increase quota or free space

## Multiple Mounts

You can have multiple encrypted storage areas:

```json
"encrypted_mounts": [
  {
    "path": "/secure",
    "database": "~/.homeshell/secure.db",
    "quota_mb": 100
  },
  {
    "path": "/docs",
    "database": "~/.homeshell/docs.db",
    "quota_mb": 50
  },
  {
    "path": "/projects",
    "database": "/media/usb/projects.db",
    "quota_mb": 200
  }
]
```

Mount each separately:
```bash
mount /secure password1
mount /docs password2
mount /projects password3
```

## Backup and Recovery

### Backup Database

```bash
# The .db file IS the encrypted storage
cp ~/.homeshell/secure.db backups/secure-$(date +%Y%m%d).db

# Or use Homeshell
homeshell> cd ~
homeshell> cp .homeshell/secure.db backups/
```

### Restore from Backup

```bash
cp backups/secure-20241120.db ~/.homeshell/secure.db
```

### Export Unencrypted

```bash
# Mount and create archive
mount /secure password
zip -r secure-export.zip /secure/*
unmount /secure

# The ZIP is NOT encrypted!
# Encrypt it separately if needed
```

## Portable Use

For USB drives:

```json
{
  "encrypted_mounts": [
    {
      "path": "/secure",
      "database": "./.homeshell/secure.db",  // Relative path
      "quota_mb": 100
    }
  ]
}
```

Directory structure:
```
USB Drive/
├── homeshell-linux
├── .homeshell/
│   ├── config.json
│   └── secure.db        // Encrypted database
└── run.sh
```

## Troubleshooting

### Wrong Password

```bash
homeshell> mount /secure wrongpass
Error: Failed to open encrypted database
# Try again with correct password
```

### Database Corrupted

```bash
# Restore from backup
cp backups/secure-backup.db ~/.homeshell/secure.db

# If no backup, data may be lost
# SQLCipher databases can't be repaired if corrupted
```

### Quota Exceeded

```bash
homeshell> vfs
Size: 100 MB / 100 MB (100% used)

# Option 1: Free space
homeshell> cd /secure
homeshell> rm largefile.dat

# Option 2: Increase quota in config.json
"quota_mb": 200  // Increase to 200 MB
```

### Can't Unmount

```bash
# Make sure you're not in the mount
homeshell> cd /
homeshell> unmount /secure
```

## Best Practices

1. **Regular Backups**
   ```bash
   # Automated backup script
   cp ~/.homeshell/secure.db backups/secure-$(date +%Y%m%d).db
   ```

2. **Strong Passwords**
   - At least 12 characters
   - Never share passwords
   - Different password per database

3. **Always Unmount**
   ```bash
   unmount /secure
   exit  # Now safe to close
   ```

4. **Test Backups**
   ```bash
   # Verify backup works
   cp backups/secure-test.db ~/.homeshell/test.db
   mount /test password
   ls /test  # Should show your files
   unmount /test
   ```

5. **Portable Setup**
   - Use relative paths
   - Keep database with config
   - Test on multiple systems

## Performance

**Read/Write Performance:**
- Encrypted I/O adds ~10-20% overhead
- Block-level caching minimizes impact
- Good for documents, configs, scripts
- Not ideal for large media files

**Optimization Tips:**
- Use reasonable quotas
- Avoid very large files
- Regular files for non-sensitive data

## See Also

- [Configuration](Configuration) - Configure mounts
- [Portable Usage](Portable-Usage) - USB drive setup
- [Usage Examples](Usage-Examples) - Practical workflows

---

**Keep your data secure!** Always use strong passwords and regular backups.
