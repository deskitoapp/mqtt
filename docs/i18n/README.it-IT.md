# Deskito MQTT: Broker & Client

**Broker MQTT 5 locale, client, explorer topic, dashboard IoT, QR ESP32 e bridge.**

Deskito MQTT (https://deskito.app) trasforma il tuo smartphone o tablet Android (e PC Windows) in un Broker MQTT completo e in un Client & Ispettore professionale per IoT, domotica, ESP32, Arduino e sistemi edge. Tutto funziona in locale, senza cloud, senza account e senza pubblicità.

### Effetto wow in 1 tap — pronti in 10 secondi

- Demo dal vivo istantanea: un tocco accende il Broker locale, collega il Client e avvia il simulatore IoT per vedere subito mappa animata, albero topic, grafici sparkline e pacchetti in tempo reale.
- QR Code & Codice ESP32 pronto: avvia il Broker in Wi-Fi o Hotspot e ottieni subito URI, QR Code e snippet pronti da copiare per ESP32 C++, MicroPython, Python e CLI.

### Broker MQTT locale completo (v3.1.1 & v5.0)

- Listener simultanei TCP (:1883), WebSocket (:8083) e TLS cifrato (:8883) con generatore CA e certificati locali 1-Tap.
- Utenti e permessi ACL visuali modificabili a caldo per pattern topic (Read & Write, Solo Lettura, Solo Scrittura).
- Persistenza SQLite per messaggi Retained e sessioni offline, metriche $SYS/broker/#, elenco client connessi con Disconnetti (Kick) e servizio background ottimizzato.

### Ispettore 4-in-1 & client multi-connessione

- Mappa Topologica dal vivo: osserva broker, client, sensori e bridge con impulsi animati del traffico.
- Albero Topic gerarchico espandibile: contatori per ramo, sparkline inline, pulizia massiva dei Retained (#) e "Fissa in Dashboard" con 1 tocco.
- Flusso con Record & Replay (2x) ed export immediato CSV / JSONL.
- Traffico Broker & Reason Code v5 leggibili, JSON Syntax Highlight, Vista Hex/Base64, Decoder intelligente Protobuf Wire / CBOR / MessagePack e Payload Diff visivo.
- Benchmark Latenza (min, avg, p50, p95, p99, msg/s), template dinamici ({{timestamp}}, {{counter}}, {{random:..}}) e Burst ×10.

### Dashboard studio, sensori, bridge & AI MCP

- Studio Dashboard: widget interattivi (Value, Sparkline, Toggle, Slider, Button, LED), Auto-Detect automatico dai topic live ed export/import workspace .dmqtt.
- Telefono come Nodo Sensore: pubblica batteria, accelerometro, luce (lux) e pressione con Home Assistant MQTT Auto-Discovery integrato.
- Broker-to-Broker Bridge (Store-and-Forward): raccogli dati in locale offline e sincronizza verso un broker remoto appena torna la rete.
- Regole locali & Alert offline + Server MCP locale (ReadOnly di default con Bearer Token e Audit Log) per diagnostica assistita dalla tua AI.

### Privacy e lingue

- 6 lingue incluse con cambio istantaneo e guida "Capire MQTT in 2 minuti": Italiano, English, Español, Français, Deutsch, Português.
- 100% locale, zero tracker, zero pubblicità. Gratuita per uso personale e didattico.

---

**Scarica Deskito MQTT:** [Google Play](https://play.google.com/store/apps/details?id=com.DataChasky.DeskitoMQTT) · [Windows](https://github.com/deskitoapp/mqtt/releases/latest)

[www.deskito.app](https://www.deskito.app/it/mqtt) · [English](../../README.md)
