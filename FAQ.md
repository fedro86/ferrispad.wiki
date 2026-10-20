# FAQ

## General

**Q: Is FerrisPad free?**
A: Yes. FerrisPad is open source under the MIT license. No paid tiers, no feature gating.

**Q: Does FerrisPad collect any data?**
A: No. Zero telemetry, zero tracking, zero personal data. The only network request is an optional update check to GitHub once per 24 hours, which can be disabled in Settings.

**Q: What platforms are supported?**
A: Prebuilt builds: Linux x86_64 (`.deb`, Flatpak from FlatPark, standalone binary), Linux ARM64 (`.deb`, Flatpak from FlatPark, standalone binary), macOS (Intel + Apple Silicon), and Windows (x86_64). The Linux builds need glibc 2.39 or newer; on older systems, build from source (see [[Getting Started]]).

**Q: Why FLTK instead of Electron/GTK/Qt?**
A: FLTK is fast, lightweight, and compiles into the binary. No runtime dependencies, no framework overhead. FerrisPad opens instantly and uses minimal memory.

## Editing

**Q: Does FerrisPad support multi-cursor editing?**
A: Not currently. FerrisPad focuses on reliability and simplicity over advanced editing features.

**Q: Does FerrisPad support regex in Find/Replace?**
A: Yes. Tick **Use regex** in Find or Find & Replace. Replacements support capture references (`$1`, `${name}`). Case-insensitive regex search folds ASCII letters only. See [[Commands and Shortcuts]].

**Q: How does FerrisPad handle very large files?**
A: Files over 50 MB show a warning, files over 150 MB open read-only, and files over ~1.8 GB use tail mode. Syntax highlighting uses chunked processing so the UI stays responsive. See [[Large Files]] for details.

## Plugins

**Q: What language are plugins written in?**
A: Lua 5.4, statically linked into FerrisPad. No external Lua installation needed.

**Q: Can plugins access any file on my system?**
A: No. Plugins are sandboxed to the project root directory. Path traversal attempts are blocked.

**Q: Can plugins run arbitrary commands?**
A: Only commands listed in the plugin's manifest (`plugin.toml`), and only after you explicitly approve them. FerrisPad will prompt you the first time a plugin tries to run a new command.

**Q: Where are plugins installed?**
A: `~/.config/ferrispad/plugins/` on Linux/macOS.

**Q: Can I write my own plugin?**
A: Yes! See the [Plugin Development Guide](https://github.com/fedro86/ferrispad-plugins/wiki) for the full API reference and a step-by-step tutorial.

## Troubleshooting

**Q: FerrisPad won't open on macOS**
A: Run `xattr -cr /Applications/FerrisPad.app` in Terminal, or go to System Settings > Privacy & Security > Click "Open Anyway".

**Q: Windows Defender quarantined FerrisPad**
A: Add an exclusion for the FerrisPad folder in Windows Security > Virus & threat protection > Exclusions. FerrisPad is safe — the source code is fully auditable on GitHub.

**Q: My session wasn't restored**
A: Check that session restore is enabled in `File > Settings`. If set to "Off", no session data is saved. If set to "Saved Files Only", unsaved tabs are not restored.
