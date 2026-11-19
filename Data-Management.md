**English** · [Español](Data-Management-es)

# Data Management

---

## Automatic Backups

Automatic backups and their frequency, retention and destination are documented in [Backup](Backup).

## Updates

CyberTray updates itself from the **About** panel, which reads GitHub Releases through `electron-updater`:

1. **Check for updates** compares your version against the latest release.
2. If one exists, the panel shows what changed and offers **Download update**.
3. When the download finishes, **Install and restart** applies it. Settings are preserved.

**Automatic updates** only notifies you when a new version exists; installing always requires your confirmation. It can be turned off in About.

---

## Data Storage

CyberTray stores all data locally. No cloud sync or data collection occurs.
