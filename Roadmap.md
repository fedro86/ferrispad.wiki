# Roadmap

FerrisPad development is guided by the [[Philosophy]]. Features that violate the core principles (0% CPU idle, event-driven, single binary, zero telemetry) will not be accepted.

## Current Focus (v0.9.x)

### Plugin Ecosystem Maturity
- Browser-style permission system for granular control
- Optional explicit tool paths for secure binary resolution
- Plugin development documentation ("The Book")

### Code Quality
- CI/CD: cargo audit, cargo deny, Dependabot, CodeQL
- Pre-commit hooks
- Dead code cleanup

## Completed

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
