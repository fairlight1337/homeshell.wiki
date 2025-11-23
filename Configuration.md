# Configuration Guide

Homeshell uses JSON configuration files for customization. This guide covers all configuration options.

## Configuration File Location

**Default:** `~/.homeshell/config.json`

**Custom:** Specify with `--config` flag:
```bash
./homeshell-linux --config /path/to/config.json
```

## Complete Configuration Example

```json
{
  "shell": {
    "prompt": "[{cyan}{user}{reset}@{yellow}{host}{reset} {blue}{cwd}{reset}]$ ",
    "history_file": "~/.homeshell_history",
    "history_size": 1000
  },
  "terminal": {
    "force_color": false,
    "color_mode": "auto"
  },
  "encrypted_mounts": [
    {
      "path": "/secure",
      "database": "~/.homeshell/secure.db",
      "quota_mb": 100,
      "auto_mount": false
    },
    {
      "path": "/docs",
      "database": "~/.homeshell/docs.db",
      "quota_mb": 50,
      "auto_mount": false
    }
  ]
}
```

## Shell Configuration

### Prompt Customization

**Available Tokens:**

| Token | Description | Example |
|-------|-------------|---------|
| `{user}` | Current username | `john` |
| `{host}` | Hostname | `laptop` |
| `{cwd}` | Current working directory | `/home/john` |
| `{cyan}` | Cyan color | |
| `{yellow}` | Yellow color | |
| `{blue}` | Blue color | |
| `{green}` | Green color | |
| `{red}` | Red color | |
| `{magenta}` | Magenta color | |
| `{white}` | White color | |
| `{reset}` | Reset color | |
| `{bold}` | Bold text | |

**Example Prompts:**

```json
// Simple
"prompt": "$ "

// With username and path
"prompt": "{user}:{cwd}$ "

// Colorful (default)
"prompt": "[{cyan}{user}{reset}@{yellow}{host}{reset} {blue}{cwd}{reset}]$ "

// Minimal with color
"prompt": "{green}>{reset} "
```

### History Settings

```json
"shell": {
  "history_file": "~/.homeshell_history",
  "history_size": 1000
}
```

**Options:**
- `history_file` - Path to history file (supports `~` expansion)
- `history_size` - Maximum commands to store (default: 1000)

## Terminal Configuration

```json
"terminal": {
  "force_color": false,
  "color_mode": "auto"
}
```

**Options:**
- `force_color` - Force color output (ignore terminal detection)
  - `false` (default) - Auto-detect
  - `true` - Always use colors
- `color_mode` - Color capability mode
  - `"auto"` (default) - Auto-detect terminal
  - `"8"` - 8 colors
  - `"16"` - 16 colors
  - `"256"` - 256 colors
  - `"truecolor"` - 24-bit color

## Encrypted Storage Configuration

```json
"encrypted_mounts": [
  {
    "path": "/secure",
    "database": "~/.homeshell/secure.db",
    "quota_mb": 100,
    "auto_mount": false
  }
]
```

**Mount Options:**
- `path` - Virtual mount point (must start with `/`)
- `database` - SQLCipher database path
- `quota_mb` - Maximum storage size in MB
- `auto_mount` - Auto-mount on startup (⚠️ requires password in config)

**Security Note:** Always use `auto_mount: false` for security. Enter passwords manually when mounting.

### Multiple Encrypted Mounts

```json
"encrypted_mounts": [
  {
    "path": "/secure",
    "database": "./.homeshell/secure.db",
    "quota_mb": 100,
    "auto_mount": false
  },
  {
    "path": "/docs",
    "database": "./.homeshell/docs.db",
    "quota_mb": 50,
    "auto_mount": false
  },
  {
    "path": "/projects",
    "database": "/media/usb/projects.db",
    "quota_mb": 200,
    "auto_mount": false
  }
]
```

## Portable Configuration

For USB drive portability, use relative paths:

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

Then run:
```bash
cd /media/usb/homeshell
./homeshell-linux --config .homeshell/config.json
```

## Environment Variables

Homeshell respects these environment variables:

- `HOME` - User home directory
- `USER` - Username
- `HOSTNAME` - System hostname
- `TERM` - Terminal type (for color detection)
- `PATH` - For executable resolution

## Configuration Best Practices

1. **Use relative paths** for portable setups
2. **Never store passwords** in config files
3. **Set reasonable quotas** for encrypted storage
4. **Backup your config** file
5. **Test on target systems** before deploying

## See Also

- [Encrypted Storage](Encrypted-Storage) - Advanced encryption setup
- [Portable Usage](Portable-Usage) - USB drive configuration
- [Usage Examples](Usage-Examples) - Practical examples

---

**Default config works great!** Only customize if you have specific needs.
