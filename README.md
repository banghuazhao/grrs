# grrs - A Rust CLI Tool

A command-line tool built in Rust that searches for patterns in files, inspired by the classic `grep` command. This project was built step-by-step following the [Rust CLI Book](https://rust-cli.github.io/book/index.html).

## 🚀 Features

- **Pattern Search**: Search for text patterns in files
- **Command Line Interface**: Easy-to-use CLI with argument parsing
- **Error Handling**: Robust error reporting with context
- **Testing**: Comprehensive test coverage
- **Cross-platform**: Works on Windows, macOS, and Linux

## 📦 Installation

### Prerequisites

- [Rust](https://rustup.rs/) (1.70 or later)
- Cargo (comes with Rust)

### Build from Source

```bash
# Clone the repository
git clone <your-repo-url>
cd grrs

# Build the project
cargo build --release

# Install globally (optional)
cargo install --path .
```

## 🎯 Usage

### Basic Usage

```bash
# Search for a pattern in a file
grrs "pattern" path/to/file.txt

# Example: Search for "hello" in example.txt
grrs "hello" example.txt
```

### Command Line Arguments

- `pattern`: The text pattern to search for (required)
- `path`: The file path to search in (required)

### Examples

```bash
# Search for "error" in log files
grrs "error" logs/app.log

# Search for "TODO" in source code
grrs "TODO" src/main.rs

# Search for "warning" in multiple files
grrs "warning" *.log
```

## 🏗️ Project Structure

```
grrs/
├── Cargo.toml          # Project configuration and dependencies
├── src/
│   ├── main.rs         # Binary entry point (CLI interface)
│   └── lib.rs          # Library code (core functionality)
└── README.md           # This file
```

### Key Components

- **`src/main.rs`**: Handles CLI argument parsing and orchestration
- **`src/lib.rs`**: Contains the core `find_matches` function
- **`Cargo.toml`**: Defines dependencies and project metadata

## 🧪 Testing

Run the test suite:

```bash
# Run all tests
cargo test

# Run tests with output
cargo test -- --nocapture

# Run specific test
cargo test find_a_match
```

### Test Coverage

The project includes:
- Unit tests for the `find_matches` function
- Integration tests for the CLI interface
- Error handling tests

## 🔧 Development

### Dependencies

- **clap**: Command-line argument parsing with derive macros
- **anyhow**: Error handling with context

### Key Rust Concepts Used

1. **Struct Derive Macros**: `#[derive(Parser)]` for CLI argument parsing
2. **Error Handling**: `Result<T, E>` with `anyhow` for context
3. **Traits**: `impl std::io::Write` for flexible output
4. **Ownership**: Proper use of references and borrowing
5. **Testing**: Unit and integration tests

### Building

```bash
# Development build
cargo build

# Release build (optimized)
cargo build --release

# Check for errors without building
cargo check
```

## 📚 Learning Journey

This project was built following the [Rust CLI Book](https://rust-cli.github.io/book/index.html) tutorial, covering:

1. **Project Setup**: Initializing a Rust project with Cargo
2. **Argument Parsing**: Using `clap` with derive macros
3. **File I/O**: Reading files and handling errors
4. **Error Handling**: Implementing robust error reporting
5. **Testing**: Writing comprehensive tests
6. **Output Flexibility**: Supporting different output destinations

### Key Learning Points

- **Rust Ownership System**: Understanding borrowing and references
- **Trait Bounds**: Using `impl std::io::Write` for flexibility
- **Error Propagation**: Using `?` operator and `anyhow`
- **CLI Design**: Creating user-friendly command-line interfaces
- **Testing Strategies**: Unit tests and integration tests

## 🤝 Contributing

1. Fork the repository
2. Create a feature branch (`git checkout -b feature/amazing-feature`)
3. Commit your changes (`git commit -m 'Add amazing feature'`)
4. Push to the branch (`git push origin feature/amazing-feature`)
5. Open a Pull Request

## 📄 License

This project is licensed under the MIT License - see the [LICENSE](LICENSE) file for details.

## 🙏 Acknowledgments

- [Rust CLI Book](https://rust-cli.github.io/book/index.html) - Excellent tutorial for building CLI applications in Rust
- [clap](https://github.com/clap-rs/clap) - Command line argument parsing library
- [anyhow](https://github.com/dtolnay/anyhow) - Error handling library

## 🔗 Related Links

- [Rust CLI Book](https://rust-cli.github.io/book/index.html) - The tutorial that inspired this project
- [Rust Book](https://doc.rust-lang.org/book/) - Official Rust documentation
- [Cargo Book](https://doc.rust-lang.org/cargo/) - Rust's package manager documentation

---

Built with ❤️ and Rust 