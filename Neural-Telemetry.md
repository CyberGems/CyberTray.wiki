**English** · [Español](Neural-Telemetry-es)

# Neural Telemetry

**Neural Telemetry** provides real-time system monitoring directly in the CyberTray shelf footer.

---

## Monitored Metrics

| Metric | Description |
|---|---|
| **RAM Usage** | Real-time progress bar with percentage |
| **CPU Info** | Processor model and core count |
| **Disk Space** | Per-drive monitoring via WMI |
| **VRAM Detection** | Background GPU memory fetch |
| **System Uptime** | Time since last boot |

---

## Display

Telemetry appears as a compact bar at the bottom of the shelf, showing the most critical metrics at a glance. The RAM progress bar gives an instant visual indicator of memory pressure.

---

## Performance

All metrics are fetched with minimal overhead. VRAM detection runs in the background to avoid blocking the UI.
