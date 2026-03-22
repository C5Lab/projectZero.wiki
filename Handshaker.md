# New FAP and JanOS implementation WPA handshake

Since FAP .024 we can select use flow:
Scan:
<img src="https://github.com/user-attachments/assets/83d53eb3-9eb6-4b27-81c4-cb4a0211f322" width="900" alt="Main view" />

Click Right to jump in to target selection:
<img src="https://github.com/user-attachments/assets/d2bf3865-649b-4f8a-9843-86d7c48e750c" width="900" alt="Target selection" />

Click OK to confirm target network selection:
<img src="https://github.com/user-attachments/assets/42a79755-69bb-425d-ba68-a33c3e0c0c85" width="900" alt="Confirm target selection" />

Click Right to jump in to attack selection:
<img src="https://github.com/user-attachments/assets/a52f9d8d-7a83-4b41-a247-6c762015c8af" width="900" alt="Attack selection 1" />

<img src="https://github.com/user-attachments/assets/35d144ba-8dd9-4f7d-ace7-4dcccf63f5c9" width="900" alt="Attack selection 2" />

<img src="https://github.com/user-attachments/assets/e60c4537-5527-47f6-8d27-cfd3054351d2" width="900" alt="Attack selection 3" />

<img src="https://github.com/user-attachments/assets/82f9a04a-2d4d-4a6c-addb-a4500ec9a388" width="900" alt="Attack selection 4" />

That's all folks ;)
<img src="https://github.com/user-attachments/assets/50147c18-9d7c-4e43-ba7c-20b3fc58c3af" width="900" alt="Wrap-up" />

## Commands Workflow

1. Prepare targets (optional):
```bash
scan_networks
select_networks 1
```
2. Start handshake capture:
```bash
start_handshake
```
3. Monitor output for successful capture:
```text
HANDSHAKE IS COMPLETE AND VALID
PCAP saved: /sdcard/lab/handshakes/...
Complete 4-way handshake saved for SSID: ...
```
4. Optional manual save trigger:
```bash
save_handshake
```
5. Stop capture:
```bash
stop
```

## Limitations

Yes yes this is only WPA/2 not WPA3 !  
If a PCAP for the same SSID already exists in `/sdcard/lab/handshakes/`, this network will be skipped until the file is removed.
