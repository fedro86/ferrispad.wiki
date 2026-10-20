# Updates

FerrisPad includes a built-in update checker that respects the zero-telemetry philosophy — it checks GitHub once, silently, and stops.

## How It Works

- On launch, FerrisPad checks the latest GitHub release (once per 24 hours)
- If a new version is available, a subtle banner appears at the top of the window
- No data is sent to any server — the check is a simple GitHub API read
- The check can be fully disabled in Settings

## Update Channels

| Channel | Description |
|---------|-------------|
| **Stable** | Releases only (default) |
| **Beta** | Includes pre-release versions |

Configure in `File > Settings` under the Updates section.

## Settings

| Setting | Default | Description |
|---------|---------|-------------|
| Auto-check for updates | On | Check GitHub on launch (once per 24 hours) |
| Update channel | Stable | Stable or Beta |

## Skip Version

If a new version is available but you don't want to update yet, you can dismiss the banner. The skipped version is remembered and won't trigger the banner again.

## Manual Check

`Help > Check for Updates` triggers an immediate check regardless of the 24-hour interval.

## Flatpak

When FerrisPad runs as a Flatpak, the built-in update checker is turned off: updates arrive through Flatpak (your software store or `flatpak update`). `Help > Check for Updates` says so instead of checking GitHub.

## Plugin Updates

Plugin updates are checked separately and independently from editor updates. The Plugin Manager shows available updates in the Installed tab.

## Privacy

- No telemetry, no tracking, no personal data collected
- The only network request is a read to the GitHub Releases API
- Fully optional — disable in Settings and FerrisPad never contacts the network
