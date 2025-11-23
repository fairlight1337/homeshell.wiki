# Installation Guide

This guide provides detailed instructions for building Homeshell from source.

## Prerequisites

### System Requirements
- **Operating System:** Linux (x86_64)
- **Compiler:** GCC 11+ or Clang 14+ with C++20 support
- **CMake:** Version 3.14 or higher
- **Git:** For cloning the repository and submodules

### Required Dependencies
```bash
# Ubuntu/Debian
sudo apt-get update
sudo apt-get install build-essential cmake git libncurses-dev libssl-dev

# Fedora/RHEL
sudo dnf install gcc-c++ cmake git ncurses-devel openssl-devel

# Arch Linux
sudo pacman -S base-devel cmake git ncurses openssl
```

## Step-by-Step Build Instructions

### 1. Clone the Repository

```bash
# Clone with submodules (recommended)
git clone --recursive https://github.com/fairlight1337/homeshell.git
cd homeshell

# Or clone and initialize submodules separately
git clone https://github.com/fairlight1337/homeshell.git
cd homeshell
git submodule update --init --recursive
```

### 2. Build SQLCipher

SQLCipher provides encrypted storage capabilities:

```bash
cd external/sqlcipher

# Configure with encryption support
./configure CFLAGS="-DSQLITE_HAS_CODEC -DSQLITE_TEMP_STORE=2" LDFLAGS="-lcrypto"

# Build the amalgamation file
make sqlite3.c

# Return to project root
cd ../..
```

**What this does:**
- Compiles SQLCipher with AES-256 encryption support
- Creates `sqlite3.c` amalgamation file used by Homeshell
- Links against OpenSSL for cryptographic functions

### 3. Build MicroPython Embed Files

MicroPython provides the embedded Python interpreter:

```bash
cd external

# Build MicroPython embed files
make -f micropython_build.mk

# Return to project root
cd ..
```

**What this does:**
- Compiles MicroPython core modules
- Creates static library for embedding
- Generates Python bytecode for standard library

### 4. Build Homeshell

```bash
# Create build directory
mkdir build
cd build

# Configure with CMake (static linking enabled by default)
cmake ..

# Build with parallel jobs
make -j$(nproc)

# The binary will be: ./homeshell-linux
```

### 5. Verify the Build

```bash
# Check the binary
ls -lh homeshell-linux
# Should show statically-linked binary (check size stats page for current size)

# Verify dependencies (should only show libc and libm)
ldd homeshell-linux
# Expected output:
#   linux-vdso.so.1
#   libc.so.6 => /lib/x86_64-linux-gnu/libc.so.6
#   libm.so.6 => /lib/x86_64-linux-gnu/libm.so.6
#   /lib64/ld-linux-x86-64.so.2

# Run the binary
./homeshell-linux --version
```

## Build Options

### Static vs Dynamic Linking

**Static Linking (Default - Recommended for Portability):**
```bash
cmake -DSTATIC_LINKING=ON ..
make -j$(nproc)
```

**Advantages:**
- ✅ Portable across different Linux distributions
- ✅ No library version conflicts
- ✅ Single self-contained binary
- ✅ USB drive ready

