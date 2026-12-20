# Notiz eines gespeicherten Trainings ändern

## Ziel und Nicht-Ziele
- Ziel: Auf der Trainings-Seite lässt sich die Notiz neben dem Datum (`s.note`) nachträglich hinzufügen, ändern und löschen.
- Nicht-Ziele: Bewertungs-Kommentar (`s.rateNote`), neue APK, sonstige Umbauten.

## Branch
`feature/kommentar-aendern`

| Nr. | Aufgabe | Agent | Modell | Branch | Dateien | hängt ab von |
|---|---|---|---|---|---|---|
| 1 | Notiz änderbar machen | entwickler | opus | feature/kommentar-aendern | index.html | – |
| 2 | Prüfen | pruefer | opus | feature/kommentar-aendern | nur lesen | 1 |

## Arbeitsanweisung Schritt 1
1. entwickler, opus.
2. Trainings-App (Puls-Training), Branch `feature/kommentar-aendern`.
3. In `openSession` die Notiz änderbar machen, mit `store.saveSession` speichern, Ansicht neu laden.
4. Nur `index.html`. Nicht: `sw.js`, `android-src/`, Versionsnummer.
5. Stil: kompakt, `esc()`, `toast()`, keine Emojis, schwarzes Design. Speicherfehler melden.
6. Fertig: ändern, löschen, abbrechen funktionieren; keine Konsolenfehler.
7. Rückgabe: geänderte Stellen, Testergebnis, Offenes.

## Arbeitsanweisung Schritt 2
1. pruefer, opus.
2. Gleiche App, gleicher Branch.
3. Änderung aus Schritt 1 prüfen.
4. Nichts ändern.
5. Achten auf: Textschutz, Speicherfehler, Verlauf, Abgleich mit dem Daten-Repo.
6. Fertig: jeder Punkt belegt.
7. Rückgabe: Fehler und Planabweichungen.

## Fertig, wenn
Test mit Demo-Daten im Handy-Format und Screenshot.

## Risiken
Abgleich holt alte Notiz zurück → Prüfschritt 2.
