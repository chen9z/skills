# Delivery Guardrails (Non-Obvious Only)

Read only the triggered section below.

## Boundary Discipline
Validate, narrow types, and parse external payloads (CLI, config, API, DB, network) **once at the entry boundary**. Inside trusted code, rely on the parsed types — no duplicate nil checks, re-validation, or downstream fallback chains.

## Concurrency & Shared State
Before adding a lock for concurrent writers, separate ownership first: give each actor its own file, key, branch, or state directory and merge on read (two writers patching separate keys in one `state.json` is still shared mutation). Only when a single shared target is a real invariant, serialize structurally (lockfile, single writer, CAS, sequential phases) — never rely on prompt instructions as concurrency control.

## Crash-Safe Idempotency
Derive state-changing steps from current observed state vs. goal (apply the diff), not from what a prior run intended. Write to a temp path and atomically rename into place. Any leftover artifact (lock, temp file, claimed job, partial record) must be detectable as stale and reconciled on rerun.

## Mechanical Edits (>=5 Sites)
Build the smallest rerunnable script/codemod instead of editing by hand: do one unit manually first, prove the script reproduces it cleanly, and keep the tool if the task outlives the session. For any comparison/verification script, seed one known-bad case to prove it flags mismatches, and fail/report inconclusive on missing inputs rather than passing silently.

## Attack the Premise (Repeated Gate Failures)
When two fixes sharing one premise fail the same gate (or a fix trips the Step 3 budget breaker), stop patching: write the shared premise in one sentence and run an observation that would fail if the premise were false before attempting another fix.

## Performance & Eval Numbers
Every performance or eval claim must include the run count, spread/range, and the **measured** limiter (from a profiler or counter, not code reading) while ruling out errors, caching, or skipped work. For benchmarks, follow [`benchmark-checklist.md`](benchmark-checklist.md).
