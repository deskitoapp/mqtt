<p align="center"><img src="assets/icon.png" width="96" alt="Deskito MQTT icon"></p>

<h1 align="center">Deskito MQTT</h1>

<p align="center"><strong>Local MQTT broker, live topic inspector, bridge and IoT dashboards offline.</strong><br>
Local MQTT 5 broker, client, topic explorer, IoT dashboard, ESP32 QR & bridge.<br>
<em>Relax, we've got this.</em></p>

<p align="center">
<a href="#download">Download</a> ·
<a href="#privacy">Privacy</a> ·
<a href="https://www.deskito.app/en/mqtt">Website</a> ·
<a href="https://github.com/deskitoapp">More Deskito apps</a>
</p>

<p align="center"><img src="assets/feature-graphic-1024x500.png" width="720" alt="Deskito MQTT"></p>

<p align="center">
<img src="assets/01-home-topology.png" width="200" alt="Deskito MQTT screenshot">
<img src="assets/02-broker-qr-esp32.png" width="200" alt="Deskito MQTT screenshot">
<img src="assets/03-inspector-tree-diff.png" width="200" alt="Deskito MQTT screenshot">
<img src="assets/04-dashboard-studio.png" width="200" alt="Deskito MQTT screenshot">
</p>

## Download

| Platform | How |
| :--- | :--- |
| **Android** | [Google Play](https://play.google.com/store/apps/details?id=com.DataChasky.DeskitoMQTT) |
| **Windows 10/11 (x64)** | [Download the installer](https://github.com/deskitoapp/mqtt/releases/latest/download/DeskitoMQTT-windows-x64.msi) (recommended: for your user only, no administrator rights, Start menu entry) · [Portable ZIP](https://github.com/deskitoapp/mqtt/releases/latest/download/DeskitoMQTT-windows-x64-portable.zip) — unzip anywhere and run `Deskito MQTT.exe`. All versions and checksums: [Releases](https://github.com/deskitoapp/mqtt/releases) |

Updating on Windows: run the new installer over the old one (or replace the folder of the portable ZIP). Your data lives in your user profile, not in the app folder, and stays when you update or uninstall. The Windows build is not code-signed yet: Windows may warn about an unknown publisher on first launch; compare the file with `SHA256SUMS` on the release page.

## What it does

Deskito MQTT (https://deskito.app) turns your Android phone or tablet (and Windows PC) into a complete local MQTT Broker, Multi-Connection Client, Visual Dashboard Studio, and Pro Protocol Inspector for IoT, smart home, ESP32, Arduino, and edge development. 100% local, zero cloud lock-in, zero accounts, zero ads.

### 1-tap live demo — connect hardware in 10 seconds

- Instant Live Demo: one tap starts the local Broker, connects the built-in Client, and runs simulated IoT devices so you see live network topology, topic trees, sparklines, and packet logs immediately.
- Instant QR & Firmware Snippets: start your Broker over Wi-Fi or Hotspot and copy ready-to-paste snippets for ESP32 C++, MicroPython, Python, CLI, or scan the connection QR code.

### Full local MQTT broker (v3.1.1 & v5.0)

- Simultaneous TCP (:1883), WebSocket (:8083), and 1-Tap encrypted TLS (:8883) with built-in local Root CA generator.
- Live visual Users & topic-pattern ACLs (Read & Write, Read Only, Write Only) with zero config files.
- SQLite persistence for Retained messages and offline QoS 1/2 queues, $SYS/broker/# metrics, Live Client Manager (Kick), and battery-aware Android foreground service.

### 4-in-1 inspector & multi-connection client

- Live Network Topology Map: watch broker, clients, sensors, and bridges with animated live traffic pulses.
- Collapsible Hierarchical Topic Tree: folder counts, inline sparklines, bulk Retained cleanup, and 1-click Pin to Dashboard.
- Chronological Stream with Session Record & Replay (2x) and instant CSV / JSONL export.
- Broker Traffic Inspector with human-readable MQTT 5.0 Reason Codes, syntax-colored JSON, Hex, Base64, smart Protobuf Wire / CBOR / MessagePack decoder, and visual Payload Diff.
- Round-trip Latency Benchmark (min, avg, p50, p95, p99, msg/s), dynamic payload variables ({{timestamp}}, {{counter}}, {{random:..}}), and Burst ×10.

### Dashboard studio, sensors, bridge & AI MCP

- Studio Dashboard: interactive Value, Sparkline, Toggle, Slider, Button, and LED cards, 1-click Auto-Detect from live traffic, and portable .dmqtt workspace export/import.
- Phone as IoT Sensor Node: stream battery, accelerometer, light (lux), and barometer with native Home Assistant MQTT Auto-Discovery.
- Store-and-Forward Broker Bridge: buffer field topics offline and automatically sync to upstream brokers with topic prefix remapping.
- Offline Alert Rules + Local MCP Server (safe ReadOnly default, Bearer Token, Audit Log) for AI-assisted broker diagnostics.

### 6 languages & zero ads

- Instant in-app switcher + "Understand MQTT in 2 Minutes" guide in English, Italiano, Español, Français, Deutsch, Português.
- Free for personal and educational use. Zero ads, zero tracking.

**Other languages:** [de-DE](docs/i18n/README.de-DE.md) · [es-ES](docs/i18n/README.es-ES.md) · [fr-FR](docs/i18n/README.fr-FR.md) · [id](docs/i18n/README.id.md) · [it-IT](docs/i18n/README.it-IT.md) · [nl-NL](docs/i18n/README.nl-NL.md) · [pl-PL](docs/i18n/README.pl-PL.md) · [pt-BR](docs/i18n/README.pt-BR.md) · [tr-TR](docs/i18n/README.tr-TR.md)

## Privacy

- Works offline. No account, no ads, no tracking, no analytics.
- Your files stay on your device, or travel only over your own local network when you send them.
- Privacy policy: [www.deskito.app/en/privacy](https://www.deskito.app/en/privacy) · Terms: [www.deskito.app/en/terms](https://www.deskito.app/en/terms)

## About

Deskito MQTT is part of [Deskito](https://www.deskito.app/en), a family of offline-first apps for Android and Windows. Source code is not public; this repository hosts the Windows releases, documentation and changelog.

Questions: [deskitoapp@gmail.com](mailto:deskitoapp@gmail.com) · Website: [www.deskito.app/en/mqtt](https://www.deskito.app/en/mqtt)
