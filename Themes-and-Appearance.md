# Themes and Appearance

## Dark and Light Mode

FerrisPad supports three theme modes (configurable in `File > Settings`):

- **Light** — bright interface
- **Dark** — dark interface
- **System Default** — follows your OS setting (GNOME/GTK on Linux, Registry on Windows, AppleInterfaceStyle on macOS)

## Syntax Themes

FerrisPad includes 7 syntax highlighting themes:

| Theme | Style |
|-------|-------|
| Base16 Ocean Dark | Dark blue tones (default dark) |
| Base16 Ocean Light | Light blue tones (default light) |
| Base16 Eighties Dark | Warm retro dark palette |
| Base16 Mocha Dark | Brown/coffee dark tones |
| Solarized Dark | Ethan Schoonover's dark palette |
| Solarized Light | Ethan Schoonover's light palette |
| Inspired GitHub | GitHub-style light theme |

You can choose **independent themes for light and dark modes** — switching mode also switches the syntax theme.

## Syntax Highlighting

FerrisPad supports syntax highlighting for over 50 languages out of the box (Rust, Python, JavaScript, TypeScript, Markdown, JSON, YAML, TOML, HTML, CSS, and many more).

- Toggle on/off via `View > Highlighting` or in `File > Settings`
- Non-blocking: large files are highlighted in 2,000-line chunks so the UI stays responsive
- Sparse checkpoints every 128 lines for efficient incremental re-highlighting

## Fonts

Three monospace font options:
- Screen Bold
- Courier (default)
- Helvetica Mono

Font size is configurable (default: 16pt).

## Line Numbers and Word Wrap

Both are toggleable via `View` menu or `File > Settings`. Line numbers have an auto-sizing gutter that adjusts to the document length.

## Platform Titlebar Theming

FerrisPad automatically colors the window titlebar to match your active syntax theme:

- **Windows 11+** — Caption color and title text color follow the syntax theme via DWM attributes.
- **macOS** — Transparent titlebar with a custom centered title label in the theme foreground color.
- **Linux** — Titlebar appearance depends on your desktop environment/window manager and is not customizable by the application.

All dialogs (Settings, About, Plugin Manager, Update, etc.) also inherit the themed titlebar and icon.

## View Toggle vs Settings

Changes made from the `View` menu (line numbers, word wrap, syntax highlighting) are **temporary** — they apply immediately but are lost when FerrisPad is restarted. To make changes permanent, use `File > Settings` instead.
