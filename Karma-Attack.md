<img width=100% height=auto alt="cyberpunk-banner" src="https://github.com/user-attachments/assets/c05ece60-3eae-4cda-9391-f18aaea51b0a" />

# 🧬 **Karma Attack — SSID Social Engineering Engine** 🧬

---

## Mechanism

Sniff what SSIDs nearby phones are searching for, then spin up a matching honeypot with your custom captive portal.

---

## Commands Workflow

1. Start sniffer:  

```bash
start_sniffer
```

2. Stop after enough packets:

```bash
stop
```
3. List probe requests:  
```bash
list_probes
```
4. Choose HTML portal on SD:  
```bash
list_sd
select_html <INDEX>
```
5. Deploy karma attack using chosen probe SSID:
```bash
start_karma <PROBE_INDEX>
```
6. Stop when done:
```bash
stop
```


---

> Use their searching habits against them.  
Beware: Only for penetration testing in legal, ethical contexts!

---
