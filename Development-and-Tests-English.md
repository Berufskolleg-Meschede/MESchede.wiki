# Development and Tests

*[Diese Seite ist auch auf Deutsch verfügbar: Entwicklung und Tests](Entwicklung-und-Tests)*

## Local setup

```bash
cd backend
pip install -r requirements.txt
alembic upgrade head
fastapi dev app/main.py       # with hot reload
```

```bash
cd frontend
npm install
npm run dev
```

In Docker, `backend/start.sh` automatically runs `alembic upgrade head` before starting — for local development outside of Compose, this has to be done manually.

## VS Code launch profiles (`.vscode/launch.json`)

| Profile | Difference |
|---|---|
| **Backend (FastAPI)** | `uvicorn --reload` — convenient for normal development, but a reload cancels running worker tasks and discards the queue |
| **Backend (FastAPI, PLC debugging)** | without `--reload` — for sessions with a real/simulated PLC connection, where the worker must not restart unexpectedly |

## Backend tests (`backend/tests/`, `cd backend && python3 -m pytest -q`)

Broad coverage of the order pipeline, the PLC handshake, and settings, including:

- **PLC/OPC UA**: `test_opc_ua_client.py` (node discovery, alias names, write/read, reset semantics), `test_plc_handshake.py`, `test_plc_order_gateway.py`, `test_mes_auftrag.py` (validation of the order contracts)
- **Order pipeline**: `test_order_dispatch.py`, `test_order_domain.py`, `test_order_recovery.py`, `test_order_reliability.py`, `test_order_repository.py`, `test_order_services.py`, `test_orders_api.py` (HTTP contracts), `test_order_migrations.py` (real Alembic upgrades against Postgres)
- **Settings & Storage**: `test_settings.py`, `test_storage_consumer.py`
- **Live storage levels**: `test_plc_storage_gateway.py` (connection setup/teardown, read errors, reconnect), `test_plc_storage_api.py` (HTTP contract of `GET /plc-storage/`, including 503), with additional coverage in `test_opc_ua_client.py`
- **Operations**: `test_worker_diagnostics.py`, `test_startup_script.py` (container entrypoint, waiting for DB readiness)

**Known gaps:** `analytics.py`/`analytics_router.py`, as well as the review path in `orders_router.py`, have no dedicated test file — only incidental coverage via other tests. `backend/app/workers/diagnostics.py` (`WorkerDiagnostics`) looks unused in the running code (not wired into `main.py`, not imported anywhere except by itself) — verify whether that is still accurate before documenting it as current behavior.

## Frontend tests

- **Playwright e2e** (`npm run test:e2e`): against an echo-fixture backend, checks proxy behavior and the order UI (see [Frontend](Frontend-English)).
- **Preview harness** (`npm run dev:preview` / `test:preview`): the real app against an in-memory fixture store, no backend/DB/PLC needed — convenient for pure UI work.

## Idea-to-spec harness

For features/bugfixes, this repo follows a fixed process defined in [`Harness/AGENTS.md`](https://github.com/Berufskolleg-Meschede/MESchede/blob/main/Harness/AGENTS.md). Short version and the Git branch convention: see [Contributing](Contributing-English).
