# Roadmap

FerrisPad development is guided by the [[Philosophy]]. Features that violate the core principles (0% CPU idle, event-driven, single binary, zero telemetry) will not be accepted.

## Current Focus (v0.9.x)

### Plugin Ecosystem Maturity
- Browser-style permission system for granular control
- Optional explicit tool paths for secure binary resolution
- Plugin development documentation ("The Book")

### Code Quality
- cargo audit / cargo deny and CodeQL in CI
- Dead code cleanup

## Completed

### v0.9.7
- Escape in the editor no longer hides or closes the main window

### v0.9.6
- Security audit fixes: plugin sandbox (isolated per-plugin Lua environments, file and command restrictions, instruction/memory/time limits), terminal memory-safety and escape-sequence hardening, plugin registry path sanitising and download size caps
- TLS stack upgrade (`ureq` 3.4 with `rustls` 0.23 on `ring`), HTTPS-only redirects
- Ctrl+letter shortcuts follow the typed letter with mismatched keyboard layouts
- Cancel button for large-file loading
- Live theme preview in Settings; themed popups and fallback file chooser
- Regex find fixes (`^`/`$`/`\b` anchors, empty matches, Find Next/Prev switching); ASCII-only regex case folding
- Opening a missing path from the command line creates the file on first save
- Flatpak support: the in-app updater turns itself off inside a Flatpak
- CI quality gates (fmt, clippy, tests) on pushes to master and on every pull request; pre-commit hooks; Dependabot

### v0.9.5
- Font picker for any installed system font
- Regex search and replace
- Start page with quick actions and a changelog card
- Named sessions with a Session Picker
- MCP diff tools (`show_diff`, `preview_edit`, `reload_file`) for reviewing agent edits
- Improved terminal input and clipboard paste

### v0.9.4
- Windows titlebar theming (caption color from syntax theme, Windows 11+)
- macOS theme-aware titlebar with custom centered title
- Consistent dialog theming across all 14 dialogs
- Read-only viewer "Open (editable)" button
- Tail/chunk edits saved back to correct position in the original file
- Dependabot for automated dependency updates

### v0.9.4-rc.1
- Lazy-loading tree view with on-demand expansion
- Structured CLI argument parsing (`--help`, `--version`, `--line`, multi-file)
- Disambiguated tab names for same-named files
- File reload shortcuts (`Ctrl+R`, `Ctrl+Shift+R`) and focus-based external change detection
- Relative file path in status bar
- Graceful deleted file handling
- Hardened plugin sandbox (`terminal_view` and `_G` restrictions)
- Preview URL whitelist and Content Security Policy

### v0.9.3
- Community plugin support with three-tier trust model (Official, Community, Manual)
- Community plugin registry with pinned git tags and SHA-256 checksums
- Plugin Manager with search in all tabs (Installed, Official, Community)
- Terminal widget for plugins (PTY-backed, VTE parsing)
- MCP server integration
- Keyboard shortcut customization dialog

### v0.9.2
- Controller extraction from AppState (11 controllers)
- FileAction pattern for cross-cutting concerns
- Memory optimization (sparse checkpoints, chunked highlighting, buffer leak fix)

### v0.9.1
- Plugin system with Lua 5.4
- Widget API (tree view, split view)
- Hook system (11 event types)
- Plugin security sandbox
- Official plugins: Python Lint, Rust Lint, File Explorer, YAML/JSON Viewer, Git Diff

### Earlier
- Core editor with Find/Replace, session restore, tab groups
- Syntax highlighting for 50+ languages
- Dark/light mode with system detection
- Cross-platform support (Linux, macOS, Windows)
- In-app update checker

## Feature Requests

Have an idea? Open a discussion on [GitHub Discussions](https://github.com/fedro86/ferrispad/discussions).
