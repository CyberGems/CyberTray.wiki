**English** · [Español](System-Tray-es)

# System Tray

CyberTray is the suite's tray launcher, so its own tray icon controls the shelf. Left-clicking the icon (or pressing the global hotkey, `Alt+Shift+T` by default) shows or hides the shelf; right-clicking opens the app menu.

The icon tooltip follows the suite format: it shows `CyberTray · Alt+Shift+T` with the current global hotkey, or just `CyberTray` when no hotkey is set. The version appears only in the menu header, never in the tooltip.

---

## Main Card

| Item | Action |
|---|---|
| **Header** | CyberTray logo, name and version. Clicking it opens **About CyberTray**. |
| **Status row** | `Shelf visible` or `Shelf hidden`. |
| **Show CyberTray / Hide CyberTray** | Shows or hides the shelf. The global hotkey is shown next to it. |
| **New shortcut...** | Adds a shortcut to the shelf. |
| **Settings...** | Opens the settings panel. |

---

## Recent Shortcuts

| Item | Action |
|---|---|
| **Recent Shortcuts** | A section label followed by the four most recently launched shortcuts. Selecting one launches it again. |
| **No recent shortcuts** | Shown when the history is empty. |
| **View all recent (n)** | Appears when there are more than four. It opens a flyout with up to ten entries, numbered `1`–`9` and `0` as accelerators, and the full path or target in a tooltip. |

![Tray menu with the recent shortcuts flyout open](images/wiki-tray-flyout-en.png)

*The tray menu with the recent-shortcuts flyout open: entries numbered 1 to 6 with their icons, plus the "View all recent" trigger.*

---

## Help

The Help submenu lists the standard suite rows in this fixed order:

| Item | Action |
|---|---|
| **Keyboard shortcuts** | Opens the keyboard shortcuts sheet. |
| **Online documentation** | Opens the CyberTray wiki. |
| **FAQ** | Opens the wiki FAQ. |
| **Changelog** | Opens the changelog in the repository. |
| **Report an issue** | Opens the repository issue tracker. |
| **Copy diagnostic info** | Copies the diagnostic block (app version, Electron, Chrome, Node, OS, portable flag, locale and config path) to the clipboard. |
| **Star on GitHub** | Stars the CyberTray repository on GitHub. |
| **Official website** | Opens cybergems.org. |
| **Donate** | Opens the donation section of the repository. |
| **Keep visible in tray...** | Shows the tip that keeps CyberTray visible in the Windows tray. |
| **Check for updates...** | Opens the About panel and looks for a new release. |
| **About CyberTray...** | Opens the About panel. |

The Help submenu inside the shelf's More menu uses the same order and labels and opens as a side flyout. There, `Donate` is the first row of the More menu itself and is not repeated inside Help.

`Exit` closes CyberTray and removes the icon from the tray.

---

## Related Behaviour

- **Global hotkey** (`Alt+Shift+T` by default) toggles the shelf from anywhere. See [Installation and Setup](Installation-and-Setup).
- **Hotspots** can also open the shelf by dwelling the cursor in a screen corner. See [Hotspots](Hotspots).
- **Follow cursor** or a pinned display decides which monitor the shelf opens on. See [Appearance](Appearance).
- The menu follows the shelf language, so its labels match the rest of the app in all six languages.
