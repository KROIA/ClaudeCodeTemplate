---
name: pm-plan
description: Plan the queued kanban items (or a feature request) into an execution order with acceptance criteria and owner agents. Use when the user says "process the issues", "plan this", or asks what to work on next.
argument-hint: "[item IDs | feature description]"
---

Input: $ARGUMENTS — item IDs, a feature description, or empty (= all `queued` items of the active milestone plus unplanned ones).

1. `list_items` / `list_milestones`. Only `queued` items get worked; Inbox items wait for the user's triage. Respect user comments and `QUESTION:` log lines (answer with `ANSWER:`).
2. For a feature request, use plan mode or the `Plan` agent to break it down, then `add_item` each part (Inbox, or into the milestone if the user asked for it) — the user queues them.
3. Per item, log the plan with `add_log`: acceptance criteria, estimate, owner agent (from `.claude/agents/`). Split items that are not one coherent unit of work.
4. Execution order: critical → dependency order → priority → the board's order. Mark which items are independent (parallel) and which touch the same files (serialize).
5. Update `PROJECT_STATUS.md`. Show the user the ordered list (ID, title, owner, estimate) and ask whether to start.
