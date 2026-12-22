# Haken am Tablet wieder wegnehmen (kommt am Handy an)

## Ziel
Wird am Tablet ein Haken entfernt (auch ein am Handy gesetzter), entfernt die Training-App die Einnahme und rechnet den Vorrat zurück.
Nicht-Ziele: anderes Datum als heute am Tablet, neue Oberflächen, Abgleich im Hintergrund, Hosting.

## Format (gilt für beide Seiten)
Datei `tablet-supps.json`, `{v:1, events:[...]}`. Ereignis: `{ev, tag, id, s, t, quelle:'tablet', weg?:true}`.
- Ohne `weg`: genommen (wie bisher). Mit `weg:true`: nicht genommen.
- Je (tag, id, s) hält die Datei nur das neueste Ereignis: ein neues ersetzt ältere mit demselben Schlüssel. Neue Absicht = neue Kennung `ev`.
- Quittung unverändert: `supps.json` → `ext {ev: tag}`, auch für `weg`.
- Handy bei `weg`: entfernt Log-Einträge mit gleichem s an (tag, id), deren `t` <= `ev.t` ist (ohne `t`: entfernen); neuere Haken vom Handy bleiben. Vorrat `left` um `a` erhöhen, wenn `left` nicht null.
- Die alte Handy-App liest `weg` als "genommen": Handy-Teil zuerst veröffentlichen.

## Schritte
| Nr. | Aufgabe | Agent | Modell | Branch | Dateien | hängt ab von |
|---|---|---|---|---|---|---|
| 1 | Handy verarbeitet `weg` | entwickler | opus | feature/tablet-haken-weg (trainings-app-tablet) | index.html, Versionsstand laut Projekt-CLAUDE.md | - |
| 2 | Tablet meldet `weg` | entwickler | opus | feature/supplements-weg (smarthome) | js/supplementdaten.js, js/tiles/supplements.js, tests/supplement*, CLAUDE.md | - (Format oben) |
| 3 | Prüfen | pruefer | opus | beide | - | 1, 2 |

## Fertig, wenn
Haken am Tablet entfernen -> nach Öffnen der Training-App am Handy entfernt, Vorrat stimmt, Haken kommt nicht zurück. Prüfweg: Mock-Tests, danach am Gerät.

## Risiken
Versehentlicher Tipp löscht einen Haken (zweiter Tipp setzt ihn wieder). Nutzerdaten: keine Einträge anderer Tage, Uhrzeiten oder Supplements anfassen.
