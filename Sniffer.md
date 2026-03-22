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

0. You can start by scanning networks yourself:
```bash
scan_networks
```
 - this grabs a list of networks into memory

1a. Start sniffer witch will scan networks first :  
```bash
start_sniffer
```

1b. Alternatively, if you have scanned networks first (0), you can claim sniff without a scan:
```bash
start_sniffer_noscan
```

2. At any stage, you can print most recent sniffer results:
```bash
show_sniffer_results
```

3. At any stage, you can pause sniffing without losing your results:
```bash
stop
```

4. Narrow (zoom) sniffing to one network:
```bash
select_networks N
```

5. Resume sniffing only on selected network:
```bash
start_sniffer
```

6. Return to sniffing all previously found networks:
```bash
unselect_networks
start_sniffer_noscan
```

7. Show probe requests:
```bash
show_probes
```

8. Wipe sniffer results:
```bash
stop
clear_sniffer_results
```

9. Optional: kick out one station (targeted deauth):
```bash
select_networks N
select_stations MAC
start_deauth
```


---

> Get your data and vanish before being seen.

---
