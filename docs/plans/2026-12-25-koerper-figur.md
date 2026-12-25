# Körper-Widget mit Scan-Figur

## Ziel
Widget „Körper“: Ansichten Werte und Umfänge, Figur (Vorne, Rechts, Hinten, Links) aus der importierten SCANECA-PDF, nur lokal auf dem Gerät.

## Nicht-Ziele
Kein echtes 3D, kein Sync und keine Sicherung der Bilder, keine Figur auf der Detail-Seite, keine neue APK.

## Schritte (Branch feature/koerper-figur, nacheinander, Agent entwickler)
| Nr. | Aufgabe | Modell | Dateien | hängt ab von |
|---|---|---|---|---|
| 1 | `bdFigs(doc)`: vier Ansichten und Messpunkte aus der PDF; Haltungslinien im linken Bild entfernen | opus | index.html | – |
| 2 | Figuren je Datum lokal speichern (`bodyFig:JJJJ-MM-TT`), verschieben, löschen; `bdFigFor(d)` | opus | index.html | 1 |
| 3 | „Alle Messungen“ und „per Hand eintragen“ auf die Detail-Seite | sonnet | index.html | 2 |
| 4 | Widget neu bauen | sonnet | index.html | 3 |
| 5 | Doku und Version (erst nach Ok vor dem Merge) | sonnet | CLAUDE.md, index.html, sw.js | 4, Prüfung |

## Regeln
- Öffentliches Repo: keine Körperbilder, Messwerte, PDF oder Screenshots in Code, Commit oder Plan.
- Verboten: `android-src/`, andere Arbeitskopien, Push, Merge.
- Bilder nie in `BD.list` (geht als `body.json` ins Daten-Repo). Demo-Modus schreibt nichts und zeigt keine Figur.

## Fertig, wenn (Prüfung durch pruefer, opus)
- Vier Ansichten richtig zugeordnet (Import der echten PDF, Screenshots nur außerhalb des Repos)
- Umfänge an der richtigen Körperstelle
- Verlauf, Balance, Haltung, Arme & Beine, Alle Messungen über „Genauer ansehen“ erreichbar
- Bilder bleiben lokal; Löschen entfernt die Figur; ohne Figur funktioniert das Widget

## Risiken
- Linke Seite kann Schmierstellen behalten: schmale Farbmaske, im Zweifel Original mit Linien.
- Anderes PDF-Layout: Gegenproben, im Zweifel keine Figur, Werte trotzdem.
- Gelöschte App-Daten: PDF neu importieren.
