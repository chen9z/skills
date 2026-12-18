---
name: deliver
description: "Single-CLI end-to-end delivery pipeline: TDD implement, deslop, parallel Herdr dual-track review (correctness + quality/spec, max 2 rounds), and verified handoff."
disable-model-invocation: true
---

# Deliver

Execute a confirmed requirement, spec, or ticket end-to-end from your CLI session: implement directly with TDD, clean slop before review, fan out parallel cross-model independent review via Herdr (`hc`), and report verified evidence.

Let `<skill-dir>` be the absolute path of this skill folder from the skill list (e.g. `~/.agents/skills/deliver`, do not `realpath`). Do not load sibling files upfront; read [`tdd.md`](tdd.md), [`herdr-protocol.md`](herdr-protocol.md), [`review-correctness.md`](review-correctness.md), [`review-quality.md`](review-quality.md), [`../deslop/SKILL.md`](../deslop/SKILL.md), and triggered `principles/<name>.md` files only when their condition fires.

## Step 0: Frame & Scope

1. Restate the user's goal, acceptance criteria, out-of-scope boundaries, and the smallest change that meets it.
2. Read the repo's `AGENTS.md` / `CLAUDE.md` (if present) and any referenced spec or ticket (from `/to-spec`, `/to-tickets`, or `.scratch/`). If the target is ambiguous, ask before editing.
3. Pin the repo root, base ref (`$BASE`), and any pre-existing dirty files before editing so later cleanup never touches the user's unrelated work. If sitting directly on a shared main branch (`main` / `master`), flag it before starting.

## Step 1: Implement & Verify

1. Name the core data shapes and state ownership first before writing stateful or cross-boundary logic.
2. Load only the triggered `principles/<name>.md` files:
   - Designing types, state, or module boundaries → `foundational-thinking`, `model-the-domain`, `boundary-discipline`, `type-system-discipline`
   - Integrating into existing code or removing dead paths → `subtract-before-you-add`, `laziness-protocol`, `minimize-reader-load`, `redesign-from-first-principles`
   - Planned migration or replacing legacy APIs → `outcome-oriented-execution`, `migrate-callers-then-delete-legacy-apis`, `sequence-verifiable-units`
   - Retries, crashes, or concurrent writers → `make-operations-idempotent`, `separate-before-serializing-shared-state`
   - Debugging, tests, or performance claims → `fix-root-causes`, `prove-it-works`, `test-behavior-not-implementation`, `explain-the-number`
   - Mechanical edits across >=5 sites → `build-the-lever`
   - Same premise fails a gate twice → `attack-the-premise`
3. Read [`tdd.md`](tdd.md): for bug fixes and testable spec requirements, write the focused failing test first, verify it fails for the intended reason, implement the minimal root-cause change at the single entry boundary, and rerun to green. Where a unit test is impractical, record the closest executable check.
4. Run real verification commands (targeted tests, affected module tests, compile/typecheck). Map each acceptance criterion to observed evidence.

Completion criterion: every acceptance criterion has passing executable evidence (or an explicit gap note) and all affected builds/tests pass.

## Step 2: Pre-Review Deslop

Read [`../deslop/SKILL.md`](../deslop/SKILL.md) and clean **only the hunks introduced by this delivery** (never touch pre-existing dirty edits). Strip unnecessary defensive checks, unused compatibility fields/annotations, narration comments, and style clutter inconsistent with local conventions. Run `git diff --check "$BASE" -- <changed-files>` (plus check new untracked files) and rerun verification tests.

Completion criterion: clean diff passing `git diff --check` and all verification tests before reviewers see it.

## Step 3: Herdr Independent Review (Max 2 Rounds Total)

**Size gate** — count scoped **changed lines** (`added + deleted`, including untracked new files):
- **0 seats (skip)**: docs/config-only edits with no behavior change (disclose explicitly in Step 4).
- **1 seat (`elder` only)**: <30 changed lines and not touching auth, concurrency, data migrations, or external contracts.
- **2 seats (`elder` + `sage`)**: all other changes.

Whenever >=1 seat is selected, read [`herdr-protocol.md`](herdr-protocol.md) and run the same protocol, completion gate, budget breaker, and cleanup for the round's expected seat(s) (default templates `elder` and `sage`; check `hc templates` only if a template fails):

### Round 1 (Initial Expected Seat(s))

