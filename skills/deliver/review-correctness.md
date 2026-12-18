# Correctness & Security Review Rubric

Use this rubric for a deep security and correctness audit of a change.

## Scope

ONLY report issues caused by code that is ADDED, MODIFIED, or DELETED in the provided diff/scope (including untracked new files and pure deletions). Do NOT report pre-existing issues in untouched code.

## Guidelines

### Breaking Functionality
Trace cross-package and cross-module side effects thoroughly. Check callers, consumers, wire/JSON contracts, database schemas, and deletion impact (e.g. removed fields, config keys, or methods still referenced elsewhere).

### Breaking Devex
Catch changes that break local build, test, or run workflows: altered secret/config lookup, renamed env vars, port/network changes, or new mandatory setup steps.

### Feature Leaks
Verify feature flags, tenant isolation, and internal/external gates cannot leak across boundaries.

### Intended Breakage
If the stated intent of the change is explicitly to remove a safeguard, feature flag, or behavior AND the scope is well constrained, do not flag the intended change itself as a bug. Flag it only if unintended side effects or under-weighted risks remain.

### Over-Reporting & Calibration
- Report P0 (severe failure, data loss/corruption, security/isolation breach) and P1 (verified contract violation, real regression, broken test/build, spec mismatch).
- Never inflate cosmetic nits or hypothetical edge cases into P0/P1.
- Never report issues with unfinished research when you have access to the codebase — trace the caller/callee yourself to confirm before reporting.

## Output Format

Write a single concise Markdown report to the path specified by the parent:
1. Header line: Run ID, round, role (`correctness`), and verdict (`PASS` or `BLOCKED`).
2. Blocking findings (`P0` / `P1`): for each, cite exact `file:line`, concrete trigger path, actual impact, and minimal fix.
3. Non-blocking notes (optional, clearly separated; never block approval).
