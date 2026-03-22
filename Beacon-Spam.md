<img width=100% height=auto alt="cyberpunk-banner" src="https://github.com/user-attachments/assets/c05ece60-3eae-4cda-9391-f18aaea51b0a" />

# 📢 Beacon Spam

Beacon Spam broadcasts fake SSIDs to clutter nearby scan results and simulate dense Wi-Fi environments.

## Highlights

- Multi-SSID broadcasting
- Starts from menu flow
- Can use saved SSID lists from storage

## Notes

Use only in controlled and authorized environments.

## Commands Workflow

1. Start beacon spam with inline SSIDs:
```bash
start_beacon_spam "Free WiFi" "Airport Lounge" "Cafe Guest"
```
2. Stop attack:
```bash
stop
```
3. Optional workflow using saved SSID list on SD:
```bash
list_ssids
add_ssid FreeAirportWiFi
remove_ssid 2
start_beacon_spam_ssids
stop
```
