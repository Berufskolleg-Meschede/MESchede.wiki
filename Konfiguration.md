# Konfiguration

*This page is also available fully in English: [Configuration-English](Configuration-English)*

Zwei getrennte Konfigurationsebenen: **`.env`-Dateien** (Verbindungs-/Geheimniswerte, nur beim Start gelesen) und die **`Settings`-Tabelle** in der Datenbank (im Betrieb über `GET/PUT /settings/` änderbar).

## `.env`-Dateien

### `backend/.env` (siehe `backend/.env.example`)

| Variable | Zweck |
|---|---|
| `POSTGRES_USER`, `POSTGRES_PASSWORD`, `POSTGRES_DB`, `POSTGRES_HOST`, `POSTGRES_PORT` | Postgres-Zugang (müssen zu `backend/.env.db` passen) |
| `DATABASE_URL`, `ALEMBIC_DATABASE_URL` | Vollständige Verbindungs-URLs — **literal angeben**, nicht aus den `POSTGRES_*`-Variablen referenzieren |
| `OPC_UA_URL`, `OPC_UA_USER`, `OPC_UA_PASSWORD` | PLC-Endpunkt und Zugangsdaten |
| `RABBITMQ_URL` | AMQP-Verbindungs-URL |
| `RABBITMQ_STORAGE_INBOUND_QUEUE` | Name der Eingangsqueue für Bestandsmeldungen; ohne diesen Wert bleibt der Storage-Consumer deaktiviert, und er darf **nicht** `storage` lauten (das ist konzeptionell die Ausgangsqueue) |
| `STORAGE_STALE_AFTER_SECONDS` | Ab wann ein nicht aktualisierter Bestand als veraltet markiert wird (Default 3600) |
| `OPC_UA_CONTRACT_VERIFIED` | Nur bestätigte Produktcodes auswerten; ohne Bestätigung gilt Status `5` als Erfolg |
| `OPC_UA_PRODUCT_RESULTS` | JSON-Zuordnung bestätigter finaler Produktcodes zu Gut/Schlecht |
| `ORDER_POLL_INTERVAL_S`, `ORDER_REFRESH_INTERVAL_S`, `ORDER_STALE_AFTER_S`, `ORDER_START_TIMEOUT_S`, `ORDER_COMPLETION_TIMEOUT_S`, `ORDER_RESET_TIMEOUT_S`, `ORDER_REST_BUFFER_S` | Timeouts/Intervalle des Auftrags-Workers |

> `env_file`-Werte werden von Docker Compose **nicht shell-interpoliert** — `DATABASE_URL`/`ALEMBIC_DATABASE_URL` müssen die Werte wörtlich wiederholen.

### `backend/.env.db` (siehe `backend/.env.db.example`)

`POSTGRES_USER`, `POSTGRES_PASSWORD`, `POSTGRES_DB`, `POSTGRES_HOST`, `POSTGRES_PORT` — Zugangsdaten für den `db`-Container selbst.

### `frontend/.env` (siehe `frontend/.env.example`, nur Produktion relevant)

| Variable | Zweck |
|---|---|
| `MES_BACKEND_URL` | Ziel für den Auftrags-Proxy (`/api/mes/...` → `productionorder`, `deliveryorder`, `orders`) |
| `BACKEND_INTERNAL_URL` | Ziel für den generischen Proxy (`/api/...` → u. a. `settings`, `storage`, `analytics`). Ohne Angabe fällt die Route auf `http://localhost:8000` zurück — im Produktions-Container muss das auf `http://backend:8000` zeigen (siehe `docker-compose.prod.yml`) |

## `Settings`-Tabelle (DB-Singleton, `id=1`)

| Feld | Default | Bedeutung |
|---|---|---|
| `opcua_node_production_order` | `MESAuftragProduktion` | Root-Node für Produktionsaufträge |
| `opcua_node_delivery_order` | `MESAuftragKommissionieren` | Root-Node für Lieferungen/Kommissionierung |
| `polling_interval_ms` | `500` | PLC-Poll-Intervall, Grenzen `[100, 10000]` ms |
| `opcua_node_kopf` | `Kopf` | Kind-Node mit dem Auftragskopf |
| `opcua_node_inhalt` | `Inhalt` | Kind-Node mit Produktqueue/Inhalt |
| `opcua_node_feedback` | `Feedback` | Kind-Node mit dem Rückmeldestatus |
| `opcua_node_auftragssteuerung` | `Auftragssteuerung_MES` | MES-Kommando-/Steuer-Node |
| `opcua_node_status` | `StatusMES` | Status-Node unter Feedback |
| `opcua_node_produktqueue_pattern` | `Produktqueue[{index}]` | Namensmuster je Queue-Slot; muss `{index}` enthalten |
| `opcua_node_lager_gehaeuse` | `LagerGehaeuse` | Gehäuselager-Knoten (Gesamtzahl + rot/silber/schwarz), gelesen über `GET /plc-storage/` |
| `opcua_node_magazin_deckel_1` | `MagazinDeckel_1` | Deckelmagazin 1 (blau), Stückzahl |
| `opcua_node_magazin_deckel_2` | `MagazinDeckel_2` | Deckelmagazin 2 (grün), Stückzahl |
| `opcua_node_lager_produkte` | `LagerProdukte` | Hochregallager-Knoten (Gesamtzahl + je Produkt/Farbe) |

Nur die **Browse-Namen** sind konfigurierbar, nicht ihre strukturelle Position im Baum (die ist im OPC-UA-Client fest verdrahtet). Das gilt auch für die vier Lagerknoten oben — ihre Felder (z. B. `StueckzahlGesamt`, `StueckzahlRot`) sind im `PlcStorageGateway` fest verdrahtet, nur der Browse-Name des jeweiligen Elternknotens ist einstellbar. `settings_service.apply_settings()` hält zusätzlich einen In-Memory-Cache aktuell und spiegelt `polling_interval_ms` in `plc_handshake.POLL_INTERVAL_S`. Ändern über `PUT /settings/` ist jederzeit möglich — außer die Ziel-Node eines Auftragstyps, während ein Auftrag dieses Typs aktiv läuft (**409**); die Lagerknoten unterliegen dieser Sperre nicht.
