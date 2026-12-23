# Troubleshooting & FAQ

---

### "Web Serial API not supported in this browser"
Web Serial is only available in **desktop Google Chrome** or **Microsoft Edge** over HTTPS (`https://setup.ulinklabs.com/`). It is not supported in Safari, Firefox, or mobile browsers.

---

### Device doesn't appear in the Chrome USB popup
- Verify you are using a **USB-C data cable** (many charging cables have no data wires).
- Try plugging directly into a computer USB port instead of an unpowered hub.
- Close any other browser tabs, serial monitors, or flashing tools that may already have the port open.

---

### Wi-Fi won't connect
- Confirm your router has a **2.4 GHz** network enabled (ESP32-S3 does not connect to 5 GHz-only SSIDs).
- Double-check SSID capitalization and password.
- Use the **Scan** button in [setup.ulinklabs.com](https://setup.ulinklabs.com/) to verify the network appears with a healthy signal strength (ideally better than `-75 dBm`).

---

### Where do I scan the Telegram QR code?
Scan the QR code with your **phone's native Camera app** (iPhone or Android), tap the popped-up `t.me` link, and press **Start** in Telegram.  
**Do not** use Telegram's *Settings → Devices → Link Desktop Device* scanner — that is only for logging into Telegram Desktop.

If you prefer not to scan, simply send the code shown on the desk screen (e.g., `/start UL123456`) directly to your bot in Telegram.

---

### Clock shows `--:--` or the wrong timezone
- `--:--` means the device has not finished syncing time over Wi-Fi yet (NTP). Once connected to the internet, time updates automatically.
- If the hour is wrong, connect via USB at [setup.ulinklabs.com](https://setup.ulinklabs.com/), pick your **Timezone**, and click **Save & Connect**.

---

### No sound when messages arrive
Check these three settings on the desk **Settings** screen (or in the Web Setup Portal):
1. **Volume** is greater than `0%` (tap `+` to hear a preview beep).
2. **Alert** is set to **ON** (not muted).
3. **DND** is not active (`DND: NOW` or inside your `DND: HH-HH` schedule window).

---

### Screen shows "Safe Mode: connect USB"
If the terminal detects repeated unexpected restarts, it enters Safe Mode to keep the touchscreen and USB connection responsive. Connect via USB to [setup.ulinklabs.com](https://setup.ulinklabs.com/), review your configuration, click **Save & Connect** (which clears Safe Mode), or check for a firmware update.

---

### How do I reset the device to give it to someone else or start over?
- **On the device:** Open **Settings**, then double-tap **Factory Reset** (*Factory Reset* → *Tap Again*).
- **On the web:** Connect via USB at [setup.ulinklabs.com](https://setup.ulinklabs.com/), expand **Device Reset** at the bottom, and click **Factory Reset**.

This erases saved Wi-Fi credentials, Telegram/MQTT settings, and message history, and reboots to the first-time setup screen.

---

### Privacy & Security FAQ
- **Does U-Link send my messages through any U-Link server?**  
  No. Messages travel directly between your terminal and the Telegram Bot API (encrypted over TLS) or your local MQTT broker.
- **Where are my Wi-Fi password and Bot Token stored?**  
  Stored locally inside the device's on-board flash storage (NVS) and never uploaded to U-Link.
- **Is there a battery inside?**  
  No. The terminal is powered continuously via USB-C (5V / 1A recommended).
