# Mitwirken

*This page is also available fully in English: [Contributing-English](Contributing-English)*

## Git-Feature-Branch-Workflow

Konvention der letzten Themen-Issues: `feature/#<Issue-Nr>-<Kurzbeschreibung>`, abgeleitet von `main` (z. B. `feature/#51-Aktualisierung-der-Projekt-README-und-Generierung-des-Projekt-Wikis`, `feature/#31-Analysenübersicht`).

```bash
git checkout main
git pull
git checkout -b feature/#<issue-nr>-<kurzbeschreibung>
# ... Änderungen, Commits ...
git push -u origin feature/#<issue-nr>-<kurzbeschreibung>
```

Danach einen Pull Request gegen `main` öffnen (z. B. über `gh pr create`), der auf das jeweilige Issue verweist.

## Der Idea-to-Spec-Harness

Für Features und Bugfixes folgt dieses Repo einem festen, in [`Harness/AGENTS.md`](https://github.com/Berufskolleg-Meschede/MESchede/blob/main/Harness/AGENTS.md) verbindlich festgelegten Ablauf (dort stehen die vollständigen Regeln — hier nur die Kurzfassung):

1. **Idee erfassen** (`Harness/harness/_idea.md`-Vorlage) unter `Harness/harness/ideas/`.
2. **Drei kritische Fragen** zur Idee stellen und beantworten (Ursache/Abgrenzung, erwartetes Verhalten, Regressionsrisiko).
3. **Offene fachliche Entscheidungen** klären, bevor Code entsteht.
4. **Spec erstellen** unter `Harness/spec/` (`Harness/harness/_requirements.md`/`_template.md`), inkl. Akzeptanzkriterien.
5. **Implementieren und testen**, minimal und aufgabenbezogen, nach den Coderichtlinien in `Harness/harness/_codeguidelines.md`.
6. **Spec und Implementierung abgleichen**: sobald beides nachweislich übereinstimmt, Spec-Status auf `Implemented` setzen — **und seit [Issue #51](https://github.com/Berufskolleg-Meschede/MESchede/issues/51): README.md und die betroffenen Wiki-Seiten im selben Zug aktualisieren**, falls die Änderung API-Vertrag, Datenmodell, Konfiguration oder Deployment betrifft.
7. **Commit** — direkt nach Fertigstellung einer Spec, auch ohne separaten Auftrag dafür. Commit-Nachrichten in diesem Projekt enthalten **keinen** Hinweis auf KI-Erstellung/-Mitwirkung.

Frühere Entscheidungen und Ideen liegen unter `Harness/harness/decisions/` bzw. `Harness/harness/ideas/` und sind über die Git-History/den jeweiligen Issue-Verlauf nachvollziehbar.

## Projektsprache

Kommunikation, Dokumentation und Kommentare erfolgen auf Deutsch (siehe `Harness/AGENTS.md`); Code-Bezeichner bleiben US-Englisch. Die README im Hauptrepo ist auf Englisch (öffentliches GitHub-Publikum), dieses Wiki auf Deutsch.
