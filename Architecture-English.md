# Architecture

*[Diese Seite ist auch auf Deutsch verfügbar: Architektur](Architektur)*

## Three-tier architecture + direct PLC connection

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

In addition, an independent background consumer reads stock events from RabbitMQ (see below), and a separate `PlcStorageGateway` reads the storage nodes (housing, lid magazines, high-rack) directly over OPC UA (see below, "Live storage levels").

## The order worker (`OrderWorkerHost`)

`backend/app/workers/order_worker_host.py` is the **only** component that holds the OPC UA connection to the PLC. It runs as a single background task (`asyncio.create_task`) and:

1. waits for **leadership** (`WorkerLeadership`, a DB-lock-based active/standby gate — only one backend process may talk to the PLC at a time),
2. watches both PLC slots (production and commissioning/delivery),
3. reconciles the persisted active run after a restart (`OrderRecoveryService`),
4. delegates each tick to the `OrderDispatchService`.

`production_queue.py` and `delivery_queue.py` are **pure facades** over the same shared `OrderWorkerHost` — they don't run their own loop, they forward `get_current_order_id()`/`get_worker_status()` to `host.diagnostics(OrderType.PRODUCTION|DELIVERY)`. This lets older call sites (e.g. `settings_router.py`, which needs to check whether an order of a given type is currently active) do a simple lookup without a direct dependency on the worker host.

`/productionorder/queue-status` and `/deliveryorder/queue-status` return pure DB/process diagnostics (`worker_running`, `worker_phase`, `queue_size`, `current_order_id`, `last_error`, …) **without touching the PLC** — useful for telling a stuck order apart from an in-progress connection attempt.

## Order pipeline (short version)

Every admitted order runs through a state machine (`RunPhase`: `queued → preparing → start_pending → running → completion_observed → awaiting_reset → completed`, with branches to `interrupted`/`review_required`). Details: [Data Model and API](Data-Model-and-API-English).

## RabbitMQ

Currently **actively wired up** is only the **inbound** direction: `backend/app/workers/storage_consumer.py` runs as its own background thread (no asyncio), consumes stock events (`snapshot`/`delta`) from an inbound queue, and writes them idempotently (deduplicated via `event_id`) into the `Storage` table. It is fully decoupled from the order worker/the PLC.

An **outbound** publisher class (`RabbitMQClient`/`send_storage_message` in `backend/app/clients/rabbitmq/base.py`) exists in the code but is **not called from anywhere currently running in the application** — no router, no service, no worker calls it. It's a building block for a future outbound publication of stock-quantity changes, not current behavior.

Message format details: [Configuration](Configuration-English) and [README → RabbitMQ Integration](https://github.com/Berufskolleg-Meschede/MESchede#rabbitmq-integration).

## Live storage levels (`PlcStorageGateway`)

As of [Issue #57](https://github.com/Berufskolleg-Meschede/MESchede/issues/57), the frontend's `/inventory` page **no longer** reads via `/storage`/RabbitMQ — it now reads live via `GET /plc-storage/`. `backend/app/clients/plc_storage_gateway.py` holds a **separate OPC UA connection, independent of the order worker's PLC connection**, in exactly one I/O thread (`ThreadPoolExecutor(max_workers=1)`), and on every request consistently reads four storage nodes under `DB_MES_Schnittstelle`:

- `LagerGehaeuse` — total plus per-color counts (red/silver/black)
- `MagazinDeckel_1` (blue) and `MagazinDeckel_2` (green) — one count each
- `LagerProdukte` — total plus per-product (salt/pepper) and per-color (red/silver/black) counts

If a read fails (`OSError`, `TimeoutError`, `KeyError`, `ValueError`, an OPC UA error), `/plc-storage/` responds with **503** and the connection is discarded (`reconnect()`), so the next attempt rebuilds it instead of reusing a broken state. The browse names of all four nodes are configurable the same way as the order nodes — via [Configuration](Configuration-English) — but their position in the tree is fixed. The old `/storage` endpoints and the RabbitMQ consumer keep running unchanged, but currently have no frontend caller anymore.
