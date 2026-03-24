# Official Plugins

FerrisPad ships with 5 official plugins, all cryptographically signed and verified on install.

## Python Lint

**Version:** 2.7.0

Integrates [ruff](https://github.com/astral-sh/ruff) and [pyright](https://github.com/microsoft/pyright) for Python linting.

**Features:**
- Automatic virtual environment detection (activates the project's venv)
- Lint-on-save toggle
- Configurable rule selection with dropdown presets
- Diagnostics displayed in the editor with line annotations

**Settings:**
| Key | Type | Default | Description |
|-----|------|---------|-------------|
| `lint_on_save` | boolean | true | Run linting automatically after saving |
| `ruff_select` | choice | default | Ruff rule preset (Default / All / Custom) |

**Requirements:** `ruff` and/or `pyright` must be installed and available on PATH.

---

## Rust Lint

**Version:** 1.5.0

Integrates `cargo clippy` and `cargo build` for Rust diagnostics.

**Features:**
- Individual toggles for clippy and cargo build
- Lint-on-save option
- Configurable arguments with dropdown presets
- Diagnostics with error/warning/info levels

**Settings:**
| Key | Type | Default | Description |
|-----|------|---------|-------------|
| `lint_on_save` | boolean | true | Run checks after saving |
| `enable_clippy` | boolean | true | Enable clippy checks |
| `enable_build` | boolean | true | Enable cargo build checks |

**Requirements:** Rust toolchain with `cargo` on PATH.

---

## File Explorer

**Version:** 0.5.1

A tree view file browser panel with git integration.

**Features:**
- Navigate project files in a sidebar tree view
- Git status indicators (colors for modified, added, untracked, conflict files)
- Context menus: create file/folder, rename, delete
- Toggle hidden files visibility
- Click to open files in new tabs

**Settings:**
| Key | Type | Default | Description |
|-----|------|---------|-------------|
| `show_hidden_files` | boolean | false | Show dotfiles and hidden directories |

**Shortcut:** `Ctrl+Shift+E` to toggle the file explorer.

---

## YAML/JSON Viewer

**Version:** 1.0.1

Displays YAML and JSON files as a collapsible tree.

**Features:**
- Hierarchical tree view with expandable/collapsible nodes
- Search filtering to find keys/values
- Copy value to clipboard
- Copy full key path to clipboard (e.g., `root.nested.key`)

---

## Git Diff

**Version:** 1.1.0

Shows git changes in a side-by-side split view.

**Features:**
- Side-by-side diff with the last committed version
- Intraline highlighting (character-level changes within modified lines)
- Revert button to discard changes
- Color-coded: green for additions, red for removals
