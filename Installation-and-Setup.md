**English** · [Español](Installation-and-Setup-es)

# Installation & Setup

---

## System Requirements

| Requirement | Minimum |
|---|---|
| **Operating system** | Windows 10 or Windows 11, 64-bit |
| **Architecture** | x64 |
| **Processor** | Dual-core 1 GHz or equivalent |
| **Memory** | 2 GB |
| **Disk space** | ~100 MB |
| **Runtime** | None (Electron bundles all dependencies) |
| **Privileges** | Standard user |
---

## Installing

1. Download the [latest release](https://github.com/CyberGems/CyberTray/releases/latest)
2. Run the installer (`CyberTray-Setup-x.x.x.exe`)
3. Follow the setup wizard
4. CyberTray launches automatically after installation

### Portable edition

The same release also ships `CyberTray-Portable-x.x.x.exe`, a single executable with nothing to install:

- Keep it in any folder; settings and backups are stored in a `data` folder created beside it, so the whole install can move on a USB stick.
- Auto-launch registers the portable file itself, since the running process lives in a temporary copy.
- There is no silent update: the updater sends you to the releases page and About explains the manual path. Replace the executable and keep the `data` folder to upgrade.

### Windows SmartScreen

Windows may show a SmartScreen warning the first time you run the CyberTray installer; this is expected until Windows builds enough reputation for the file.

To continue:

1. Click **More info**.
2. Click **Run anyway**.

---

## First run

On a new installation with no saved shortcuts, CyberTray opens a three-step welcome dialog:

1. **Welcome**: choose the interface language
2. **Bring your shortcuts**: select Desktop, Start Menu and Microsoft Store apps to scan, or choose **START EMPTY**. Original shortcuts are never moved or deleted, and uninstallers and auxiliary links are skipped
3. **Your global hotkey**: set the shortcut that shows or hides CyberTray, or clear it to use the tray icon only. The step also reports how many shortcuts were imported.

Close the dialog with the X button to finish early with the choices made so far. The wizard only appears automatically on a fresh profile; to reopen it, use **Settings → General → View introduction again → Open**. Imported shortcuts can be reviewed, rescanned or undone later in Settings under Data management.

---

## Keyboard Shortcuts

| Key | Action | Scope |
|---|---|---|
| `Alt+Shift+T` (default) | Toggle CyberTray shelf | Global |
| `Escape` | Exit selection mode | Application |
| `Ctrl+A` | Select all shortcuts | Selection mode |

---

## Development

### Prerequisites
- [Node.js](https://nodejs.org/) 22.22.2+ (CI uses the latest 22.x and 24.x)
- npm

### Setup

```bash
git clone https://github.com/CyberGems/CyberTray.git
cd CyberTray
npm install
npm run dev
```

### Build for Production

```bash
npm run build
npm run build:electron
```

The installer will be in the `release/` directory.

---

## Architecture

| Component | Technology |
|---|---|
| Framework | Electron 42 + React 19 + TypeScript |
| Bundler | Vite 6 |
| Styling | CSS custom properties with glassmorphism |

### Window architecture

The app has one main shelf window plus transient tray, watcher and pin-tip windows. There is no separate activator bar.

| Window | Purpose | Behavior |
|---|---|---|
| **Shelf** | Main shortcut panel | Fixed-size work-area overlay; resizing is disabled; always-on-top only when enabled |

Communication uses Electron IPC via `contextBridge`. A native helper checks the input desktop before a corner gesture fires. Hotspot sampling starts at 100 ms and settles to 250 ms away from a corner.
