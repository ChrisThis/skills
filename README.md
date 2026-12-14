# Skills

Eigene Skills für Claude Code. Ein Skill ist ein Ordner mit einer Datei `SKILL.md`: oben Name und Beschreibung,
darunter die Anweisungen. Claude lädt einen Skill, wenn seine Beschreibung zur Aufgabe passt, oder wenn du ihn mit
`/<name>` aufrufst.

## Enthaltene Skills

| Skill | Wofür |
| --- | --- |
| [`bauen-release-workflow`](bauen-release-workflow/SKILL.md) | Arbeitsregeln für alle Projekte: gebaut wird nur auf „Bauen“, gepusht nur auf `ki-dev`, jede Änderung steht im Changelog, veröffentlicht wird nur auf „release und push“ – mit dem Ablauf für Versionsnummer und Push auf `main`. |

## Installation

**Für alle Projekte auf einem Rechner** – das Repo direkt als Skill-Ordner klonen:

```bash
git clone https://github.com/ChrisThis/skills.git ~/.claude/skills
```

Gibt es `~/.claude/skills` schon, das Repo woanders klonen und jeden Skill verlinken:

```bash
git clone https://github.com/ChrisThis/skills.git ~/Github/skills
ln -s ~/Github/skills/bauen-release-workflow ~/.claude/skills/bauen-release-workflow
```

**Nur für ein Projekt** – den Skill-Ordner ins Repo kopieren:

```bash
mkdir -p .claude/skills
cp -r ~/Github/skills/bauen-release-workflow .claude/skills/
```

Ein neuer oder geänderter Skill gilt ab der nächsten Sitzung von Claude Code.

## Aktualisieren

```bash
git -C ~/.claude/skills pull        # geklont
git -C ~/Github/skills pull         # verlinkt
```

Kopierte Skills (nur für ein Projekt) musst du nach einem Update erneut kopieren.

## Wichtig: Grundregeln zusätzlich in die `CLAUDE.md`

Ein Skill wird nur geladen, wenn seine Beschreibung zur Aufgabe passt – sicher ist das nicht in jeder Sitzung. Eine
`CLAUDE.md` wird dagegen immer geladen. Die wichtigste Regel gehört deshalb zusätzlich dorthin, zum Beispiel in
`~/Github/CLAUDE.md` für alle Projekte darunter:

```markdown
Nichts bauen, außer der User schreibt ausdrücklich das Wort "Bauen".
Jede Änderung wird auf den Branch `ki-dev` gepusht, nie direkt auf `main`.
Eine neue Version entsteht nur auf die ausdrückliche Ansage "release und push".
```

Steht in der `CLAUDE.md` eines Projekts etwas Genaueres oder anderes als im Skill, gilt die `CLAUDE.md`.

## Einen neuen Skill anlegen

1. Einen Ordner mit dem Namen des Skills anlegen (Kleinbuchstaben, Ziffern, Bindestriche), darin `SKILL.md`.
2. Oben in der Datei Name und Beschreibung eintragen. Der Name ist der Ordnername. Die Beschreibung sagt, was der
   Skill regelt und **wann** er geladen werden soll – nach ihr entscheidet Claude.

   ```markdown
   ---
   name: mein-skill
   description: Was der Skill regelt und bei welchen Aufgaben oder Stichwörtern er geladen werden soll.
   ---

   # Titel

   Die Anweisungen.
   ```

3. Den Skill oben in die Tabelle „Enthaltene Skills“ eintragen und im [Changelog](CHANGELOG.md) vermerken.

## Arbeiten an diesem Repo

Es gelten die Regeln aus `bauen-release-workflow`: Änderungen auf `ki-dev`, Eintrag im Changelog, `main` nur über
einen Release.
