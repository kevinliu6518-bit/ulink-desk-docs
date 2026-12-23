# User Manual

Complete guide to daily use of the **U-Link Voice Desk Terminal**.

---

## 1. Main Chat Screen

The main screen displays your recent conversation as chat bubbles:

- **Incoming Voice Bubbles**: Tap a voice bubble to **play or stop** audio with live waveform progress.
- **Incoming Text Messages**: Short messages appear right inside the bubble; tap any text bubble to open the full-screen **Message Reader** for longer messages.
- **Photos & Stickers**: Incoming photos and stickers display as previews inside the chat; tap to open the full-screen **Photo Viewer**.
- **Emoji Reactions (Long-Press)**: Press and hold any chat bubble (or use the inline reaction bar inside Message Reader / Photo Viewer) to send one of 5 reactions directly back to Telegram:
  - `❤️`  `👍`  `😂`  `👌`  `🎉`
- **Quick Replies**: Tap any of the **3 customizable quick-reply buttons** below the chat to send an instant message.
- **Heart Button**: Tap the **Heart (`❤️`)** button to send a heart message with a full-screen heart animation.
- **Hold to Talk (Up to 20s)**:
  - Press and hold the bottom bar to record a voice message.
  - **Slide up** while holding and release to cancel.
  - **Release** normally to send your voice note directly as a native voice bubble in Telegram.
- **History Navigation**: Use **Older** / **Newer** buttons (or jump to latest) to browse recent saved messages.
- **Unread & Read Receipts**: When enabled in the Web Setup Portal, viewing or playing an incoming message automatically sends a read receipt (`👀`) back to Telegram.

---

## 2. Standby Desk Clock

When idle, the terminal dims and transitions to the **Standby Clock** screen featuring:

- Crisp high-resolution tabular time (`HH:MM`) synced automatically via NTP in your configured timezone
- Current date
- Device name & online status indicator
- **Unread message badge** whenever new messages arrive while you are away
- **Tap anywhere** on the screen to wake back to the Chat screen

---

## 3. Settings Screen

Tap **Settings** in the top-right corner of the main screen to adjust device options on the fly:

- **System Status**: Quick health indicators for **Display**, **Touch**, **Mic**, and **Speaker**.
- **Chat Font Size**: Switch between **Small**, **Medium**, and **Large**.
- **Brightness**: Choose **50%**, **75%**, or **100%**.
- **Display Theme**: Cycle between:
  - **Theme: Auto** — light during the day, dark automatically when Do Not Disturb is active
  - **Theme: Light** — always light
  - **Theme: Dark** — always dark
- **3-State Do Not Disturb (DND)**: Tap to cycle through:
  - **DND: OFF** — normal chimes and wake brightness
  - **DND: `HH-HH`** *(Scheduled)* — active automatically during your configured start/end hours (e.g., `22-07`)
  - **DND: NOW** *(Always On)* — active immediately all day: mutes alert tones, dims wake backlight, and enables dark mode if set to `Theme: Auto`
- **Volume & Alert Mute**: Use **`-` / `+`** to step speaker volume in 10% increments (with a live preview beep) or toggle **Alert: ON / OFF**.
- **Audio Self-Test**: Play a test tone, record up to 20 seconds locally, and play back the recording to verify microphone and speaker performance.
- **Check Update**: Check for new firmware releases over Wi-Fi and install updates with **Update Now**.
- **Setup Guide**: View first-time USB setup instructions.
- **Factory Reset**: **Double-tap** (*Factory Reset* → *Tap Again*) to erase all saved Wi-Fi credentials, Telegram/MQTT settings, and message history, then reboot to first-time setup.

---

## 4. Telegram Bot Commands

When paired in Telegram mode, you can send these commands directly to your bot from your phone:

| Command | Description |
| :--- | :--- |
| `/status` | Reply with firmware version, IP address, Wi-Fi signal (RSSI), uptime, volume, DND state, unread count, and reminder count |
| `/ring` | Wake the screen and chime the desk speaker |
| `/volume <0-100>` | Set speaker volume remotely (omit value to show current volume) |
| `/dnd [off\|sched\|now]` | Set 3-state DND (`off` = Off, `sched` = Scheduled hours, `now` / `on` = Always On); omit argument to cycle states |
| `/remind HH:MM <text>` | Set a local daily reminder on the desk terminal |
| `/remind list` | List all active reminders |
| `/remind clear` | Clear all saved reminders |

---

## 5. Languages & Automatic Font Packs

The terminal supports 5 UI languages:

- English (`en`)
- Simplified Chinese (`zh-CN`)
- Traditional Chinese (`zh-TW`)
- Japanese (`ja`)
- Korean (`ko`)

Select your preferred language in the **Web Setup Portal** ([setup.ulinklabs.com](https://setup.ulinklabs.com/)). When you save and connect to Wi-Fi, the terminal automatically downloads the needed CJK font packs into local storage for crisp rendering of both UI labels and incoming messages.

---

## 6. Wi-Fi Firmware Updates (OTA)

You can update firmware without plugging in USB-C:

1. Open **Settings** on the desk screen and tap **Check Update** (or use **Software Update → Check for Updates** in the Web Setup Portal while connected via USB).
2. If an update is available, tap **Update Now** and keep USB-C power connected while the device downloads and restarts.
3. Updates are verified with **SHA-256** checksums before activation. The terminal uses dual A/B firmware slots and **automatically rolls back** to the previous working version if a new update fails to boot cleanly.
