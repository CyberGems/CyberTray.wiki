**English** · [Español](Backup-es)

# Backup

CyberTray saves a copy of your configuration on a schedule and also exports the entire setup on demand, so a bad change is never final. Both live in **Settings → Backup and Data**.

## Automatic backups

- **Frequency**: every 6 hours, 12 hours, 24 hours or 7 days.
- **Copies to keep**: 1, 3, 5 or 7. When the limit is reached, the oldest copy is deleted.
- **Destination**: the default folder inside your user profile, or any folder you choose. If the chosen folder is unavailable, copies fall back to the default one and the panel says so.
- **Back up now**: create a copy at any time, without waiting for the schedule.

Every restore saves the current state first, so restoring is itself reversible.

## Backup and restore (manual)

Export your entire CyberTray configuration as a JSON file:

- All shortcuts and categories
- Embedded icons
- Settings and preferences
- The vault folder setting

The vault PIN is never written to a backup file: it is stored only as a salted hash on the device and is stripped from every export. Import restores everything else from a backup file.

## Portable edition

The portable edition stores settings, backups and the vault in a `data` folder created beside the executable, so the whole setup travels with the folder.

## Related

- [Data Management](Data-Management) — updates, storage and the rest of the data panel
- [Settings](Settings) — the Backup and Data section
- [Installation & Setup](Installation-and-Setup) — portable edition and data location
