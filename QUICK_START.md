# Quick Start Guide

Set up your **U-Link Voice Desk Terminal** in about 5 minutes using a web browser.

---

## Prerequisites

- **USB-C data cable** (make sure it supports data transfer, not power-only)
- **Desktop Google Chrome or Microsoft Edge** (Web Serial API is not supported on Safari, Firefox, or mobile browsers)
- **2.4 GHz Wi-Fi network** (ESP32-S3 does not support 5 GHz-only networks)
- Either a **Telegram account** (for direct mobile messaging) or a **local MQTT broker** (for Home Assistant)

---

## Step 1: Connect USB-C & Open the Setup Portal

1. Plug the U-Link Voice Desk Terminal into your computer using a USB-C data cable.
2. Open **[https://setup.ulinklabs.com/](https://setup.ulinklabs.com/)** in desktop Chrome or Edge.
3. Click **Connect USB Device** in the top-right corner and select the device port in the browser popup (usually named `USB JTAG/serial debug unit` or `USB Serial`).
4. Once connected, the status pill turns green (**Connected**) and shows your Device ID, firmware version, and hardware readiness.

---

## Step 2: Configure Wi-Fi & Personal Preferences

1. Click **Scan** under **Wi-Fi (2.4 GHz)** to pick your network, or type the **Wi-Fi SSID** and **Wi-Fi Password** manually.
2. *(Optional)* Customize:
   - **Device Name** (displayed in the header and Home Assistant)
   - **Device Language** (`English`, `简体中文`, `繁體中文`, `日本語`, or `한국어`)
   - **Display Theme** (`Auto`, `Light`, or `Dark`)
   - **Quick Replies 1–3** (shown as one-tap buttons on the chat screen)
   - **Boot Chime**, **Message Alert Tone**, **Speaker Volume**, **Timezone**, and **Night Do Not Disturb**

---

## Step 3: Choose Your Messaging Mode

### Option A: Telegram Bot (Direct, Zero Relay)

1. Open **Telegram** on your phone and search for **`@BotFather`** (verified blue checkmark).
2. Send `/newbot` and follow the prompts to choose a display name and username (must end in `bot`).
3. Copy the **HTTP API Bot Token** that `@BotFather` gives you.
4. In the Web Setup Portal:
   - Set **Communication Mode** to **Telegram Bot (Direct)**.
   - Paste the **Bot Token**.
   - **Leave Chat ID blank** for first-time pairing.
5. Click **Save & Connect**. The terminal connects to Wi-Fi and displays a **pairing QR code** on its screen.
6. **Scan the QR code with your phone's native Camera app**:
   - **Important:** Do **not** use Telegram's *Settings → Devices → Link Desktop Device* scanner — that scanner is only for logging into Telegram Desktop.
   - Open your iPhone or Android **Camera** app, point it at the screen QR code, tap the `t.me/...` link banner, and tap **Start** inside Telegram.
   - Your desk terminal automatically verifies the one-time code and completes pairing!

> **Manual fallback (no camera):** Open your bot chat in Telegram and send the exact command shown beside the QR code (for example, `/start UL123456`). You can also send any message to your bot, then tap the confirmation button on the desk screen (or click **Use This Chat ID** in the Web Setup Portal).

### Option B: Local MQTT / Home Assistant

1. In the Web Setup Portal, set **Communication Mode** to **Local MQTT / Home Assistant**.
2. Fill in your broker details:
   - **Broker Host** (e.g., `192.168.1.10` or `homeassistant.local`)
   - **Port** (default: `1883`)
   - **Username / Password** (leave blank if your broker allows anonymous access)
   - **Topic Prefix** (default: `ulink`)
3. Click **Save & Connect**. Once connected, the terminal publishes Home Assistant Auto-Discovery configs automatically. See [Home Assistant & MQTT](./HOME_ASSISTANT_MQTT.md) for topics and examples.

---

## Step 4: Verify Two-Way Messaging

1. In the Web Setup Portal, click **Send Test Message** to confirm the device can send a message to your phone or MQTT broker.
2. Send a text or voice message from your phone to your Telegram bot — it should appear immediately on the desk screen with an alert chime.
3. Press and hold the bottom **Hold to Talk (20s)** button on the desk screen, speak a short test, and release to verify voice messages arrive on your phone.
4. Once confirmed, unplug from your computer and power the terminal from any reliable **5V / 1A USB-C adapter**.

Next: read the [User Manual](./USER_MANUAL.md) to explore all touchscreen features, Telegram commands, and customization options.
