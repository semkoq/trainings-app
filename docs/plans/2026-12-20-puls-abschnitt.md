# Abschnitt im Puls-Diagramm auswählen und auswerten

Freigegeben von Semir am 20.12.2026.

## Ziel und Nicht-Ziele
- Ziel: Nach dem Training aufs Puls-Diagramm tippen → große Ansicht „Puls-Verlauf“. Abschnitt wählen (Griffe ziehen, Von/Bis eintippen, Runden-Knöpfe) und alle berechenbaren Werte dafür sehen.
- Nicht-Ziele: Abschnitte speichern; Runden-Zeiten für alte Trainings; HRV für Datei-Importe; Änderungen an Verlauf, Analyse-Tab, Sync, `sw.js`, `android-src/`; Versionsnummer, Commit, Push, APK (erst nach Semirs Ok, durch die Hauptsession).

## Branch
`feature/puls-abschnitt` von `main` (0eded5d), Arbeitskopie `trainings-app-abschnitt` (Worktree).

| Nr. | Aufgabe | Agent | Modell | Branch | Dateien | hängt ab von |
|---|---|---|---|---|---|---|
| 1 | Rechenkern `segStats`, `hrSec`, `parseClock`, Rundenstart `s` | entwickler | opus | feature/puls-abschnitt | index.html | – |
| 2 | Ansicht „Puls-Verlauf“ und Demo-Training | entwickler | sonnet | feature/puls-abschnitt | index.html | 1 |
| 3 | Prüfung | pruefer | opus | feature/puls-abschnitt | nur lesen | 2 |

## Arbeitsanweisung Schritt 1
1. entwickler, opus (ändert das Format gespeicherter Trainingsdaten).
2. Trainings-App (Puls-Training, Kickbox-Kämpfer), alles in `index.html`, Ordner `trainings-app-abschnitt`, Branch `feature/puls-abschnitt`. `CLAUDE.md` zuerst lesen. Nur die Rechnung, keine Oberfläche.
3. Schritt:
   - `roundStats`: jede Runde zusätzlich `s: r.start` (Startsekunde der Arbeitsphase). Nichts entfernen oder umbenennen.
   - `hrSec(s)` → `{v, approx}` oder `null`: `s.hr1`, sonst `s.hr.v` auf Sekunden gestreckt (`approx: true`).
   - `parseClock(str)` → Sekunden oder `NaN`: `m`, `mm:ss`, `h:mm:ss`, `75:00`; Punkt und Komma wie Doppelpunkt.
   - `segStats(s, a, b)` (Sekunden, Profil `s.prof || state.profile`), `null` ohne Kurve, sonst `{a,b,dur,n,gap,approx,avg,max,min,avgPct,maxPct,startHr,endHr (Ø erste/letzte 10 s),drift (Ø 2. Hälfte − Ø 1. Hälfte),kcal,kcalMin,trimp,trimpShare (% von s.trimp),zones[5],z85 (≥ 85 % Max, 5-s-geglättet wie analyzeSeries),efforts[{s,d,p,r}] (Start in [a,b]),hrrIn (Ø r oder null),after{drop30,drop60,hr60}|null,rounds[{r,s,d,avg,max,drop,full}] (überlappend, nur mit r.s),hrv{rmssd,n}|null,hrvWhy}`.
     - Phasen aus der ganzen Sekundenreihe (wie `analyzeSeries`), ungekürzt (dort 40er-Grenze), je `s.id` + Länge zwischenspeichern. Rückgabe von `analyzeSeries` für bestehende Aufrufer bleibt gleich.
     - `after`: Höchstwert der letzten 10 s im Abschnitt minus Tiefstwert in 30 s bzw. 60 s nach `b`, plus Puls bei b+60; `null` bei weniger als 40 s Daten danach.
     - `hrv`: Schläge aus `s.rr`/`s.rrT` in [a,b), Artefakt-Filter wie `hrvFrom`, mindestens 60 gute Schläge. Sonst `hrvWhy` („Training ohne Schlag-Abstände (nur Live-Training mit Brustgurt)“ / „Abschnitt zu kurz für HRV“).
     - a, b auf [0, Länge] begrenzen; ohne Werte `n: 0`, kein Fehler.
4. Erlaubt: nur `index.html` (Analyse-Kern und `roundStats`). Verboten: `sw.js`, `APP_VERSION`, `CLAUDE.md`, `android-src/`, `docs/`, Oberfläche, Sync, Speicher. Kein Commit, kein Push.
5. Kompakte Einzeiler, keine Emojis, deutsche Kommentare; `null` = Lücke; nichts speichern; `analyzeSeries` wirft bei leerer Reihe.
6. Fertig: `node --check`; Test mit erzeugtem Training: `segStats(s,0,len)` = `analyzeSeries` bei avg/max/kcal/trimp/zones; `parseClock` `23:58`/`23,58` = 1438, `75:00` = 4500, `1:02:03` = 3723, `x` = NaN; ohne `rr` `hrvWhy`; nur `hr` → `approx`.
7. Rückgabe: Zeilenbereiche, Signatur und Rückgabeobjekt, Testergebnisse, Offenes.

