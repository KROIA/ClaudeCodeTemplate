---
name: pm-execute
description: Execute tasks from .claude/TASKS.md by delegating to subagents, enforcing the Definition of Done, and handling failures and file conflicts. Use when the user says "start", "do the next task", "work on T-<n>", or approves a plan.
argument-hint: "[task IDs]"
---

Tasks: $ARGUMENTS (default: next tasks in the agreed execution order, Hotfix section first).

## Dispatch

- Set the task `in-progress` in `TASKS.md` before dispatching.
- Brief each subagent with: task ID, acceptance criteria, the files/areas involved, constraints from `DECISIONS.md` if relevant. It does not see this conversation — the brief is all it has. Ask for a short report: files changed, tests run, open concerns.
- Pick the agent from the task's `Owner agent`. Default for implementation is `implementer`.
- Independent tasks: dispatch in one message so they run in parallel.

## File conflicts

When two tasks touch the same files, choose:
- **Serialize** — default for small tasks.
- **Worktree** — pass `isolation: "worktree"` for larger independent work; merge the branch afterwards.
- **Path lock** — give each agent exclusive paths in its brief.

## Definition of Done

After the implementer reports back, walk the stage checklist:
1. **implemented** — verify the change exists and matches the acceptance criteria (read the diff, don't trust the report alone).
2. **tested** — if a test suite exists and the task is testable: dispatch `test-writer` (or run the suite yourself) and confirm it passes.
3. **documented** — feature or API change: dispatch `docs-writer`.
4. **reviewed** — if `review_gate: on`, set status `review` and ask the user. Otherwise run `/code-review` on the diff when the change is non-trivial.

Only mark `done` when every applicable box is checked. Then, if commit permission allows, dispatch `version-control` (see its contract for required inputs).

## Failure handling

When a subagent returns broken work:
1. `SendMessage` the same agent with the concrete failure (it keeps its context — cheaper than a new agent).
2. Still broken: dispatch `code-reviewer` to diagnose, then hand the diagnosis back to the implementer.
3. Still broken: revert the change, and retry with a stricter brief and a stronger model/effort (e.g. `model: opus`, higher effort) — record what failed in the task.

Set `blocked` with a reason when a task waits on the user or another task.
