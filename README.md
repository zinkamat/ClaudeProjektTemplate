# Projekt-Template

Stack-neutrales Template mit Voreinstellungen, die den Token-Verbrauch in Claude Code niedrig halten.

## Vorbereitung: Lastenheft (empfohlen)
Im normalen Claude-Chat erstellen, nicht in Claude Code (dort ist jeder Turn deutlich teurer).
Vorlage und Regeln liegen im Repo `zinkamat/Lastenheft`. Fertiges Lastenheft als `docs/lastenheft.md` ablegen.

## Verwendung
1. Auf GitHub: **Use this template → Create a new repository** (privat).
2. Neues Repo in der Claude-App auswählen und Session starten.
3. Als erste Nachricht: `/init-projekt`. Das füllt `CLAUDE.md` aus und erstellt aus `docs/lastenheft.md` (falls vorhanden) `docs/umsetzungsplan.md`.
   Danach pro Session: "Setze P<n> aus dem Umsetzungsplan um."
4. Diese README durch eine projekteigene ersetzen.

## Inhalt
- `CLAUDE.md`: kurze Projektregeln und Sparregeln (immer im Kontext, deshalb klein halten)
- `.claude/settings.json`: Standardmodell Sonnet, Deny-Regeln für große/irrelevante Dateien
- `.claude/skills/init-projekt`: Ersteinrichtung
- `docs/`: Detailwissen, wird nur bei Bedarf geladen

## Bedienhinweise
- Pro Aufgabe eine neue Session. Lange Sessions werden teuer.
- Opus nur, wenn Sonnet ein Problem wirklich nicht löst.
- Subagents nur für echte Such-/Recherche-Aufgaben.
- `CLAUDE.md` nicht wachsen lassen: Wissen nach `docs/` auslagern.
- Verbrauch gelegentlich mit `/context` bzw. `/cost` prüfen.
