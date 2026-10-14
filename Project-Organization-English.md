# Project Organization

*[Diese Seite ist auch auf Deutsch verfügbar: Projektorganisation](Projektorganisation)*

The subject-matter planning lives in the repository under [`docs/issues/projektwoche/`](https://github.com/Berufskolleg-Meschede/MESchede/tree/main/docs/issues/projektwoche) and is only linked here, not duplicated.

## Topic issues ("Projektwoche")

The collection consists of seven topic issues plus one shared overview ([Issue #19](https://github.com/Berufskolleg-Meschede/MESchede/issues/19)): configuration UI, analytics overview, order and production overview, manually starting orders, storage/inventory overview, Docker operations on the NAS, integration/tests/project documentation. Each topic has requirements, acceptance criteria, open questions, and three separate work packages; details and links in [`docs/issues/projektwoche/README.md`](https://github.com/Berufskolleg-Meschede/MESchede/blob/main/docs/issues/projektwoche/README.md).

## Role split (120 team-hours total, 3 × 40 h)

- **Person 1 — UI:** 28 h implementation, 3 h bugfixing/retesting, 8 h own documentation, 1 h demo.
- **Person 2 — Backend:** 28 h implementation, 3 h domain/data contract, 8 h own documentation, 1 h demo.
- **Person 3 — NAS/Docker/Integration:** 8 h NAS/Docker, 9 h OPC UA/interface clarification, 15 h integration/acceptance/bugfixing, 8 h own documentation, 1 h demo.

Agreeing early on shared fields/example values lets the UI be built in parallel with the real backend/plant connection. A topic issue only counts as done once the shared acceptance criteria are met.

## Issue import tool

`scripts/import_projektwoche_issues.py` imports the topic structure from `docs/issues/projektwoche/backlog.json` into GitHub via the `gh` CLI (preview without `--apply`, see the script's help). `published.json` holds the mapping between the local structure and the real issue numbers.
