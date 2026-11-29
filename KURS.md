# Seminar: Spec-Driven Development mit KI-Coding-Agenten

Der SDD-Workflow `spec` → `code` → `verify` entsteht hier Übung für Übung am Issue #1
(Kategorien für Habits mit Filter). Jede Übung hat genau einen Musterlösungs-Branch,
der direkt auf dem vorherigen aufbaut. Die Skills liegen unter `.claude/skills/`.

Die Diff-Befehle nutzen `origin/`, damit sie in einem frischen Fork oder Clone ohne
lokale Branches funktionieren.

## Einheitliche Musterlösungs-Kette

| Übung | Branch | Was dazukommt | Diff zur Vorstufe |
| --- | --- | --- | --- |
| Start | `main` | Ausgangsprojekt: Nuxt 4, Pinia, Dexie, Zod, Tests (inkl. Windows-Vitest-Fix) und lokale Kopien der Demo-Issues unter `issues/` | – |
| Ü2 | `seminar/ue2-spec-starter` | Kurze `AGENTS.md` (36 Zeilen) und minimaler `spec`-Skill | `git diff origin/main origin/seminar/ue2-spec-starter` |
| Ü3 | `seminar/ue3-spec-voll` | Voller `spec`-Skill v2 (Issue per `gh` oder lokal aus `issues/`, Explore-Subagent, ADRs, Rückfragen, Stopp, Freigabe über `Status:` und `Approved-by:`), Ticket-Vorlage mit Pflichtfeld Akzeptanzkriterien, Spec-Entwurf `specs/kategorien.md` (`Status: draft`) | `git diff origin/seminar/ue2-spec-starter origin/seminar/ue3-spec-voll` |
| Ü4 | `seminar/ue4-code` | `code`-Skill (TDD, kleine Commits, unabhängige Tasks parallel in Subagenten, Gates); Spec freigegeben (`Status: approved`); Feature #1 in 7 kleinen Commits | `git diff origin/seminar/ue3-spec-voll origin/seminar/ue4-code` |
| Ü5 | `seminar/ue5-verify-gates` | `verify`-Skill v1 (Gates inkl. E2E auf Port 3110, Beleg pro Akzeptanzkriterium, Bericht `specs/kategorien.verification.md` mit `## Fix list`) und Rückweg `Fix list` im `code`-Skill | `git diff origin/seminar/ue4-code origin/seminar/ue5-verify-gates` |
| Ü6 | `seminar/ue6-review-browser` | Frischer, nur lesender Review-Subagent (`.claude/agents/reviewer.md`) und Browser-Check mit `playwright-cli` in `verify`; blockierende Review- und Browser-Befunde gehen in die Fix-Liste | `git diff origin/seminar/ue5-verify-gates origin/seminar/ue6-review-browser` |
| Ü7 | `seminar/ue7-hooks-permissions` | Stop-Hook `gates-on-stop` und Permissions (`deny` vor `ask` vor `allow`) in `.claude/settings.json`, `.env.example`, Bonus-Beispiel `schema-guard.sh` (nicht registriert) sowie `--pr`-Draft-PR-Abschnitt in `verify` für die Hausaufgabe | `git diff origin/seminar/ue6-review-browser origin/seminar/ue7-hooks-permissions` |
| Ü7 Bonus | `seminar/ue7-quick-skill` | Skill `quick` (`/quick <Aufgabe>`): kurzes Interview, kurze Spec, Stopp für Freigabe, `/code` und `/verify` je im frischen Subagenten inkl. Fix-Schleife | `git diff origin/seminar/ue7-hooks-permissions origin/seminar/ue7-quick-skill` |

Nur eine Datei ansehen:
`git diff origin/seminar/ue5-verify-gates origin/seminar/ue6-review-browser -- .claude/skills/verify/SKILL.md`
Nur die Übersicht: `--stat` anhängen.

## Gates, Node & Ports

