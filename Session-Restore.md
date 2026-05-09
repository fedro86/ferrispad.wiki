# Session Restore

FerrisPad can restore your editing session across restarts, crashes, and even forced kills.

## Restore Modes

Configure in `File > Settings`:

| Mode | What it restores |
|------|-----------------|
| **Off** | Nothing — fresh start every time |
| **Saved Files Only** | Only tabs with files saved on disk (paths, tab order, active tab) |
| **Full** | Everything including unsaved content, cursor positions, and tab groups |

## How It Works

- Sessions are **auto-saved every 30 seconds** in the background
- Session data is stored in `~/.local/share/ferrispad/session/`
- In Full mode, unsaved content is written to temporary files
- Each FerrisPad instance tracks its own session (multi-instance safe)

## What Gets Restored

- Open tabs and their order
- Active tab selection
- Tab groups (names, colors, membership)
- Cursor positions
- Unsaved content (Full mode only)
- Last open directory

## Named Sessions (Multi-Project)

You can keep separate sessions for different projects and switch between them without losing state.

- Open the **Session Picker** from `File > Sessions…`
- Pick an existing session, **switch** the current window to it, **open it in a new window**, or **create** a new named session
- Locked sessions (already in use by another running instance) cannot be opened twice — the picker indicates which sessions are locked
- Deleting a session removes its persisted tabs, cursor positions, and any unsaved-content scratch files
- Session names are sanitized to safe filenames automatically

Named sessions live alongside the default session under `~/.local/share/ferrispad/session/` so you can back them up or sync them with a dotfiles repo.
