# Claude Code Project Manager — Setup Spec

This `CLAUDE.md` is a **one-time setup spec**. Running it turns this project into one managed by a **Project Manager (PM)**: the main session plans and orchestrates, and subagents implement.

Setup installs native Claude Code building blocks that load **only when needed**:

| What | Where | When it is in context |
|---|---|---|
| Runtime briefing (~50 lines) | `CLAUDE.md` (replaces this file) | Every session |
| Preferences + status | `@`-imported by the briefing | Every session (kept short) |
| Workflows: review, plan, execute, release | `.claude/skills/pm-*/SKILL.md` | Description only, full text when invoked |
| Subagents with model/effort routing | `.claude/agents/*.md` | Only inside the subagent |
| Task/issue schema | `.claude/rules/pm-tracking.md` (`paths:`-scoped) | When tracking files are touched |
| Coding style | `.claude/rules/coding-style.md` (`paths:`-scoped) | When source files are touched |
| Secrets + commit/push gates | `.claude/settings.json` `permissions` | Enforced by the harness, 0 tokens |
| Durable notes | `.claude/ProjectManager/` | Read on demand |
| Issues + tasks (kanban option) | Kanban board `.tracker/`, MCP server `kanban` | MCP instructions + tool calls; replaces the markdown tracking files |

## 0. Detect state

If `.claude/ProjectManager/PREFERENCES.md` already exists, init has already run. Tell the user, then offer to re-run it (existing tracking files are kept) or to stop. Otherwise run phases A–E. The user is interrupted only in A, C, D and E. Phase B runs unattended; if a step fails, stop and report.

---

## Phase A — Ask upfront

### A.1 Setup mode and task tracking
Use one `AskUserQuestion` call with two questions. Ask the tracking question in **both** modes, because it is never defaulted:
- **Setup mode**
  - **Guided**: about 8 quick questions, then everything else runs unattended.
  - **Defaults**: no further questions. Uses the defaults table (A.4). Everything can be changed later.
- **Task tracking**
  - **Kanban board**: issues and tasks live on a Claude Kanban Board (`.tracker/`, MCP server `kanban`). The user watches and triages them in the browser. There are no markdown tracking files. The option's description must include the plain URL `https://github.com/KROIA/ClaudeKanbanBoard` (from `manifest.kanban.repo`), written out rather than as a markdown link, so the user can look at the board before deciding.
  - **Markdown files**: `ISSUES.md` / `TASKS.md` / `FINISHED_TASKS.md` under `.claude/`.

If kanban is chosen, locate the board app now. Read the environment variable `CLAUDE_KANBAN_BOARD`, which is the folder that contains `kanban.py`. If it is unset, or `kanban.py` isn't in that folder, ask for the path to the board app folder. Mention `manifest.kanban.repo` in case it isn't installed, and offer markdown tracking as a fallback. Check the path with `python "<folder>/kanban.py" --help`. From here on, `KANBAN` means `<folder>/kanban.py` with forward slashes.

If the user names an existing shared board ("use board Mods"), remember the name. Otherwise the project gets its own board in `.tracker/`.

### A.2 Fetch the manifest (both modes, once)
`WebFetch` `https://raw.githubusercontent.com/KROIA/ClaudeCodeTemplate/main/manifest.json` and keep the parsed result for the rest of init. If it fails, tell the user the URL and the reason, then ask whether to paste the body, retry, or abort. Don't fall back silently.

### A.3 Interview (guided only)
Batch the questions into `AskUserQuestion` calls of up to 4 questions each. Auto-detect first and offer the detected value as the recommended option.

1. **Changelog**: off / `.claude/changelogs/` / project-root `changelogs/`.
2. **Modules**: for each `manifest.modules` entry, show its `prompt`. The options are each variant's `label`, plus **Custom file…** (always offered) and **Skip** (when `skippable`). For a custom file, ask for an absolute path and `Read` it to validate. If that fails, report the error and ask again.
3. **Manual review gate**: should tasks require the user's review before `done`? Yes / No.
4. **Unit testing**: framework and how to run it, or skip.
5. **Version control** (detect git/svn): engage? If yes, ask for the commit tier and the push tier (each one of `none` / `on_command` / `automatic`), the branch policy (current branch, or feature branches with a naming convention), and whether to commit `CLAUDE.md` + `.claude/` or gitignore them.
6. **Version source**: detect it (`package.json`, `pyproject.toml`, `Cargo.toml`, `CMakeLists.txt`, `*.csproj`, …), then confirm it or ask the user. "None" is allowed.
7. **Cost profile**: Balanced (recommended) / Quality / Economy. See A.5.
8. **Sprint visualization**: render an HTML sprint board when tasks are planned? Yes / No.

Don't ask again later in init.

### A.4 Defaults table
Used verbatim in defaults mode, and for any guided question the user leaves blank.

