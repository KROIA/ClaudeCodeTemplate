---
name: pm-plan
description: Turn reviewed issues (or a feature request) into tasks in .claude/TASKS.md with an execution order. Use when the user says "process the issues", "plan this", or asks what to work on next.
argument-hint: "[issue IDs | feature description]"
---

Input: $ARGUMENTS — specific issue IDs, a feature description, or empty (= all open issues the user has reviewed).

1. Read `.claude/ISSUES.md` and `.claude/TASKS.md`. Respect user comments and reprioritizations on issues.
2. For a feature request, use plan mode or the `Plan` agent to break it down before writing tasks.
3. Write one task per coherent unit of work, following the tracking schema: linked issue, acceptance criteria, estimate, owner agent (pick from `.claude/agents/`), stage checklist. Hotfix items go to the Hotfix section.
4. Propose an execution order: hotfixes → critical → dependency order → priority. Mark which tasks are independent (can run in parallel) and which touch the same files (must serialize).
5. If `sprint_visualization: on` in `PREFERENCES.md`, render all pending tasks as a single self-contained HTML page (status columns, priority colors, dependencies) at `.claude/ProjectManager/sprint.html`, or publish it as an Artifact if the session offers that.
6. Update `PROJECT_STATUS.md`. Show the user the ordered task list (ID, title, owner, estimate) and ask whether to start.
