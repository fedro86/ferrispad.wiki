# Community Plugins

Community plugins are developed by third-party contributors and listed in the [plugin registry](https://github.com/fedro86/ferrispad-plugins/blob/master/community-plugins.json).

## Available Community Plugins

### JavaScript Lint

ESLint integration for JavaScript and TypeScript files.

- **Repository:** [ferrispad-js-linter](https://github.com/fedro86/ferrispad-js-linter)
- **Requirements:** ESLint installed in the project or globally

## Installing Community Plugins

1. Open `Plugins > Plugin Manager`
2. Go to the **Community** tab
3. Browse or search for the plugin you want
4. Click **Install**

Community plugins are pinned to specific git tags with SHA-256 checksums to ensure integrity. When you install a community plugin, FerrisPad verifies the checksums of `init.lua` and `plugin.toml` against the registry.

## Trust Model

Community plugins are **not cryptographically signed** like official plugins. Instead, they rely on:

- **Pinned git tags** — each version points to an immutable tag in the plugin's repository
- **SHA-256 checksums** — the registry stores checksums for `init.lua` and `plugin.toml`
- **Source code review** — the plugin source is publicly available on GitHub

You should review a community plugin's source code before installing if you have concerns.

## Creating a Community Plugin

If you want to publish your own plugin, see the [Plugin Development Guide](https://github.com/fedro86/ferrispad-plugins/wiki) and the [community plugin publishing instructions](https://github.com/fedro86/ferrispad-plugins/wiki/Publishing-Community-Plugins).
