<img width=100% height=auto alt="cyberpunk-banner" src="https://github.com/user-attachments/assets/c05ece60-3eae-4cda-9391-f18aaea51b0a" />

# 📁 PCAP Capture

PCAP Capture stores Wi-Fi traffic on SD card for later analysis in desktop tools.

## Highlights

- Packet capture to `.pcap`
- Supports analysis workflows
- Useful with handshake and recon tasks

## Notes

Always follow local law and authorized scope.

## Commands Workflow

1. Radio capture mode:
```bash
start_pcap radio
```
2. Stop and save file:
```bash
stop
```
3. Network capture mode (requires Wi-Fi connection first):
```bash
wifi_connect AX4 your_password
start_pcap net
stop
```
4. Check output for save path and counters:
```text
PCAP saved: /sdcard/lab/pcaps/sniff_N.pcap (frames, drops)
```