**Disadvantages:**
- ⚠️ Larger binary size (static vs dynamic linking - [see size comparison](https://fairlight1337.github.io/homeshell/stats/))
- ⚠️ Slower compilation

**Dynamic Linking (For Development):**
```bash
cmake -DSTATIC_LINKING=OFF ..
make -j$(nproc)
```

**Advantages:**
- ✅ Faster compilation
- ✅ Smaller binary size
- ✅ Easier debugging

**Disadvantages:**
- ⚠️ Requires system libraries
- ⚠️ May not work on other distributions
- ⚠️ Not suitable for portable usage

### Testing Options

**Build with tests (default):**
```bash
cmake -DBUILD_TESTING=ON ..
make -j$(nproc)
make test
```

**Build without tests (faster):**
```bash
cmake -DBUILD_TESTING=OFF ..
make -j$(nproc)
```

### Release vs Debug Builds

**Release Build (Optimized):**
```bash
cmake -DCMAKE_BUILD_TYPE=Release ..
make -j$(nproc)
```

**Debug Build (With Symbols):**
```bash
cmake -DCMAKE_BUILD_TYPE=Debug ..
make -j$(nproc)
```

## Optional Setup

### Enable Ping Command

The `ping` command requires raw socket capabilities:

```bash
# Grant CAP_NET_RAW capability
sudo setcap cap_net_raw+ep ./homeshell-linux

# Verify
getcap ./homeshell-linux
# Should show: ./homeshell-linux = cap_net_raw+ep
```

**Without this capability:**
- All other commands work normally
- Ping will show an error message

### Code Formatting

```bash
# Format all source files
make format

# Requires clang-format to be installed
sudo apt-get install clang-format  # Ubuntu/Debian
```

## Running Homeshell

### Basic Usage

```bash
# Run interactively
./homeshell-linux

# With custom config
./homeshell-linux --config ~/.homeshell/config.json

# Execute single command
./homeshell-linux -e "ls -l"
./homeshell-linux --execute "pwd"

# Show version
./homeshell-linux --version

# Verbose output
./homeshell-linux --verbose
```

### First Run

On first run, Homeshell will:
1. Create `~/.homeshell/` directory
2. Initialize command history file
3. Auto-detect terminal capabilities
4. Load default configuration

## Troubleshooting

### Build Issues

**CMake version too old:**
```bash
# Check your version
cmake --version

# Upgrade if needed (Ubuntu)
sudo apt-get install cmake
```

**Missing OpenSSL:**
```bash
# Ubuntu/Debian
sudo apt-get install libssl-dev

# Fedora/RHEL
sudo dnf install openssl-devel
```

**Submodules not initialized:**
```bash
# Initialize all submodules
git submodule update --init --recursive
```

**SQLCipher build fails:**
```bash
# Clean and rebuild
cd external/sqlcipher
make clean
./configure CFLAGS="-DSQLITE_HAS_CODEC -DSQLITE_TEMP_STORE=2" LDFLAGS="-lcrypto"
make sqlite3.c
cd ../..
```

**MicroPython build fails:**
```bash
# Clean and rebuild
cd external
make -f micropython_build.mk clean
make -f micropython_build.mk
cd ..
```

### Runtime Issues

**"command not found" errors:**
```bash
# Make sure the binary is executable
chmod +x homeshell-linux

# Run with explicit path
./homeshell-linux
```

**Library dependency errors:**
```bash
# Check dependencies
ldd homeshell-linux

# If many dependencies are listed, you may have built with dynamic linking
# Rebuild with static linking:
cd build
rm -rf *
cmake -DSTATIC_LINKING=ON ..
make -j$(nproc)
```

**Terminal display issues:**
```bash
# Set TERM environment variable
export TERM=xterm-256color

# Or run without color
./homeshell-linux  # Auto-detects and adapts
```

## Updating

To update to the latest version:

```bash
# Pull latest changes
git pull origin main

# Update submodules
git submodule update --init --recursive

# Rebuild SQLCipher (if needed)
cd external/sqlcipher
make clean
./configure CFLAGS="-DSQLITE_HAS_CODEC -DSQLITE_TEMP_STORE=2" LDFLAGS="-lcrypto"
make sqlite3.c
cd ../..

# Rebuild MicroPython (if needed)
cd external
make -f micropython_build.mk clean
make -f micropython_build.mk
cd ..

# Rebuild Homeshell
cd build
make clean
cmake ..
make -j$(nproc)
```

## Clean Build

For a completely fresh build:

```bash
# Remove build directory
rm -rf build

# Clean submodules
cd external/sqlcipher
make clean
cd ../..

cd external
make -f micropython_build.mk clean
cd ..

# Rebuild from scratch
mkdir build
cd build
cmake ..
make -j$(nproc)
```

## Next Steps

- 📖 [Usage Examples](Usage-Examples) - Learn how to use Homeshell
- 📦 [Portable Usage](Portable-Usage) - Set up on a USB drive
- ⚙️ [Configuration](Configuration) - Customize your shell
- 💻 [Development Guide](Development-Guide) - Build targets and testing

---

**Need help?** [Open an issue](https://github.com/fairlight1337/homeshell/issues) or check [GitHub Discussions](https://github.com/fairlight1337/homeshell/discussions)

