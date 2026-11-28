# Startprompt: Lastenheft im Claude-Chat erstellen

Im normalen Claude-Chat (nicht Claude Code) verwenden. Text unten kopieren, die Vorlage `lastenheft-vorlage.md` als Datei anhängen und die Projektidee ergänzen.

---

```
Hilf mir, ein Lastenheft für ein neues Projekt zu erstellen. Es dient später als Eingangsdokument für die Umsetzung mit Claude Code.

Regeln:
- Halte dich exakt an die Gliederung der angehängten Vorlage. Optionale Abschnitte streichen, wenn sie nicht gebraucht werden.
- Jede Anforderung bekommt eine eindeutige ID und eine Priorität (M/S/K).
- Stelle Rückfragen gebündelt, maximal 5 pro Runde, und mach zu jeder Frage einen Vorschlag.
- Wenn ich den Stack nicht kenne, schlage einen passenden vor und begründe ihn in 1–2 Sätzen.
- Die Etappen müssen auf Anforderungs-IDs und Abnahmekriterien (T-Nummern) verweisen.
- Formuliere knapp: eine Anforderung pro Zeile, keine Prosa.
- Gib das Lastenheft am Ende als vollständige Markdown-Datei aus.

Meine Projektidee:
<hier beschreiben: was soll es können, für wen, auf welchen Geräten>
```

---

Danach: fertiges Lastenheft als `docs/lastenheft.md` ins neue Projekt-Repo hochladen.

**Tipp:** Im Claude-Chat ein Projekt "Lastenhefte" anlegen, die Vorlage als Projektdatei hinzufügen und die Regeln oben als Projektanweisungen eintragen. Dann reicht in jedem neuen Chat dort die Projektidee.
