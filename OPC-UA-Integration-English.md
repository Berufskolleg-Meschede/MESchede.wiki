# OPC-UA Integration

*[Diese Seite ist auch auf Deutsch verfügbar: OPC-UA-Integration](OPC-UA-Integration)*

This page briefly summarizes the current state. The **authoritative, complete** description (node details, sequence, test instructions) lives in [`docs/opc-ua-integration.md`](https://github.com/Berufskolleg-Meschede/MESchede/blob/main/docs/opc-ua-integration.md) in the repository — please consult that instead of duplicating it here, so there aren't two diverging sources of truth.

## Quick overview

- Production uses `DB_MES_Schnittstelle.MESAuftragProduktion`; commissioning/delivery uses the commissioning node (`MESAuftragKommissionieren`, with support for the spelling actually used on the PLC, `MESAuftragKommisionieren`, with one `s`).
- Both order types run through **the same** handshake code and poll every 0.5 s (`POLL_INTERVAL_S`, derived from settings).
- Status/command: `Feedback.StatusMES` (`0`=idle, `1`=started, `5`=done), `Kopf.Auftragssteuerung_MES` (MES writes `1`=start, `0`=acknowledgement).
- The product quantity (`Inhalt.Anzahl`) is **derived from the length of the product queue**, never supplied separately.
- Node names (Kopf/Inhalt/Feedback/Auftragssteuerung/Status/product-queue pattern) are configurable via [Settings](Configuration-English) — only the *browse names*, not their position in the tree.
- Before starting, `Inhalt.Anzahl` and every `ProduktID`/`Seriennummer` are read back; a mismatch prevents starting.
- After feedback `5`, all MES input fields are cleared in **every** exposed queue slot (not just the currently filled ones), then `Anzahl=0`, then `Auftragssteuerung_MES=0`.
- A lost/uncertain write **never** triggers a repeated start request — only read/acknowledgement operations are retried.

## Open points (as of the code + `docs/opc-ua-integration.md`)

- The product catalog reader for `DB_MES_Schnittstelle.Produktspezifikationen` is **not implemented yet** — before implementing it, the real browse names/field bounds must be checked.
- It is currently **not confirmed** that the PLC provides a result counter or a good/bad field per product; without confirmation from the control group, produced/good/defective quantities remain unknown (see the good/bad logic in [Data Model and API](Data-Model-and-API-English)).
- A live-observed, cycling feedback sequence (`0→1→5→0→1→5…`) during a test delivery is **not proven fixed by backend changes** — no further live deliveries until this is clarified with the control team.

## Live storage levels (separate connection)

The order handshake above only covers `/productionorder` and `/deliveryorder`. The `/inventory` page independently reads four storage nodes (`LagerGehaeuse`, `MagazinDeckel_1`/`_2`, `LagerProdukte`) via `GET /plc-storage/`, over its own OPC UA connection (`PlcStorageGateway`), without touching the order worker. Details: [Architecture](Architecture-English#live-storage-levels-plcstoragegateway) and [Configuration](Configuration-English).

## Testing without real equipment

The VS Code launch profile **"Backend (FastAPI, PLC debugging)"** (`.vscode/launch.json`) starts the server **without** `--reload` (a reload would cancel running worker tasks). Example order: `backend/examples/production-order.json`. Local regression tests (simulated PLC, no plant contact): `cd backend && python3 -m pytest -q`.
