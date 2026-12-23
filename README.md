# U-Link Voice Desk Terminal

**A privacy-first, cloud-free ESP32-S3 desktop voice & text communicator.**  
Talk directly between your desk and your phone using your own **Telegram Bot** or **local MQTT / Home Assistant** — with **zero relay servers**, **zero accounts**, and **zero subscriptions**.

[![Buy on Tindie](https://img.shields.io/badge/Buy%20on-Tindie-orange?style=for-the-badge&logo=shoppingcart&logoColor=white)](https://www.tindie.com/stores/ulink-lab/)
[![Watch Demo on YouTube](https://img.shields.io/badge/Watch%20Demo-YouTube-red?style=for-the-badge&logo=youtube&logoColor=white)](https://www.youtube.com/watch?v=hNtXe_Jm3ug)
[![Web Setup Portal](https://img.shields.io/badge/Web%20Setup-setup.ulinklabs.com-0E7C66?style=for-the-badge&logo=googlechrome&logoColor=white)](https://setup.ulinklabs.com/)

---

## Hardware Photos

| Two-Way Voice & Chat Screen | Standby Desk Clock |
| :---: | :---: |
| <img src="./assets/chat-screen.jpg" alt="U-Link Voice Desk Terminal chat screen with voice bubbles, emoji, and quick replies" width="340" /> | <img src="./assets/standby-clock.jpg" alt="U-Link Voice Desk Terminal crisp standby desk clock" width="340" /> |

---

## Video Demo

[![U-Link Voice Desk Terminal Demo Video](https://img.youtube.com/vi/hNtXe_Jm3ug/maxresdefault.jpg)](https://www.youtube.com/watch?v=hNtXe_Jm3ug)

[Watch the demo on YouTube](https://www.youtube.com/watch?v=hNtXe_Jm3ug)

---

## Where to Buy

Available on Tindie: **[U-Link Hardware Lab on Tindie](https://www.tindie.com/stores/ulink-lab/)**

---

## Documentation

| Guide | Description |
| :--- | :--- |
| [Quick Start Guide](./QUICK_START.md) | 5-minute first-time setup with USB-C, Wi-Fi, Telegram Bot, or Local MQTT |
| [User Manual](./USER_MANUAL.md) | Touchscreen controls, voice bubbles, reactions, standby clock, DND, bot commands, and OTA updates |
| [Home Assistant & MQTT](./HOME_ASSISTANT_MQTT.md) | Complete topic map, Auto-Discovery entities, and example YAML automations |
| [Troubleshooting & FAQ](./TROUBLESHOOTING.md) | Solutions for USB Web Serial, Wi-Fi, QR pairing, audio, timezone, Safe Mode, and factory reset |

---

## Key Features

- **Zero Cloud, Zero Subscription**: Connects directly from your desk to the Telegram Bot API over TLS or to your own local MQTT broker.
- **Two-Way Voice Bubbles**: Press and hold to record up to **20 seconds** and send native voice notes directly to Telegram; tap incoming voice bubbles to play/stop with waveform visualization.
- **Text, Photo, Sticker & Reaction Support**: View incoming text messages, photos, and stickers right on the 3.97" IPS touchscreen. Long-press bubbles to send quick emoji reactions (`❤️`, `👍`, `😂`, `👌`, `🎉`).
- **One-Tap Quick Replies & Heart**: Three customizable quick-reply buttons plus a dedicated Heart button for effortless check-ins.
- **Crisp Standby Desk Clock**: High-resolution anti-aliased clock & date screen with unread badge, auto-dimming, and tap-to-wake.
- **3-State Do Not Disturb (DND)**: Cycle between **Off**, **Scheduled (HH–HH)**, and **Always On (Now)** directly from the Settings screen, Telegram `/dnd`, or Home Assistant.
- **Adaptive Themes**: Choose **Theme: Auto** (dark during DND), **Theme: Light**, or **Theme: Dark**.
- **5 Interface Languages**: `English`, `简体中文`, `繁體中文`, `日本語`, and `한국어` — with automatic on-demand CJK font pack download over Wi-Fi.
- **Safe Wi-Fi Firmware Updates (OTA)**: One-tap updates checked over HTTPS with SHA-256 verification and automatic rollback protection.
- **Browser-Based Setup**: Configure everything over USB-C directly from Chrome or Edge at [setup.ulinklabs.com](https://setup.ulinklabs.com/) — no drivers or desktop software required.

---

## Specifications

| Item | Specification |
| :--- | :--- |
| Display | 3.97" 480×800 IPS LCD with capacitive multi-touch |
| Processor & Wireless | ESP32-S3 dual-core MCU with 2.4 GHz Wi-Fi (802.11 b/g/n) |
| Audio | Integrated digital microphone and chamber speaker |
| Power & Data | USB-C (5V / 1A recommended), **no internal battery** |
| Setup Interface | Web Serial API over USB-C ([setup.ulinklabs.com](https://setup.ulinklabs.com/)) |
| Supported Protocols | Telegram Bot API (HTTPS TLS) & Local MQTT / Home Assistant Auto-Discovery |
| UI Languages | English, Simplified Chinese, Traditional Chinese, Japanese, Korean |

---

## Support & Feedback

Need help setting up your U-Link Voice Desk Terminal or found a bug?  
Open an issue in [GitHub Issues](https://github.com/kevinliu6518-bit/ulink-desk-docs/issues) and include your firmware version (shown in the Web Setup Portal after connecting via USB).
