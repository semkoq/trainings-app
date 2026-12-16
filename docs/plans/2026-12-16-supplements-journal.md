# Plan: Supplements retten, nachtragen, Abendjournal automatisch

## Ziel
1. Supplements zurückholen und vor Datenverlust schützen.
2. Supplements für beliebige Tage nachtragen.
3. Abendjournal füllt Supplements und Training automatisch, Training mit Art (z. B. Kickboxen, Sparring).

## Nicht-Ziele
Kein neues Design, keine neuen Trainingsarten, keine Änderung an den APK-Erinnerungen.

## Schritte (nacheinander, alle in index.html)
| Nr. | Aufgabe | Agent | Modell | Branch | Dateien | hängt ab von |
|---|---|---|---|---|---|---|
| 0 | supps.json im Daten-Repo prüfen (nur lesen) | sucher | haiku | – | – | – |
| 1 | Sicherung, Rückholen, Schutz vor Überschreiben | entwickler | opus | fix/supplements-sicherung | index.html | 0 |
| 2 | Supplements für beliebigen Tag nachtragen | entwickler | sonnet | feature/supplements-nachtragen | index.html | 1 |
| 3 | Journal automatisch, Training mit Art | entwickler | sonnet | feature/journal-automatisch | index.html | 2 |
| 4 | Prüfung je Branch | pruefer | opus | – | – | je Schritt |

## Fertig, wenn
- 1: Fehlerhafte Ladung überschreibt keine Daten. Sicherung und Rückspielen bringt Supplements und Journal zurück.
- 2: Supplement für gestern abhakbar, erscheint im Log von gestern, nicht heute.
- 3: Einheit "Sparring" erscheint im Journal mit Haken "Training" und Zusatz "Sparring". Abgehaktes Supplement erscheint ohne Handeintrag.

## Risiken
- Daten evtl. auch auf GitHub weg: dann Neuanlage, Schutz gilt trotzdem für die Zukunft.
- Eine Datei für alles: kleine Branches, feste Reihenfolge.
- Handy-Cache: App nach Merge neu laden. Merge auf main ist sofort live.

Die vollständigen Arbeitsanweisungen je Schritt stehen im Chat-Plan vom 2026-12-16.
