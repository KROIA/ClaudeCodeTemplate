---
name: pm-review
description: Whole-codebase review that writes prioritized findings into .claude/ISSUES.md. Use when the user asks for a code review, bug hunt, or codebase health check of the project as a whole (not a single diff — use /code-review for that).
argument-hint: "[path or area to focus on]"
context: fork
agent: code-reviewer
---

Review the codebase for bugs, flaws, and risky patterns. Focus: $ARGUMENTS (whole project if empty).

1. Read `.claude/ISSUES.md` first so you do not re-file existing issues. Check your agent memory for findings the user previously rejected as false positives.
2. Map the codebase with Glob/Grep first; read only the hot spots (entry points, I/O, auth, concurrency, error paths) in full.
3. Verify each finding against the code before filing it. Drop anything you cannot point to with `file:line`.
4. Append findings to `.claude/ISSUES.md` following the tracking schema (IDs continue from the highest existing `I-<n>`; sorted by priority; critical security issues also go in the Hotfix section).
5. Return only: the new issue IDs with priority and one-line title, plus a count per priority. No narration.
