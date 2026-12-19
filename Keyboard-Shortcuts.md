**English** · [Español](Keyboard-Shortcuts-es)

# Keyboard Shortcuts

CyberTray has one factory global hotkey plus hotkeys you record for individual shortcuts. The shelf, grid and tray flyout also respond to fixed navigation keys, while dialogs share the usual **Esc** and **Tab** behavior. See [Settings](Settings) to change the shelf hotkey and [Shortcut Launcher](Shortcut-Launcher) to assign per-shortcut hotkeys.

Press **Ctrl+/** or choose **Help > Keyboard shortcuts** in the More menu, or in the tray menu, to open the built-in reference sheet. It shows the fixed combinations and your current global hotkeys, with search and the usual modal close controls.

![Keyboard shortcuts sheet with grouped shortcuts and search field](images/wiki-shortcuts-modal-en.png)

**Window shortcuts use one modifier plus a key.** **Shift+Tab** moves focus backwards in dialogs, as in any Windows app; the shelf hotkey works from any app, so it is the one that can use two modifiers.

## Global shortcuts

| Shortcut | Action |
| --- | --- |
| **Alt+Shift+T** | Factory default: show or hide the shelf. Configurable; clearing it disables the hotkey and leaves tray controls available. |
| **Per-shortcut hotkey** | No factory value. Launch a specific shortcut from anywhere after recording its combination in [Shortcut Launcher](Shortcut-Launcher). |

- The shelf hotkey recorder requires at least one modifier; the per-shortcut recorder accepts any combination you press.
- Electron normalizes `Meta` to Super and `Ctrl` to CommandOrControl when registering a global hotkey.

## Shortcut grid and folders

| Shortcut | Action |
| --- | --- |
| **Arrow keys** | Move focus by one item, or by one row with Up/Down in the grid. |
| **Home** / **End** | Jump to the first / last item. |
| **Enter** / **Space** | Launch the focused shortcut or open the focused folder tile. |
| **Delete** / **Backspace** | Delete the focused shortcut after confirmation. |
| **Letters** | Type-ahead jump to a shortcut whose name starts with the typed prefix. |
| **Esc** / **Down** from the search box | Move focus into the grid. |

- Type-ahead uses an 800 ms buffer and applies to the grid only, not to the search box.

## Selection and tray flyout

| Shortcut | Action |
| --- | --- |
| **Ctrl+A** / **Cmd+A** | Select all visible shortcuts. |
| **Esc** | Leave selection mode. |
| **Delete** / **Backspace** | Delete all selected shortcuts. |
| **1**–**9**, **0** | Launch the matching recent shortcut while the "View all recent" flyout is open. |
| **Up** / **Down** | Move focus between buttons in the flyout. |
| **Left** / **Right** | Open or close the side flyout. |
| **Enter** / **Space** | Activate the focused flyout button. |
| **Esc** | Close the flyout; if none is open, hide the tray card. |

- The numeric recent keys are DOM handlers gated on the flyout being open, not system-wide accelerators.

## Dialogs and panels

| Shortcut | Action |
| --- | --- |
| **Esc** | Close dialogs, menus and panels. |
| **Tab** / **Shift+Tab** | Move focus inside dialogs. |
| **Ctrl+/** | Open the keyboard shortcuts sheet. |
| **Ctrl+F** | Focus the search field in Settings. |

- Corner hotspots are cursor-dwell gestures rather than keys, and the Process Matrix uses pointer controls only. See [Hotspots](Hotspots).
