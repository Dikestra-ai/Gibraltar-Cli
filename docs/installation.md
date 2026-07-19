# Installation

## Pre-built Binaries (recommended)

Download the latest release for your platform from the [releases page](https://github.com/Gibraltar-ai/Gibraltar-Cli/releases):

| Platform | File |
|----------|------|
| Linux x86_64 | `gibraltar-cli-linux-x86_64` |
| macOS ARM64 | `gibraltar-cli-macos-aarch64` |
| Windows x86_64 | `gibraltar-cli-windows-x86_64.exe` |

```bash
# Linux / macOS
chmod +x gibraltar-cli-linux-x86_64
mv gibraltar-cli-linux-x86_64 ~/.local/bin/gibraltar-cli

# Verify
gibraltar-cli --version
```

## From Source

Requires Rust 1.80+.

```bash
git clone https://github.com/Gibraltar-ai/Gibraltar-Cli
cd Gibraltar-Cli
cargo install --path .
```

## Verify Installation

```bash
gibraltar-cli --version
gibraltar-cli --help
```
