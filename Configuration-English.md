# Configuration

*[Diese Seite ist auch auf Deutsch verfügbar: Konfiguration](Konfiguration)*

Two separate configuration layers: **`.env` files** (connection/secret values, read only at startup) and the **`Settings` table** in the database (changeable at runtime via `GET/PUT /settings/`).

## `.env` files

### `backend/.env` (see `backend/.env.example`)

| Variable | Purpose |
|---|---|
| `POSTGRES_USER`, `POSTGRES_PASSWORD`, `POSTGRES_DB`, `POSTGRES_HOST`, `POSTGRES_PORT` | Postgres access (must match `backend/.env.db`) |
| `DATABASE_URL`, `ALEMBIC_DATABASE_URL` | Full connection URLs — **spell them out literally**, don't reference the `POSTGRES_*` variables |
| `OPC_UA_URL`, `OPC_UA_USER`, `OPC_UA_PASSWORD` | PLC endpoint and credentials |
| `RABBITMQ_URL` | AMQP connection URL |
| `RABBITMQ_STORAGE_INBOUND_QUEUE` | Name of the inbound queue for stock events; without this value the storage consumer stays disabled, and it must **not** be `storage` (that's conceptually the outbound queue) |
| `STORAGE_STALE_AFTER_SECONDS` | How long before stock not updated is marked stale (default 3600) |
| `OPC_UA_CONTRACT_VERIFIED` | Only evaluate confirmed product codes; without confirmation, status `5` counts as success |
| `OPC_UA_PRODUCT_RESULTS` | JSON mapping of confirmed final product codes to good/bad |
| `ORDER_POLL_INTERVAL_S`, `ORDER_REFRESH_INTERVAL_S`, `ORDER_STALE_AFTER_S`, `ORDER_START_TIMEOUT_S`, `ORDER_COMPLETION_TIMEOUT_S`, `ORDER_RESET_TIMEOUT_S`, `ORDER_REST_BUFFER_S` | Timeouts/intervals of the order worker |

> `env_file` values are **not** shell-interpolated by Docker Compose — `DATABASE_URL`/`ALEMBIC_DATABASE_URL` must repeat the literal values rather than reference other variables.

### `backend/.env.db` (see `backend/.env.db.example`)

`POSTGRES_USER`, `POSTGRES_PASSWORD`, `POSTGRES_DB`, `POSTGRES_HOST`, `POSTGRES_PORT` — credentials for the `db` container itself.

### `frontend/.env` (see `frontend/.env.example`, production only)

| Variable | Purpose |
|---|---|
| `MES_BACKEND_URL` | Target for the order proxy (`/api/mes/...` → `productionorder`, `deliveryorder`, `orders`) |
| `BACKEND_INTERNAL_URL` | Target for the generic proxy (`/api/...` → among others `settings`, `storage`, `plc-storage`, `analytics`). Without a value, the route falls back to `http://localhost:8000` — in the production container this must point to `http://backend:8000` (see `docker-compose.prod.yml`) |

## `Settings` table (DB singleton, `id=1`)

| Field | Default | Meaning |
|---|---|---|
| `opcua_node_production_order` | `MESAuftragProduktion` | Root node for production orders |
| `opcua_node_delivery_order` | `MESAuftragKommissionieren` | Root node for deliveries/commissioning |
| `polling_interval_ms` | `500` | PLC poll interval, bounds `[100, 10000]` ms |
| `opcua_node_kopf` | `Kopf` | Child node holding the order header |
| `opcua_node_inhalt` | `Inhalt` | Child node holding the product queue/content |
| `opcua_node_feedback` | `Feedback` | Child node holding the feedback status |
| `opcua_node_auftragssteuerung` | `Auftragssteuerung_MES` | MES command/control node |
| `opcua_node_status` | `StatusMES` | Status node under Feedback |
| `opcua_node_produktqueue_pattern` | `Produktqueue[{index}]` | Name pattern per queue slot; must contain `{index}` |
| `opcua_node_lager_gehaeuse` | `LagerGehaeuse` | Housing storage node (total + red/silver/black), read via `GET /plc-storage/` |
| `opcua_node_magazin_deckel_1` | `MagazinDeckel_1` | Lid magazine 1 (blue), count |
| `opcua_node_magazin_deckel_2` | `MagazinDeckel_2` | Lid magazine 2 (green), count |
| `opcua_node_lager_produkte` | `LagerProdukte` | High-rack storage node (total + per product/color) |

Only the **browse names** are configurable, not their structural position in the tree (that is hardwired in the OPC UA client). The same applies to the four storage nodes above — their fields (e.g. `StueckzahlGesamt`, `StueckzahlRot`) are hardwired in `PlcStorageGateway`, only the browse name of each parent node is adjustable. `settings_service.apply_settings()` additionally keeps an in-memory cache up to date and mirrors `polling_interval_ms` into `plc_handshake.POLL_INTERVAL_S`. Changes via `PUT /settings/` are possible at any time — except the target node of an order type while an order of that type is active (**409**); the storage nodes are not subject to this lock.
