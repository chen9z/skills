---
name: thermos
description: "Run parallel Herdr dual-track deep audit (correctness & security + code quality & anti-over-engineering) and synthesize findings."
disable-model-invocation: false
---

# Thermos

> Read [`../deliver/herdr/herdr.md`](../deliver/herdr/herdr.md) and [`../deliver/herdr/models.md`](../deliver/herdr/models.md) before spawning reviewers.

Run both thermo-nuclear review passes as parallel read-only Herdr reviewers, then synthesize their results. Report findings only; do not edit application code unless the user asks.

## Workflow

1. Determine the review scope from the user request, PR, current branch diff against its base branch (default `main` or `master`), or working tree changes. Confirm the diff is non-empty.
2. Look up `thermos reviewers` in `.pstack/models.md` or [`../deliver/herdr/models.md`](../deliver/herdr/models.md) (default: `template:elder, template:sage`).
3. Dispatch both read-only reviewers in parallel via `hc run --bg --json --cwd "$PWD"` (check `first_message.sent` on each; start every kickoff with `Read <herdr-dir>/worker.md and <herdr-dir>/herdr.md before anything else.`):
   - **Reviewer A (`elder` / Correctness & Security)**: instruct it to read [`../deliver/review-correctness.md`](../deliver/review-correctness.md) in full and audit ONLY added/modified code and cross-module side effects for bugs, regressions, security issues, feature leaks, and devex breakages. Write its report to `/tmp/thermos-correctness.md` and `hc send "$HC_TERMINAL_ID"`.
   - **Reviewer B (`sage` / Code Quality & Anti-Over-Engineering)**: instruct it to read [`../deliver/review-quality.md`](../deliver/review-quality.md) in full plus the repo's `AGENTS.md`, and audit maintainability, structural simplification ("code judo"), file-size bloat, over-defensive guards, duplicate fallbacks, and boundary leaks. Write its report to `/tmp/thermos-quality.md` and `hc send "$HC_TERMINAL_ID"`.
4. Wait via a single `hc wait`, read both reports, and immediately clean up both spawned terminals (`hc kill <id> && hc rm <id>`).
5. Synthesize the results with findings first, deduplicated across both reviewers:
   - Weight overlapping findings more heavily.
   - When Reviewer A asks for a defensive check and Reviewer B flags over-defense or duplication, recommend fixing the invariant once at the single entry boundary instead of adding downstream guards.
   - State the unified verdict (`PASS` or `BLOCKED`), prioritized findings with `file:line` evidence, links to both detail reports, and any remaining uncertainty.
