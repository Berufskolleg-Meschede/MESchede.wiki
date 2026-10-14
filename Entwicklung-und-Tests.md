# Entwicklung und Tests

*This page is also available fully in English: [Development-and-Tests-English](Development-and-Tests-English)*

## Lokales Setup

```bash
cd backend
pip install -r requirements.txt
alembic upgrade head
fastapi dev app/main.py       # mit Hot-Reload
```

```bash
cd frontend
npm install
npm run dev
```

Im Docker-Betrieb führt `backend/start.sh` `alembic upgrade head` automatisch vor dem Start aus — bei lokaler Entwicklung außerhalb von Compose muss das manuell passieren.

## VS-Code-Launch-Profile (`.vscode/launch.json`)

| Profil | Unterschied |
|---|---|
| **Backend (FastAPI)** | `uvicorn --reload` — praktisch für normale Entwicklung, aber ein Reload bricht laufende Worker-Tasks und verwirft die Queue |
| **Backend (FastAPI, PLC debugging)** | ohne `--reload` — für Sitzungen mit echter/simulierter PLC-Verbindung, bei denen der Worker nicht unerwartet neu starten darf |

## Backend-Tests (`backend/tests/`, `cd backend && python3 -m pytest -q`)

Breite Abdeckung der Order-Pipeline, des PLC-Handshakes und der Settings, u. a.:

- **PLC/OPC-UA**: `test_opc_ua_client.py` (Node-Discovery, Alias-Namen, Schreiben/Lesen, Reset-Semantik), `test_plc_handshake.py`, `test_plc_order_gateway.py`, `test_mes_auftrag.py` (Validierung der Auftragskontrakte)
- **Order-Pipeline**: `test_order_dispatch.py`, `test_order_domain.py`, `test_order_recovery.py`, `test_order_reliability.py`, `test_order_repository.py`, `test_order_services.py`, `test_orders_api.py` (HTTP-Verträge), `test_order_migrations.py` (echte Alembic-Upgrades gegen Postgres)
- **Settings & Storage**: `test_settings.py`, `test_storage_consumer.py`
- **Live-Lagerbestand**: `test_plc_storage_gateway.py` (Verbindungsaufbau/-abbruch, Lesefehler, Reconnect), `test_plc_storage_api.py` (HTTP-Vertrag von `GET /plc-storage/`, inkl. 503), ergänzend in `test_opc_ua_client.py`
- **Betrieb**: `test_worker_diagnostics.py`, `test_startup_script.py` (Container-Entrypoint, Wartet auf DB-Bereitschaft)

**Bekannte Lücken:** Für `analytics.py`/`analytics_router.py` und den Review-Pfad über `orders_router.py` gibt es keine eigene Testdatei — nur beiläufige Abdeckung über andere Tests. `backend/app/workers/diagnostics.py` (`WorkerDiagnostics`) wirkt im laufenden Code unbenutzt (nicht in `main.py` verdrahtet, nirgends importiert außer in sich selbst) — vor einer Doku als „aktuelles Verhalten“ erst verifizieren, ob das noch zutrifft.

## Frontend-Tests

- **Playwright e2e** (`npm run test:e2e`): gegen einen Echo-Fixture-Backend, prüft Proxy-Verhalten und das Auftrags-UI (siehe [Frontend](Frontend)).
- **Preview-Harness** (`npm run dev:preview` / `test:preview`): echte App gegen einen in-memory Fixture-Store, kein Backend/DB/PLC nötig — praktisch für reine UI-Arbeit.

## Idea-to-Spec-Harness

Dieses Repo folgt für Features/Bugfixes einem festen Ablauf, definiert in [`Harness/AGENTS.md`](https://github.com/Berufskolleg-Meschede/MESchede/blob/main/Harness/AGENTS.md). Kurzfassung und Git-Branch-Konvention: siehe [Mitwirken](Mitwirken).
