<img width=100% height=auto alt="cyberpunk-banner" src="https://github.com/user-attachments/assets/c05ece60-3eae-4cda-9391-f18aaea51b0a" />


# 🚗 **Wardriving** 🚗

Drive through the city. Discover, map, and log every available network.  
GPS-based logging in **WiGLE** format for net explorers and analysts.

---

## Commands Workflow

1. Start wardrive mode:
```bash
start_wardrive
# or
start_wardrive_promisc
```
2. Monitor GPS and logging output:
```text
Waiting for GPS fix...
GPS fix obtained: ...
Logged N networks to /sdcard/lab/wardrives/...
GPS fix lost! Pausing wardrive...
GPS fix recovered: ... Resuming wardrive.
```
3. Stop wardrive:
```bash
stop
```

---

## 📦 Output

- Network data saved to SD card in WiGLE.net-compatible format.
- Networks will only log after GPS coordinates are fixed.

> Drive safe. Map the city. Own the wireless matrix.

---
