# Projektorganisation

*This page is also available fully in English: [Project-Organization-English](Project-Organization-English)*

Die fachliche Planung liegt im Repository unter [`docs/issues/projektwoche/`](https://github.com/Berufskolleg-Meschede/MESchede/tree/main/docs/issues/projektwoche) und wird hier nur verlinkt, nicht dupliziert.

## Themen-Issues („Projektwoche“)

Die Sammlung besteht aus sieben Themen-Issues plus einer gemeinsamen Übersicht ([Issue #19](https://github.com/Berufskolleg-Meschede/MESchede/issues/19)): Konfigurationsoberfläche, Analysenübersicht, Auftrags- und Produktionsübersicht, manuelles Starten von Aufträgen, Lagerbestandsübersicht, Docker-Betrieb auf dem NAS, Integration/Tests/Projektdokumentation. Jedes Thema hat Anforderungen, Akzeptanzkriterien, offene Fragen und drei getrennte Arbeitspakete; Details und Links in [`docs/issues/projektwoche/README.md`](https://github.com/Berufskolleg-Meschede/MESchede/blob/main/docs/issues/projektwoche/README.md).

## Rollenverteilung (120 Teamstunden gesamt, 3 × 40 h)

- **Person 1 — Oberflächen:** 28 h Umsetzung, 3 h Fehlerkorrektur/Nachtests, 8 h eigene Doku, 1 h Demo.
- **Person 2 — Backend:** 28 h Umsetzung, 3 h Fach-/Datenvertrag, 8 h eigene Doku, 1 h Demo.
- **Person 3 — NAS/Docker/Integration:** 8 h NAS/Docker, 9 h OPC-UA-/Schnittstellenklärung, 15 h Integration/Abnahme/Fehlerkorrektur, 8 h eigene Doku, 1 h Demo.

Frühe Absprache gemeinsamer Felder/Beispielwerte ermöglicht, dass die Oberfläche parallel zur echten Backend-/Anlagenanbindung entsteht. Ein Themen-Issue gilt erst als abgeschlossen, wenn die gemeinsamen Akzeptanzkriterien erfüllt sind.

## Issue-Import-Werkzeug

`scripts/import_projektwoche_issues.py` importiert die Themenstruktur aus `docs/issues/projektwoche/backlog.json` über die `gh`-CLI nach GitHub (Vorschau ohne `--apply`, siehe Skript-Hilfe). `published.json` hält den Abgleich zwischen lokaler Struktur und echten Issue-Nummern.
