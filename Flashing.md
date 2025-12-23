<img width=100% height=auto alt="cyberpunk-banner" src="https://github.com/user-attachments/assets/c05ece60-3eae-4cda-9391-f18aaea51b0a" />

# 🛠️ **Flashing ESP32-C5 — Activate Your Gear** 🛠️

## ⚡ Option A — Quick Flash (Dedicated Web Flasher)

**Fastest and simplest method**

Using the dedicated web flasher, you can **flash the ESP32-C5 firmware _and_ update the Flipper application directly from your browser**.

👉 **[WEB FLASHER](https://c5lab.github.io/projectZero/)**

### Steps

1. Open the web flasher:
   https://c5lab.github.io/projectZero/
2. Open GPIO > USB-UART bridge on your Flipper
3. On ESP32C5 - press and hold BOOT button, next once press RESET button, then release BOOT button.
4. Click "Connect" and select the correct serial port.
5. Click **Flash** and wait for the process to complete.

Once finished, your board is ready to use.

---

## 🧰 Option B — Manual Flash (Local Script)

---

## Setup Instructions

1. Enter the `binaries-esp32c5` folder in your terminal.
2. Run the flashing script:

```bash
python flash_board.py
```
3. Watch the below for visual guidance.

![LABC5-flash4](https://github.com/user-attachments/assets/da796122-6d13-4106-85e6-691f6affc0bc)

---

** ⚠️ Pro tip:**  
> A USB cable with **data transmission support** is required (charging-only cables will not work).  
> For best compatibility, **Google Chrome is the recommended browser**.

---