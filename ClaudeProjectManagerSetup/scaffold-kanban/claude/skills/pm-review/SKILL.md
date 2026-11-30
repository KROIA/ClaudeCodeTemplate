---
name: pm-review
description: Whole-codebase review that files prioritized findings on the kanban board (Inbox). Use when the user asks for a code review, bug hunt, or codebase health check of the project as a whole (not a single diff — use /code-review for that).
argument-hint: "[path or area to focus on]"
---

Focus: $ARGUMENTS (whole project if empty).

1. `list_items` (all statuses, incl. done/rejected) so known and rejected findings are not re-filed. Pass their titles to the reviewer.
2. Dispatch `code-reviewer` (several in parallel for large codebases, one per area) with the focus, the known-items list, and: map with Glob/Grep, read only hot spots (entry points, I/O, concurrency, error paths) in full, verify every finding with `file:line`.
3. File each returned finding with `add_item` (Inbox): type bug/issue, priority per the rubric in `.claude/rules/pm-tracking.md`, body with `file:line`, failure scenario, possible solution.
4. Show the user: new item IDs with priority and one-line title, count per priority. They triage by moving items to *To process*.
