# Contributing

*[Diese Seite ist auch auf Deutsch verfügbar: Mitwirken](Mitwirken)*

## Git feature-branch workflow

Convention from the recent topic issues: `feature/#<issue-number>-<short-description>`, branched off `main` (e.g. `feature/#51-Aktualisierung-der-Projekt-README-und-Generierung-des-Projekt-Wikis`, `feature/#31-Analysenübersicht`).

```bash
git checkout main
git pull
git checkout -b feature/#<issue-number>-<short-description>
# ... changes, commits ...
git push -u origin feature/#<issue-number>-<short-description>
```

Then open a pull request against `main` (e.g. via `gh pr create`) that references the respective issue.

## The idea-to-spec harness

For features and bugfixes, this repo follows a fixed process laid out as binding in [`Harness/AGENTS.md`](https://github.com/Berufskolleg-Meschede/MESchede/blob/main/Harness/AGENTS.md) (the full rules are there — this is just the short version):

1. **Capture the idea** (`Harness/harness/_idea.md` template) under `Harness/harness/ideas/`.
2. **Ask and answer three critical questions** about the idea (root cause/scope, expected behavior, regression risk).
3. **Clarify open domain decisions** before writing any code.
4. **Write a spec** under `Harness/spec/` (`Harness/harness/_requirements.md`/`_template.md`), including acceptance criteria.
5. **Implement and test**, minimally and scoped to the task, following the code guidelines in `Harness/harness/_codeguidelines.md`.
6. **Reconcile spec and implementation**: once the two are demonstrably in sync, set the spec status to `Implemented` — **and, since [Issue #51](https://github.com/Berufskolleg-Meschede/MESchede/issues/51), update README.md and the affected wiki pages in the same pass**, if the change touches the API contract, data model, configuration, or deployment.
7. **Commit** — right after finishing a spec, even without a separate instruction to do so. Commit messages in this project contain **no** mention of AI authorship/involvement.

Earlier decisions and ideas live under `Harness/harness/decisions/` and `Harness/harness/ideas/` respectively, and can be traced through the Git history/the respective issue thread.

## Project language

Communication, documentation, and comments are in German (see `Harness/AGENTS.md`); code identifiers stay in US English. The README in the main repository is in English (public GitHub audience); this wiki's German page set mirrors that in German, and the `-English`-suffixed page set (including this page) mirrors it in English.
