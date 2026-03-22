# ProjectZero – ESP32-C5 + Flipper Zero Edition
is an offensive and research framework for ESP32-C5 with optional Flipper Zero integration.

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
| 🤝 | **[Handshake Capture](Handshake-Capture)** | WPA handshake capture with validation and automatic PCAP save |
| 📢 | **[Beacon Spam](Beacon-Spam)** | Fake SSID broadcasting, including launch from saved SSID lists |
| 🛜 | **[Rogue AP](Rogue-AP)** | WPA2 rogue access point with captive portal and credential collection |
| 📡 | **[Wardriving](Wardriving)** | GPS logging, SD storage, WiGLE-compatible format |
| 🛰️ | **[Sniffer](Sniffer)** | Passive listener: AP ⇄ STA, probes, connection insight |
| 🕵️ | **[Blackout / SnifferDog](Blackout-SnifferDog)** | Persistent chaos mode, probe hunting |
| 🦾 | **[Karma Attack](Karma-Attack)** | Clone probe requests, automated social engineering |
| 📁 | **[PCAP Capture](PCAP-Capture)** | Radio/network packet capture to SD card for later analysis |

---

## 🧭 Wiki Navigation

- ⚔️ **[Attacks](Attacks)** – detailed attack documentation
- ⚙️ **[ESP32-C5 CLI](ESP32-C5-CLI)** – command-line workflow and control
- 🔌 **[Flashing](Flashing)** – firmware installation & setup
- 📱 **[Flipper Zero](Flipper-Zero)** – companion workflow and controls
- ❓ **[FAQ](FAQ)** – common issues and troubleshooting

---

## 🛡️ Disclaimer

ProjectZero is an **offensive security research tool**.  
Use it only on networks you own or are authorized to test.
