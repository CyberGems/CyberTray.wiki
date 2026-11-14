**English** · [Español](Data-Management-es)

# Data Management

---

## Automatic Backups

CyberTray saves a copy of your configuration on a schedule, so a bad change is never final.

- **Frequency**: every 6 hours, 12 hours, 24 hours or 7 days.
- **Copies to keep**: 1, 3, 5 or 7. When the limit is reached, the oldest copy is deleted.
- **Destination**: the default folder inside your user profile, or any folder you choose. If the chosen folder is unavailable, copies fall back to the default one and the panel says so.
- **Back up now**: create a copy at any time, without waiting for the schedule.

Every restore saves the current state first, so restoring is itself reversible.

---

## Backup & Restore (manual)

Export your entire CyberTray configuration as a JSON file:

- All shortcuts and categories
- Embedded icons
- Settings and preferences
- Vault configuration (the PIN is stored hashed, never in clear text)

Import restores everything from a backup file.

---

## Updates

CyberTray updates itself from the **About** panel, which reads GitHub Releases through `electron-updater`:

1. **Check for updates** compares your version against the latest release.
2. If one exists, the panel shows what changed and offers **Download update**.
3. When the download finishes, **Install and restart** applies it. Settings are preserved.

**Automatic updates** only notifies you when a new version exists; installing always requires your confirmation. It can be turned off in About.

---

## Data Storage

CyberTray stores all data locally. No cloud sync or data collection occurs.
