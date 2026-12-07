# Zonen-Alarm im Live-Training (2026-12-07)

## Ziel
Im laufenden Training eine Zielzone (Z1–Z5) wählen. Ist der Puls länger als die eingestellte Wartezeit darüber/darunter, piept das Handy und sagt „too high“ / „too low“. Zurück in der Zone: einmal „perfect, stay in the zone“. Funktioniert auch bei gesperrtem Handy (Hintergrunddienst der APK).

## Nicht-Ziele
- Statistik „Zeit in Zielzone“
- Zielzone schon beim Planen festlegen

## Verhalten
- Auswahl auf der Seite „Puls“ im Training: `Aus Z1 Z2 Z3 Z4 Z5`, jederzeit änderbar, letzte Wahl gemerkt (localStorage `ta_zalarm` = `{z, delay}`).
- „Warnen nach“: 0–60 s in 5er-Schritten, Standard 10 s. Kurz raus und wieder rein = kein Alarm.
- Über der Zone: 2× piepen + „too high“. Darunter: 1× piepen + „too low“. Bleibt man draußen: alle 30 s erneut.
- Zurück in der Zone nach einem Alarm: einmal „perfect, stay in the zone“.
- Kein Alarm in der Pause, ohne frischen Puls oder ohne laufendes Training.
- Grenzen in bpm aus `zoneBounds(state.profile)`.

## Schnittstelle Web → nativ
`HN().zoneAlarm({ on, zone, lo, hi, delay })`: `lo` = erster bpm der Zone (Z1: 0), `hi` = erster bpm der nächsten Zone (Z5: 999), `delay` in Sekunden. Puls < lo = zu tief, Puls ≥ hi = zu hoch.
Alte APK ohne `zoneAlarm` → Promise wird abgelehnt → Alarm läuft im Web-Teil (nur bei eingeschaltetem Bildschirm).

## Branch
`feature/zonen-alarm`

## Schritte
| Nr | Aufgabe | Agent | Dateien | hängt ab von |
|---|---|---|---|---|
| 1 | Alarm im Hintergrunddienst | entwickler | `android-src/java/TrainingService.java`, `android-src/java/HrPlugin.java` | – |
| 2 | Auswahl + Wartezeit im Live-Modus, Übergabe an nativ, Web-Ersatz | entwickler | `index.html` | – |
| 3 | Prüfen | pruefer | alle | 1, 2 |
| 4 | Vorschau im Handy-Format, Screenshot | Hauptsession | – | 3 |

## Fertig, wenn
JS-Syntax sauber (`node --check`), Auswahl im Screenshot sichtbar und bedienbar, Prüfer ohne offene Fehler. Echter Test bei gesperrtem Handy: Semir mit neuer APK.

## Risiken
- Gesperrt-Test am PC nicht möglich → Semir testet am Handy.
- Sprachausgabe ist auf Deutsch gestellt → für die Ansage kurz auf Englisch umstellen, für Kombi-Ansagen wieder Deutsch.
- Versionsnummer erst beim Hochladen hochzählen.
