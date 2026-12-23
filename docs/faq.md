# Deskito MQTT: frequently asked questions

## Can I run an MQTT broker on Windows without installing a server?

Yes. Install Deskito MQTT, open Broker and tap Start: it listens on port 1883 (and 8083 for WebSocket). Allow it through the Windows firewall on private networks so other devices can connect.

## Which MQTT versions are supported?

MQTT 3.1.1 and 5.0, including MQTT 5 reason codes, user properties and retained messages.

## How do I connect an ESP32 to the broker?

Open QR & ESP32 Code: the app shows the broker address and generates a ready-to-paste snippet for ESP32 C++ or MicroPython with your LAN address and port.

## Can I use TLS?

Yes. The app creates a local certificate authority with one tap and serves TLS on port 8883. Devices need to trust that local CA.

## Does it work without internet?

Yes. Everything runs on your device and local network. Internet is never required, and no data is sent to any Deskito server.

## Can I inspect binary payloads?

Yes: hex, Base64, Protobuf wire format, CBOR and MessagePack views are built in, plus a visual diff between two payloads.

## Can I use my phone as a sensor for Home Assistant?

Yes, on Android: the app publishes battery, accelerometer, light and barometer readings with Home Assistant MQTT discovery, so entities appear automatically.

## What does the bridge do?

It subscribes to topics on your local broker, buffers them while the upstream broker is unreachable, and forwards them when the connection returns, optionally with a topic prefix.

## How do I measure latency?

Use the benchmark in the inspector: it reports min, average, p50, p95 and p99 round-trip times and the message rate.

## Is it free?

It is free for personal and educational use. For business use, see the licensing information on deskito.app.

---

**Download Deskito MQTT:** [Google Play](https://play.google.com/store/apps/details?id=com.DataChasky.DeskitoMQTT) · [Windows](https://github.com/deskitoapp/mqtt/releases/latest)

More: [Deskito MQTT on deskito.app](https://www.deskito.app/en/mqtt) · [Privacy and permissions](privacy-and-permissions.md)
