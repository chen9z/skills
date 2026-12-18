---
name: deslop
description: Remove AI-generated code slop, unnecessary defensive checks, and dead style clutter from the branch diff.
disable-model-invocation: false
---

# Remove AI code slop

Check the diff against the branch's base and remove AI-generated slop introduced in the branch. The base is the PR's base branch, else the branch this one was cut from, else the repository's default branch. Include uncommitted changes.

## Focus Areas

- Extra comments that are unnecessary or inconsistent with local style
- Defensive checks or try/catch blocks that are abnormal for trusted code paths
- Unused compatibility fields, annotations, or fallback branches added only for hypothetical cases
- Casts or type workarounds used only to bypass type issues
- Deeply nested code that should be simplified with early returns
- Other patterns inconsistent with the file and surrounding codebase

## Guardrails

- Keep behavior unchanged unless fixing a clear bug.
- Prefer minimal, focused edits over broad rewrites.
- After editing, rerun the checks that verified the change (tests, type check, build) and report their results.
- Revert any edit whose check fails.
- Keep the final summary concise (1-3 sentences).
