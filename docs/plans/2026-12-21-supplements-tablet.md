# Plan: Supplements auf dem Tablet anzeigen und abhaken (Etappe 3)

Gilt für zwei Projekte: Training-App (Branch `feature/tablet-haken`) und Smarthome (Branch `feature/supplements-kachel`). Kopie dieser Datei liegt auf beiden Branches.

## Ziel
Auf dem Tablet sieht Semir die heute fälligen Supplements nach Uhrzeit und kann sie abhaken. Der Haken kommt dauerhaft in der Training-App auf dem Handy an, zieht dort den Vorrat (`left`) genau einmal ab und unterdrückt die Erinnerung dieser Uhrzeit. Haken vom Handy erscheinen auf dem Tablet. Kein Gerät überschreibt oder verliert Haken des anderen.

## Nicht-Ziele
- Keine Änderung an `android-src/`, keine neue APK, kein Abgleich im Hintergrund.
- Menge am Tablet nicht änderbar; keine Supplements am Tablet anlegen oder bearbeiten; keine Produktbilder am Tablet.
- Keine Änderung an `spMerge`, `spPull`, `spForeign`, `putFile`, `spToggle`, `spPullTaken` der Training-App.
- Keine vergangenen Tage am Tablet nachtragen (nur heute).
- Kein Push, kein Merge, kein Veröffentlichen ohne Semirs Ok.
- Whoop-Aktualität, Stresswert und Erinnerungen (Etappe 4) sind eigene Pläne.

## Entscheidung (Semir hat zugestimmt)
Das Tablet schreibt nie `supps.json`, sondern nur seine eigene Datei `tablet-supps.json` im Wurzelordner des Daten-Repos `trainings-daten`. Das Handy schreibt diese Datei nie. Das Handy liest sie beim Start und beim Zurückkehren in den Vordergrund (höchstens einmal pro Minute), übernimmt gültige Ereignisse in sein Log (wie `spPullTaken`, inklusive Dosis-Abzug von `left`) und quittiert sie in `supps.json` im neuen Feld `ext`. Das Tablet zeigt ein Ereignis nur so lange als eigenen Haken, wie seine Kennung nicht in `ext` steht.

Format `tablet-supps.json`: `{v:1, events:[{ev, tag:"JJJJ-MM-TT", id:"<supp-id>", s:"08:00", t:<ms>, quelle:"tablet"}]}`; Ereignisse älter als 30 Tage entfernt das Tablet.
Zusatz in `supps.json`: `ext: {"<ev>":"JJJJ-MM-TT"}` (alte App-Versionen ignorieren das Feld).

Zurücknehmen am Tablet: nur solange das Ereignis noch nicht quittiert ist; danach nur in der Training-App.

## Schreib-Token (Sicherheit)
Neuer eigener Fine-grained-Token nur für `trainings-daten`, "Contents: Read and write", Ablauf 90 Tage; Semir erstellt und tippt ihn selbst am Tablet ein, nie im Chat oder Code. Das Tablet schreibt nur per PUT auf `tablet-supps.json`, nie DELETE, nie ein anderer Pfad, nur wenn GitHub `permissions.push` meldet, nie im Probe-Modus oder mit Testzeit (`?jetzt=`). Token nur im Header, nie in URLs, Konsole oder Fehlertexten. Die Training-App nie im Chrome des Tablets öffnen. Bei Verlust Token auf GitHub widerrufen.

## Features und Branches
- **A:** Training-App übernimmt Tablet-Haken (`trainings-app`, `feature/tablet-haken`). Kommt zuerst, abwärtskompatibel (fehlt die Datei: nichts passiert).
- **B:** Smarthome-Kachel `supplements` (`smarthome`, `feature/supplements-kachel`).

## Schritte
| Nr. | Aufgabe | Agent | Modell | Branch | Dateien | hängt ab von |
|---|---|---|---|---|---|---|
| A1 | Tablet-Haken einlesen, quittieren (`ext`), hochladen | entwickler | opus | feature/tablet-haken | trainings-app/index.html, CLAUDE.md, docs/plans | – |
| A2 | Prüfung A1 | pruefer | opus | feature/tablet-haken | nur lesen | A1 |
| A3 | Version hochzählen (nach Ok, vor Merge) | entwickler | sonnet | feature/tablet-haken | index.html (`APP_VERSION`), sw.js (`CACHE`) | A2, Ok |
| B1 | Datenmodul `js/supplementdaten.js` + Tests | entwickler | opus | feature/supplements-kachel | js/supplementdaten.js, tests | – |
| B2 | Einstellungen: Token-Text, Schreibrecht, Löschen | entwickler | opus | feature/supplements-kachel | js/settings.js, js/trainingsdaten.js (2 Funktionen) | B1 |
| B3 | Kachel `supplements` + Grund-CSS | entwickler | sonnet | feature/supplements-kachel | js/tiles/supplements.js, css/style.css, index.html, sw.js | B1 |
| B4–B6 | Design himmel / blatt / bogen: Farben, Seite s4 | entwickler | sonnet | feature/supplements-kachel | css/design-*.css, js/designs/*.js | B3 |
| B7 | CLAUDE.md, Version | entwickler | sonnet | feature/supplements-kachel | CLAUDE.md, js/app.js, sw.js | B2–B6 |
| B8 | Gesamtprüfung | pruefer | opus | feature/supplements-kachel | nur lesen | B7 |
| C1 | Ende-zu-Ende-Test mit Handy und Tablet (mit Semir, Sicherung vorher) | pruefer | opus | beide | nur lesen | A3 + Merge A, B8 |

## Fertig, wenn
- Tablet-Haken kommt auf dem Handy an und zieht den Vorrat genau einmal ab (A1-Tests, C1).
- Handy überschreibt keine Tablet-Haken, Tablet verliert keine Handy-Haken (Diff-Prüfung A2/B8, C1).
- Zurücknehmen kommt nie wieder zurück.
- Ohne Tablet-Datei verhält sich die Training-App wie vorher.
- Token nie in URL, Konsole, Fehlertext; nur `tablet-supps.json` wird beschrieben.
- Kachel in drei Designs und allen Zuständen lesbar; alle Tests grün.

## Risiken und Gegenmaßnahmen
- Datenverlust in der produktiven Training-App: nur ergänzen, nie Liste/Log leeren; bei `spSave`-Fehler zurücknehmen; Sicherung in der App vor dem ersten echten Test; GitHub-Verlauf der Dateien; Rückfall per Git-Revert nach Ok.
- Token gestohlen: eigener Token, nur ein Repo, 90 Tage, Training-App nicht im Tablet-Chrome, bei Verlust widerrufen.
- Doppelter Abzug: Prüfung "Uhrzeit schon abgehakt" im selben synchronen Block wie `spPullTaken`.
- Erinnerung trotz Tablet-Haken, solange die Handy-App zu ist: bekannt und akzeptiert.
- Quittungen (`ext`) fehlen auf dem Handy (Neuinstallation, "Supplements aus GitHub zurückholen", `spExt` nicht lesbar): Jeder Upload von `supps.json` vereinigt sie vorher mit denen aus GitHub (`spExtJoin` in `syncGuarded`); `spPull` und `putFile` bleiben unverändert.
- Zurücknehmen am Tablet, nachdem das Handy den Haken schon übernommen hat: bekannte Grenze, muss am Handy (Training-App) wiederholt werden.
- Testzeit/Probe-Modus schreibt falsche Tage: harte Sperre im Code und Test.
