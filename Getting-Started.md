# Getting Started

## Installation

### Pre-Built Binaries

Visit [www.ferrispad.com](https://www.ferrispad.com) to download ready-to-use binaries:

- **Linux** — `.deb` package (Ubuntu/Debian)
- **macOS** — Universal `.dmg` (Intel + Apple Silicon)
- **Windows** — Portable `.zip` archive

### Quick Install (Linux/Ubuntu)

```bash
wget https://github.com/fedro86/ferrispad/releases/latest/download/FerrisPad-ubuntu-amd64.deb
sudo dpkg -i FerrisPad-ubuntu-amd64.deb
FerrisPad
```

### Build from Source

Prerequisites: Rust (latest stable)

```bash
git clone https://github.com/fedro86/ferrispad
cd ferrispad
cargo build --release
./target/release/FerrisPad
```

For Linux build dependencies and detailed instructions, see the [BUILD_GUIDE](https://github.com/fedro86/ferrispad/blob/master/docs/guides/BUILD_GUIDE.md).

## First Launch

FerrisPad opens instantly with a blank document. Here's a quick orientation:

1. **Open files** with `Ctrl+O` or drag files onto the window
2. **Create new tabs** with the `+` button in the tab bar or `Ctrl+T`
3. **Access settings** via `File > Settings` to configure theme, fonts, and session restore
4. **Install plugins** via `Plugins > Plugin Manager` to add linting, file explorer, and more

## Platform Notes

### Windows

You may see a "Windows protected your PC" warning on first launch. Click "More info" then "Run anyway". FerrisPad is safe — the source code is fully auditable on GitHub.

### macOS

If macOS blocks the app, run:
```bash
xattr -cr /Applications/FerrisPad.app
```

Or go to System Settings > Privacy & Security > Click "Open Anyway".
