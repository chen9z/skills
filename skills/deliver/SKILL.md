---
name: deliver
description: "Single-CLI end-to-end delivery pipeline: TDD implement, verify, parallel Herdr dual-track review (correctness + anti-over-engineering, capped at 2 rounds), and deslop cleanup."
disable-model-invocation: false
---

# Deliver

Execute a confirmed requirement, spec, or ticket end-to-end from your CLI session: implement directly with TDD, verify against real builds/tests, fan out parallel cross-model independent review via Herdr (`hc`), clean AI slop, and report verified evidence.

Do not load all sibling files upfront. Read [`tdd.md`](tdd.md), [`review-correctness.md`](review-correctness.md), [`review-quality.md`](review-quality.md), [`deslop.md`](deslop.md), and individual `principles/<name>.md` files only when their stage or trigger fires.

## Step 0: Frame & Scope

1. Restate the user's goal, definition of done, and the smallest change that meets it.
2. Read the repo's `AGENTS.md` / `CLAUDE.md` and any referenced spec or ticket (e.g., from `/to-spec` or `.scratch/`). If the target is ambiguous, ask before editing.
3. Keep one delivery unit focused and clean. If the working tree already holds unrelated dirty changes or sits directly on a shared main branch (`main` / `master`), flag it before mixing changes.

## Step 1: Implement & Verify

1. Consult triggered principles under `principles/<name>.md` before designing or editing:
   - Core: `laziness-protocol`, `foundational-thinking`, `redesign-from-first-principles`, `attack-the-premise`, `subtract-before-you-add`, `minimize-reader-load`, `outcome-oriented-execution`, `build-the-lever`
   - Architecture: `model-the-domain`, `boundary-discipline`, `type-system-discipline`, `make-operations-idempotent`, `migrate-callers-then-delete-legacy-apis`, `separate-before-serializing-shared-state`
   - Verification: `prove-it-works`, `fix-root-causes`, `sequence-verifiable-units`, `test-behavior-not-implementation`, `explain-the-number`
2. Read [`tdd.md`](tdd.md) when fixing a bug or adding testable behavior: write the focused failing test first, confirm it fails for the intended reason, implement the minimal root-cause fix at the right boundary, and rerun to green.
3. Run the repo's real verification commands (targeted tests, affected module tests, compile/typecheck). Record exact commands and observed counts.

Completion criterion: every new/changed behavior is covered by a passing executable check and all affected module builds/tests pass.

## Step 2: Parallel Dual-Track Herdr Review (Hard Cap: 2 Rounds)

Let `<skill-dir>` be the absolute path of the folder containing this `SKILL.md`. Always resolve and pass absolute paths to child terminals.

Dispatch both read-only reviewers in parallel via Herdr (`hc`; default templates `elder` and `sage`, or override via `.pstack/models.md` if present; consult `hc --skill` / `hc templates` only if a command fails). Never run a correctness reviewer without a paired simplification reviewer.

1. Check `hc ls` to pick unique `--name` values, then launch both in parallel:
   ```sh
   hc run --bg --json --name <unique-a> --cwd "$PWD" elder "<brief>"
   hc run --bg --json --name <unique-b> --cwd "$PWD" sage "<brief>"
   ```
   Verify `first_message.sent` is `true` on each (if `false`, run `hc read <id> --lines 30` first instead of blind resend). In every brief: state strict read-only (no repo edits, no nested subagents), only block on real bugs or failing runs in this diff, and include `$HC_TERMINAL_ID` for reporting:
   - **Reviewer A (`elder` / Correctness & Security)**: read `<skill-dir>/review-correctness.md` in full, audit ONLY added/modified code and cross-module side effects, write report to `/tmp/deliver-review-correctness.md`, and report once via `hc send "$HC_TERMINAL_ID"`.
   - **Reviewer B (`sage` / Code Quality & Anti-Over-Engineering)**: read `<skill-dir>/review-quality.md` in full plus the repo's `AGENTS.md`, aggressively flag code-judo simplification opportunities, file bloat, over-defensive guards, duplicate fallbacks, unused compatibility fields/annotations, and boundary leaks, write report to `/tmp/deliver-review-quality.md`, and report once via `hc send "$HC_TERMINAL_ID"`.
2. Wait with one single `hc wait --children all` (no shell loop or `sleep`), read both reports, and immediately clean up both child terminals (`hc kill <id> && hc rm <id>`).

### Synthesize & Circuit Breaker

1. Merge and deduplicate findings from A and B.
2. When A requests a defensive check and B flags over-defense or duplication, solve the invariant **once at the single entry boundary** (`principles/boundary-discipline.md`) instead of bolting guards onto downstream paths.
3. Fix accepted P0/P1 findings and rerun verification tests.
4. **Hard circuit breaker (`principles/attack-the-premise.md`)**: run at most **2 autonomous fix-and-rereview rounds**. Pause immediately and present the complexity-vs-risk tradeoff to the user if:
   - the same area still blocks after round 2, OR
   - fixing review findings would add >100 net lines to a single file or introduce a new state machine / retry protocol not in the original spec.

Completion criterion: both reviewers pass with zero unresolved P0/P1 blockers (and all spawned Herdr terminals are killed and removed), OR the circuit breaker paused for a human scope decision.

## Step 3: Deslop & Hygiene

1. Read [`deslop.md`](deslop.md) and clean the full branch/working-tree diff: strip unnecessary defensive checks, unused compatibility stubs, narration comments, and style clutter inconsistent with the repo's `AGENTS.md`.
2. Run `git diff --check` and rerun the affected test/compile suite after cleanup. Revert any cleanup edit that breaks a check.

Completion criterion: diff is minimal, clean, passes `git diff --check`, and passes all verification tests after the final edit.

## Step 4: Handoff

Report concisely with:
- Goal restated and summary of what changed (clickable file links).
- Exact verification evidence (commands, test counts, red-to-green / review verdict).
- Any tradeoffs, deferred items, or recurring mistake classes worth capturing via `/correct`.

Do **not** run `git commit` or `git push` unless the user explicitly requested it.
