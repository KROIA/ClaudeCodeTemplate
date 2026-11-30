---
name: pm-execute
description: Execute queued kanban items by delegating to subagents, enforcing the Definition of Done, and handling failures and file conflicts. Use when the user says "start", "do the next task", "work on <ID>", or approves a plan.
argument-hint: "[item IDs]"
---

Items: $ARGUMENTS (default: the `queued` items of the active milestone in the planned / board order, critical first).

## Dispatch

- `update_item` → `working` before dispatching.
- Brief each subagent with: item ID, acceptance criteria (from the item log), the files/areas involved, constraints from `DECISIONS.md` if relevant. It does not see this conversation or the board — the brief is all it has. Ask for a short report: files changed, tests run, open concerns.
- Owner agent from the plan; default `implementer`. Independent items: dispatch in one message so they run in parallel.
- New problems found on the side: `add_item` (Inbox) — don't fix them unasked.

## File conflicts

When two items touch the same files: **serialize** (default for small work), **worktree** (`isolation: "worktree"` for larger independent work; merge afterwards), or **path lock** (exclusive paths per brief).

## Definition of Done

Walk the checklist from `.claude/rules/pm-tracking.md`, logging each step with `add_log`:
1. **implemented** — read the diff, don't trust the report alone.
2. **tested** — if testable: `test-writer` or run the suite (`testing` status while it runs).
3. **documented** — feature or API change: `docs-writer`.
4. **reviewed** — `review_gate: on` → status `review`, ask the user. Otherwise `/code-review` on non-trivial diffs.

Then, if commit permission allows, dispatch `version-control`; set the item `done` with the commit hash (`update_item` … `commit`). Without commit permission: `done` with a log note "uncommitted".

## Failure handling

1. `SendMessage` the same agent with the concrete failure (keeps its context).
2. Still broken: `code-reviewer` diagnoses, hand the diagnosis back.
3. Still broken: revert, retry with a stricter brief and a stronger model/effort; log what failed on the item.

Waiting on the user or another item: status `waiting` with a `QUESTION:` / reason log line.
