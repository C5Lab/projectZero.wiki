# ProjectZero – ESP32-C5 + Flipper Zero Edition
is an offensive and research framework for ESP32-C5 with optional Flipper Zero integration.

<img src="https://github.com/user-attachments/assets/9ce8e9da-b5d2-4a2b-9d19-df5fb7c30433" alt="IMG_5761" width="50%" />

> **Hybrid Wi-Fi Offensive & Research Framework**  
> Evil Twin • WPA3 SAE Overflow • Handshake Capture • Beacon Spam • Wardriving • Sniffer • Karma  
> Powered by **ESP32-C5** | Optional control via **Flipper Zero**

ProjectZero is a modular Wi-Fi offensive and research toolkit for **ESP32-C5** platforms.

⚠️ **Core firmware and attack logic remain unchanged.**  
Interface and control workflow depend on your selected hardware path.

---

## 🚀 Features

| Attack | Name | Description |
|------|------|-------------|
| ⚡️ | **[Deauthentication](Deauthentication)** | Multi-channel deauth, 5GHz support, ultra-fast |
| 👾 | **[Evil Twin](Evil-Twin)** | Fake AP, captive portal, credential capture, password verify |
| 👾 | **[Phishing Portal](Phishing-Portal)** | Portable captive portal with live credential harvesting |
| 🔥 | **[WPA3 SAE Overflow](WPA3-SAE-Overflow)** | Commit frame flood, router DDoS, blocks new connections |
| 🤝 | **[Handshaker](Handshaker)** | WPA handshake capture with validation and automatic PCAP save |
| 📢 | **[Beacon Spam](Beacon-Spam)** | Fake SSID broadcasting, including launch from saved SSID lists |
| 🛜 | **[Rogue AP](Rogue-AP)** | WPA2 rogue access point with captive portal and credential collection |
| 📡 | **[Wardriving](Wardriving)** | GPS logging, SD storage, WiGLE-compatible format |
| 🛰️ | **[Sniffer](Sniffer)** | Passive listener: AP ⇄ STA, probes, connection insight |
| 🕵️ | **[Blackout / SnifferDog](Blackout-SnifferDog)** | Persistent chaos mode, probe hunting |
| 🦾 | **[Karma Attack](Karma-Attack)** | Clone probe requests, automated social engineering |
| 📁 | **[MITM](MITM)** | Radio/network packet capture to SD card for later analysis |

---

## 💾 SD Card Files

<img width="673" height="280" alt="Zrzut ekranu 2026-07-21 o 14 34 06" src="https://github.com/user-attachments/assets/f69ca9b1-f709-4344-ac5a-bf3b52df3787" />

- `/lab/home.txt` - saved home networks for automatically upload wardrive data when you come home.
- `/lab/htmls/` – captive portal HTML templates used by Evil Twin / Portal / Rogue AP flows.
- `/lab/white.txt` - whitelist BSSIDs (colon or dash separated) respected by Blackout and Sniffer Dog.
- `/lab/wardrives/wXXXX.log` - Wigle-compatible wardrive logs incremented automatically.
- `/lab/wigle.txt` - WiGLE API credentials loaded on boot in format api_name:api_token (single line, no quotes), e.g. your_wigle_user:your_wigle_api_token.
- `/lab/wdgwars.txt` - Watch Dog Go: Wars API key
- `/lab/portals.txt` - persistent CSV-like log of every POST field the captive portal receives.
- `/lab/ssids.txt` - SSID name list used by Beacon Spam menu mode.
- `/lab/oui_wifi.bin` - vendor lookup table streamed on demand.
- `/lab/home.txt` - saved home Wi‑Fi networks used to automatically upload wardrive data when the device detects that you are home. Format: `"SSID", "password", "BSSID"`; BSSID is optional.

---

## 🧭 Wiki Navigation

- ⚔️ **[Attacks](Attacks)** – all attacks in one place
- ⚙️ **[ESP32-C5 CLI](ESP32-C5-CLI)** – command-line workflow and control
- 🔌 **[Flashing](Flashing)** – firmware installation & setup
- ❓ **[FAQ](FAQ)** – common issues and troubleshooting

---

## 🛡️ Disclaimer

ProjectZero is an **offensive security research tool**.  

Use it only on networks you own or are authorized to test.
