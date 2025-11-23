# Extending Homeshell

Guide for adding custom commands to Homeshell.

## Overview

Homeshell uses a registry pattern for commands. Adding a new command requires:

1. Create command class
2. Implement required methods
3. Register in `main.cpp`
4. Add tests
5. Document with Doxygen

## Quick Example

### 1. Create Header File

`include/homeshell/commands/GreetCommand.hpp`:

```cpp
#pragma once

#include <homeshell/Command.hpp>
#include <homeshell/Status.hpp>
#include <fmt/color.h>

namespace homeshell {

/**
 * @brief Greet the user
 * 
 * Simple command that prints a greeting message.
 * Demonstrates basic command implementation.
 * 
 * Usage:
 * ```
 * greet
 * greet World
 * ```
 */
class GreetCommand : public ICommand {
public:
    std::string getName() const override {
        return "greet";
    }

    std::string getDescription() const override {
        return "Greet the user";
    }

    CommandType getType() const override {
        return CommandType::Synchronous;
    }

    Status execute(const CommandContext& context) override {
        std::string name = "User";
        
        if (!context.args.empty()) {
            name = context.args[0];
        }

        fmt::print(fg(fmt::color::green), "Hello, {}! 👋\n", name);
        return Status::ok();
    }
};

} // namespace homeshell
```

### 2. Register Command

In `src/main.cpp`:

```cpp
#include <homeshell/commands/GreetCommand.hpp>

// In main():
shell.registerCommand(std::make_unique<GreetCommand>());
```

### 3. Add Tests

`tests/test_greet_command.cpp`:

```cpp
#include <homeshell/commands/GreetCommand.hpp>
#include <gtest/gtest.h>

TEST(GreetCommandTest, GetName) {
    homeshell::GreetCommand cmd;
    EXPECT_EQ(cmd.getName(), "greet");
}

TEST(GreetCommandTest, GetDescription) {
    homeshell::GreetCommand cmd;
    EXPECT_FALSE(cmd.getDescription().empty());
}

TEST(GreetCommandTest, DefaultGreeting) {
    homeshell::GreetCommand cmd;
    homeshell::CommandContext ctx;
    
    auto status = cmd.execute(ctx);
    EXPECT_TRUE(status.isSuccess());
}

TEST(GreetCommandTest, CustomName) {
    homeshell::GreetCommand cmd;
    homeshell::CommandContext ctx;
    ctx.args = {"World"};
    
    auto status = cmd.execute(ctx);
    EXPECT_TRUE(status.isSuccess());
}
```

Add to `tests/CMakeLists.txt`:
```cmake
target_sources(homeshell_tests PRIVATE
    test_greet_command.cpp
)
```

## Command Interface

All commands must implement `ICommand`:

```cpp
class ICommand {
public:
    virtual ~ICommand() = default;

    // Command name (e.g., "ls", "cd")
    virtual std::string getName() const = 0;

    // Short description
    virtual std::string getDescription() const = 0;

    // Sync or Async
    virtual CommandType getType() const = 0;

    // Main execution logic
    virtual Status execute(const CommandContext& context) = 0;

    // Optional: supports cancellation?
    virtual bool supportsCancellation() const { return false; }

    // Optional: cancel command
    virtual void cancel() {}
};
```

## Command Context

The `CommandContext` struct provides:

```cpp
struct CommandContext {
    std::vector<std::string> args;        // Command arguments
    bool use_colors = true;               // Terminal supports colors
    Shell* shell = nullptr;               // Shell instance
    std::string std_out;                  // Stdout redirection
    std::string std_err;                  // Stderr redirection
    RedirectionMode stdout_mode;          // Overwrite/Append
    RedirectionMode stderr_mode;          // Overwrite/Append
};
```

## Return Status

Use `Status` for success/error:

```cpp
// Success
return Status::ok();

// Error with message
return Status::error("File not found");

// Check status
if (status.isSuccess()) { /* ... */ }
if (!status.isOk()) { /* ... */ }

// Get error message
std::string msg = status.message;
```

## Command Types

### Synchronous Commands

Most commands are synchronous:

```cpp
CommandType getType() const override {
    return CommandType::Synchronous;
}
```

### Asynchronous Commands

For long-running operations:

```cpp
class LongCommand : public ICommand {
public:
    CommandType getType() const override {
        return CommandType::Asynchronous;
    }

    bool supportsCancellation() const override {
        return true;
    }

    void cancel() override {
        cancelled_.store(true);
    }

    Status execute(const CommandContext& context) override {
        while (!cancelled_.load()) {
            // Do work
            std::this_thread::sleep_for(std::chrono::seconds(1));
        }
        return Status::ok();
    }

private:
    std::atomic<bool> cancelled_{false};
};
```

## Accessing Shell Features

### Virtual Filesystem

```cpp
#include <homeshell/VirtualFilesystem.hpp>

auto& vfs = VirtualFilesystem::getInstance();

// Check existence
if (vfs.exists(path)) { /* ... */ }

// Read file
std::string content = vfs.read(path);

// Write file
vfs.write(path, content);

// List directory
auto files = vfs.list(path);
```

### Output Redirection

Commands automatically support output redirection. Just use `fmt::print()`:

```cpp
Status execute(const CommandContext& context) override {
    fmt::print("This goes to stdout\n");
    fmt::print(stderr, "This goes to stderr\n");
    return Status::ok();
}

// User can redirect:
// mycommand > output.txt
// mycommand 2> errors.txt
```

### Color Output

Use `fmt` color support:

```cpp
#include <fmt/color.h>

// Colored output
fmt::print(fg(fmt::color::red), "Error!\n");
fmt::print(fg(fmt::color::green), "Success!\n");
fmt::print(fg(fmt::color::yellow), "Warning\n");

// Check if colors enabled
if (context.use_colors) {
    fmt::print(fg(fmt::color::blue), "Colored\n");
} else {
    fmt::print("Plain\n");
}
```

## Best Practices

1. **Use Doxygen Comments**
   - Document public methods
   - Include usage examples
   - Explain parameters

2. **Handle Errors Gracefully**
   ```cpp
   if (args.empty()) {
       fmt::print(fg(fmt::color::red), "Error: No arguments\n");
       fmt::print("Usage: mycommand <arg>\n");
       return Status::error("No arguments");
   }
   ```

3. **Support --help**
   ```cpp
   if (!context.args.empty() && context.args[0] == "--help") {
       showHelp();
       return Status::ok();
   }
   ```

4. **Respect Color Settings**
   ```cpp
   if (context.use_colors) {
       // Use colors
   } else {
       // Plain output
   }
   ```

5. **Write Tests**
   - Test success cases
   - Test error cases
   - Test edge cases

6. **Format Code**
   ```bash
   make format
   ```

## Complete Example

See `include/homeshell/commands/` for examples:
- **Simple:** `VersionCommand.hpp`
- **File I/O:** `CatCommand.hpp`
- **Complex:** `FindCommand.hpp`
- **Async:** `PingCommand.hpp`

## Building and Testing

```bash
# Build
cd build
cmake ..
make -j$(nproc)

# Run tests
make test

# Test your command
./homeshell-linux
homeshell> greet
Hello, User! 👋

homeshell> greet World
Hello, World! 👋
```

## See Also

- [Development Guide](Development-Guide) - Build system, testing, CI/CD
- [Architecture](Architecture) - System design
- [API Documentation](https://fairlight1337.github.io/homeshell/docs/) - C++ API reference

---

**Build something cool?** [Share it](https://github.com/fairlight1337/homeshell/discussions)!
