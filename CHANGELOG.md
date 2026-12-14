# Changelog

Neueste Version oben. Jede Änderung steht zuerst im Abschnitt „Nächste Version“ und wandert beim Release unter die
Versionsnummer.

## 1.0.0 – 2026-12-14

Kurz: Erster Skill `bauen-release-workflow` und die Anleitung zum Repo

Veröffentlicht am 14.12.2026 (main).

### Skills

#### bauen-release-workflow

Die Arbeitsregeln für alle Projekte als Skill: gebaut wird nur auf „Bauen“, gearbeitet und gepusht nur auf
`ki-dev`, jede Änderung bekommt einen Eintrag im Changelog, vor dem Commit laufen die Prüfungen, und eine neue
Version entsteht nur auf „release und push“ – mit dem Ablauf für Changelog, Versionsnummer und Push auf `main`.
Dazu Regeln zu Produktionsdatenbank, Geheimnissen und zur Form der Berichte.

### Dokumentation

#### README

Die README erklärt, was das Repo enthält, wie die Skills für alle Projekte oder für ein einzelnes installiert und
aktualisiert werden, warum die Grundregeln zusätzlich in die `CLAUDE.md` gehören und wie ein neuer Skill angelegt
wird.