## Arbeitsanweisung Schritt 2
1. entwickler, sonnet.
2. Gleiche App, gleicher Ordner und Branch. `CLAUDE.md` zuerst lesen. `segStats`, `hrSec`, `parseClock` gibt es aus Schritt 1.
3. Schritt:
   - Neue Ansicht `<section class="view" id="view-hrzoom" hidden></section>` neben `view-session`.
   - `openSession`: nur wenn `hrSec(s)` etwas liefert, Hinweis „Antippen für Abschnitt“ unter `#hrChart`, Antippen öffnet `openHrZoom(s, isNew)`.
   - Kopf: `<button class="back" id="hzBack">‹ Training</button>` (nicht `backBtn`), Titel „Puls-Verlauf“. Zurück: `showView('session')`, `drawHR` neu. `__appBack` nicht ändern, nur testen.
   - Großes Canvas (ca. 280 px) wie `drawHR`; außerhalb des Abschnitts abgedunkelt; zwei Griffe mit Pointer-Events, `touch-action:none` nur auf dem Canvas, näherer Griff gewinnt, Mindestabstand 10 s.
   - Von/Bis (`type="text" inputmode="decimal"`, `mm:ss`), `parseClock`; ungültig = rot, alter Wert bleibt. Alles über `hzSet(a,b)`.
   - Knöpfe „Ganzes Training“ und „Runde 1…n“ (`[r.s, r.s+r.d]`); Runden ohne `s`: „Runden-Knöpfe gibt es erst bei neuen Trainings.“
   - Karten: Überblick (Dauer, Ø/Max/Min mit % vom Max, Start/Ende, Drift, kcal und kcal/min, Belastung mit Anteil, Messlücken), Zonen + Zeit ≥ 85 %, Belastungsphasen, Erholung (Ø Abfall in Pausen, 30 s/60 s danach, Puls 60 s danach, „Mehr Abfall = besser erholt“), Runden im Abschnitt, HRV oder `hrvWhy`; bei `approx` „ungefähr – älteres Training mit 5-s-Werten“; fehlend „–“; unten „Gefühl, Anstrengung und Gerät-Kalorien gibt es nur fürs ganze Training.“
   - Neu zeichnen bei `resize`.
   - `startDemo`: zusätzliches Training „Sparring“, heute 17:00, erzeugte 1-s-Kurve (Aufwärmen, 5 × 3 min Arbeit / 1 min Pause, Auslaufen), `rr`/`rrT`, Werte über `analyzeSeries`, `roundStats`, `hrvFrom`, `prof: profSnap(p)`, `hr`, `hr1`. Bestehende Demo-Trainings bleiben.
4. Erlaubt: nur `index.html` (View, CSS am Ende des `<style>`, openSession nur Hinweis und Tap, neue Funktionen hinter `drawHR`, `startDemo`). Verboten: Rechenfunktionen ändern, `__appBack`, Sync, Speicher, Notiz-Code, `sw.js`, `APP_VERSION`, `CLAUDE.md`, `android-src/`, `docs/`. Nichts speichern. Kein Commit, kein Push.
5. Farben nur `C.*`, `ZONE_COLORS`, CSS-Variablen; `MONO`, `--f-disp`; keine Emojis; schwarz; `esc()`; `devicePixelRatio`; erst zeichnen, wenn sichtbar; Seite außerhalb des Canvas scrollbar; beim Ziehen sofort zeichnen, Werte höchstens alle ca. 80 ms.
6. Fertig: `node --check`; `?demo` bei 390×844 ohne Konsolenfehler; Ziehen, `3:00`–`6:00` tippen, „Runde 2“, Zurück und `history.back()`; Training ohne Kurve ohne Hinweis; Screenshots. Lokaler Server muss diesen Ordner ausliefern.
7. Rückgabe: geänderte Bereiche, Screenshots, Ergebnisse, Offenes.

## Arbeitsanweisung Schritt 3
1. pruefer, opus.
2. Gleiche App, gleicher Ordner und Branch. `CLAUDE.md` und diesen Plan lesen.
3. Schritte 1 und 2 unabhängig prüfen.
4. Nur lesen. Kein Commit.
5. Diff gegen `main` vollständig lesen; `APP_VERSION`/`sw.js` unverändert; bestehende Aufrufer von `analyzeSeries` gleich; doppelte IDs, feste Farben, Emojis; nirgends neu gespeichert außer dem Feld `s` in Runden neuer Trainings.
6. Fertig: `node --check`; Tippen, Ziehen, Von/Bis (`23:58`, `23,58`, `abc`), Runden, Ganzes Training = Werte der Trainings-Ansicht; Zurück; Training ohne Kurve; nur-`hr`-Training „ungefähr“; HRV-Text ohne `rr`; `samplesToSession` mit Runden liefert `s`.
7. Rückgabe: bestanden/nicht bestanden, Befunde mit Zeile und Schwere, Ungeprüftes.

## Fertig, wenn
Ansicht öffnet per Antippen; Griffe und Felder synchron; „Ganzes Training“ = Trainings-Ansicht; Zurück schließt; Diff nur Planinhalt. Prüfweg: Demo-Modus, Handy-Format, Screenshot, Gegenrechnung, `git diff main`.

## Risiken
| Risiko | Gegenmaßnahme |
|---|---|
| `analyzeSeries`-Änderung verfälscht Werte | Rückgabe unverändert, Gegenrechnung |
| Neues Feld `s` in Runden (Sync ins Daten-Repo) | nur hinzufügen; Datenformat dort erst nach Ok ergänzen |
| Ziehen am Handy scrollt oder ruckelt | `touch-action:none`, gedrosselt; am echten Handy testen |
| Keine Doppelpunkt-Taste | Komma/Punkt erlaubt |
| Alte 5-s-Daten ungenau | Hinweis „ungefähr“ |
