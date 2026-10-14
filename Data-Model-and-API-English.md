# Data Model and API

*[Diese Seite ist auch auf Deutsch verfügbar: Datenmodell und API](Datenmodell-und-API)*

Complete reference, verified against the code. Source: `backend/app/models/*.py`, `backend/app/routers/*.py`, `backend/app/services/*.py`.

## Two parallel order models

The code has **two** order concepts side by side:

- **Legacy CRUD** (`ProductionOrder`, `DeliveryOrder`, `Article`, `Storage`, `Machine`, `User`): simple SQLModel tables with an `OrderStatus` enum (`PENDING/IN_PROGRESS/ERROR/COMPLETED`). Independent of the PLC pipeline below.
- **Durable order pipeline** (currently actively used for `/productionorder`, `/deliveryorder`, `/orders`): `MesOrderRecord` → `OrderRunRecord` → `ProductUnitRecord` → optional `RunReviewRecord`.

## Durable order pipeline

| Model | Purpose |
|---|---|
| `MesOrderRecord` (`mes_order`) | Durable, type-bound order identity. Unique on `(order_type, order_id)` and `(order_type, plc_order_number)`; `accepted_sequence` is a global FIFO counter spanning **both** order types. |
| `OrderRunRecord` (`order_run`) | The actual state machine. `phase` (`RunPhase`), `version` (optimistic locking, starts at 1), `review_required`/`review_reason`, `manual_good_quantity`/`manual_error_quantity`, `has_manual_review`, timestamps. |
| `ProductUnitRecord` (`product_unit`) | One planned product unit per run. Unique on `(run_id, queue_index)`; `result` is `good`, `failed`, or `NULL`. |
| `RunReviewRecord` (`run_review`) | Idempotency and audit trail for manual reviews, including the full original request payload. |
| `DispatchStateRecord` (`dispatch_state`) | Singleton row: global `accepted_sequence` counter and `active_run_id` (which run exclusively holds the PLC). |
| `PlcSourceStateRecord` (`plc_source_state`) | Per order type: PLC connection health (`connection_status`, `last_success_at`, `error`), independent of run outcome. |

`RunPhase`: `queued → preparing → start_pending → running → completion_observed → awaiting_reset → completed`, with branches to `interrupted` and `review_required`. The public `status` (`pending/in_progress/completed/error/review_required`) is derived from the phase.

## API contracts

### `/storage` (legacy storage)

| Method | Path | Description |
|---|---|---|
| GET | `/storage/status` | RabbitMQ consumer status (`configured`, `connected`, `last_error`, staleness via `STORAGE_STALE_AFTER_SECONDS`) |
| GET | `/storage/` | All articles with stock (outer join — articles without a stock row appear with `quantity=null`) |
| GET/POST/PATCH | `/storage/{item_id}`, `/storage/{item_id}/{amount}` | Single-item access, creation, update, relative quantity change |

Currently has no frontend caller (see `/plc-storage` below and [Architecture](Architecture-English#live-storage-levels-plcstoragegateway)).

### `/plc-storage` (live storage levels, since [Issue #57](https://github.com/Berufskolleg-Meschede/MESchede/issues/57))

| Method | Path | Description |
|---|---|---|
| GET | `/plc-storage/` | Consistent live snapshot of `LagerGehaeuse` (total + red/silver/black), `MagazinDeckel_1`/`_2` (blue/green), and `LagerProdukte` (total + per product/color), read directly over OPC UA; **503** on PLC error |

Independent of the durable order pipeline and of the `/storage` RabbitMQ path; its own PLC connection via `PlcStorageGateway`. This is what the frontend's `/inventory` page actually polls.

### `/productionorder` and `/deliveryorder` (durable pipeline, identical contract per type)

| Method | Path | Description |
|---|---|---|
| GET | `.../` | Paginated (`offset`, `limit` 1–200), `search`, `status` filter → `OrderPageView` |
| GET | `.../queue-status` | Worker diagnostics, no PLC access |
| GET | `.../{order_id}` | Full `OrderView` including `units: ProductUnitView[]` |
| POST | `.../` | `OrderPayload` → **202** (admission dict); **503** if the worker isn't running |

Error mapping (centralized in `order_dependencies.execute_order_operation`): `OrderConflict → 409`, `LookupError → 404`, `ValueError → 422`, `SQLAlchemyError → 503`.

### `/orders` (combined + manual review)

| Method | Path | Description |
|---|---|---|
| GET | `/orders/overview` | `OverviewView`: combined summary, dispatch status, PLC source health per type, active/waiting runs — stored data only |
| POST | `/orders/runs/{run_id}/reviews` | `ReviewRequest` → `ReviewView`. Optimistically locked (`expected_version`), idempotent via `request_id` |

**Review rules** (`run_review_service.py`): same `request_id` with an identical payload → returns the unchanged result (idempotent); differing payload/`run_id` → `409`; `version` mismatch → `409`; quantities above the plan or below already-observed results → `422`. After a successful review, `phase` is set to `completed`/`interrupted` (only if `outcome != unknown`), `version` is incremented, and an audit entry is written.

If a **later** PLC observation contradicts an already-stored manual review, the run is automatically set back to `review_required` (reason: *"New PLC results contradict the manual quantity assessment."*).

### `/settings`

| Method | Path | Description |
|---|---|---|
| GET | `/settings/` | Current OPC UA node names + polling interval (loads/creates the singleton row) |
| PUT | `/settings/` | Update; **409** if `opcua_node_production_order`/`opcua_node_delivery_order` is changed while an order of that type is active |

All other fields (e.g. the polling interval) may be changed even while an order is active. Field reference: see [Configuration](Configuration-English).

### `/analytics`

| Method | Path | Description |
|---|---|---|
| GET | `/analytics/?from=&to=&order_type=` | Historical runs, merging two sources (see below) |

`analytics.list_runs()` merges:
- **Legacy rows** from the old `ProductionRun` table (filtered by `started_at`/`created_at`), and
- **Pipeline rows**, assembled from `MesOrderRecord` + `OrderRunRecord` + aggregated `ProductUnitRecord` counts.

`(order_type, order_id)` pairs already present in the new pipeline are filtered out of the legacy rows (no double-counting). Quantities (`processed_quantity`, `good_quantity`, `defective_quantity`) are reported **only** when `run.result_observed` is true — i.e. never before an actual PLC result has been observed. On backend startup, `mark_interrupted_runs_unknown()` marks all legacy runs still stuck at `queued`/`running` as `unknown` (`last_error_type="BackendRestart"`).

## Good/bad quantity logic (`product_result_service.py`)

A unit's result is derived from `settings.product_results[raw_status]` (configured via `OPC_UA_PRODUCT_RESULTS`, only effective when `OPC_UA_CONTRACT_VERIFIED=true`). If a status isn't mapped and the unit has no result yet, it is **assumed to be "good"** and `completion_assumed=True` is set — so an unknown mapping doesn't block completion, but marks it as "assumed". Once a result is set, it cannot be overwritten with a contradicting one (raises `OrderConflict`).

## Areas without independent test coverage

`backend/tests/` covers the order pipeline, the PLC handshake, settings, and the storage consumer very broadly (see [Development and Tests](Development-and-Tests-English)). `analytics.py`/`analytics_router.py`, as well as the review path in `orders_router.py`, have **no dedicated** test file — only incidental coverage via other tests. Implemented as current behavior, but with less test coverage than the rest of the pipeline.
