---
name: thermos
description: "Run standalone parallel Herdr dual-track deep audit (correctness & security + code quality & anti-over-engineering) without editing code."
disable-model-invocation: true
---

# Thermos

Let `<skill-dir>` be the absolute path of this skill folder from the skill list (e.g. `~/.agents/skills/thermos`, do not `realpath`). This skill depends on sibling [`../deliver/herdr-protocol.md`](../deliver/herdr-protocol.md), [`../deliver/review-correctness.md`](../deliver/review-correctness.md), and [`../deliver/review-quality.md`](../deliver/review-quality.md).

Run both deep review passes as parallel read-only Herdr (`hc`) reviewers, then synthesize their results. Report findings only; do not edit application code unless the user asks.

## Workflow

1. Determine the exact review scope — either a **commit range** (`$FROM..$TO`, or PR merge-base to target SHA) or **working tree** changes (including deletions and scoped untracked files).
2. Follow [`../deliver/herdr-protocol.md`](../deliver/herdr-protocol.md): verify `$HC_TERMINAL_ID`, create `$RUN/r1`, and freeze `$RUN/scope.patch` using the matching mode (commit range or working tree). Confirm `$RUN/scope.patch` is non-empty.
3. Dispatch both read-only reviewers in parallel via `hc run --bg --json --cwd "$PWD"` using default templates `elder` and `sage`, following the uniform brief contract in [`../deliver/herdr-protocol.md`](../deliver/herdr-protocol.md) (`$RUN/scope.patch`, ref/range, changed file list, and any spec/intent):
   - **Reviewer A (`elder` — Correctness & Security)**: read `<skill-dir>/../deliver/review-correctness.md` in full, audit the diff (including deletions and untracked files), write report to `$RUN/r1/correctness.md` (`Run=<$RUN> Round=r1 Role=correctness Verdict=<PASS|BLOCKED>`), and report once via `hc send <literal-parent-id>`.
   - **Reviewer B (`sage` — Code Quality & Anti-Over-Engineering)**: read `<skill-dir>/../deliver/review-quality.md` in full plus the repo's `AGENTS.md`, check spec alignment (if provided) and structural simplicity / over-defense / boundary leaks, write report to `$RUN/r1/quality.md` (`Run=<$RUN> Round=r1 Role=quality Verdict=<PASS|BLOCKED>`), and report once via `hc send <literal-parent-id>`.
   - **Precedence rule in both briefs**: template pass bar overrides rubric prose — only real bugs, failing checks, spec violations, or newly introduced over-defense/duplication/boundary leaks are `BLOCKED`; out-of-diff refactoring is non-blocking follow-up.
4. Wait per [`../deliver/herdr-protocol.md`](../deliver/herdr-protocol.md) until both seats finish in `done` or `idle` with valid reports, then clean up both terminals (`hc kill <addr>; hc rm <addr>`).
5. If either seat failed to produce a valid report, report **review incomplete** (never `PASS`).
6. Otherwise synthesize deduplicated findings first:
   - Weight overlapping findings more heavily.
   - When Reviewer A requests a guard and Reviewer B flags over-defense, recommend solving the invariant once at the single entry boundary.
   - State the unified verdict (`PASS` or `BLOCKED`), prioritized findings with `file:line` evidence, links to both detail reports, and any remaining uncertainty.
