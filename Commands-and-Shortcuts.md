# Commands and Shortcuts

## All Default Shortcuts

| Shortcut | Action |
|----------|--------|
| **Files** | |
| Ctrl+T | New tab |
| Ctrl+O | Open file |
| Ctrl+S | Save |
| Ctrl+Shift+S | Save As |
| Ctrl+W | Close active tab |
| Ctrl+Q | Quit |
| **Editing** | |
| Ctrl+Z | Undo |
| Ctrl+Shift+Z | Redo |
| Ctrl+X | Cut |
| Ctrl+C | Copy |
| Ctrl+V | Paste |
| Ctrl+A | Select All |
| **Search** | |
| Ctrl+F | Find |
| Ctrl+H | Find & Replace |
| Ctrl+G | Go to Line |
| **Tabs** | |
| Ctrl+Tab | Next tab |
| Ctrl+Shift+Tab | Previous tab |
| Ctrl+Page Down | Next tab (alternative) |
| Ctrl+Page Up | Previous tab (alternative) |
| **File Reload** | |
| Ctrl+R | Reload current file from disk |
| Ctrl+Shift+R | Reload all open files from disk |
| **Features** | |
| Ctrl+M | Markdown preview in browser |
| Ctrl+Shift+L | Run all plugin checks |

## Find

`Ctrl+F` opens the find dialog.

- Forward search from the current cursor position
- Case-sensitive toggle
- **Regex** toggle — interpret the pattern as a regular expression (Rust `regex` syntax). Invalid patterns surface a themed error inline.
- Wrap around — continues from the beginning when the end is reached
- Matching text is highlighted and scrolled into view

## Find & Replace

`Ctrl+H` opens the replace dialog.

- **Replace** — replaces the current match and finds the next one
- **Replace All** — replaces every occurrence (shows count)
- Same case-sensitive and **regex** toggles as Find. In regex mode, replacement strings support capture references (e.g. `$1`, `$name`).

## Go to Line

`Ctrl+G` — enter a line number to jump directly to it.

## Customizing Shortcuts

Open `Edit > Key Shortcuts...` to view and rebind any shortcut.

- Supports modifiers: Ctrl, Shift, Alt
- Supports keys: letters, numbers, F1-F12, Tab, Backspace, Delete, Insert, Home, End, PageUp, PageDown, arrows
- Plugin menu actions can also have custom shortcuts
- Custom shortcuts persist across sessions
- Some reserved shortcuts cannot be overridden by plugins
