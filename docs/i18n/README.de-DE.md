# Deskito MQTT: Broker & Client

**Lokaler MQTT-5-Broker, Client, Topic-Baum, Dashboard, ESP32-QR, Bridge & MCP.**

Deskito MQTT (https://deskito.app) macht dein Android-Smartphone oder Tablet (und Windows-PC) zu einem vollwertigen lokalen MQTT-Broker, Multi-Client-Debugger, IoT-Dashboard-Studio und Protokoll-Inspektor für ESP32, Arduino, Smart Home und Edge-Systeme. 100 % lokal, ohne Cloud, ohne Konto, ohne Werbung.

### 1-tap live-demo — in 10 sekunden verbunden

- Sofort-Demo: Ein Tipp startet den lokalen Broker, verbindet den Client und erzeugt simulierte IoT-Daten für Live-Topologie, Baumansicht und Sparklines.
- QR-Code & fertige ESP32-Snippets: Broker per WLAN oder Hotspot starten und Code für ESP32 C++, MicroPython, Python oder CLI direkt kopieren.

### Vollwertiger lokaler mqtt-broker (v3.1.1 & v5.0)

- Gleichzeitiges Lauschen auf TCP (:1883), WebSocket (:8083) und 1-Tap-TLS (:8883) mit lokalem Root-CA-Generator.
- Visuelle Benutzer- & Topic-ACL-Verwaltung (Lesen/Schreiben) ohne Konfigurationsdateien.
- SQLite-Persistenz für Retained-Nachrichten, $SYS-Metriken, Live-Client-Verwaltung (Trennen/Kick) und akkuschonenden Hintergrunddienst.

### 4-in-1 inspektor & multi-verbindungs-client

- Animierte Live-Topologiekarte zwischen Broker, Clients, Sensoren und Bridges.
- Aufklappbarer hierarchischer Topic-Baum mit Zählern, Inline-Sparklines, Bulk-Retained-Löschung und 1-Klick-Pinning ans Dashboard.
- Stream mit Aufnahme & Replay (2x) sowie CSV-/JSONL-Export.
- Low-Level-Traffic-Inspektor mit verständlichen MQTT-5-Reason-Codes, farbigem JSON, Hex, Base64, Protobuf-Wire-/CBOR-/MessagePack-Decoder und visuellem Payload-Diff.
- Latenz-Benchmark (min, avg, p50, p95, p99), dynamische Platzhalter und Burst ×10.

### Dashboard, sensoren, bridge & lokaler mcp-server

- Dashboard Studio: Value-, Sparkline-, Toggle-, Slider-, Button- und LED-Karten, 1-Klick-Auto-Detect und .dmqtt-Export/Import.
- Smartphone als IoT-Sensorknoten: Akku, Beschleunigung, Licht (Lux) und Luftdruck mit Home Assistant MQTT Auto-Discovery.
- Store-and-Forward-Bridge zu Remote-Brokern + Offline-Alarmregeln + lokaler KI-MCP-Server (sicherer Nur-Lese-Standard mit Audit-Log).

### 6 sprachen • kostenlos für privatnutzung

- Inklusive „MQTT in 2 Minuten verstehen“-Guide in Deutsch, English, Italiano, Español, Français und Português.

---

**Herunterladen Deskito MQTT:** [Google Play](https://play.google.com/store/apps/details?id=com.DataChasky.DeskitoMQTT) · [Windows](https://github.com/deskitoapp/mqtt/releases/latest)

[www.deskito.app](https://www.deskito.app/de/mqtt) · [English](../../README.md)
