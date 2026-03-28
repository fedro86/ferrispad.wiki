# Tabs and Groups

FerrisPad supports multi-file editing with draggable tabs and colored tab groups.

## Basic Tab Operations

| Action | How |
|--------|-----|
| New tab | Click `+` button or `Ctrl+T` |
| Open file | `Ctrl+O` |
| Close tab | Click `x` on tab, middle-click, or `Ctrl+W` |
| Switch tabs | Click tab, `Ctrl+Tab` (next), `Ctrl+Shift+Tab` (previous) |
| Reorder tabs | Drag a tab to the left/right edge of another tab |

When multiple open files share the same name (e.g. two `mod.rs` files), FerrisPad automatically shows the parent directory to disambiguate them.

## Tab Groups

Groups let you organize related tabs under a colored label.

### Creating Groups

- **Right-click** a tab and select "Create Group"
- **Drag** a tab onto the center of another tab to group them together
- Choose from 7 colors: Red, Orange, Yellow, Green, Blue, Purple, Grey

### Managing Groups

- **Click** a group label to collapse/expand the group into a compact chip (switching to a tab inside a collapsed group auto-expands it)
- **Drag** a collapsed group chip to reorder the entire group
- **Right-click** a group label to rename, recolor, ungroup, or close the group
- Groups are preserved across session restores

### Drag and Drop Rules

- **Drag to center** of a tab → add to that tab's group
- **Drag to edge** of a tab → reorder (insert before/after)
- **Drag collapsed chip** → move the entire group