1. Run pre-flight (`$HC_TERMINAL_ID`), create `$RUN/r1`, and freeze `$RUN/scope.patch` per [`herdr-protocol.md`](herdr-protocol.md) (excluding pre-existing dirty files recorded in Step 0).
2. Dispatch the expected read-only seat(s) in parallel via `hc run --bg --json --cwd "$PWD"`, following the uniform brief contract in [`herdr-protocol.md`](herdr-protocol.md) (`$RUN/scope.patch`, `$BASE`, changed file list, spec/acceptance criteria):
   - **Seat A (`elder` — Correctness & Security)**: read `<skill-dir>/review-correctness.md` in full, audit the diff (including deletions and untracked files) for real bugs, regressions, security issues, and broken contracts; write report to `$RUN/r1/correctness.md` (`Run=<$RUN> Round=r1 Role=correctness Verdict=<PASS|BLOCKED>`).
   - **Seat B (`sage` — Code Quality, Anti-Over-Engineering & Spec Alignment)** (2-seat mode only): read `<skill-dir>/review-quality.md` in full plus the repo's `AGENTS.md`, check (a) spec alignment (missing, extra, or wrong behavior vs acceptance criteria) and (b) structural simplicity / over-defense / duplicate fallbacks / boundary leaks; write report to `$RUN/r1/quality.md` (`Run=<$RUN> Round=r1 Role=quality Verdict=<PASS|BLOCKED>`).
   - **Precedence rule in every brief**: template pass bar overrides rubric prose — only real bugs, failing checks, spec violations, or newly introduced over-defense/duplication/boundary leaks are `BLOCKED`; out-of-diff refactoring/code-judo is non-blocking follow-up.
3. Wait per [`herdr-protocol.md`](herdr-protocol.md) until every expected R1 seat finishes in `done` or `idle` with a valid report. Do NOT kill terminals yet if a second round may be needed.

### Synthesize, Budget Gate & Round 2 (At Most 1 Incremental Re-Review)

1. If any expected seat failed to produce a valid report, clean up recorded terminals (`hc kill <addr>; hc rm <addr>`) and report **review incomplete** (never `PASS`).
2. If all expected seats returned `PASS`, clean up recorded terminals (`hc kill <addr>; hc rm <addr>`) and proceed to Step 4.
3. Deduplicate confirmed P0/P1 blockers. When Seat A requests a guard and Seat B flags over-defense, solve the invariant **once at the single entry boundary** (`principles/boundary-discipline.md`).
4. **Budget circuit breaker (`principles/attack-the-premise.md`) — check BEFORE editing**: if the planned fix would add >100 net lines to a single file or introduce a state machine / retry protocol outside the spec, clean up recorded terminals, **STOP immediately** (do NOT enter Step 4 as done), and present the complexity-vs-risk tradeoff to the user.
5. Otherwise apply the minimal fix, rerun verification tests, create `$RUN/r2`, and generate `$RUN/r2/delta.patch` plus updated `$RUN/r2/scope.patch`.
6. **Incremental R2**: set R2 expected seats to ONLY the seat(s) that were `BLOCKED` in R1 (skip seats that passed R1). Send `$RUN/r2/delta.patch`, `$RUN/r2/scope.patch`, prior findings, and the uniform R2 brief contract (`$RUN/r2/<role>.md`, `Round=r2`, literal parent address) via `hc send --wait` to each still-alive blocked seat (spawn a fresh replacement only if a blocked seat exited). Wait per [`herdr-protocol.md`](herdr-protocol.md) until all R2 expected seats finish in `done` or `idle` with valid R2 reports.
7. Clean up all recorded terminals (`hc kill <addr>; hc rm <addr>`).
8. If any R2 expected seat fails to produce a valid report, report **review incomplete**. If **any** blocker remains in R2 (old or new), **STOP immediately** (no Round 3) and hand back to the user with the reports and concrete options.

## Step 4: Handoff

Report concisely:
- Goal restated, summary of changes (clickable file links), and spec-to-evidence mapping.
- Verification commands and observed counts, review verdict (explicitly noting if skipped, 1-seat, or which seat ran R1 only), and links to `$RUN` reports.
- Any non-blocking follow-ups, tradeoffs, or recurring mistake classes worth capturing via `/correct`.

Do **not** run `git commit` or `git push` unless the user explicitly requested it.
