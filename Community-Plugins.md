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

Community plugins are pinned to specific git tags with SHA-256 checksums to ensure integrity. When you install a community plugin, FerrisPad verifies the checksums of `init.lua` and `plugin.toml` against the registry. Static source analysis is also performed to detect suspicious patterns.

## Security Review

Every community plugin undergoes a mandatory security review before being listed. If a plugin is found to represent a security threat, it is removed from the registry. Removed plugins can still be installed manually by pasting their GitHub URL in the Plugin Manager.

See [[Plugin Introduction]] for more details on the trust model.

## Creating a Community Plugin

If you want to publish your own plugin, see the [Plugin Development Guide](https://github.com/fedro86/ferrispad-plugins/wiki) and the [community plugin publishing instructions](https://github.com/fedro86/ferrispad-plugins/wiki/Publishing-Community-Plugins).
