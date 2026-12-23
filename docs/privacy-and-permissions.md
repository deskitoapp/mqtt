# Deskito MQTT: privacy and permissions

Deskito apps work on your device. There is no Deskito account, no advertising, no tracking and no analytics, and no usage data is collected. This page lists exactly what the app can access and why.

## Network

The app opens network connections only to devices on your local network, and to an upstream broker if you set up a bridge. There is no Deskito server, no telemetry and no account.

```mermaid
flowchart LR
  dev["ESP32 · Arduino · Home Assistant"] <-->|"MQTT 1883 / 8083 / 8883"| app["Deskito MQTT<br/>broker + inspector"]
  app -->|"optional bridge you configure"| up[("Upstream broker")]
  app -.-x|"no Deskito server · no telemetry"| cloud(("Deskito cloud"))
```

## Android permissions

| Permission | Why |
| :--- | :--- |
| **INTERNET** | Required to open network sockets: the broker and client talk to devices on your local network. |
| **ACCESS_NETWORK_STATE, ACCESS_WIFI_STATE** | To show your LAN address and connection QR code. |
| **FOREGROUND_SERVICE, FOREGROUND_SERVICE_DATA_SYNC, WAKE_LOCK** | To keep the broker running with a visible notification while the screen is off. |
| **POST_NOTIFICATIONS** | To show the broker notification and alert rules. |

You can check them on your phone in **Settings → Apps → Deskito MQTT → Permissions**, or in the "About this app" section of the Google Play listing.

## Where your data is stored

- **Android:** in the app's private storage, readable only by the app.
- **Windows:** `%LOCALAPPDATA%\DeskitoMQTT`. The program itself is installed separately, so updating or uninstalling keeps your data. Delete this folder to reset the app.
- **Stored as:** On the device. Retained messages and offline queues in a local SQLite store.

## What is never collected

- No account, e-mail or phone number.
- No analytics, crash reporting or advertising identifiers.
- No contacts, location or call logs.

Full policy: [www.deskito.app/en/privacy](https://www.deskito.app/en/privacy). Questions: [deskitoapp@gmail.com](mailto:deskitoapp@gmail.com).
