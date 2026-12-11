**English** · [Español](Shortcut-Launcher-es)

# Shortcut Launcher

The **Shortcut Launcher** is the core of CyberTray, an animated shelf that slides out from your screen edge, giving you instant access to organized applications, files, and URLs.

---

## Adding Shortcuts

### Drag & Drop
Drag `.exe`, `.lnk`, or any file directly into the shelf to register it as a shortcut.

### Manual Registration
Use the **Add Shortcut** button to browse for an application or enter a URL manually.

---

## Shelf Toolbar

The toolbar at the top of the shelf keeps the everyday controls one click away:

- **Icon size** slider adjusts the grid.
- **View toggle** switches between grid and list without leaving the bar.
- **Watcher button** turns the new-item watcher on or off (it glows green while active); the full controls stay in Settings.
- **Import button** opens Windows Import & Sync directly.

### Search and the type filter

The search field sits in the content header, on the same row as the folder path it filters, and focuses with a sweeping underline. Beside it, the **type filter** narrows the grid to one kind of destination:

- Programs, Microsoft Store apps, Steam games, links, scripts, and files or folders.
- Each option reports how many shortcuts of that kind exist inside the folder and the search you have open, not in the whole library.
- The kind is derived from the destination and never stored, so an existing library classifies itself without a migration.

---

## Windows Import & Sync

CyberTray can read the shortcuts Windows already has and bring them into the shelf:

- **Sources**: Desktop, Start menu, any custom folder, and Microsoft Store apps.
- **Review before importing**: pick the source, the destination folder, and which items to keep. Nothing enters the library until you confirm.
- **Later syncs are additive**: new items are added and changed targets are updated, while your folders, names, icons, hotkeys, favorites and usage stats stay exactly as you left them.
- **Nothing is deleted for you**: shortcuts that disappear from disk are reported, never removed automatically.
- **Undo**: the last import can be reverted in one click, either from the import panel or right from the success toast that appears after applying.

### Icons and Steam games

- Imported shortcuts render the **real application logo at full resolution** (up to 256 px), without the shortcut arrow. Microsoft Store apps take their logo from the app's own manifest, so tiles stay sharp at any icon size.
- Shortcuts that genuinely have no icon draw a **vector glyph** instead of a generic Windows placeholder.
- **Steam shortcuts resolve to the real game executable**: the subtitle shows the game's path instead of an opaque `steam://` string, and you can open the game's folder from the shortcut. Launchers kept in subfolders are found too. Games that are not installed keep the original Steam entry and still launch through Steam.
- **Desktop shortcuts of Store apps resolve to the app id**: a `.lnk` that points into `C:\Program Files\WindowsApps` carries the package identity inside the file, so CyberTray reads it and stores the app id. Those entries keep working after the desktop file is deleted, and the line under the name shows a short origin label instead of the raw identifier.
- **Refresh icon** in the shortcut's context menu drops the cached extraction and resolves again: it re-reads the package manifest of a Store app or repeats the 256 px extraction for a file. Handy after an app updates and changes its logo.

---

## New-Item Watcher

The watcher offers to add shortcuts as they appear, without you opening the shelf:

- Watches the **Desktop**, the **Start menu** and **Microsoft Store apps** (each with its own toggle).
- The notice appears bottom-right on the monitor where your cursor is and never steals focus.
- **Prompt duration** controls how long it waits before closing on its own.
- Anything you leave undecided waits in the **notification center** (the bell at the top right), where you can add, dismiss, or clear everything at once.
- Announcements are **deduplicated by launch target**: an installer that drops the same shortcut on the Desktop and the Start menu prompts once, not twice. Different executables or arguments are still announced separately.
- It is **off by default**. Enable it in Settings, General tab, or with the watcher button in the shelf toolbar.

---

## Organizing Shortcuts

### Categories & Folders
- Create **categories** to group related shortcuts
- Nest folders within categories for deeper organization
- Navigate with the folder tree sidebar

![Folder contents opened from the sidebar tree](images/wiki-shelf-folders-en.png)

*The shelf with the Development folder open: the breadcrumb shows ALL / DEVELOPMENT and the sidebar highlights the active folder.*

### Favorites
Mark frequently used shortcuts as **favorites** for quick access at the top of the shelf.

### Sort Options
- **Alphabetical** — A to Z
- **Most Used** — By launch frequency
- **Recently Added** — Newest first

---

## Launching

- **Single click** — Launch a shortcut
- **Group Launch** — Launch all shortcuts in a category at once
- **Real-Time Search** — Type to filter shortcuts instantly
- **Keyboard** — Arrow keys move through the grid and `Enter` launches the focused shortcut
- **Per-shortcut hotkeys** — Give any shortcut its own global hotkey from its edit form
- **Recent strip** — The last launched shortcuts, one click away
- **Working directory** — Choose the folder a shortcut starts in

---

## Multi-Selection Mode

| Key | Action |
|---|---|
| `Ctrl+A` | Select all shortcuts |
| `Escape` | Exit selection mode |

In selection mode you can bulk-delete shortcuts.

---

## Shortcuts Without a Folder

Shortcuts that belong to no folder are listed under **All**. There is no catch-all category in the tree, and the hidden bucket that holds them never appears in the folder picker or as a drop target.

---

## Import & Export (configuration)

Export your entire shortcut configuration (with embedded icons) as a JSON backup file. Import restores all shortcuts, categories, and settings. This is separate from **Windows Import & Sync**, which reads the shortcuts already installed on the system.
