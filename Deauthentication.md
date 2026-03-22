<img width=100% height=auto alt="cyberpunk-banner" src="https://github.com/user-attachments/assets/c05ece60-3eae-4cda-9391-f18aaea51b0a" />

# ⚡ Deauthentication

ProjectZero deauthentication mode sends targeted deauth frames across selected channels and targets.

## Highlights

- Multi-channel operation
- Fast attack loop
- Works with target selection workflows

## Notes

Use only on networks you own or are authorized to test.

## Commands Workflow

1. Prepare targets:
```bash
scan_networks
select_networks 1 2
```
2. Optional: switch to targeted client mode:
```bash
select_stations AA:BB:CC:DD:EE:FF
```
3. Start attack:
```bash
start_deauth
```
4. Stop attack:
```bash
stop
```
5. Optional cleanup:
```bash
unselect_stations
unselect_networks
```
