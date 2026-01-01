<img width=100% height=auto alt="cyberpunk-banner" src="https://github.com/user-attachments/assets/c05ece60-3eae-4cda-9391-f18aaea51b0a" />


# 👁️ **Passive Sniffer — Ghost in the Network** 👁️

---

## Functionality

- Silent listening to packets between AP and clients.
- Reports which access points have active clients & their MAC addresses.
- Ability to temporarily switch to one network to have a full insight how many clients are there
- Inspect probe requests for hidden SSIDs.

---

## 🟧 Usage Steps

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

2. At any stage, you can pause sniffing without losing your results:  
```bash
stop
```

3. Now, you can narrow (zoom) your sniffing to one network:  
```bash
select_networks N
```

4. And now you can resume sniffing on this selected network only which is way faster and more precise:
```bash
start_sniffer
```

5. Next, you may want to return to sniffing of the all previously found networks without rescanning:
```bash
unselect_networks
start_sniffer_noscan
```

6. Show probe requests:  
```bash
show_probes
```

7. Finally you can wipe sniffer results:
```bash
stop
clear_sniffer_results
```

8. You can also kick out one of the stations:
```bash
select_networks N
select_stations MAC
start_deauth
```


---

> Get your data and vanish before being seen.

---
