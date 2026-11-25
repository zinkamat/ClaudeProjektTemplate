---
name: init-projekt
description: Richtet ein neues Projekt aus dem Template ein. Erkennt den Stack und füllt die Platzhalter in CLAUDE.md aus. Nur beim ersten Start oder auf Aufforderung nutzen.
---

# Projekt einrichten

1. Prüfe, ob `CLAUDE.md` noch Platzhalter in spitzen Klammern (`<...>`) enthält. Wenn nicht, abbrechen und melden.
2. Frage den Nutzer kurz nach: Projektname, Zweck (1–2 Sätze), gewünschter Stack (falls unbekannt: Vorschlag machen).
3. Gibt es schon Code, erkenne den Stack an Manifest-Dateien (`package.json`, `pyproject.toml`, `requirements.txt`, `go.mod`, `Cargo.toml` usw.) und lies nur diese, keine Quelldateien.
4. Trage in `CLAUDE.md` ein: Name, Zweck, Stack, Build-/Test-/Lint-Befehle, Struktur (5–10 Zeilen). Die Datei bleibt unter 60 Zeilen.
5. Passe bei Bedarf die Deny-Liste in `.claude/settings.json` an den Stack an (z. B. `target/` bei Rust).
6. Lege `docs/architektur.md` mit 5–10 Zeilen Grobübersicht an, sobald es etwas zu beschreiben gibt.
7. Entferne am Ende im Abschnitt "Bedienhinweise" der README nichts. Melde in 3 Zeilen, was gesetzt wurde.
