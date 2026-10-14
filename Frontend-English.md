# Frontend

*[Diese Seite ist auch auf Deutsch verfügbar: Frontend](Frontend)*

Next.js (App Router), connected server-side to the FastAPI backend through two proxy routes. Page by page, as of the current code:

| Page | Shows real backend data? | Description |
|---|---|---|
| `/dashboard` | ✅ Yes | Combined operations overview via `GET /orders/overview`: stat tiles (pending/running/review needed/completed), per-type source freshness, dispatch/review hint, active runs with product-queue detail, FIFO waiting list. |
| `/production-orders`, `/delivery-orders` | ✅ Yes | Shared `OrdersSection` component: paginated, searchable, status-filterable order list, review dialog (posts a `RunReview` including an optimistic-concurrency/idempotency key against `POST /orders/runs/{run_id}/reviews`). |
| `/analytics` | ✅ Yes | Date-range and type filter against `GET /analytics/`; stat tiles + run table. **No charts** — `recharts` is present as a dependency but is not used anywhere in the code. |
| `/inventory` | ✅ Yes | Live storage levels via `GET /plc-storage/` (polled every 5 s): lid magazines (blue/green), housing storage (total + red/silver/black), and high-rack storage (total + per product/color), read directly from the PLC. **No longer** uses `GET /storage/` — see [Architecture → Live storage levels](Architecture-English#live-storage-levels-plcstoragegateway). On a PLC error (**503**), an error message is shown instead of stale values. |
| `/settings` | ✅ Yes | Form for the OPC UA node names and the polling interval via `GET/PUT /settings/`, including a visual node tree. |
| `/machines` | ❌ Empty stub | `export default function MachinePage() { return null }` — renders nothing and isn't linked in the sidebar navigation. Mock data for it exists in `lib/api.ts` but is called from nowhere. |
| `/` | – | Plain redirect to `/dashboard`. |

## Proxy mechanism

Two independent server-side Next.js routes forward requests to the backend:

- **`app/api/mes/[...path]/route.ts`** — only allows `GET`/`POST` for `productionorder`, `deliveryorder`, `orders`. Target: `MES_BACKEND_URL` (fallback `http://127.0.0.1:8000`).
- **`app/api/[...path]/route.ts`** (generic, all methods) and **`app/api/analytics/route.ts`** — used for `settings`, `storage`, `plc-storage`, `analytics`. Target: `BACKEND_INTERNAL_URL` (fallback `http://localhost:8000`) — explicitly set to `http://backend:8000` in the production Compose file.

Details on both variables: [Configuration](Configuration-English).

## Tests

- **Playwright e2e** (`playwright.config.ts`): starts an echo-fixture backend (`tests/support/backend-server.mjs`) and `next dev`; checks the `/api/mes` proxy (`tests/proxy.spec.ts`) and the order UI including the review dialog and responsive layout (`tests/orders.spec.ts`).
- **Preview harness** (`npm run dev:preview` / `test:preview`): starts the real frontend app against an in-memory fixture store (`PreviewOrderStore`, no backend/Postgres/PLC needed) with a visible notice banner (`MES_PREVIEW_MODE=true`). `tests/preview/store.test.mjs` tests the store directly (FIFO, idempotent/conflicting reviews, validation); `tests/preview/ui.spec.ts` drives the full UI flow including review and reset.
