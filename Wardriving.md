<img width=100% height=auto alt="cyberpunk-banner" src="https://github.com/user-attachments/assets/c05ece60-3eae-4cda-9391-f18aaea51b0a" />


# 🚗 **Wardriving Module — Trace the Neon Grid** 🚗

---

## Objective

Drive through the city. Discover, map, and log every available network.  
GPS-based logging in **WiGLE** format for cyber explorers and analysts.

---

## Commands Workflow

1. Standard wardrive:
```bash
start_wardrive
```
2. Wait for GPS lock and logging messages:
```text
Waiting for GPS fix...
GPS fix obtained: ...
Logged N networks to /sdcard/lab/wardrives/...
```
3. Stop wardrive:
```bash
stop
```
4. Optional promiscuous mode:
```bash
start_wardrive_promisc
stop
```

---

## 📦 Output

- Network data saved to SD card in WiGLE.net-compatible format.
- Networks will only log after GPS coordinates are fixed.

> Drive safe. Map the city. Own the wireless matrix.

---
