# CHAIN_LOOP_CONTROLLER — gate-aware Iterationslogik

> Dieser Controller wird pro Aufwachen **einmal** gelesen und befolgt. Er führt
> **genau einen** Schritt der Kette aus, schreibt das Ergebnis nach
> `CHAIN_PROGRESS.md` und beendet entweder die Iteration (weiter) oder den
> ganzen Loop (STOP/DONE). Kein Schritt wird übersprungen, keine zwei Schritte
> pro Aufwachen.

## Geltungsbereich

- **Repo:** `/home/robmus/projects/web/od-admin` · **Branch:** `main`
- **Fortschritt:** `CHAIN_PROGRESS.md` (einzige Status-Quelle).
- **Git-Identität:** `robin.muskietorz@gmail.com`. Commits **ohne**
  `Co-authored-by`-Trailer.

## Pro Aufwachen — exakte Schrittfolge

1. **Lesen.** `CHAIN_PROGRESS.md` laden. Ist `Gesamtstatus` bereits `DONE` oder
   `STOPPED` → nichts tun, melden, Loop beenden.
2. **Vorbedingung Git.** `git fetch origin`. Wenn HEAD != `@{u}` **oder** der
   Working-Tree nicht clean ist (außer den erlaubten Chain-Dateien, s.u.) →
   Hard-Stop `divergierender Git-Stand`.
3. **Nächsten Schritt wählen.** Den **ersten** Schritt von oben mit Status
   `!= PASS` nehmen. Gibt es keinen → **Abschluss** (siehe Abschnitt *Abschluss*).
4. **Auf `IN_PROGRESS` setzen** (Tabelle schreiben) und die im Prompt genannten
   Befehle ausführen — nur diese, kein Folge-Scope.
5. **Gate prüfen:**
   - **PASS:** Status `PASS` + knappe **Evidenz** (Commit-SHA, Tool-Ausgabe-Kernzeile,
     Befund) in die Reason-Spalte. Änderungen an `CHAIN_PROGRESS.md` (+ ggf. im
     Prompt erlaubte Artefakte) committen. Iteration beenden → nächstes Aufwachen
     nimmt den Folgeschritt.
   - **STOP/BLOCKED/Human/Extern:** Status `BLOCKED` + **Reason-Code** + 1–3 Zeilen
     Beleg. **STOP-Bericht** ausgeben (siehe Vorlage). `Gesamtstatus` auf `STOPPED`.
     `CHAIN_PROGRESS.md` committen. **Loop beenden.**

## Hard-Stop-Reason-Codes (Loop sofort beenden)

| Code | Wann |
|------|------|
| `BLOCKED_SECRET_OR_BACKEND` | Secret/Backend-Wert fehlt oder müsste ausgegeben/committet werden. |
| `BLOCKED_DEVICE` | Server/Gerät nötig (Deploy, Restore-Drill, VPS-Zugriff). |
| `BLOCKED_INTERACTIVE_DEVICE_VALIDATION` | Interaktive Live-Prüfung am Gerät nötig (z. B. 2FA-Login im Browser). |
| `NEEDS_HUMAN_DECISION` | Inhaltliche Entscheidung/Mehrdeutigkeit; auch: Push/Merge nicht vom Prompt erlaubt. |
| `NEEDS_EXTERNAL_REVIEW` | Externe Freigabe/Review erforderlich. |
| `divergierender Git-Stand` | HEAD != origin oder unerwartete uncommittete Änderungen. |
| `Test-/Build-Fehler` | composer/twig/phpstan/phpunit nicht grün. |

## Sicherheitsgrenzen (immer, ausnahmslos)

- **Kein Deployment / kein Release.** Server-Deploy, `compose up` auf dem VPS,
  Releases → `BLOCKED_DEVICE`, nie selbst ausführen.
- **Keine Secrets ausgeben oder committen.** Nur strukturelle `key=<gesetzt>`-
  Befunde. Werte aus `.env.local`, `od_oauth.env`, `.env.claude-cli` niemals
  loggen oder in Dateien schreiben.
- **Keine Buildartefakte committen** (`vendor/`, `var/cache/`, `var/data/`,
  `node_modules/`, `*.sqlite`, Logs).
- **Gesperrte Folge-Scopes nicht starten.** Nur der gewählte Schritt; keine
  „während ich dabei bin"-Erweiterungen.
- **Push/Merge nur, wo der Prompt es ausdrücklich erlaubt.** Sonst lokal
  committen und — falls der Schritt einen Push erwartet — `NEEDS_HUMAN_DECISION`.
  In dieser Kette ist Push für **keinen** Schritt freigegeben → Commits bleiben lokal.
- **Erlaubte Schreibpfade beim Committen:** ausschließlich `CHAIN_PROGRESS.md`,
  `CHAIN_LOOP_CONTROLLER.md` und ein im Prompt genanntes Artefakt
  (`HANDOVER_REPORT.md`). Alles andere → `NEEDS_HUMAN_DECISION`.

## Commit-Konvention

```
chore(chain): <Pn> <PASS|BLOCKED:<REASON>> — <kurz>

<Evidenz: SHA / Tool-Kernzeile / Befund>
```

Kein `Co-authored-by`. Nur die erlaubten Chain-/Artefakt-Dateien stagen
(`git add CHAIN_PROGRESS.md ...`), nie `git add -A`.

## STOP-Bericht (Vorlage, bei jedem Hard-Stop ausgeben)

```
■ CHAIN STOPPED an <Pn> — <REASON_CODE>
  Befund:   <1–3 Zeilen, ohne Secret-Werte>
  Erledigt: <P1..P(n-1) = PASS, je 1 Stichwort>
  Mensch:   <was der Mensch tun muss, damit es weitergeht>
  Weiter:   nach Erledigung <Pn>-Status in CHAIN_PROGRESS.md auf PASS setzen,
            dann Loop erneut starten.
```

## Abschluss (kein Schritt mehr `!= PASS`)

1. `HANDOVER_REPORT.md` aus den PASS-Evidenzen erzeugen (Stand, durchlaufene
   Schritte mit Evidenz, verbleibende menschliche Schritte). Kein Secret/Buildartefakt.
2. `Gesamtstatus` in `CHAIN_PROGRESS.md` auf `DONE`.
3. `HANDOVER_REPORT.md` + `CHAIN_PROGRESS.md` committen (kein Push).
4. Abschlussmeldung ausgeben, **Loop beenden**.

## Determinismus-Regeln

- Genau **ein** Schritt pro Aufwachen; bei Unklarheit, welcher → `NEEDS_HUMAN_DECISION`.
- Tabelle ist die Wahrheit; Status nie aus dem Gedächtnis ableiten — immer frisch lesen.
- Jeder Statuswechsel wird **committet**, bevor die Iteration endet (Wiederaufnahme-fest).
