<img width=100% height=auto alt="cyberpunk-banner" src="https://github.com/user-attachments/assets/c05ece60-3eae-4cda-9391-f18aaea51b0a" />

# 🧬 **Karma Attack — SSID Social Engineering Engine** 🧬

---

## Mechanism

Sniff what SSIDs nearby phones are searching for, then spin up a matching honeypot with your custom captive portal.

---

## Commands Workflow

1. Collect probe SSIDs:
```bash
start_sniffer
stop
list_probes
```
2. Prepare captive portal HTML:
```bash
list_sd
select_html <INDEX>
```
3. Start Karma attack with selected probe index:
```bash
start_karma <PROBE_INDEX>
```
4. Monitor output:
```text
AP: Client connected - MAC: ...
Password: ...
Portal data saved to portals.txt
```
5. Stop when done:
```bash
stop
```


---

> Use their searching habits against them.  
Beware: Only for penetration testing in legal, ethical contexts!

---
