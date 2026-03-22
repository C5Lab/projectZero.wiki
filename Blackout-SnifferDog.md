<img width=100% height=auto alt="cyberpunk-banner" src="https://github.com/user-attachments/assets/c05ece60-3eae-4cda-9391-f18aaea51b0a" />

# 💀 **Blackout & SnifferDog — Urban Instability Protocol** 💀

---

## Blackout Attack

Unleash chaos on all detected networks — send constant deauth loop to all the networks around you. Periodic re-scan is triggered every 3 minutes for full area blackout.

**Command:**  
```bash
start_blackout
```

---

## Sniffer Dog Attack

The persistent hunter:  
Listens for traffic between AP and devices; when detected direct deauths is sent directly to the device. This is softer than blackout and creates uncertainty about the devices rather than the network. 

**Command:**  
```bash
start_sniffer_dog
```

---

## Commands Workflow

1. Start one mode:
```bash
start_blackout
# or
start_sniffer_dog
```
2. Monitor output:
```text
[SnifferDog #N] DEAUTH sent: AP=... -> STA=... (Ch=..., RSSI=...)
```
3. Stop current running mode:
```bash
stop
```
4. Optional mode switch (always stop first):
```bash
stop
start_blackout
# or
start_sniffer_dog
```

---

> For full control of the city’s wireless darkness.

---
