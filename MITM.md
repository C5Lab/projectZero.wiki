<img width=100% height=auto alt="cyberpunk-banner" src="https://github.com/user-attachments/assets/c05ece60-3eae-4cda-9391-f18aaea51b0a" />

# 📁 MITM

PCAP Capture stores Wi-Fi traffic on SD card for later analysis in desktop tools.

## Highlights

- Packet capture to `.pcap`
- Supports analysis workflows
- Useful with handshake and recon tasks

## Notes

Always follow local law and authorized scope.

## Commands Workflow

1. Choose capture mode:
```bash
start_pcap radio
```
2. Optional net-mode capture (requires Wi-Fi connection):
```bash
wifi_connect <SSID> <PASSWORD>
start_pcap net
```
3. Monitor capture status:
```text
PCAP radio capture started -> /sdcard/lab/pcaps/sniff_N.pcap
PCAP net capture started -> /sdcard/lab/pcaps/sniff_N.pcap
```
4. Stop capture:
```bash
stop
```
5. Confirm saved file:
```text
PCAP saved: /sdcard/lab/pcaps/sniff_N.pcap (N frames, M drops)
```
