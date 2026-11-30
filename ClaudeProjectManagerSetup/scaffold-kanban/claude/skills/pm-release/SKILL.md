---
name: pm-release
description: Release workflow — finalize the changelog for a version, make the release commit through the version-control agent, and reset project state for the next version. Use when the project version changed since last_released_version, or the user asks to release / cut a version.
argument-hint: "[version]"
---

1. Read the version from `version_source` in `PREFERENCES.md`. If it differs from `last_released_version`, ask: "Version changed from X to Y. Roll out as a new version?" Stop if no. If `version_source: none`, tell the user and stop.
2. `list_milestones` / `list_items`: unfinished items of the milestone for this version → ask whether to finish, defer (move to the next milestone) or release without them. Follow `release_steps` if the board has them.
3. Change summary from the `done` items since the last release (milestone items, or done since `last_released_version`), grouped added / changed / removed, each with its item ID.
4. Dispatch `version-control` with a **release** request: files, that summary, the item IDs, the release version. It finalizes the changelog and makes the release commit (tag / branch if its template defines them and permission allows).
5. Cleanup (you): `PROJECT_STATUS.md` → the new version's starting state; `PREFERENCES.md` → `last_released_version: Y`. Activate the next milestone only if the user asks.
6. Push only if push permission is `automatic`, or the user asks and it is `on_command`.
