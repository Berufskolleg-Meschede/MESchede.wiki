# Architektur

*This page is also available fully in English: [Architecture-English](Architecture-English)*

## Drei-Schichten-Architektur + direkte PLC-Anbindung

```
┌──────────────────────────────────────────────────────────┐
│                        Browser                           │
│              Next.js Frontend (Port 3000)                │
└───────────────────────────┬──────────────────────────────┘
                            │ HTTP / REST
┌───────────────────────────▼──────────────────────────────┐
│              FastAPI Backend (Port 8000)                  │
│  /storage  /plc-storage  /productionorder  /deliveryorder │
│  /orders  /settings  /analytics                            │
└──────────┬────────────────────────────────┬───────────────┘
           │ SQLAlchemy / psycopg           │ OPC UA
┌──────────▼───────────────────┐  ┌─────────▼───────────────┐
│   PostgreSQL Database         │  │   PLC (Siemens S7)       │
└────────────────────────────────┘  └──────────────────────────┘
```

Zusätzlich liest ein unabhängiger Hintergrund-Consumer Lagerbestandsmeldungen aus RabbitMQ (siehe unten), und ein eigenes `PlcStorageGateway` liest die Lagerknoten (Gehäuse, Deckelmagazine, Hochregal) direkt per OPC UA (siehe unten, Abschnitt „Live-Lagerbestand“).

## Der Auftrags-Worker (`OrderWorkerHost`)

`backend/app/workers/order_worker_host.py` ist die **einzige** Komponente, die die OPC-UA-Verbindung zur PLC hält. Sie läuft als ein einziger Hintergrund-Task (`asyncio.create_task`) und:

1. wartet auf **Leadership** (`WorkerLeadership`, ein DB-Lock-basiertes Active/Standby-Gate — nur ein Backend-Prozess darf gleichzeitig mit der PLC sprechen),
2. beobachtet beide PLC-Slots (Produktion und Kommissionierung/Lieferung),
3. gleicht nach einem Neustart den persistierten aktiven Lauf ab (`OrderRecoveryService`),
4. delegiert jeden Takt an den `OrderDispatchService`.

`production_queue.py` und `delivery_queue.py` sind **reine Fassaden** über denselben gemeinsamen `OrderWorkerHost` — sie führen keine eigene Schleife, sondern leiten `get_current_order_id()`/`get_worker_status()` an `host.diagnostics(OrderType.PRODUCTION|DELIVERY)` weiter. Das erlaubt älteren Aufrufstellen (z. B. `settings_router.py`, das prüfen muss, ob gerade ein Auftrag aktiv ist) eine einfache Abfrage ohne direkte Abhängigkeit vom Worker-Host.

`/productionorder/queue-status` und `/deliveryorder/queue-status` liefern reine DB-/Prozess-Diagnose (`worker_running`, `worker_phase`, `queue_size`, `current_order_id`, `last_error` …) **ohne PLC-Zugriff** — nützlich, um einen hängenden Auftrag von einem laufenden Verbindungsaufbau zu unterscheiden.

## Order-Pipeline (Kurzfassung)

Jeder angenommene Auftrag läuft durch eine Zustandsmaschine (`RunPhase`: `queued → preparing → start_pending → running → completion_observed → awaiting_reset → completed`, mit Abzweigen nach `interrupted`/`review_required`). Details siehe [Datenmodell und API](Datenmodell-und-API).

## RabbitMQ

Aktuell **aktiv verdrahtet** ist nur die **eingehende** Richtung: `backend/app/workers/storage_consumer.py` läuft als eigener Hintergrund-Thread (kein asyncio), konsumiert Bestandsmeldungen (`snapshot`/`delta`) aus einer Eingangsqueue und schreibt sie idempotent (dedupliziert über `event_id`) in die `Storage`-Tabelle. Er ist vollständig vom Auftrags-Worker/der PLC entkoppelt.

Eine **ausgehende** Publisher-Klasse (`RabbitMQClient`/`send_storage_message` in `backend/app/clients/rabbitmq/base.py`) existiert im Code, wird aber **von keiner laufenden Stelle der Anwendung aufgerufen** — kein Router, kein Service, kein Worker ruft sie auf. Sie ist ein Baustein für eine künftige ausgehende Veröffentlichung von Lagermengen-Änderungen, kein aktuelles Verhalten.

Details zum Nachrichtenformat: [Konfiguration](Konfiguration) und [README → RabbitMQ Integration](https://github.com/Berufskolleg-Meschede/MESchede#rabbitmq-integration).

## Live-Lagerbestand (`PlcStorageGateway`)

Seit [Issue #57](https://github.com/Berufskolleg-Meschede/MESchede/issues/57) liest die `/inventory`-Seite des Frontends **nicht mehr** über `/storage`/RabbitMQ, sondern live über `GET /plc-storage/`. `backend/app/clients/plc_storage_gateway.py` hält dafür eine **eigene, von der Auftrags-PLC-Verbindung unabhängige** OPC-UA-Verbindung in genau einem I/O-Thread (`ThreadPoolExecutor(max_workers=1)`) und liest bei jeder Anfrage konsistent vier Lagerknoten unterhalb von `DB_MES_Schnittstelle`:

- `LagerGehaeuse` — Gesamtzahl sowie Stückzahlen rot/silber/schwarz
- `MagazinDeckel_1` (blau) und `MagazinDeckel_2` (grün) — jeweils eine Stückzahl
- `LagerProdukte` — Gesamtzahl sowie Stückzahlen je Produkt (Salz/Pfeffer) und Farbe (rot/silber/schwarz)

Schlägt ein Lesevorgang fehl (`OSError`, `TimeoutError`, `KeyError`, `ValueError`, OPC-UA-Fehler), antwortet `/plc-storage/` mit **503** und die Verbindung wird verworfen (`reconnect()`), damit der nächste Versuch neu aufbaut statt einen kaputten Zustand weiterzuverwenden. Die Browse-Namen aller vier Knoten sind — wie bei den Auftragsknoten — über [Konfiguration](Konfiguration) einstellbar, ihre Position im Baum ist fest. Die alten `/storage`-Endpunkte und der RabbitMQ-Consumer laufen unverändert weiter, haben aber aktuell keinen Frontend-Aufrufer mehr.