- **Node 22 (`>=22 <23`):** siehe `.nvmrc` und `engines` in `package.json`.
- **Gates:**
  ```bash
  npm run lint && npm run typecheck && npm test
  PORT=3110 E2E_PORT=3110 npm run test:e2e
  ```
- **Dev-Server:** `PORT=3110 npm run dev`. Nie Port 3000 (Playwright-Default).

## Fork oder lokaler Clone (ohne GitHub-Account)

- **Mit GitHub-Account (Fork):** `gh repo fork dinooo13/habit-tracker-demo --clone`.
  Issues liest `/spec` per `gh issue view <n>`, und in der Hausaufgabe funktioniert `/verify … --pr`.
- **Ohne GitHub-Account / ohne `gh`:** `git clone https://github.com/dinooo13/habit-tracker-demo.git`.
  Alle Musterlösungs-Branches sind sofort dabei, und alle vier Seminar-Issues liegen lokal unter `issues/` (`issues/1-kategorien.md` … `issues/4-heatmap.md`). Ihr arbeitet rein lokal und überspringt alle `gh`- und `git push`-Schritte.

## Hilfsbranches neben der Kette

| Branch | Wofür |
| --- | --- |
| `kurs/kategorien-prompt` | Ergebnis eines freien Laufs ohne Spec/Workflow (Rückfall und Vergleich für Ü1) |
| `kurs/verify-rot` | Eingebauter Leerzustand-Fehler auf dem Open-Tab + Bericht mit `Verdict: Issues found` (Demo und Bonus für Ü5/Ü6) |
| `kurs/gitlab-jira` | Zeigt, welche Zeilen ihr im `spec`- und `verify`-Skill für GitLab (`glab`) und Jira (`acli`) tauscht |

## Hausaufgabe

Baut Issue #3 (CSV-Export der Check-ins) und Issue #4 (Heatmap pro Habit) mit dem fertigen
Workflow von `origin/seminar/ue7-hooks-permissions`.

### Variante A: Mit eigenem GitHub-Fork (inkl. Draft-PR)

```bash
gh repo fork dinooo13/habit-tracker-demo --clone
cd habit-tracker-demo
git switch --no-track -c feat/3-csv-export origin/seminar/ue7-hooks-permissions
npm ci    # Node 22, siehe .nvmrc
```

1. `/spec 3` (liest #3 aus dem Kurs-Repo `upstream`), Rückfragen beantworten, Spec freigeben (`Status: approved`, `Approved-by: <Name>, <Datum>`) und committen.
2. Neue Session: `/code specs/<slug>.md`.
3. Vor `--pr` das Standard-Repo auf euren Fork umstellen, damit der Draft-PR dort landet:
   ```bash
   gh repo set-default <euer-github-name>/habit-tracker-demo
   ```
4. Neue Session: `/verify specs/<slug>.md --pr`.

Für Issue #4 auf einem neuen Branch `feat/4-heatmap` starten und `gh` vorher zurückstellen (`gh repo set-default dinooo13/habit-tracker-demo`).

### Variante B: Ohne GitHub-Account (lokaler `git clone`)

```bash
git clone https://github.com/dinooo13/habit-tracker-demo.git
cd habit-tracker-demo
git switch --no-track -c feat/3-csv-export origin/seminar/ue7-hooks-permissions
npm ci    # Node 22, siehe .nvmrc
```

1. `/spec 3` (liest automatisch die lokale Datei `issues/3-csv-export.md`) oder `/spec issues/3-csv-export.md`, Rückfragen beantworten, Spec freigeben und committen.
2. Neue Session: `/code specs/<slug>.md`.
3. Neue Session: `/verify specs/<slug>.md` (ohne `--pr`, da lokal gearbeitet wird).

Für Issue #4 auf einem neuen Branch `feat/4-heatmap` genauso mit `issues/4-heatmap.md`.
