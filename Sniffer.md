<img width=100% height=auto alt="cyberpunk-banner" src="https://github.com/user-attachments/assets/c05ece60-3eae-4cda-9391-f18aaea51b0a" />


# 👁️ **Passive Sniffer — Ghost in the Network** 👁️

---

## Functionality

- Silent listening to packets between AP and clients.
- Reports which access points have active clients & their MAC addresses.
- Ability to temporarily switch to one network to have a full insight how many clients are there
- Inspect probe requests for hidden SSIDs.

---

## Commands Workflow

1. Prepare network list (optional but recommended):
```bash
scan_networks
```
2. Start sniffing:
```bash
start_sniffer
# or, if scan was already done:
start_sniffer_noscan
```
3. Monitor collected data:
```bash
show_sniffer_results
show_probes
```
4. Optional focus mode (single target):
```bash
select_networks N
start_sniffer
```
5. Return to all discovered networks:
```bash
unselect_networks
start_sniffer_noscan
```
6. Stop and optional cleanup:
```bash
stop
clear_sniffer_results
```
7. Optional targeted deauth workflow:
```bash
stop
select_networks N
select_stations AA:BB:CC:DD:EE:FF
start_deauth
stop
unselect_stations
```


---

> Get your data and vanish before being seen.

---
