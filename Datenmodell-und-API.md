# Datenmodell und API

*This page is also available fully in English: [Data-Model-and-API-English](Data-Model-and-API-English)*

Vollständige, aus dem Code verifizierte Referenz. Quelle: `backend/app/models/*.py`, `backend/app/routers/*.py`, `backend/app/services/*.py`.

## Zwei parallele Order-Modelle

Im Code existieren **zwei** Order-Konzepte nebeneinander:

- **Legacy-CRUD** (`ProductionOrder`, `DeliveryOrder`, `Article`, `Storage`, `Machine`, `User`): einfache SQLModel-Tabellen mit `OrderStatus`-Enum (`PENDING/IN_PROGRESS/ERROR/COMPLETED`). Unabhängig von der PLC-Pipeline unten.
- **Durable Order-Pipeline** (aktuell aktiv genutzt für `/productionorder`, `/deliveryorder`, `/orders`): `MesOrderRecord` → `OrderRunRecord` → `ProductUnitRecord` → optional `RunReviewRecord`.

## Durable Order-Pipeline

| Modell | Zweck |
|---|---|
| `MesOrderRecord` (`mes_order`) | Dauerhafte, typ-gebundene Auftragsidentität. Eindeutig über `(order_type, order_id)` und `(order_type, plc_order_number)`; `accepted_sequence` ist ein globaler FIFO-Zähler über **beide** Auftragstypen hinweg. |
| `OrderRunRecord` (`order_run`) | Die eigentliche Zustandsmaschine. `phase` (`RunPhase`), `version` (optimistisches Locking, startet bei 1), `review_required`/`review_reason`, `manual_good_quantity`/`manual_error_quantity`, `has_manual_review`, Zeitstempel. |
| `ProductUnitRecord` (`product_unit`) | Eine geplante Produkteinheit je Lauf. Eindeutig über `(run_id, queue_index)`; `result` ist `good`, `failed` oder `NULL`. |
| `RunReviewRecord` (`run_review`) | Idempotenz- und Audit-Trail für manuelle Reviews, inkl. des vollständigen ursprünglichen Request-Payloads. |
| `DispatchStateRecord` (`dispatch_state`) | Singleton-Zeile: globaler `accepted_sequence`-Zähler und `active_run_id` (welcher Lauf exklusiv die PLC belegt). |
| `PlcSourceStateRecord` (`plc_source_state`) | Pro Auftragstyp: PLC-Verbindungsgesundheit (`connection_status`, `last_success_at`, `error`), unabhängig vom Lauf-Ergebnis. |

`RunPhase`: `queued → preparing → start_pending → running → completion_observed → awaiting_reset → completed`, mit Abzweigen zu `interrupted` und `review_required`. Der öffentliche `status` (`pending/in_progress/completed/error/review_required`) wird aus der Phase abgeleitet.

## API-Verträge

### `/storage` (Legacy-Lager)

| Methode | Pfad | Beschreibung |
|---|---|---|
| GET | `/storage/status` | RabbitMQ-Consumer-Status (`configured`, `connected`, `last_error`, Staleness via `STORAGE_STALE_AFTER_SECONDS`) |
| GET | `/storage/` | Alle Artikel mit Bestand (Outer Join — Artikel ohne Bestandszeile erscheinen mit `quantity=null`) |
| GET/POST/PATCH | `/storage/{item_id}`, `/storage/{item_id}/{amount}` | Einzelzugriff, Anlage, Update, relative Mengenänderung |

