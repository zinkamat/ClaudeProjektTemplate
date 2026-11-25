---
name: init-projekt
description: Richtet ein neues Projekt aus dem Template ein. Füllt die Platzhalter in CLAUDE.md aus. Nur beim ersten Start oder auf Aufforderung nutzen.
---

# Projekt einrichten (möglichst wenige Turns)

Ziel: fertig in 2 Turns. Nichts erkunden, nichts installieren, keine Zusatzdateien anlegen.

1. Lies nur `CLAUDE.md`. Enthält sie keine Platzhalter in spitzen Klammern (`<...>`) mehr: abbrechen und das melden.
2. Hat der Nutzer Name, Zweck und Stack schon in seiner Nachricht genannt, überspringe die Fragen. Sonst stelle **alle fehlenden Fragen in einer einzigen Nachricht** (Name, Zweck in 1–2 Sätzen, Stack; bei unbekanntem Stack einen Vorschlag mitgeben) und warte auf die Antwort.
3. Ist das Repo leer (nur Template-Dateien): keine Code-Erkundung. Gibt es Code, lies ausschließlich Manifest-Dateien (`package.json`, `pyproject.toml`, `go.mod`, `Cargo.toml` o. Ä.), keine Quelldateien.
4. Fülle `CLAUDE.md` in **einem einzigen Edit** aus: Name, Zweck, Stack, Build-/Test-/Lint-Befehle (nur wenn bekannt, sonst "noch offen"), Struktur in max. 5 Zeilen. Die Datei bleibt unter 60 Zeilen.
5. Passe `.claude/settings.json` nur an, wenn der Stack es zwingend verlangt (z. B. `target/` bei Rust).
6. Antworte mit höchstens 3 Zeilen: was eingetragen wurde, was noch offen ist.