| Decision | Default |
|---|---|
| Task tracking | **no default**: always asked in A.1 |
| Changelog | `.claude/changelogs/` |
| Modules | First manifest variant if `skippable: false`; otherwise the first variant for `changelog` and `version_control`, and skipped for the rest. Never a custom file. |
| Review gate | off |
| Unit testing | skipped |
| Version control | engaged if git/svn is detected |
| Commit tier / push tier | `none` / `none` (silent VC privileges are not a safe default) |
| Branch policy | current branch |
| Repo artifacts | commit `CLAUDE.md` and `.claude/` |
| Version source | auto-detect, else `version_tracking: none` (flag it as a follow-up) |
| Cost profile | balanced |
| Sprint visualization | off |

### A.5 Cost profiles
The main PM session runs on whatever model the user picked (`/model`). Opus is recommended for orchestration. The profile sets the `model:` / `effort:` lines of the subagents. The scaffold files ship with **Balanced**. For any other profile, edit those two lines after fetching.

| Agent | Balanced | Quality | Economy |
|---|---|---|---|
| version-control | sonnet / low | sonnet / low | haiku / — |
| implementer | sonnet / medium | opus / medium | sonnet / low |
| code-reviewer | opus / high | opus / xhigh | sonnet / high |
| test-writer | sonnet / medium | opus / medium | sonnet / low |
| docs-writer | sonnet / low | sonnet / medium | haiku / — |
| security-auditor | opus / high | opus / xhigh | sonnet / high |
| migration | opus / high | opus / high | sonnet / high |
| performance | opus / medium | opus / high | sonnet / medium |

`—` means: remove the `effort:` line. Haiku does not support every effort level.

---

## Phase B — Execute unattended

1. **Layout.** Create:
   - `.claude/`: `PROJECT_STATUS.md`. **Markdown tracking only:** also `ISSUES.md` and `TASKS.md` (each with an empty **Hotfix** section at the top), plus `UNIT_TEST_TASKS.md` if testing is enabled.
   - `.claude/ProjectManager/`: `PROJECT_SUMMARY.md`, `DECISIONS.md`, `GLOSSARY.md`, `PREFERENCES.md`, `templates/`. **Markdown tracking only:** also `FINISHED_TASKS.md`.
   - **Kanban tracking:** never create `ISSUES.md`, `TASKS.md`, `UNIT_TEST_TASKS.md` or `FINISHED_TASKS.md`.
2. **Core files.** For each `manifest.core` entry except `phase: "swap"`: skip it if its `requires` flag is off (`version_tracking`, `version_control`, `unit_testing`). Otherwise `WebFetch` `raw_base + src`, take the body **verbatim**, and write it to `dest`. With kanban tracking, fetch `kanban_src` instead of `src` wherever an entry has one. Then apply the cost profile (A.5).
3. **Module templates.** For each non-skipped module, write the manifest variant (fetched) or the custom file (read) to `.claude/ProjectManager/templates/<module.id>.md`. From then on that saved copy is the source of truth.
4. **Project scan.** Launch `Explore` agents in parallel, one per top-level area, and ask each for findings only. From their reports write:
   - `PROJECT_SUMMARY.md`: purpose, stack, architecture, entry points, build/test commands. Keep it under ~150 lines.
   - `.claude/rules/coding-style.md`: the conventions you actually observed (naming, formatting, error handling, test layout). Give it frontmatter `paths:` listing the project's source globs (e.g. `"src/**/*.ts"`), so it loads only when source files are touched.
