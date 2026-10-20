# Getting Started

## Installation

### Pre-Built Binaries

Visit [www.ferrispad.com](https://www.ferrispad.com) to download ready-to-use binaries:

- **Linux** — `.deb` package (Ubuntu/Debian), a Flatpak from FlatPark (other distributions), or a standalone binary; x86_64 and ARM64
- **macOS** — Universal `.dmg` (Intel + Apple Silicon)
- **Windows** — Portable `.zip` archive

All builds are on the [GitHub releases page](https://github.com/fedro86/ferrispad/releases/latest). Release file names carry the version (for example `FerrisPad-v0.9.7-ubuntu-amd64.deb`).

### Quick Install (Ubuntu/Debian)

```bash
VER=$(curl -s https://api.github.com/repos/fedro86/ferrispad/releases/latest | grep -oP '"tag_name": "\K[^"]+')
wget "https://github.com/fedro86/ferrispad/releases/download/$VER/FerrisPad-v$VER-ubuntu-amd64.deb"
sudo apt install "./FerrisPad-v$VER-ubuntu-amd64.deb"
FerrisPad
```

### Flatpak (Fedora, Arch, openSUSE and other distributions)

FerrisPad is on [FlatPark](https://flatpark.org/apps/com.ferrispad.FerrisPad/), a Flatpak remote. The package installs the official release binary and updates with `flatpak update`:

```bash
flatpak remote-add --if-not-exists flatpark https://dl.flatpark.org/flatpark.flatpakrepo
flatpak install flatpark com.ferrispad.FerrisPad
flatpak run com.ferrispad.FerrisPad
```

Inside the Flatpak, FerrisPad can open and save files in your home folder. For files elsewhere (`/etc`, mounted drives): `flatpak override --user --filesystem=host com.ferrispad.FerrisPad`.

### Standalone Binary (any Linux)

Download `FerrisPad-v<version>-linux-amd64` from the releases page, make it executable (`chmod +x`) and run it. It needs the usual desktop libraries (X11 or Wayland, Pango, Cairo), which every desktop distribution ships.

### Linux on ARM64

Since 0.9.8 every release has ARM64 Linux builds (Raspberry Pi, Armbian, ARM laptops): `FerrisPad-v<version>-ubuntu-arm64.deb` and the standalone `FerrisPad-v<version>-linux-arm64`. The in-app updater installs ARM64 updates on ARM64, and the FlatPark Flatpak is available for ARM64 too. On macOS, the Universal `.dmg` runs natively on Apple Silicon.

### Older Linux systems

The Linux builds need glibc 2.39 or newer (Ubuntu 24.04, Debian 13, Fedora 40 and later). On Debian 12, bookworm-based Raspberry Pi OS and other older systems, build from source as below.

### Build from Source

Prerequisites: Rust (latest stable)

```bash
git clone https://github.com/fedro86/ferrispad
cd ferrispad
cargo build --release
./target/release/FerrisPad
```

For Linux build dependencies and detailed instructions, see the [BUILD_GUIDE](https://github.com/fedro86/ferrispad/blob/master/docs/guides/BUILD_GUIDE.md).

## Command-Line Usage

```
FerrisPad [OPTIONS] [FILE...]
```

| Option | Description |
|--------|-------------|
| `-h`, `--help` | Print help and exit |
| `-v`, `--version` | Print version and exit |
| `-l`, `--line <N>` | Go to line N after opening (applies to the last file) |
| `-n`, `--new` | Open a new empty tab |

**Examples:**

```bash
FerrisPad file1.txt file2.txt     # Open multiple files as tabs
FerrisPad --line 42 main.rs       # Open file and jump to line 42
FerrisPad .                       # Open with current directory as project
FerrisPad notes.txt               # A file that doesn't exist yet opens as an empty tab; it is created on first save
```

## First Launch

When no tabs are open, FerrisPad shows a **Start Page** with quick actions (new file, open file, recent files) alongside a changelog card so you can see what's new at a glance. The Start Page disappears as soon as you open or create a tab.

Quick orientation:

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
