**English** · [Español](Hotspots-es)

# Hotspots

**Hotspots** let you trigger CyberTray by dwelling your cursor in any screen corner; no clicking required.

---

## Configuration

- **Activation Corner** — Choose which corner triggers CyberTray (top-left, top-right, bottom-left, bottom-right)
- **Delay** — Configurable dwell time before activation (prevents accidental triggers)

![Corner hotspots section in Settings](images/wiki-hotspots-en.png)

*The Corner hotspots section of Settings (General tab): the active-corners diagram and the activation-delay slider.*

---

## UAC Secure Desktop Guard

CyberTray automatically hides when a UAC prompt appears (secure desktop). This prevents the shelf from interfering with system security dialogs.

A native helper verifies the input desktop and the cursor position, so corner gestures no longer fire while the secure desktop is active: any gesture in progress is discarded, the shelf hides during the switch, and a new activation waits for the cursor to leave and re-enter an active corner.

---

## Tips

- Set a longer delay if you find CyberTray triggering accidentally
- Combine with auto-hide for a completely hands-free experience
- Works alongside the global hotkey; use whichever feels more natural
