# OPC-UA-Integration

*This page is also available fully in English: [OPC-UA-Integration-English](OPC-UA-Integration-English)*

Diese Seite fasst den aktuellen Stand kurz zusammen. Die **maßgebliche, vollständige** Beschreibung (Node-Details, Ablauf, Testanleitung) steht in [`docs/opc-ua-integration.md`](https://github.com/Berufskolleg-Meschede/MESchede/blob/main/docs/opc-ua-integration.md) im Repository — bitte dort nachschlagen statt hier zu duplizieren, damit es keine zwei abweichenden Wahrheiten gibt.

## Kurzüberblick

- Produktion nutzt `DB_MES_Schnittstelle.MESAuftragProduktion`, Kommissionierung/Lieferung die Kommissionier-Node (`MESAuftragKommissionieren`, mit Unterstützung für die auf der SPS tatsächlich verwendete Schreibweise `MESAuftragKommisionieren`, ein `s`).
- Beide Auftragstypen laufen über **denselben** Handshake-Code und pollen alle 0,5 s (`POLL_INTERVAL_S`, aus den Settings abgeleitet).
- Status/Kommando: `Feedback.StatusMES` (`0`=idle, `1`=gestartet, `5`=fertig), `Kopf.Auftragssteuerung_MES` (MES schreibt `1`=Start, `0`=Quittierung).
- Die Produktmenge (`Inhalt.Anzahl`) wird **aus der Länge der Produktqueue abgeleitet**, nie separat mitgegeben.
- Node-Namen (Kopf/Inhalt/Feedback/Auftragssteuerung/Status/Produktqueue-Pattern) sind über [Settings](Konfiguration) konfigurierbar — nur die *Browse-Namen*, nicht ihre Position im Baum.
- Vor dem Start werden `Inhalt.Anzahl` und jede `ProduktID`/`Seriennummer` zurückgelesen; bei Abweichung wird nicht gestartet.
- Nach Feedback `5` werden alle MES-Eingabefelder in **jedem** exponierten Queue-Slot geleert (nicht nur die aktuell befüllten), erst dann `Anzahl=0`, dann `Auftragssteuerung_MES=0`.
- Ein verlorener/unsicherer Schreibvorgang führt **nie** zu einer wiederholten Startanfrage — nur Lese-/Quittierungs-Operationen werden wiederholt.

## Offene Punkte (Stand Code + `docs/opc-ua-integration.md`)

- Der Produktkatalog-Reader für `DB_MES_Schnittstelle.Produktspezifikationen` ist **noch nicht implementiert** — vor einer Umsetzung müssen die echten Browse-Namen/Feldgrenzen geprüft werden.
- Es ist aktuell **nicht bestätigt**, dass die SPS einen Ergebnis-Zähler oder ein Gut/Schlecht-Feld pro Produkt liefert; ohne Bestätigung der Steuerungsgruppe bleiben produzierte/gute/defekte Mengen unbekannt (siehe Gut/Schlecht-Logik in [Datenmodell und API](Datenmodell-und-API)).
- Eine live beobachtete, durchlaufende Feedback-Sequenz (`0→1→5→0→1→5…`) bei einer Testauslieferung ist **nicht durch Backend-Änderungen als behoben belegt** — weitere Live-Auslieferungen erst nach Klärung mit dem Steuerungsteam.

## Live-Lagerbestand (separate Verbindung)

Der Auftrags-Handshake oben betrifft nur `/productionorder` und `/deliveryorder`. Die `/inventory`-Seite liest unabhängig davon per `GET /plc-storage/` vier Lagerknoten (`LagerGehaeuse`, `MagazinDeckel_1`/`_2`, `LagerProdukte`) über eine eigene OPC-UA-Verbindung (`PlcStorageGateway`), ohne den Auftrags-Worker zu berühren. Details: [Architektur](Architektur#live-lagerbestand-plcstoragegateway) und [Konfiguration](Konfiguration).

## Testen ohne echte Anlage

VS-Code-Launch-Profil **„Backend (FastAPI, PLC debugging)“** (`.vscode/launch.json`) startet den Server **ohne** `--reload` (ein Reload würde laufende Worker-Tasks abbrechen). Beispielauftrag: `backend/examples/production-order.json`. Lokale Regressionstests (simulierte PLC, kein Anlagenkontakt): `cd backend && python3 -m pytest -q`.