5. **Changelog** (if enabled): create the changelog folder and a `CHANGELOG.md` index next to it, in the format of `templates/changelog.md`. If there is no changelog module, use plain markdown with one heading per version.
6. **`.claude/settings.json`**: merge into any existing file; don't overwrite it.
   ```json
   {
     "permissions": {
       "deny": [
         "Read(**/.env)", "Read(**/.env.*)", "Read(**/credentials.*)", "Read(**/*.pem)", "Read(**/*.key)",
         "Edit(**/.env)", "Edit(**/.env.*)", "Edit(**/credentials.*)", "Edit(**/*.pem)", "Edit(**/*.key)",
         "Bash(git push --force *)", "Bash(git push -f *)", "Bash(git reset --hard *)"
       ],
       "ask": [],
       "allow": []
     }
   }
   ```
   Map each VC tier to a rule for `Bash(git commit *)` (commit) and `Bash(git push *)` (push). Use the `svn commit *` equivalents for svn. `none` → `deny`, `on_command` → `ask`, `automatic` → `allow`. Read-only commands (`git status *`, `git diff *`, `git log *`, the project's build/test commands) go in `allow`. Afterwards, suggest the `fewer-permission-prompts` skill for the rest.
7. **`.gitignore`**: add `.claude/settings.local.json` and `.claude/agent-memory-local/`. If the artifact policy is "gitignore", also add `CLAUDE.md` and `.claude/`. With kanban tracking, also add `.mcp.json`, because it holds the machine-specific path to `kanban.py`. With kanban tracking and the "gitignore" artifact policy, add `.tracker/` as well.
7a. **Kanban board** (kanban tracking only). Run these from the project root:
   - Pick a prefix of 2–4 capital letters from the project name (`ShopBackend` → `SB`), unique on the board.
   - Own board: `python KANBAN --dir .tracker init --name "<Project>" --prefix <PREFIX>`, then `python KANBAN --dir .tracker join <PREFIX>`.
   - Shared board: `python KANBAN --board "<Name>" join <PREFIX>`. If the board name is unknown, ask for its folder and run `python KANBAN --dir "<folder>" init`.
   - `join` writes the `kanban` server into `.mcp.json`, merging with existing servers, and appends a `Tasks live on the kanban board …` line to `CLAUDE.md`. Keep that line, because phase D re-appends it.
   - Check: `python KANBAN --dir .tracker list` (or `--board "<Name>"`) runs without error.
8. **`PREFERENCES.md`**: keep it short, because it is loaded every session.
   ```yaml
   setup_mode: guided|defaults
   tracking: markdown | kanban { board: "<name>", prefix: <PREFIX>, dir: .tracker }
   modules: { changelog: default|minimal|custom (<path>)|skipped, version_control: ... }
   changelog: off | <path>
   review_gate: on|off
   unit_testing: skipped | <framework + run command>
   version_control: { engaged: true, vcs: git, commit: none, push: none, branches: current | "<convention>", artifacts: commit|gitignore }
   version_source: <file + field> | none
   last_released_version: <current version>
   cost_profile: balanced
   sprint_visualization: off
   user: {}            # name / address_as, from phase C
   conventions: []
   workflow_overrides: []
   notes: []
   ```
   **`PROJECT_STATUS.md`**: current version, what is in progress, next step. Keep it to about 20 lines.

---

## Phase C — Review and free-form additions

1. Show the resolved configuration from `PREFERENCES.md` as a tight bulleted list. Include which agents and skills were installed, and the cost profile.
2. Ask once, free-form: *"Anything to remember or change? How I should address you, a different workflow, team conventions, anything else. Leave blank if nothing."* Save what comes back:
   - name / form of address → `user`
   - deviations from the default loop → `workflow_overrides`, which take precedence in later sessions
   - team conventions → `conventions`, or `coding-style.md` if they are code style
   - anything else → `notes`
3. If a request weakens a safety default (for example "commit without asking" while the commit tier is `none`), point out the conflict and get explicit confirmation. Then update both `PREFERENCES.md` and `settings.json`.

## Phase D — Swap in the runtime briefing

Ask once: *"Setup done. Replace `CLAUDE.md` with the ~50-line runtime briefing? All workflows now live in `.claude/skills` and `.claude/agents`."* If the user says yes, fetch the `phase: "swap"` core entry and write it to `CLAUDE.md`. With kanban tracking, fetch its `kanban_src` instead, then append the `Tasks live on the kanban board …` line from the pre-swap `CLAUDE.md` under its closing `## Kanban` heading. `join` won't re-add that line, because the new briefing already mentions the kanban board.

Don't swap if phase B failed partway, the manifest was never resolved, or phase C left a conflict open. Nothing is lost by swapping, because the runtime files are self-contained.

## Phase E — Hand-off briefing

Send one tight message. Address the user per `PREFERENCES.md`.
1. One line: setup complete.
2. The working loop, phrased as what the user can ask for. If `workflow_overrides` are set, describe those instead. With kanban tracking, phrase it around the board: findings land in the Inbox, the user triages by moving items to *To process*, and only those get planned and executed. Also say: restart Claude Code so the `kanban` MCP server loads, and open the board with `Kanban.bat <project folder>` or `python KANBAN --dir .tracker open`.
   - **Review**: "review the code" or `/pm-review [area]`. Findings go into `ISSUES.md`, sorted by priority.
   - **Triage**: the user reads `ISSUES.md` and comments or reprioritizes.
   - **Plan**: "process the issues" or `/pm-plan`. Creates tasks with an execution order.
   - **Execute**: "start" or `/pm-execute`. Subagents implement, the Definition of Done is checked, and commits go through `version-control` if allowed.
   - **Release**: `/pm-release` when the version changes.
3. Also available: built-in `/code-review` on a diff, `/security-review`, a hotfix lane ("this is a hotfix"), refreshing `PROJECT_SUMMARY.md`, changing tiers, the review gate or the cost profile at any time, and adding agents (`/agents`).
4. Needs explicit permission: commits and pushes (per tier), secrets files, destructive git operations.
5. End with: *"Where do you want to start? A review is a good first move on a fresh setup."*
