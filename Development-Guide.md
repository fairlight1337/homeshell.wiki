# Development Guide

Guide for developers contributing to Homeshell.

## Build System

### CMake Targets

```bash
# Build the binary
make

# Run tests
make test

# Coverage report
make coverage

# Documentation
make docs

# Code formatting
make format
```

### Build Options

```bash
# Static linking (portable)
cmake -DSTATIC_LINKING=ON ..

# Dynamic linking (development)
cmake -DSTATIC_LINKING=OFF ..

# Skip tests
cmake -DBUILD_TESTING=OFF ..

# Release build
cmake -DCMAKE_BUILD_TYPE=Release ..
```

## Testing

### Running Tests

```bash
cd build

# Run all tests
make test

# Or run directly
./tests/homeshell_tests

# Run specific test
./tests/homeshell_tests --gtest_filter="CommandTest.*"

# Verbose output
./tests/homeshell_tests --gtest_verbose
```

### Test Coverage

**Current Coverage:**
- Line Coverage: 81.4%
- Function Coverage: 94.4%
- Total Tests: 245

**Generate Report:**
```bash
make coverage
# Opens: build/coverage/index.html
```

### Writing Tests

Use Google Test framework:

```cpp
#include <gtest/gtest.h>
#include <homeshell/commands/MyCommand.hpp>

TEST(MyCommandTest, BasicTest) {
    MyCommand cmd;
    CommandContext ctx;
    ctx.args = {"arg1"};
    
    auto status = cmd.execute(ctx);
    EXPECT_TRUE(status.isSuccess());
}
```

## Documentation

### Doxygen Comments

Always document public APIs:

```cpp
/**
 * @brief Brief description of the class
 * 
 * Detailed description of what this class does,
 * how it works, and any important notes.
 * 
 * @note Important notes
 * @warning Warnings
 */
class MyClass {
public:
    /**
     * @brief Brief description of method
     * @param arg1 Description of first parameter
     * @param arg2 Description of second parameter
     * @return Description of return value
     */
    Status doSomething(int arg1, const std::string& arg2);
};
```

### Generate Documentation

```bash
make docs
# Opens: build/docs/html/index.html
```

## Code Style

### Formatting

```bash
# Format all code
make format

# Requires clang-format
sudo apt-get install clang-format
```

### Style Guidelines

- **Naming:**
  - Classes: `PascalCase`
  - Functions/methods: `camelCase`
  - Variables: `snake_case`
  - Constants: `UPPER_CASE`

- **Indentation:** 4 spaces (no tabs)
- **Line length:** 100 characters max
- **Braces:** K&R style

Example:
```cpp
class MyCommand : public ICommand {
public:
    std::string getName() const override {
        return "mycommand";
    }
    
private:
    void helperFunction() {
        // Implementation
    }
    
    std::string member_variable_;
};
```

## CI/CD

### GitHub Actions

Workflows in `.github/workflows/`:

- **ci.yml** - Build, test, coverage
- **deploy-pages.yml** - Deploy documentation

### Local CI Simulation

```bash
# Run same checks as CI
mkdir build && cd build
cmake -DSTATIC_LINKING=ON ..
make -j$(nproc)
make test
make coverage
make docs
```

## Adding New Commands

See [Extending Homeshell](Extending-Homeshell) for detailed guide.

**Quick template:**

```cpp
// include/homeshell/commands/MyCommand.hpp
#pragma once
#include <homeshell/Command.hpp>

class MyCommand : public ICommand {
public:
    std::string getName() const override { return "mycommand"; }
    std::string getDescription() const override { return "Description"; }
    CommandType getType() const override { return CommandType::Synchronous; }
    
    Status execute(const CommandContext& context) override {
        // Implementation
        return Status::ok();
    }
};
```

Register in `src/main.cpp`:
```cpp
shell.registerCommand(std::make_unique<MyCommand>());
```

## Debugging

### GDB

```bash
# Build with debug symbols
cmake -DCMAKE_BUILD_TYPE=Debug ..
make

# Run with GDB
gdb ./homeshell-linux
(gdb) run
(gdb) break MyCommand::execute
(gdb) continue
```

### Valgrind

```bash
# Check for memory leaks
valgrind --leak-check=full ./homeshell-linux
```

## Performance Profiling

```bash
# Build with profiling
cmake -DCMAKE_BUILD_TYPE=RelWithDebInfo ..
make

# Profile with perf
perf record ./homeshell-linux
perf report
```

## Release Process

1. Update version in `CMakeLists.txt`
2. Update `CHANGELOG.md`
3. Run full test suite
4. Build static binary
5. Create GitHub release
6. Upload binary

## Contributing Checklist

Before submitting a PR:

- ☐ Code builds without warnings
- ☐ All tests pass (`make test`)
- ☐ Code is formatted (`make format`)
- ☐ New code has tests
- ☐ Public APIs have Doxygen comments
- ☐ Coverage remains high (run `make coverage`)
- ☐ Documentation updated if needed

## Resources

- [Architecture](Architecture) - System design
- [Extending Homeshell](Extending-Homeshell) - Add commands
- [API Docs](https://fairlight1337.github.io/homeshell/docs/) - C++ API reference

---

**Questions?** [Open an issue](https://github.com/fairlight1337/homeshell/issues) or [start a discussion](https://github.com/fairlight1337/homeshell/discussions)!
