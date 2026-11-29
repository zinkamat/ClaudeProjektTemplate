# Projekt: <NAME – beim Start ausfüllen>

<!-- Platzhalter werden vom Skill /init-projekt ausgefüllt. Diese Datei kurz halten (< 60 Zeilen). -->

## Zweck
<1–2 Sätze: Was macht das Projekt?>

## Stack & Befehle
- Stack: <Sprache/Framework>
- Build: `<befehl>`
- Test: `<befehl>`
- Lint: `<befehl>`

## Struktur
<max. 10 Zeilen: nur Ordner und ihr Zweck, keine Dateilisten (dafür Glob)>

## Arbeitsregeln (Token sparen)
- Antworte immer auf Deutsch, kurz und direkt. Keine Zusammenfassung der eigenen Arbeit am Ende.
- Erst planen, bei Unklarheit nachfragen statt raten. Größere Änderungen vorher kurz abstimmen.
- Gezielt lesen: erst Grep/Glob, dann nur die relevanten Zeilen. Keine ganzen Dateien ohne Grund.
- Änderungen als Edits, Dateien nicht komplett neu schreiben.
- Lange Ausgaben filtern (`| head`, `| tail`, `grep`). Logs nie komplett einlesen.
- Dateien klein halten (< ca. 300 Zeilen); bei Überschreitung vor dem Erweitern aufteilen.
- Nichts installieren oder Abhängigkeiten ändern ohne Rückfrage.
- Detailwissen steht in `docs/`. Nur bei Bedarf lesen, nicht vorsorglich.
- `docs/lastenheft.md` nie komplett lesen, nur gezielt nach IDs oder Abschnitten (Grep).
- Lastenheft bleibt aktuell: Weicht eine Entscheidung davon ab, nach meinem Okay im Lastenheft nachziehen, Version erhöhen und im Abschnitt "Änderungen" vermerken (Version, Datum, Paket, Änderung, Grund).
- Arbeit läuft über `docs/umsetzungsplan.md`: ein Paket pro Session, danach abhaken. Ohne Auftrag kein nächstes Paket beginnen.
- Neues dauerhaftes Wissen in `docs/architektur.md` ablegen, nicht hier. Regeln im Kopf dieser Datei beachten (kurze Einträge, Stand überschreiben, ab 15 KB aufteilen).
- Diese Datei bleibt unter 60 Zeilen; Struktur ohne Dateilisten.
- Projektwissen gehört ins Repo (kurze Regeln hierher, Details nach `docs/`), nicht ins Gedächtnis. Gedächtnis nur für persönliche Vorlieben, die nicht ins Repo gehören; nichts doppelt ablegen.
- Gebaute/eingecheckte Bundles (z. B. gebündeltes JS/HTML) nie lesen oder greppen; in `.claude/settings.json` sperren.
