# Tracking: kanban board

All issues and tasks live on the kanban board (`.tracker/`, MCP server `kanban`). No markdown tracking files.

Priority rubric for new items — apply strictly, otherwise everything trends "high":
- **critical** — data loss, security vulnerability, production-down
- **high** — blocks release or dependent work
- **medium** — meaningful defect, no blocker
- **low** — polish, nice-to-have

Item body: what happens, where (`file:line`), how to reproduce / failure scenario, possible solution, what was ruled out.

Definition of Done for a worked item (record each in the item log):
- implemented — diff matches the acceptance criteria
- tested — N/A if no test suite or not testable
- documented — N/A if not a feature or API change
- reviewed — only if `review_gate: on` in `PREFERENCES.md` (then status `review`, the user confirms)

Status reflects reality, not intent. Hotfixes: `critical` priority, worked first.
