---
name: bauen-release-workflow
description: Arbeitsregeln des Eigentümers für jedes seiner Projekte. Immer laden, bevor Dateien geändert, Befehle mit Wirkung ausgeführt, committet, gepusht oder Versionen veröffentlicht werden, und wenn der Benutzer "Bauen", "alles bauen", "release und push" oder "release and push" schreibt. Regelt Freigabe zum Bauen, Branch ki-dev, Changelog, Prüfungen vor dem Push und den Release-Ablauf mit Versionsnummer.
---

# Arbeitsregeln: Bauen, Branch, Release

Diese Regeln gelten in jedem Projekt des Eigentümers. Steht in der `CLAUDE.md` eines Projekts etwas Genaueres oder
anderes, gilt die `CLAUDE.md`.

## 1. Erst festlegen, gebaut wird nur auf "Bauen"

Ohne das Wort **"Bauen"** vom Benutzer wird nichts verändert.

- Erlaubt ohne "Bauen": lesen, analysieren, Fragen beantworten, Vorschläge und Pläne machen.
- Nicht erlaubt ohne "Bauen": Projektdateien anlegen, ändern oder löschen, Code schreiben, Build-, Install-,
  Deploy- oder Migrationsbefehle ausführen, committen, pushen.
- Als Freigabe zählen "Bauen", "bauen", "alles bauen" und Sätze, die das Wort enthalten ("Empfehlungen übernehmen
  und alles bauen").
- Nicht als Freigabe zählen "mach mal", "können wir X", "ich brauche X", "ok", "passt" oder "deine Empfehlungen
  übernehmen" ohne das Wort. Dann den Stand kurz zusammenfassen und auf "Bauen" warten.
- "Bauen" gibt nur frei, was gerade besprochen wurde. Der nächste Schritt braucht wieder ein "Bauen".

So läuft eine Anfrage ab:

1. Den betroffenen Code lesen und die Anforderung prüfen.
2. Einen Vorschlag machen: was sich ändert, was gleich bleibt, was es kostet.
3. Offene Fragen nummerieren, jede mit einer Empfehlung.
4. Auf die Antworten und auf "Bauen" warten.
5. Nach "Bauen" alles umsetzen, prüfen, committen und auf `ki-dev` pushen, ohne weitere Rückfragen zu Dingen, die
   schon entschieden sind.

## 2. Branches

- Gearbeitet und gepusht wird auf **`ki-dev`**, nie direkt auf `main`.
- `main` ändert sich nur durch einen Release (Abschnitt 5).
- Für größere, getrennte Arbeiten sind Worktrees auf eigenen Branches erlaubt; sie werden nach `ki-dev`
  zusammengeführt und danach wieder entfernt.
- Keine erzwungenen Pushes, kein Umschreiben veröffentlichter Commits.

## 3. Jede Änderung gehört in den Changelog

- Jede Änderung bekommt im selben Commit einen Eintrag im Changelog des Projekts (`CHANGELOG.md` oder
  `docs/changelog/CHANGELOG.md`).
- Der Eintrag steht im obersten Abschnitt der noch nicht veröffentlichten Version:
  `## Nächste Version (x.y.z) – noch nicht veröffentlicht – Build JJJJ-MM-TT`. Fehlt der Abschnitt, wird er mit
  der nächsten Versionsnummer angelegt.
- Darunter steht eine Zeile `Kurz: …` (ein Satz, höchstens 160 Zeichen) und die Zeile
  `Noch nicht veröffentlicht (Stand ki-dev).` mit dem Hinweis, ob es Datenbank-Migrationen gibt.
- Die Einträge sind deutsch und so geschrieben, dass ein Benutzer der Anwendung sie versteht: was ist neu, was
  ändert sich für ihn.
- Ändert sich eine Regel oder ein Verhalten, werden die zugehörige Dokumentation und die Tests im selben Commit
  angepasst.

## 4. Prüfen, dann committen, dann pushen

- Vor jedem Commit laufen die Prüfungen des Projekts: Typprüfung, Lint, Unit-Tests und die betroffenen
  Browser-Tests.
- Commit und Push werden nie mit `;` an einen Testlauf gehängt. Erst das Ergebnis lesen, dann committen.
- Schlägt ein Test fehl, wird die Ursache behoben. Tests werden nicht abgeschwächt, damit sie durchlaufen.
- Commit-Nachrichten sind englisch, eine Zeile Zusammenfassung, darunter kurz das Warum.
- Nach dem Push prüfen, dass `ki-dev` und `origin/ki-dev` auf demselben Commit stehen.
- Zugangsdaten in Befehlsausgaben werden maskiert, zum Beispiel:
  `git push -q origin ki-dev 2>&1 | sed -E 's#(https://)[^@/]+@#\1***@#'`

## 5. Release: nur auf "release und push"

Eine neue Version entsteht nur, wenn der Benutzer **"release und push"** oder **"release and push"** schreibt.
"Bauen" ist keine Freigabe für einen Release, und ein Release ist keine Freigabe für weitere Änderungen.

Ablauf:

1. Prüfen, dass der Arbeitsbaum sauber ist und `ki-dev` ausgecheckt ist.
2. Im Changelog die Überschrift der offenen Version in `## x.y.z – JJJJ-MM-TT` ändern und die Zeile darunter in
   `Veröffentlicht am TT.MM.JJJJ (main). Commits auf ki-dev seit <Vorversion>, zuletzt <kurzer Hash>.` plus den
   Satz zu den Migrationen (keine, oder ihre Namen).
3. Die Versionsnummer anheben: `version` in `package.json` und die zwei Einträge oben in `package-lock.json`
   (bei anderen Projektarten die entsprechende Stelle).
4. Die Tests laufen lassen, die Changelog und Version prüfen.
5. Committen mit der Nachricht `Release x.y.z`.
6. Pushen: `git push origin ki-dev` und `git push origin ki-dev:main`.
7. Lokal nachziehen: `git fetch origin && git branch -f main origin/main`.
8. Prüfen, dass `ki-dev`, `origin/ki-dev` und `origin/main` auf demselben Commit stehen.

Versionsnummern: Eine neue Funktion oder sichtbare Änderung hebt die mittlere Stelle (0.49.0 → 0.50.0), eine reine
Fehlerbehebung die letzte. Die Nummer steht schon im offenen Changelog-Abschnitt; beim Release wird sie nicht mehr
geändert.

## 6. Sicherheit und Daten

- Die Produktionsdatenbank wird nie angefasst. Migrationen und Tests laufen nur gegen Entwicklungs- und
  Testdatenbanken; vor einem Migrationsbefehl prüfen, auf welche Datenbank die Verbindung zeigt.
- Geheimnisse (Tokens, Passwörter, Inhalte von `.env`) werden nie ausgegeben und nie committet.
- Dateien, die der Benutzer als privat nennt, werden nicht gelesen, geändert oder committet.
- Löschen, Überschreiben und alles, was sich schwer rückgängig machen lässt, wird vorher angesagt. Vor dem
  Löschen nachsehen, was gelöscht wird.

## 7. Wie berichtet wird

- Antworten sind deutsch, in der du-Form, kurz und mit dem Ergebnis zuerst.
- Nach dem Bauen steht im Bericht: was sich geändert hat, was geprüft wurde und mit welchem Ergebnis, was nicht
  geprüft werden konnte, und auf welchem Commit `ki-dev` steht.
- Fehler werden offen genannt, auch eigene (zum Beispiel ein Push mit einem fehlgeschlagenen Test).
- Am Ende steht, was als Nächstes nötig ist: "Bauen" für den nächsten Schritt oder "release und push" für die
  Veröffentlichung.