Aktuell ohne Frontend-Aufrufer (siehe `/plc-storage` unten und [Architektur](Architektur#live-lagerbestand-plcstoragegateway)).

### `/plc-storage` (Live-Lagerbestand, seit [Issue #57](https://github.com/Berufskolleg-Meschede/MESchede/issues/57))

| Methode | Pfad | Beschreibung |
|---|---|---|
| GET | `/plc-storage/` | Konsistenter Live-Snapshot von `LagerGehaeuse` (Gesamt + rot/silber/schwarz), `MagazinDeckel_1`/`_2` (blau/grün) und `LagerProdukte` (Gesamt + je Produkt/Farbe), direkt per OPC UA gelesen; **503** bei PLC-Fehler |

Unabhängig von der Durable-Order-Pipeline und vom `/storage`-RabbitMQ-Pfad; eigene PLC-Verbindung über `PlcStorageGateway`. Das ist, was die `/inventory`-Seite des Frontends tatsächlich abfragt.

### `/productionorder` und `/deliveryorder` (Durable-Pipeline, identischer Vertrag je Typ)

| Methode | Pfad | Beschreibung |
|---|---|---|
| GET | `.../` | Paginiert (`offset`, `limit` 1–200), `search`, `status`-Filter → `OrderPageView` |
| GET | `.../queue-status` | Worker-Diagnose, kein PLC-Zugriff |
| GET | `.../{order_id}` | Volle `OrderView` inkl. `units: ProductUnitView[]` |
| POST | `.../` | `OrderPayload` → **202** (Admission-Dict); **503** falls Worker nicht läuft |

Fehler-Mapping (zentral in `order_dependencies.execute_order_operation`): `OrderConflict → 409`, `LookupError → 404`, `ValueError → 422`, `SQLAlchemyError → 503`.

### `/orders` (kombiniert + manuelle Review)

| Methode | Pfad | Beschreibung |
|---|---|---|
| GET | `/orders/overview` | `OverviewView`: kombinierte Summary, Dispatch-Status, PLC-Quellgesundheit je Typ, aktive/wartende Läufe — rein aus gespeicherten Daten |
| POST | `/orders/runs/{run_id}/reviews` | `ReviewRequest` → `ReviewView`. Optimistisch gesperrt (`expected_version`), idempotent über `request_id` |

**Review-Regeln** (`run_review_service.py`): gleiche `request_id` mit identischem Payload → unverändertes Ergebnis zurück (idempotent); abweichender Payload/`run_id` → `409`; `version`-Mismatch → `409`; Mengen über Plan oder unter bereits beobachteten Ergebnissen → `422`. Nach erfolgreicher Review wird `phase` auf `completed`/`interrupted` gesetzt (nur falls `outcome != unknown`), `version` erhöht, ein Audit-Eintrag geschrieben.

Widerspricht eine **spätere** PLC-Beobachtung einer bereits gespeicherten manuellen Review, wird der Lauf automatisch wieder auf `review_required` gesetzt (Grund: *„Neue PLC-Ergebnisse widersprechen der manuellen Mengenbewertung.“*).

### `/settings`

| Methode | Pfad | Beschreibung |
|---|---|---|
| GET | `/settings/` | Aktuelle OPC-UA-Node-Namen + Polling-Intervall (lädt/erzeugt die Singleton-Zeile) |
| PUT | `/settings/` | Update; **409** falls `opcua_node_production_order`/`opcua_node_delivery_order` geändert wird, während ein Auftrag dieses Typs aktiv ist |

Alle übrigen Felder (z. B. Polling-Intervall) dürfen auch bei aktivem Auftrag geändert werden. Feld-Referenz: siehe [Konfiguration](Konfiguration).

### `/analytics`

| Methode | Pfad | Beschreibung |
|---|---|---|
| GET | `/analytics/?from=&to=&order_type=` | Historische Läufe, vereint zwei Quellen (siehe unten) |

`analytics.list_runs()` vereint:
- **Legacy-Zeilen** aus der alten `ProductionRun`-Tabelle (gefiltert nach `started_at`/`created_at`), und
- **Pipeline-Zeilen**, zusammengesetzt aus `MesOrderRecord` + `OrderRunRecord` + aggregierten `ProductUnitRecord`-Zählern.

Bereits in der neuen Pipeline vorhandene `(order_type, order_id)`-Paare werden aus den Legacy-Zeilen herausgefiltert (keine Doppelzählung). Mengen (`processed_quantity`, `good_quantity`, `defective_quantity`) werden **nur** gemeldet, wenn `run.result_observed` wahr ist — also nie, bevor ein tatsächliches PLC-Ergebnis beobachtet wurde. Beim Backend-Start markiert `mark_interrupted_runs_unknown()` alle noch `queued`/`running` hängenden Legacy-Läufe als `unknown` (`last_error_type="BackendRestart"`).

## Gut/Schlecht-Mengenlogik (`product_result_service.py`)

Das Ergebnis einer Einheit wird aus `settings.product_results[raw_status]` abgeleitet (konfiguriert über `OPC_UA_PRODUCT_RESULTS`, nur wirksam wenn `OPC_UA_CONTRACT_VERIFIED=true`). Ist ein Status nicht zugeordnet und die Einheit hat noch kein Ergebnis, wird sie **als „gut“ angenommen** und `completion_assumed=True` gesetzt — eine unbekannte Zuordnung blockiert also nicht den Abschluss, macht ihn aber als „angenommen“ kenntlich. Ein einmal gesetztes Ergebnis kann nicht widersprüchlich überschrieben werden (löst `OrderConflict` aus).

## Nicht unabhängig getestete Bereiche

`backend/tests/` deckt die Order-Pipeline, den PLC-Handshake, die Settings und den Storage-Consumer sehr breit ab (siehe [Entwicklung und Tests](Entwicklung-und-Tests)). `analytics.py`/`analytics_router.py` sowie der Review-Pfad über `orders_router.py` haben **keine eigene** Testdatei — nur beiläufige Abdeckung über andere Tests. Als aktuelles Verhalten implementiert, aber mit geringerer Testabdeckung als der Rest der Pipeline.
