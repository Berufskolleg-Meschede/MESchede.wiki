# Frontend

*This page is also available fully in English: [Frontend-English](Frontend-English)*

Next.js (App Router), serverseitig über zwei Proxy-Routen mit dem FastAPI-Backend verbunden. Seite für Seite, Stand aktueller Code:

| Seite | Zeigt echte Backend-Daten? | Beschreibung |
|---|---|---|
| `/dashboard` | ✅ Ja | Kombinierte Betriebsübersicht über `GET /orders/overview`: Stat-Kacheln (ausstehend/laufend/Review nötig/abgeschlossen), Quellen-Frische je Typ, Dispatch-/Review-Hinweis, aktive Läufe mit Produktqueue-Detail, FIFO-Warteliste. |
| `/production-orders`, `/delivery-orders` | ✅ Ja | Gemeinsame `OrdersSection`-Komponente: paginierte, durchsuchbare, nach Status filterbare Auftragsliste, Review-Dialog (postet `RunReview` inkl. Optimistic-Concurrency/Idempotenz-Key gegen `POST /orders/runs/{run_id}/reviews`). |
| `/analytics` | ✅ Ja | Datumsbereich- und Typfilter gegen `GET /analytics/`; Stat-Kacheln + Lauftabelle. **Keine Diagramme** — `recharts` ist als Abhängigkeit vorhanden, wird aber nirgends im Code verwendet. |
| `/inventory` | ✅ Ja | Live-Lagerbestand über `GET /plc-storage/` (Polling alle 5 s): Deckelmagazine (blau/grün), Gehäuselager (gesamt + rot/silber/schwarz) und Hochregallager (gesamt + je Produkt/Farbe), direkt aus der SPS. Nutzt **nicht mehr** `GET /storage/` — siehe [Architektur → Live-Lagerbestand](Architektur#live-lagerbestand-plcstoragegateway). Bei PLC-Fehler (**503**) erscheint ein Fehlerhinweis statt veralteter Werte. |
| `/settings` | ✅ Ja | Formular für die OPC-UA-Node-Namen und das Polling-Intervall über `GET/PUT /settings/`, inkl. visuellem Node-Baum. |
| `/machines` | ❌ Leerer Stub | `export default function MachinePage() { return null }` — rendert nichts und ist nicht in der Sidebar-Navigation verlinkt. Mock-Daten dafür existieren in `lib/api.ts`, werden aber von nirgends aufgerufen. |
| `/` | – | Reiner Redirect auf `/dashboard`. |

## Proxy-Mechanismus

Zwei unabhängige serverseitige Next.js-Routen reichen Anfragen an das Backend weiter:

- **`app/api/mes/[...path]/route.ts`** — erlaubt nur `GET`/`POST` für `productionorder`, `deliveryorder`, `orders`. Ziel: `MES_BACKEND_URL` (Fallback `http://127.0.0.1:8000`).
- **`app/api/[...path]/route.ts`** (generisch, alle Methoden) und **`app/api/analytics/route.ts`** — genutzt für `settings`, `storage`, `plc-storage`, `analytics`. Ziel: `BACKEND_INTERNAL_URL` (Fallback `http://localhost:8000`) — im Produktions-Compose explizit auf `http://backend:8000` gesetzt.

Details zu beiden Variablen: [Konfiguration](Konfiguration).

## Tests

- **Playwright e2e** (`playwright.config.ts`): startet einen Echo-Fixture-Backend (`tests/support/backend-server.mjs`) und `next dev`; prüft den `/api/mes`-Proxy (`tests/proxy.spec.ts`) und das Auftrags-UI inkl. Review-Dialog, responsives Layout (`tests/orders.spec.ts`).
- **Preview-Harness** (`npm run dev:preview` / `test:preview`): startet die echte Frontend-App gegen einen in-memory Fixture-Store (`PreviewOrderStore`, kein Backend/Postgres/PLC nötig) mit sichtbarem Hinweis-Banner (`MES_PREVIEW_MODE=true`). `tests/preview/store.test.mjs` testet den Store direkt (FIFO, idempotente/konfliktbehaftete Reviews, Validierung), `tests/preview/ui.spec.ts` fährt den vollen UI-Flow inkl. Review und Reset.
