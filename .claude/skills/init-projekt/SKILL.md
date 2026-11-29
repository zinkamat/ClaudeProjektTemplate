---
name: init-projekt
description: Richtet ein neues Projekt aus dem Template ein. Füllt CLAUDE.md aus und erstellt aus docs/lastenheft.md (falls vorhanden) einen Umsetzungsplan. Nur beim ersten Start oder auf Aufforderung nutzen.
---

# Projekt einrichten (möglichst wenige Turns)

Nichts erkunden, nichts installieren, keine Dateien außer den unten genannten anlegen.

1. Lies `CLAUDE.md`. Enthält sie keine Platzhalter in spitzen Klammern (`<...>`) mehr: abbrechen und das melden.
2. Prüfe, ob `docs/lastenheft.md` existiert. Dann **Weg A**, sonst **Weg B**.

## Weg A: mit Lastenheft

3. Lies `docs/lastenheft.md` einmal vollständig. Das ist die einzige Gelegenheit, es komplett zu lesen.
4. Sammle echte Lücken (z. B. Stack "Vorschlag gewünscht", fehlende Test-Werkzeuge). Gibt es welche: **alle in einer Nachricht** fragen, je mit Vorschlag, und auf die Antwort warten. Sonst direkt weiter.
5. Fülle `CLAUDE.md` in **einem Edit** aus: Name, Zweck (1–2 Sätze), Stack, Build-/Test-/Lint-Befehle (unbekannt = "noch offen"), geplante Struktur in max. 5 Zeilen. Unter 60 Zeilen bleiben.
6. Lege `docs/umsetzungsplan.md` an:
   - Je Etappe aus dem Lastenheft ein Abschnitt mit dem Abnahmekriterium ("Fertig, wenn T…").
   - Darin Arbeitspakete als Checkboxen: `- [ ] P<n>: <Titel> – <Anforderungs-IDs>`.
   - Jedes Paket ist in **einer Session** umsetzbar (Richtwert: wenige Dateien, max. ca. 5 Anforderungen). Lieber mehr kleine Pakete.
   - Offene Punkte aus dem Lastenheft als Paket dort einplanen, wo sie geklärt werden müssen.
   - Keine Wiederholung der Anforderungstexte, nur IDs.
   - Am Ende jeder Etappe ein Aufräumpaket: `docs/architektur.md` verdichten (Stand aktualisieren, Einträge kürzen/zusammenfassen, ggf. aufteilen) und `CLAUDE.md` prüfen (unter 60 Zeilen, keine Dateilisten).
7. Fehlt im Lastenheft der Abschnitt "Änderungen", hänge ihn am Ende an: Tabelle `| Version | Datum | Paket | Änderung | Grund |` mit einer Zeile für die aktuelle Version ("Ausgangsstand"). Sonst das Lastenheft nicht ändern.
8. Ergänze in `.claude/settings.json` die Deny-Liste nur um stackspezifische Pfade (z. B. `target/` bei Rust) und um geplante gebaute Dateien, die eingecheckt werden (z. B. gebündeltes JS/HTML).
9. Antworte mit höchstens 5 Zeilen: was eingetragen wurde, Anzahl Etappen/Pakete, was offen ist, erstes Paket.

## Weg B: ohne Lastenheft

3. Hat der Nutzer Name, Zweck und Stack schon genannt, überspringe die Fragen. Sonst **alle fehlenden Fragen in einer Nachricht** (bei unbekanntem Stack mit Vorschlag) und auf die Antwort warten.
4. Gibt es schon Code, lies ausschließlich Manifest-Dateien (`package.json`, `pyproject.toml`, `go.mod`, `Cargo.toml` o. Ä.).
5. Fülle `CLAUDE.md` in **einem Edit** aus wie in Weg A, Schritt 5.
6. Antworte mit höchstens 3 Zeilen.
