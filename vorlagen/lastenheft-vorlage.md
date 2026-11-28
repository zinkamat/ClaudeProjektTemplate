# Lastenheft: <Projektname>

Stand: <TT.MM.JJJJ> · Version <n> · Eingangsdokument für die Umsetzung mit Claude Code

Priorität: **M** = Muss, **S** = Soll, **K** = Kann

<!--
Ausfüllhinweise:
- Abschnitte mit "(optional)" streichen, wenn sie nicht gebraucht werden.
- Jede Anforderung bekommt eine eindeutige ID (z. B. F-1, A-E1). Claude kann später gezielt danach suchen.
- Kurz und konkret formulieren: eine Anforderung pro Zeile.
- Das "Was" steht im Vordergrund. Das "Wie" nur, wo es feststeht (Abschnitte 7 und 8).
-->

---

## 1. Ausgangslage und Ziel

<Welches Problem gibt es heute? Was soll das Ergebnis leisten? 3–10 Zeilen, gern als nummerierte Liste.>

**Schwerpunkt:** <Was ist am wichtigsten?>

<Bestehende Lösungen oder Vorbilder, ggf. warum sie nicht reichen.>

## 2. Glossar (optional)

| Begriff | Bedeutung |
|---|---|
| <Begriff> | <eindeutige Definition, wie sie im ganzen Dokument gilt> |

## 3. Umgebung und Rahmen

| Punkt | Wert |
|---|---|
| Zielplattform | <z. B. Web, Windows, Android, Home Assistant> |
| Endgeräte | <PC, Tablet, Handy> |
| Sprache der Oberfläche | <Deutsch> |
| Nutzer | <nur ich / Familie / öffentlich> |
| Testumgebung | <vorhanden? wie wird gefahrlos getestet?> |

## 4. Stack und Technik

| Punkt | Vorgabe |
|---|---|
| Sprache(n) | <z. B. Python, TypeScript – oder "Vorschlag gewünscht"> |
| Frameworks/Bibliotheken | <oder "Vorschlag gewünscht"> |
| Datenhaltung | <Datei, SQLite, keine …> |
| Tests | <z. B. pytest – oder "Vorschlag gewünscht"> |
| Bereitstellung | <wie kommt es zum Nutzer: Download, HACS, Webserver …> |

## 5. Systemaufbau (optional, bei mehreren Teilen)

<Komponenten und wie sie zusammenhängen. Eine kleine ASCII-Skizze hilft.>

- **Komponente A:** <Aufgabe>
- **Komponente B:** <Aufgabe>
- **Kopplung:** <wie tauschen sie Daten aus?>

## 6. Funktionale Anforderungen

<Je Komponente oder Themenbereich eine Tabelle. ID-Präfix je Bereich, z. B. A-E = Komponente A, Export.>

### 6.1 <Bereich>

| ID | Prio | Anforderung |
|---|---|---|
| <X-1> | M | <eine konkrete, prüfbare Anforderung> |
| <X-2> | S | <…> |

Regeln: <übergreifende Regeln für diesen Bereich, falls nötig>

## 7. Daten und Schnittstellen (optional)

<Dateiformate, APIs, Datenstrukturen. Nur was feststeht oder wichtig ist.>

## 8. Technische Randbedingungen (optional)

| Thema | Vorgabe |
|---|---|
| <z. B. Zugriff> | <z. B. nur über offizielle API, kein direktes SQL> |

## 9. Nichtfunktionale Anforderungen

- **Einfachheit (<Prio>):** <…>
- **Datensicherheit (<Prio>):** <…>
- **Leistung (<Prio>):** <Richtwerte, z. B. Datenmengen>
- **Datenschutz (<Prio>):** <…>

## 10. Nicht im Umfang (Version 1)

- <Was ausdrücklich NICHT gebaut wird>

## 11. Test und Abnahme

<Wie wird getestet? Kurze Beschreibung des Vorgehens.>

| Nr. | Abnahmekriterium |
|---|---|
| T1 | <prüfbares Kriterium> |

## 12. Etappen

<Jede Etappe nennt die Anforderungs-IDs und die Abnahmekriterien, mit denen sie fertig ist.>

| Etappe | Inhalt | Anforderungen | Fertig, wenn |
|---|---|---|---|
| 0 | <Grundgerüst, Spezifikation> | <IDs> | <T-Nummern> |
| 1 | <…> | <X-1 bis X-5> | <T1, T2> |

## 13. Offene Punkte

| Nr. | Frage | Vorschlag |
|---|---|---|
| O1 | <offene Frage> | <wann/wie klären> |

## 14. Quellen (optional)

- <Links zu Dokumentation, Quellcode, Vorbildern>
