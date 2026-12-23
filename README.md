<p align="center"><img src="assets/icon.png" width="112" alt="Deskito MQTT icon"></p>

<h1 align="center">Deskito MQTT</h1>

<p align="center"><strong>A complete MQTT toolkit that runs on your own phone or PC: broker, client, inspector and dashboards, with no cloud and no account.</strong><br>
<em>Relax, we've got this.</em></p>

<p align="center">
<a href="https://github.com/deskitoapp/mqtt/releases/latest"><img alt="Latest Windows release" src="https://img.shields.io/github/v/release/deskitoapp/mqtt?label=windows&color=F26B3A"></a>
<img alt="Android and Windows" src="https://img.shields.io/badge/platforms-Android%20%7C%20Windows-444">
<img alt="Works offline" src="https://img.shields.io/badge/works-offline-2e7d32">
<img alt="No account" src="https://img.shields.io/badge/account-not%20needed-2e7d32">
<img alt="Free for personal use" src="https://img.shields.io/badge/personal%20use-free-1565c0">
</p>

<p align="center">
<a href="#download"><b>Download</b></a> ·
<a href="#features">Features</a> ·
<a href="docs/faq.md">FAQ</a> ·
<a href="docs/privacy-and-permissions.md">Privacy</a> ·
<a href="https://www.deskito.app/en/mqtt">Website</a>
</p>

<p align="center"><img src="assets/windows.png" width="860" alt="Deskito MQTT running on Windows 11"></p>

Deskito MQTT puts a full MQTT 3.1.1 / 5.0 broker, a multi-connection client, a protocol inspector and a dashboard builder in one app for Android and Windows. Start a broker on your laptop or phone, point your ESP32, Arduino or Home Assistant at it, and watch every topic and packet live, without installing a server or creating an account.

## At a glance

| Topic | Details |
| :--- | :--- |
| **Platforms** | Android (Google Play) · Windows 10/11 x64 (installer or portable ZIP) |
| **Account** | Not needed. No sign-up, no ads, no tracking, no analytics. |
| **Network** | Local network only. The broker listens on your LAN; the optional bridge connects only to brokers you configure. |
| **Your data** | On the device. Retained messages and offline queues in a local SQLite store. |
| **Languages** | English, Italian, Spanish, French, German, Portuguese |
| **Price** | Free for personal and educational use |

## Who it's for

- Embedded and IoT developers testing ESP32, Arduino and MicroPython firmware
- Home automation users who want a local broker they can see inside
- Integrators and technicians debugging MQTT traffic on site, even without internet
- Teachers and students learning publish/subscribe with a live demo

## Download

