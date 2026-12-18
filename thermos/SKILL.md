---
name: thermos
description: "Deep read-only code review in the current session covering correctness/security and code quality/anti-over-engineering without editing code."
disable-model-invocation: true
---

# Thermos

Perform a thorough read-only review in the current session across two lenses: **Correctness & Security** and **Code Quality & Anti-Over-Engineering**. Report findings only; do not edit code unless the user asks.

## 1. Frame the Scope

1. Pin what the user named — a commit range (`A..B`), branch vs base (`git diff --merge-base <base>`), or working tree changes (including deletions and untracked files). Confirm the diff is non-empty before auditing.
2. Read the repo's `AGENTS.md` / `CLAUDE.md` and any referenced spec/ticket if present.
3. Audit ONLY issues introduced by added, modified, or deleted code in scope. Trace real callers, callees, and contracts in the codebase before reporting — never guess.

## 2. Two Review Lenses

### Correctness & Security
- **Breaking behavior & contracts**: subtle cross-module side effects, broken callers/consumers, wire/JSON/schema mismatches, and deletion impact (removed fields, config keys, or methods still referenced).
- **Devex & isolation**: broken local build/test/config/env assumptions; feature-flag or tenant-isolation leaks.
- **Intended breakage**: if the stated intent explicitly removes a safeguard or old behavior in a bounded scope, do not flag the intended removal itself — flag only unintended side effects.

### Code Quality, Simplification & Anti-Over-Engineering
- **Delete complexity, don't shuffle it**: push for *code judo* — reframing data shape or state ownership so whole branches, modes, or layers disappear instead of merely moving complexity into a new helper. Prefer direct, boring code over speculative abstractions, thin pass-through wrappers, or unnecessary indirection.
- **Over-defense & silent fallbacks**: redundant null/empty checks inside trusted paths, post-hoc guards or duplicate fallbacks that belong at one entry boundary, silent fallbacks papering over unclear type/contract boundaries (unnecessary optionality, casts, loosely-shaped maps), unused `@Deprecated` / compatibility stubs, or swallowed errors.
- **Structural health & boundaries**: ad-hoc conditionals bolted onto busy flows, feature logic leaking into shared layers, bespoke helpers duplicating canonical utilities, or a change pushing a file past ~1000 lines without clear decomposition.
- **Spec alignment (when a spec/intent is provided)**: missing or partial requirements, unrequested scope creep, or behavior diverging from intent.

## 3. Blocking Bar

- **BLOCKED (`P0` / `P1`)**: real bugs, regressions, security/data risks, broken contracts or builds, clear spec violations, newly introduced over-defense/duplicate fallbacks/boundary leaks, or violations of documented repo rules.
- **Non-blocking**: out-of-diff refactoring, pre-existing debt, cosmetic nits, or hypothetical edge cases. Never inflate nits into blockers.
- When correctness wants a guard and quality flags over-defense, recommend solving the invariant **once at the single entry boundary**.

## 4. Output

Lead with the unified verdict (`PASS` or `BLOCKED`), then:
1. **Blocking findings (`P0` / `P1`)**: exact `file:line`, concrete trigger or structural problem, real impact, and minimal fix.
2. **Non-blocking notes** (optional, brief, clearly separated from blockers).
