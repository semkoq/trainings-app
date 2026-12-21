# Plan: Laufendes Training nach App-Neuladen wiederherstellen

Branch: `fix/training-wiederherstellen`

## Ziel und Nicht-Ziele
- Ziel: Läuft die native Aufzeichnung (Benachrichtigung sichtbar), die Web-Seite hat aber neu geladen, zeigt die App wieder die Live-Ansicht mit Pause und „Beenden“.
- Nicht-Ziele: keine Änderung an `android-src/`, kein neues APK, kein Whoop-Import, keine Versionsnummer (kommt erst kurz vor dem Merge).

## Ursache
`nativeInit` liest `info.recording`, wertet es aber nicht aus. `nativeResync` bricht bei `!live.running` ab. Nach einem Neuladen ist `live.running` false, obwohl der Dienst weiter aufzeichnet.

## Schritte
| Nr. | Aufgabe | Agent | Modell | Branch | Dateien | hängt ab von |
|---|---|---|---|---|---|---|
| 1 | Wiederherstellung in `nativeInit` | entwickler | sonnet | fix/training-wiederherstellen | index.html | – |
| 2 | Prüfung | pruefer | opus | – | – | 1 |

### Arbeitsanweisung Schritt 1
1. Rolle: entwickler, sonnet.
2. Projekt Trainings-App (`C:\Users\semir\OneDrive\Desktop\Trainigs App\trainings-app`), Zweck: laufendes Training nach Neuladen wieder anzeigen, Branch `fix/training-wiederherstellen`.
3. Genau dieser Schritt: in `nativeInit` (index.html) nach `P.info()`: wenn `info.recording` true und `!live.running`, dann den Live-Zustand herstellen. `P.snapshot()` liefert `samples`, `startedAt`, `sec`, `paused`, `rounds`, `rr`, `rrT`. Setze `live.running=true`, `live.startedAt=new Date(d.startedAt)`, `live.rounds/rr/rrT` aus dem Snapshot, `live.type` aus localStorage `ta_last_type` bzw. Entwurf `ta_live_draft` (falls vorhanden), sonst `Sonstiges`; Samples/Zähler über `nativeRecompute`, `activeMs=d.sec*1000`, `segStart=Date.now()`, `paused=!!d.paused`; Tick starten wie in `liveStart` (`clearInterval(live.tick); live.tick=setInterval(liveTick,1000)`, `keepAwake(true)`), `$('#lvType')` setzen, `renderLiveButtons(); renderLive(); showView('live')`. Notiz aus Entwurf in `#lvNote`. Der Entwurfs-Hinweis „Unterbrochenes Training“ darf in diesem Fall nicht zusätzlich erscheinen. Falls `liveSec`/`liveTick` Samples erneut anhängen würden, Doppelungen vermeiden (nativ ist die Quelle der Wahrheit; `liveStop` nutzt ohnehin `HN().stop()`).
4. Erlaubt: nur `index.html`. Verboten: `android-src/`, `sw.js`, Versionsnummern, andere Funktionen.
5. Stil: kompakte Einzeiler, `$()`, kein Emoji, deutsche Texte. Fallstrick: nur ausführen, wenn `HN()` existiert und `info.recording`; try/catch drum herum; Demo-Modus nicht beeinflussen.
6. Fertig, wenn: `node --check` auf dem Script-Block ohne Fehler; Logik mit einem Browser-Test und gemocktem `HN()` (recording true, Snapshot mit sec) zeigt Live-Ansicht mit „Beenden“. Selbstprüfung beschreiben.
7. Rückgabe: geänderte Dateien, Prüfergebnis, Offenes. Commit auf dem Branch, deutsche Beschreibung.

## Fertig, wenn
Live-Ansicht mit Zeit und „Beenden“ erscheint nach Neuladen bei laufender Aufzeichnung; Beenden speichert das Training. Prüfweg: gemockter Test + Diff-Durchsicht durch `pruefer`.

## Risiken
- Doppelte Samples im Zähler → nativ als Quelle, `nativeRecompute` ersetzt Samples komplett.
- Nicht am echten Gerät prüfbar → Semir testet nach Merge: Training starten, App aus dem Speicher werfen, wieder öffnen.
