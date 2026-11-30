---
name: pm-release
description: Release workflow — finalize the changelog for a version, make the release commit through the version-control agent, and reset project state for the next version. Use when the project version changed since last_released_version, or the user asks to release / cut a version.
argument-hint: "[version]"
---

1. Read the version from `version_source` in `PREFERENCES.md`. If it differs from `last_released_version`, ask: "Version changed from X to Y. Roll out as a new version?" Stop if no. If `version_tracking: none`, tell the user and stop.
2. Check `TASKS.md` for unfinished tasks targeted at this version; ask whether to finish, defer, or release without them.
3. Build a complete change summary for every finished task/issue since the last release (from `FINISHED_TASKS.md`), grouped by category: added / changed / removed, each with its task/issue ID.
4. Dispatch `version-control` with a **release** request: files, that summary, all finished task IDs, the release version. It finalizes the changelog file for the version and makes the release commit (and tag / release branch, if the version-control template defines them and permission allows).
5. Cleanup (you, not the agent):
   - `FINISHED_TASKS.md` → emptied (its content now lives in the version's changelog).
   - `ISSUES.md` → resolved issues removed, open ones kept.
   - `PROJECT_STATUS.md` → reset to the new version's starting state.
   - `PREFERENCES.md` → `last_released_version: Y`.
6. Dispatch `version-control` once more for the cleanup commit: "open v<next> development".
7. Push only if push permission is `automatic`, or the user asks and it is `on_command`.
