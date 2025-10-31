<img width=100% height=auto alt="cyberpunk-banner" src="https://github.com/user-attachments/assets/c05ece60-3eae-4cda-9391-f18aaea51b0a" />

# 🟧 **Evil Twin Attack — The Doppelgänger Protocol** 🟧

### How it works:
- User will run Scan Networks 
- Next, user will select networks
— Order is important, the first network gives name to the Evil Twin, other selected networks are just deauthenticated 
- New clone network is created, its SSID is based on the first selected network with invisible character appended to avoid IPhone SSIDs names grouping 
- When a victim connects to the Evil Twin cloned network, will be redirected to a captive portal using SD HTML file which typically looks like a Router Upgrade page asking for password.
- Entered password will be captured and validated (this stops deauth process for a few seconds and tries to connect to the original network). 
- In case of successful connection: deauth stops, credentials are logged to a file on SD card(`EVILTWIN.TXT`) and presented on flipper screen.

---

**CLI Workflow:**

1. `scan_networks`
2. `select_networks 1 2`
3. `list_sd`
4. `select_html 1`
5. `start_evil_twin`

> 🌐 Passwords are saved to SD card for future infiltration.

---
