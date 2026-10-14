# MESchede Wiki

*This wiki is also available fully in English: [Home-English](Home-English)*

Dieses Wiki ist die Referenzdokumentation für **MESchede**, ein Schulprojekt des Berufskolleg Meschede: ein schlankes Manufacturing Execution System (MES), das Produktions- und Lieferaufträge verwaltet, Lagerbestände abbildet und über OPC UA direkt mit einer Siemens-S7-Steuerung spricht.

Die [README](https://github.com/Berufskolleg-Meschede/MESchede#readme) im Repository deckt Setup und einen kurzen Architekturüberblick ab. Dieses Wiki geht in die Tiefe und verlinkt, wo sinnvoll, auf die ausführlichen Dateien unter [`docs/`](https://github.com/Berufskolleg-Meschede/MESchede/tree/main/docs) statt sie zu duplizieren.

## Seiten

- **[Architektur](Architektur)** — Drei-Schichten-Architektur, Worker-Modell, RabbitMQ-Datenflüsse
- **[Datenmodell und API](Datenmodell-und-API)** — vollständige Modell- und Endpoint-Referenz, Order-Pipeline, Review-Workflow
- **[OPC-UA-Integration](OPC-UA-Integration)** — PLC-Handshake, Node-Namen, offene Punkte
- **[Konfiguration](Konfiguration)** — Settings-Felder, Umgebungsvariablen
- **[Frontend](Frontend)** — Seiten-für-Seite-Überblick, was echte Daten zeigt
- **[Deployment](Deployment)** — Dev-/Prod-Compose, CI/Image-Build, NAS-Betrieb
- **[Entwicklung und Tests](Entwicklung-und-Tests)** — lokales Setup, Testüberblick
- **[Projektorganisation](Projektorganisation)** — Themen-Issues, Rollenverteilung
- **[Mitwirken](Mitwirken)** — Git-Branch-Workflow und der Idea-to-Spec-Harness

## Wichtig für alle Seiten

Dieses Wiki beschreibt den **tatsächlichen Code-Stand**, nicht den geplanten. Wo etwas im Code existiert, aber nicht verdrahtet/aufgerufen wird (z. B. aktuell unbenutzte Hilfsklassen), wird das ausdrücklich so benannt statt als fertiges Feature dargestellt.

## Sprache

Dieses Wiki existiert vollständig in zwei getrennt gepflegten Seitensätzen — **Deutsch** (Seitennamen ohne Suffix, z. B. `Architektur`) und **Englisch** (Seitennamen mit Suffix `-English`, z. B. `Architecture-English`). Jede Seite ist komplett in einer Sprache geschrieben; Fachbegriffe, Bezeichner und Eigennamen (Node-Namen, Klassen-/Funktionsnamen, Umgebungsvariablen, HTTP-Pfade, Enum-Werte) bleiben in beiden Fassungen unverändert, da sie wörtliche Bestandteile des Systems sind, keine zu übersetzende Prosa.
