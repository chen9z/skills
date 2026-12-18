---
name: deslop
description: Remove AI-generated code slop, unnecessary defensive checks, and dead style clutter from the current change.
disable-model-invocation: true
---

# Remove AI code slop

Check the scoped diff and remove AI-generated slop introduced by the change.
- When invoked inside `/deliver`, touch **only the hunks introduced by this delivery** — never touch pre-existing dirty edits.
- When invoked standalone, use the user's specified files/range, or else the current diff against the base branch (including untracked files created for this change).

## Focus Areas

- Extra comments that narrate obvious code or violate local style (`AGENTS.md`)
- Defensive checks, duplicate fallbacks, or try/catch blocks abnormal for trusted internal paths
- Unused compatibility fields, annotations, or fallback branches added only for hypothetical cases
- Type casts or workarounds used only to bypass type issues
- Deeply nested code that simplifies cleanly with early returns
- Patterns inconsistent with the surrounding codebase

## Guardrails

- Keep behavior unchanged unless fixing a clear bug.
- Prefer minimal, focused edits over broad rewrites.
- After editing, run `git diff --check` on the scoped files and rerun the checks that verified the change (tests, compile/typecheck).
- Revert only your own cleanup edit if a check fails (never run broad `git checkout -- .` over unrelated edits).
- Keep the final summary concise (1–3 sentences).
