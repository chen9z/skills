---
name: thermos
description: "Run parallel Herdr dual-track deep audit (correctness & security + code quality & anti-over-engineering) and synthesize findings."
disable-model-invocation: false
---

# Thermos

Let `<skill-dir>` be the absolute path of the folder containing this `SKILL.md`. Always pass resolved absolute paths (e.g. `<skill-dir>/../deliver/review-correctness.md`) to child terminals.

Run both thermo-nuclear review passes as parallel read-only Herdr (`hc`) reviewers, then synthesize their results. Report findings only; do not edit application code unless the user asks.

## Workflow

1. Determine the review scope from the user request, PR, current branch diff against its base branch (default `main` or `master`), or working tree changes. Confirm the diff is non-empty.
2. Check `hc ls` for unique names and dispatch both read-only reviewers in parallel (default templates `elder` and `sage`, or `.pstack/models.md` if present; consult `hc --skill` / `hc templates` only on error):
   ```sh
   hc run --bg --json --name <unique-a> --cwd "$PWD" elder "<brief>"
   hc run --bg --json --name <unique-b> --cwd "$PWD" sage "<brief>"
   ```
   Verify `first_message.sent` is `true` on each (if `false`, `hc read <id> --lines 30` first). Forbid repo edits and nested subagents, and pass `$HC_TERMINAL_ID`:
   - **Reviewer A (`elder` / Correctness & Security)**: read `<skill-dir>/../deliver/review-correctness.md` in full and audit ONLY added/modified code and cross-module side effects for bugs, regressions, security issues, feature leaks, and devex breakages. Write report to `/tmp/thermos-correctness.md` and report once via `hc send "$HC_TERMINAL_ID"`.
   - **Reviewer B (`sage` / Code Quality & Anti-Over-Engineering)**: read `<skill-dir>/../deliver/review-quality.md` in full plus the repo's `AGENTS.md`, and audit maintainability, structural simplification ("code judo"), file-size bloat, over-defensive guards, duplicate fallbacks, and boundary leaks. Write report to `/tmp/thermos-quality.md` and report once via `hc send "$HC_TERMINAL_ID"`.
3. Wait with one single `hc wait --children all` (no shell loop or `sleep`), read both reports, and immediately clean up both spawned terminals (`hc kill <id> && hc rm <id>`).
4. Synthesize the results with findings first, deduplicated across both reviewers:
   - Weight overlapping findings more heavily.
   - When Reviewer A asks for a defensive check and Reviewer B flags over-defense or duplication, recommend fixing the invariant once at the single entry boundary instead of adding downstream guards.
   - State the unified verdict (`PASS` or `BLOCKED`), prioritized findings with `file:line` evidence, links to both detail reports, and any remaining uncertainty.
