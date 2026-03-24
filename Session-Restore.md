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