| Platform | Get it |
| :--- | :--- |
| **Windows 10/11 (x64)** | [**Installer (.msi)**](https://github.com/deskitoapp/mqtt/releases/latest/download/DeskitoMQTT-windows-x64.msi) — recommended. Installs for your user only, no administrator rights, Start menu entry. |
| | [Portable ZIP](https://github.com/deskitoapp/mqtt/releases/latest/download/DeskitoMQTT-windows-x64-portable.zip) — unzip anywhere and run `Deskito MQTT.exe`. |
| **winget** | `winget install Deskito.MQTT` — available once the package is approved in the winget catalog. |
| **Android** | [Get it on Google Play](https://play.google.com/store/apps/details?id=com.DataChasky.DeskitoMQTT) |

All versions, release notes and `SHA256SUMS`: [Releases](https://github.com/deskitoapp/mqtt/releases). **Updating:** run the new installer over the old one, or replace the portable folder; your data lives in your user profile and is kept. **First launch:** the Windows build is not code-signed yet, so Windows may show an "unknown publisher" warning; compare the file's SHA-256 with `SHA256SUMS` on the release page.

<p align="center">
<img src="assets/01-home-topology.png" width="190" alt="Deskito MQTT on Android: home topology">
<img src="assets/02-broker-qr-esp32.png" width="190" alt="Deskito MQTT on Android: broker qr esp32">
<img src="assets/03-inspector-tree-diff.png" width="190" alt="Deskito MQTT on Android: inspector tree diff">
<img src="assets/04-dashboard-studio.png" width="190" alt="Deskito MQTT on Android: dashboard studio">
</p>

<a id="features"></a>

## Features

### Local broker (MQTT 3.1.1 and 5.0)

- TCP on port 1883, WebSocket on 8083 and TLS on 8883, all at the same time.
- One-tap local certificate authority to enable TLS without command-line tools.
- Users and topic-pattern access rules (read and write, read only, write only), edited visually: no configuration files.
- Retained messages and QoS 1/2 offline queues persisted in SQLite; `$SYS/broker/#` metrics; live client list with disconnect.

### Inspector and multi-connection client

- Live network map of broker, clients, sensors and bridges with traffic pulses.
- Collapsible topic tree with message counts, inline sparklines and bulk cleanup of retained messages.
- Chronological stream with session record and replay, export to CSV and JSONL.
- Packet inspector with readable MQTT 5 reason codes and payload views for JSON, hex, Base64, Protobuf wire format, CBOR and MessagePack, plus a visual payload diff.
- Round-trip latency benchmark (min, average, p50, p95, p99, messages per second) and payload templates such as `{{timestamp}}`, `{{counter}}` and `{{random:..}}`.

### Connect hardware in seconds

- Live demo: starts the broker, connects the client and runs simulated devices, so every screen has data immediately.
- Connection QR code and ready-to-paste snippets for ESP32 (C++), MicroPython, Python and the command line.

### Dashboards, sensors and bridge

- Dashboard studio with value, sparkline, toggle, slider, button and LED cards; auto-detect cards from live traffic; portable `.dmqtt` workspaces.
- Use an Android phone as a sensor node (battery, accelerometer, light, barometer) with Home Assistant MQTT discovery.
- Store-and-forward bridge: buffer topics while offline and forward them to an upstream broker with topic prefix remapping.
- Offline alert rules, and an optional local MCP server (read-only by default, bearer token, audit log) so assistant tools on the same machine can query the broker.

## How your data moves

```mermaid
flowchart LR
  dev["ESP32 · Arduino · Home Assistant"] <-->|"MQTT 1883 / 8083 / 8883"| app["Deskito MQTT<br/>broker + inspector"]
  app -->|"optional bridge you configure"| up[("Upstream broker")]
  app -.-x|"no Deskito server · no telemetry"| cloud(("Deskito cloud"))
```

The app opens network connections only to devices on your local network, and to an upstream broker if you set up a bridge. There is no Deskito server, no telemetry and no account.

## Technical details

| Item | Specification |
| :--- | :--- |
| **Protocols** | MQTT 3.1.1 and 5.0 over TCP, WebSocket and TLS |
| **Default ports** | 1883 (TCP), 8083 (WebSocket), 8883 (TLS) |
| **Payload views** | Text, JSON, hex, Base64, Protobuf wire, CBOR, MessagePack |
| **Export** | CSV, JSONL, `.dmqtt` workspace |
| **Snippets** | ESP32 C++, MicroPython, Python, CLI |

## On Windows

- The broker, client, inspector and dashboards work the same as on Android.
- Windows may ask to allow the app through the firewall the first time the broker starts: allow it on private networks so devices on your LAN can connect.
- Phone sensors (accelerometer, light, barometer) are available only on Android.
- Data folder: `%LOCALAPPDATA%\DeskitoMQTT`. Back it up to keep your work; it is not removed when you update or uninstall.

## Frequently asked questions

<details><summary><b>Can I run an MQTT broker on Windows without installing a server?</b></summary>

Yes. Install Deskito MQTT, open Broker and tap Start: it listens on port 1883 (and 8083 for WebSocket). Allow it through the Windows firewall on private networks so other devices can connect.

</details>

<details><summary><b>Which MQTT versions are supported?</b></summary>

MQTT 3.1.1 and 5.0, including MQTT 5 reason codes, user properties and retained messages.

</details>

<details><summary><b>How do I connect an ESP32 to the broker?</b></summary>

Open QR & ESP32 Code: the app shows the broker address and generates a ready-to-paste snippet for ESP32 C++ or MicroPython with your LAN address and port.

</details>

<details><summary><b>Can I use TLS?</b></summary>

Yes. The app creates a local certificate authority with one tap and serves TLS on port 8883. Devices need to trust that local CA.

</details>

<details><summary><b>Does it work without internet?</b></summary>

Yes. Everything runs on your device and local network. Internet is never required, and no data is sent to any Deskito server.

</details>

All 10 answers: [docs/faq.md](docs/faq.md)

## Good to know

- Designed for development, testing, small installations and field diagnostics, not as a clustered production broker.

**This page in other languages:** [de-DE](docs/i18n/README.de-DE.md) · [es-ES](docs/i18n/README.es-ES.md) · [fr-FR](docs/i18n/README.fr-FR.md) · [id](docs/i18n/README.id.md) · [it-IT](docs/i18n/README.it-IT.md) · [nl-NL](docs/i18n/README.nl-NL.md) · [pl-PL](docs/i18n/README.pl-PL.md) · [pt-BR](docs/i18n/README.pt-BR.md) · [tr-TR](docs/i18n/README.tr-TR.md)

## License and support

- Free for personal and educational use. Business use: see the [terms](https://www.deskito.app/en/terms) or write to [licenze@deskito.app](mailto:licenze@deskito.app).
- Privacy policy: [www.deskito.app/en/privacy](https://www.deskito.app/en/privacy) · details for this app: [privacy and permissions](docs/privacy-and-permissions.md).
- Questions and feedback: [deskitoapp@gmail.com](mailto:deskitoapp@gmail.com).
- Source code is not public. This repository hosts the Windows releases, documentation and changelog.

## More Deskito apps

| App | What it does |
| :--- | :--- |
| [Deskito Factory](https://github.com/deskitoapp/factory) | Read machine and PLC tags from your phone — no heavy vendor suites. |
| [Deskito Flow](https://github.com/deskitoapp/flow) | Plan a real project with Gantt and deadlines without a steep course. |
| [Deskito Notes](https://github.com/deskitoapp/notes) | Do the inspection and hand over the PDF report before leaving. |
| [Deskito Print](https://github.com/deskitoapp/print) | Print labels, barcodes and packing forms right from the warehouse. |
| [Deskito Diff](https://github.com/deskitoapp/diff) | Return to the exact spot and see what changed between two photos. |
| [Deskito Space](https://github.com/deskitoapp/space) | Walk through a room and get a 2D floor plan and a 360° tour in one file. |
| [Deskito Measure](https://github.com/deskitoapp/measure) | Count and measure parts in seconds from a single photo. |
| [Deskito Send](https://github.com/deskitoapp/send) | Move files and notes between phone and PC — no cables, no cloud. |
| [Deskito Pulse](https://github.com/deskitoapp/pulse) | Hear if a machine is unhealthy with your phone — before it breaks. |
| [Deskito Meeting](https://github.com/deskitoapp/meeting) | Real-time meeting minutes, offline and without recording. Nothing leaves the device. |
| [Deskito Expenses](https://github.com/deskitoapp/expenses) | Offline expense reports: receipts, mileage and trips ready in PDF and XLSX. |
| [Deskito Net](https://github.com/deskitoapp/net) | Your network explained on a live map: devices, open ports and checks offline. |

<p align="center"><sub>Deskito MQTT is part of <a href="https://www.deskito.app/en">Deskito</a>: simple apps for field and office work that run on your device, with no account and no cloud.</sub></p>
