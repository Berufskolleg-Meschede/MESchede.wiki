# Architektur

## Drei-Schichten-Architektur + direkte PLC-Anbindung

```
┌──────────────────────────────────────────────────────────┐
│                        Browser                           │
│              Next.js Frontend (Port 3000)                │
└───────────────────────────┬──────────────────────────────┘
                            │ HTTP / REST
┌───────────────────────────▼──────────────────────────────┐
│              FastAPI Backend (Port 8000)                  │
│  /storage  /productionorder  /deliveryorder  /orders      │
│              /settings  /analytics                        │
└──────────┬────────────────────────────────┬───────────────┘
           │ SQLAlchemy / psycopg           │ OPC UA
┌──────────▼───────────────────┐  ┌─────────▼───────────────┐
│   PostgreSQL Database         │  │   PLC (Siemens S7)       │
└────────────────────────────────┘  └──────────────────────────┘
```

Zusätzlich liest ein unabhängiger Hintergrund-Consumer Lagerbestandsmeldungen aus RabbitMQ (siehe unten).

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
