# Home Assistant & Local MQTT Guide

In **Local MQTT / Home Assistant** mode, the U-Link Voice Desk Terminal operates completely on your local network with zero external cloud dependency.

---

## 1. Setup

1. Open **[https://setup.ulinklabs.com/](https://setup.ulinklabs.com/)** in desktop Chrome or Edge and connect via USB-C.
2. Set **Communication Mode** to **Local MQTT / Home Assistant**.
3. Configure:
   - **Broker Host**: IP address or hostname of your MQTT broker (e.g., `192.168.1.10`)
   - **Port**: `1883` (default)
   - **Username / Password**: Optional broker credentials
   - **Topic Prefix**: Default `ulink` (must not contain spaces, `+`, or `#`)
4. Click **Save & Connect**.

Once connected, the terminal publishes retained Home Assistant MQTT Auto-Discovery payloads under `homeassistant/...` and reports availability using an MQTT Last Will and Testament (`online` / `offline`).

---

## 2. MQTT Topics

Assuming your configured topic prefix is `ulink`:

| Topic | Direction | Payload |
| :--- | :--- | :--- |
| `ulink/inbox` | Broker → Desk | Plain UTF-8 text message displayed on the desk screen |
| `ulink/outbox` | Desk → Broker | Text sent from the desk's Quick Reply buttons |
| `ulink/status` | Desk → Broker | Retained availability status: `online` or `offline` |
| `ulink/state/volume` | Desk → Broker | Retained speaker volume (`0`–`100`) |
| `ulink/state/brightness` | Desk → Broker | Retained screen brightness (`50`, `75`, `100`) |
| `ulink/state/mute` | Desk → Broker | Retained alert mute state (`ON` / `OFF`) |
| `ulink/state/dnd` | Desk → Broker | Retained Do Not Disturb state (`ON` when Scheduled or Always On, `OFF` when Off) |
| `ulink/cmd/volume` | Broker → Desk | Integer `0`–`100` |
| `ulink/cmd/brightness` | Broker → Desk | Integer (`50`, `75`, or `100`) |
| `ulink/cmd/mute` | Broker → Desk | `ON` / `OFF` (also accepts `1`/`0`, `true`/`false`) |
| `ulink/cmd/dnd` | Broker → Desk | `ON`/`NOW`/`2`/`1`/`true` (Always On), `SCHED`/`SCHEDULE` (Scheduled hours), or `OFF`/`0`/`false` (Off) |
| `ulink/cmd/ring` | Broker → Desk | Any payload wakes the screen and plays the alert chime |

---

## 3. Home Assistant Auto-Discovery Entities

With MQTT discovery enabled in Home Assistant (default), the following 8 entities appear automatically under your device:

| Entity Type | Discovery Topic Suffix | Purpose |
| :--- | :--- | :--- |
| `sensor` | `homeassistant/sensor/<device>_outbox/config` | Last quick reply sent from the desk |
| `binary_sensor` | `homeassistant/binary_sensor/<device>_connectivity/config` | Online / offline status |
| `text` | `homeassistant/text/<device>_notify/config` | Send a text message to the desk screen |
| `number` | `homeassistant/number/<device>_volume/config` | Control speaker volume (`0`–`100`) |
| `number` | `homeassistant/number/<device>_brightness/config` | Control screen brightness |
| `switch` | `homeassistant/switch/<device>_mute/config` | Mute / unmute incoming message tones |
| `switch` | `homeassistant/switch/<device>_dnd/config` | Toggle Do Not Disturb |
| `button` | `homeassistant/button/<device>_ring/config` | Wake and ring the desk speaker |

---

## 4. Example Home Assistant Automations

### Send a Doorbell Alert & Ring the Desk

```yaml
alias: "Desk Alert - Doorbell"
trigger:
  - platform: state
    entity_id: binary_sensor.front_door_bell
    to: "on"
action:
  - service: mqtt.publish
    data:
      topic: "ulink/inbox"
      payload: "Front door bell pressed!"
  - service: mqtt.publish
    data:
      topic: "ulink/cmd/ring"
      payload: "1"
```

### Trigger an Action from a Desk Quick Reply

```yaml
alias: "Desk Quick Reply - On My Way"
trigger:
  - platform: mqtt
    topic: "ulink/outbox"
    payload: "On my way"
action:
  - service: notify.mobile_app_phone
    data:
      message: "Desk says: On my way!"
```

### Enable DND Automatically at Bedtime

```yaml
alias: "Desk - Bedtime DND"
trigger:
  - platform: time
    at: "22:30:00"
action:
  - service: mqtt.publish
    data:
      topic: "ulink/cmd/dnd"
      payload: "ON"
```
