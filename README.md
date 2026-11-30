# Claude Startvorlagen


## Vorlage verwenden
Für die Verwendung einer der Vorlagen in diesem ordner, werden folgende Schritte benötigt.
- Kopiere `CLAUDE.md` in das Hauptverzeichnis deines Projektes — Claude Code lädt sie beim Sessionstart automatisch.
- Starte claude in dem Verzeichnis wo sich die `CLAUDE.md` Datei befindet. 
- Sende claude einen startbefehl um das Setup zu starten. Beispiel: `init`

Claude wird selbständig das Projekt aufsetzen und während des Setups bestimmte Dinge fragen, die relevant für das Aufsetzen sind.

> **Internetzugang nötig beim Init:** Während der Einrichtung lädt Claude eine `manifest.json` aus diesem Repo (`https://raw.githubusercontent.com/KROIA/ClaudeCodeTemplate/main/manifest.json`) sowie die Kern-Dateien (Agents, Skills, Rules) und die ausgewählten Modul-Templates (Changelog, Versionskontrolle, …) über `WebFetch` nach. Alles wird einmalig nach `.claude/` geschrieben und ist danach offline verfügbar.

---

## Vorlagen
### ClaudeProjectManagerSetup

Vorlage, um Claude Code in einem neuen Projekt als **Projektmanager-Agent** einzurichten.

Die Datei [`ClaudeProjectManagerSetup/CLAUDE.md`](./ClaudeProjectManagerSetup/CLAUDE.md) enthält die vollständige Setup-Spezifikation. 



**Was die Vorlage macht:**
- Definiert die Hauptsession als Projektmanager (empfohlen: Opus) — plant, orchestriert Subagenten, implementiert nicht selbst.
- Installiert native Claude-Code-Bausteine, die nur bei Bedarf Kontext kosten:
  - **Subagenten** in `.claude/agents/` (version-control, implementer, code-reviewer, test-writer, docs-writer, security-auditor, migration, performance) — jeweils mit eigenem `model`/`effort`, Tool-Rechten, ggf. `isolation: worktree` und Agent-Memory.
  - **Skills** in `.claude/skills/` (`/pm-review`, `/pm-plan`, `/pm-execute`, `/pm-release`) — nur die Beschreibung liegt im Kontext, der Inhalt lädt beim Aufruf.
  - **Pfad-gebundene Rules** in `.claude/rules/` (Task/Issue-Schema, Coding Style) — laden nur, wenn passende Dateien bearbeitet werden.
  - **Permissions** in `.claude/settings.json` — Secrets-Sperre und Commit/Push-Stufen (`none`/`on_command`/`automatic` → `deny`/`ask`/`allow`) werden vom Harness erzwungen, nicht per Prompt.
- **Kostenprofile** (Balanced / Quality / Economy) steuern, welche Subagenten auf Opus, Sonnet oder Haiku laufen.
- Tracking unter `.claude/` (PROJECT_STATUS, ISSUES, TASKS, …) mit Hotfix-Spur, Status-Lifecycle, Definition of Done, Prioritätsraster.
- **Alternativ: Kanban-Board** ([ClaudeKanbanBoard](https://github.com/KROIA/ClaudeKanbanBoard)) als einziger Tracker statt der Markdown-Dateien. Wird bei jedem Setup gefragt (auch im Defaults-Modus), mit Link zum Repo. Das Board-Tool wird über die Umgebungsvariable `CLAUDE_KANBAN_BOARD` gefunden, sonst fragt Claude nach dem Pfad. Die angepassten Skills/Agents/Briefing liegen unter [`ClaudeProjectManagerSetup/scaffold-kanban/`](./ClaudeProjectManagerSetup/scaffold-kanban/) (`kanban_src` in `manifest.json`).
- Versionsverwaltung über einen dedizierten Version-Control-Agenten, Commit-Stil (`+`, `~`, `-`), Release-Workflow mit Changelog-Pflege.
- **Runtime-Briefing nach Init:** Die Setup-`CLAUDE.md` wird durch ein ~50-Zeilen-Briefing ersetzt; alle Workflows liegen danach selbständig in `.claude/`.

Die generierten Dateien liegen als echte Dateien unter [`ClaudeProjectManagerSetup/scaffold/`](./ClaudeProjectManagerSetup/scaffold/) (Ordner `claude/` → Ziel `.claude/`) und sind in `manifest.json` unter `core` gelistet.

---

## Changelog

Alle Änderungen am Projekt sind versionsweise in [`changelogs/`](./changelogs/) dokumentiert. Format: per-Version-Dateien folgen dem **Default**-Changelog-Template aus diesem Repo (Tabellen mit Badge-Tags). Authoring-Regeln siehe [`ChangelogTemplates/Default.md`](./ChangelogTemplates/Default.md).

| Version | Datum | Highlights |
|---|---|---|
| [0.2.0](./changelogs/0.2.0.md) | 2026-11-30 | Umbau auf native Claude-Code-Features: echte Subagenten, Skills, pfad-gebundene Rules, Permissions statt Fantasie-Hooks, Kostenprofile. |
| [0.1.0](./changelogs/0.1.0.md) | 2026-05-07 | Initial release — modulares Manifest, zwei Changelog-Templates, Default-Versionskontroll-Template, Guided/Defaults-Setup, Post-Setup-Workflow-Briefing. |
