## Installation

`avail` can be installed by either:
- [installing a pre-built binary](#pre-built-binary)
- [building from source](#from-source)

### Pre-built binary

To install a pre-built binary, you can use the [install.sh](https://github.com/mufeez-amjad/avail/install.sh) script to install the binary from the latest release that is supported by your architecture and platform. The binary is installed to `$HOME/.local/bin`.

```bash
curl -fsSL https://raw.githubusercontent.com/mufeez-amjad/avail/install.sh | sh -
```

Alternatively, you may install the binary manually:
1. Download the binary for your architecture and platform in the latest [release](https://github.com/mufeez-amjad/avail/releases/latest).
2. Untar/unzip to your desired folder.
3. Ensuring that the folder is in your `$PATH` environment variable.

### From source

To build from source, you need to have Rust installed.

To install Rust:
```bash
# Install Rust
curl --proto '=https' --tlsv1.2 -sSf https://sh.rustup.rs | sh

# Add the Rust bin directory to your PATH
echo 'export PATH="$HOME/.cargo/bin:$PATH"' >> ~/.bashrc
source ~/.bashrc

# Test the installation
rustc --version
```

To build and install:
```bash
git clone https://github.com/mufeez-amjad/avail
cargo install --force --path ./avail
```

## Retrieving OAuth keys

`avail` needs to retrieve event data from your calendar(s) to determine availability. To do this, you need to specify your OAuth keys in `avail`'s config file: `$HOME/.avail/conf.toml`.