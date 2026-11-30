---
paths:
  - ".claude/TASKS.md"
  - ".claude/ISSUES.md"
  - ".claude/UNIT_TEST_TASKS.md"
  - ".claude/ProjectManager/FINISHED_TASKS.md"
  - ".claude/PROJECT_STATUS.md"
---

# Tracking file schema

## Issues (`ISSUES.md`)

Entry: `ID` (`I-<n>`), `Title`, `Description` (with `file:line`), `Possible solution`, `Priority`. Sorted by priority. A **Hotfix** section sits at the top, separate from the backlog.

Priority rubric — apply strictly, otherwise everything trends "high":
- **critical** — data loss, security vulnerability, production-down
- **high** — blocks release or dependent work
- **medium** — meaningful defect, no blocker
- **low** — polish, nice-to-have

## Tasks (`TASKS.md`)

Entry: `ID` (`T-<n>`), `Title`, `Linked issue` (if any), `Acceptance criteria`, `Estimate`, `Status`, `Owner agent`, and a stage checklist:

```
- [ ] implemented
- [ ] tested       (N/A if no test suite or not testable)
- [ ] documented   (N/A if not a feature or API change)
- [ ] reviewed     (only if review_gate is on in PREFERENCES.md)
```

Status lifecycle: `pending → in-progress → blocked → review → done`. A task is `done` only when every applicable box is checked. Status reflects reality, not intent.

**Hotfix** section at the top: worked first, bypasses prioritization. Non-essential DoD stages may be skipped only with explicit user approval. Still recorded in the changelog under bugfixes.

## Finished tasks (`FINISHED_TASKS.md`)

Done tasks move here (moved by the `version-control` agent at commit time). Emptied into the version's changelog on release.
