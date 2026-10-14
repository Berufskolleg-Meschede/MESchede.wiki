# MESchede Wiki (English)

*[Diese Seite ist auch auf Deutsch verfügbar: Home](Home)*

This wiki is the reference documentation for **MESchede**, a school project of Berufskolleg Meschede: a lightweight Manufacturing Execution System (MES) that manages production and delivery orders, tracks storage/inventory, and talks directly to a Siemens S7 PLC over OPC UA.

The [README](https://github.com/Berufskolleg-Meschede/MESchede#readme) in the repository covers setup and a brief architecture overview. This wiki goes into depth and, where it makes sense, links to the detailed files under [`docs/`](https://github.com/Berufskolleg-Meschede/MESchede/tree/main/docs) instead of duplicating them.

## Pages

- **[Architecture](Architecture-English)** — three-tier architecture, worker model, RabbitMQ data flows, live PLC storage reads
- **[Data Model and API](Data-Model-and-API-English)** — complete model and endpoint reference, order pipeline, review workflow
- **[OPC-UA Integration](OPC-UA-Integration-English)** — PLC handshake, node names, open questions
- **[Configuration](Configuration-English)** — settings fields, environment variables
- **[Frontend](Frontend-English)** — page-by-page overview, what shows real data
- **[Deployment](Deployment-English)** — dev/prod Compose, CI/image build, NAS operations
- **[Development and Tests](Development-and-Tests-English)** — local setup, test overview
- **[Project Organization](Project-Organization-English)** — topic issues, role split
- **[Contributing](Contributing-English)** — Git branch workflow and the idea-to-spec harness

## Important for every page

This wiki describes the **actual current state of the code**, not the planned one. Where something exists in the code but isn't wired up/called (e.g. a currently unused helper class), that is stated explicitly rather than presented as a finished feature.

## Language

This wiki exists in two complete, separately maintained sets of pages — **German** (unsuffixed page names, e.g. `Architektur`) and **English** (page names suffixed `-English`, e.g. `Architecture-English`). Each page is written entirely in one language; technical terms, identifiers, and proper nouns (node names, class/function names, environment variable names, HTTP paths, enum values) are kept verbatim in both versions since they are literal parts of the system, not prose to translate. The project's own communication, docs, and code comments are in German (see [Contributing](Contributing-English)); the repository's README is in English for a public GitHub audience, and this English wiki set mirrors that for English-speaking readers.
