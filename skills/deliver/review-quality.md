# Code Quality, Simplification & Anti-Over-Engineering Rubric

Use this rubric for a strict read-only review focused on structural simplicity, maintainability, boundary cleanliness, and eliminating AI over-engineering.

## Core Standard

Push for **code judo**: structural reframings that preserve behavior while deleting whole branches, helpers, duplicate fallbacks, or layers of indirection. Prefer direct, boring, legible code over speculative generality or defensive sprawl.

## What to Check & Flag

1. **Over-engineering & speculative defense**: redundant null/empty checks in trusted internal paths, post-hoc guards that belong at a single entry boundary, unused `@Deprecated` / compatibility stubs, speculative flags, or try/catch blocks swallowing errors.
2. **Structural simplification (code judo)**: complicated implementations where reframing the data model or moving ownership to the right boundary deletes branches outright instead of shuffling complexity around.
3. **Boundary & layer discipline**: feature logic leaking into shared utilities, duplicate fallbacks repeated across downstream callers instead of normalized once at ingress, or bespoke helpers duplicating existing canonical utilities.
4. **Spaghetti & file bloat**: ad-hoc conditionals bolted onto busy flows, repeated switches, or a change pushing a cohesive file past healthy size (~1000 lines) when decomposition is clear.
5. **Type & contract clarity**: unnecessary optionality, casts, or loosely-shaped maps obscuring invariants that an explicit type or boundary check makes clean.
6. **Spec alignment (when a spec/ticket is provided)**: requirements missing or partial, unrequested scope creep, or behavior diverging from the spec.

## Blocking Bar (Read-Only)

Do **not** edit repo files yourself. Follow the parent brief's precedence rule:
- **BLOCKED (`P1`)**: clear spec violation, newly introduced over-defense or duplicate boundary fallbacks, clear architectural boundary leak, unjustified spaghetti/file-bloat regression introduced by this diff, or violation of documented repo rules (`AGENTS.md`).
- **Non-blocking follow-up**: out-of-diff refactoring opportunities, pre-existing file size/debt, or stylistic preferences. Do not block approval on out-of-diff redesigns.

## Output Format

Write a single concise Markdown report to the path specified by the parent:
1. Header line: Run ID, round, role (`quality`), and verdict (`PASS` or `BLOCKED`).
2. Blocking findings (`P1`), prioritized by structural impact, each with `file:line`, concrete problem, and simpler remedy.
3. Non-blocking follow-ups (optional, clearly separated; never block approval).
