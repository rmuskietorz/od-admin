# CHAIN_PROGRESS — od-admin Handover-/Verifikationskette

> Fortschritts-Tabelle für den gate-aware Loop. **Single Source of Truth** für
> den Status jedes Prompts. Der Loop-Controller (`CHAIN_LOOP_CONTROLLER.md`)
> liest und schreibt ausschließlich hier. Genau **ein** Prompt pro Aufwachen.

- **Gesamtstatus:** `RUNNING`
- **Quelle der Kette:** abgeleitet aus dem aktuellen od-admin-Stand (keine
  CHAIN.md/Handover-Paket vorhanden — Ableitung als Handover-Verifikation).
- **Repo:** `/home/robmus/projects/web/od-admin` · **Branch:** `main`
- **Status-Werte:** `PENDING` · `IN_PROGRESS` · `PASS` · `BLOCKED`

## Schritte

| #  | Prompt / Aufgabe | Gate (PASS-Bedingung) | Hard-Stop-Reason falls nicht PASS | Push/Merge erlaubt? | Status | Reason / Evidenz |
|----|------------------|-----------------------|-----------------------------------|---------------------|--------|------------------|
| P1 | **Git-Sync & Working-Tree.** `git fetch origin`; HEAD == origin/main; Tree clean. | `git rev-parse HEAD` == `git rev-parse @{u}` **und** `git status --porcelain` leer. | `divergierender Git-Stand` | nein (read-only) | `PENDING` | — |
| P2 | **Statische Validierung.** `composer validate --strict`; `php bin/console lint:twig templates`; `php bin/console cache:warmup --env=dev`; `vendor/bin/phpstan analyse --no-progress`; `vendor/bin/phpunit`. | Alle fünf grün (phpstan „No errors", phpunit ohne Errors/Failures). | `Test-/Build-Fehler` | nein | `PENDING` | — |
| P3 | **Secret-/Config-Struktur-Check (KEINE Werte ausgeben).** Existenz + erwartete Keys *strukturell* prüfen: `.env.local`, `deploy/.env.claude-cli`, `var/data/od_oauth.env`; Keys `TRUSTED_HOSTS`, `TRUSTED_PROXIES`, `COOKIE_DOMAIN`, `OD_PUBLIC_URL` vorhanden. Nur `key=<gesetzt>`-Befund, nie der Wert. | Alle Dateien vorhanden **und** alle Keys gesetzt (nicht-leer). | `BLOCKED_SECRET_OR_BACKEND` (fehlend → Mensch muss Secret bereitstellen) | nein | `PENDING` | — |
| P4 | **Doku-Konsistenz.** `deploy/SERVER.md`, helper-Menüpunkte (Deploy/Token/2FA-Reset/Backup) und Obsidian-Daily spiegeln den aktuellen Stand (2FA + Recovery-Regen + Subdomain-Split). | Keine Widersprüche zwischen Doku und Code/Helper gefunden. | `NEEDS_HUMAN_DECISION` (bei inhaltlichem Widerspruch, der eine Entscheidung braucht) | nein | `PENDING` | — |
| P5 | **Server-Deploy.** `git pull` + `docker compose up -d --build` + `/healthz == 200` auf dem VPS. | — (nicht automatisierbar) | `BLOCKED_DEVICE` — **kein Deployment/Release erlaubt**; Mensch führt aus. | nein | `PENDING` | — |
| P6 | **2FA-Live-Verifikation.** Login + TOTP + Recovery-Code-Regenerierung im Browser gegen die Live-Subdomain. | — (interaktiv, Gerät nötig) | `BLOCKED_INTERACTIVE_DEVICE_VALIDATION` | nein | `PENDING` | — |
| P7 | **Backup-/Restore-Drill.** Backup-Cron + Restore auf dem Server prüfen. | — (Server nötig) | `BLOCKED_DEVICE` | nein | `PENDING` | — |
| P8 | **Abschluss-Handover-Artefakt.** `HANDOVER_REPORT.md` aus den PASS-Evidenzen erzeugen (Stand, offene Hard-Stops, nächste menschliche Schritte). | Artefakt geschrieben + committet (kein Secret/Buildartefakt). | — | nein | `PENDING` | — |

## Hinweise

- P5–P7 sind **bewusste Hard-Stops**: Server-Deploy, interaktive Geräte-Validierung
  und Restore-Drill sind dem Menschen vorbehalten. Der Loop hält dort und beendet
  sich mit STOP-Bericht; nach manueller Erledigung kann der Mensch den jeweiligen
  Schritt auf `PASS` setzen und den Loop erneut starten.
- P8 läuft erst, wenn **kein** Schritt mehr `!= PASS` ist — also nur, nachdem ein
  Mensch P5–P7 erledigt und quittiert hat.
