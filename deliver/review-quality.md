# Code Quality, Simplification & Anti-Over-Engineering Rubric

Use this rubric for a strict read-only review focused on structural simplicity, maintainability, boundary cleanliness, and eliminating AI over-engineering. What blocks is decided by [`verdict.md`](verdict.md).

## Core Standard

Push for **code judo**: structural reframings that preserve behavior while deleting whole branches, helpers, duplicate fallbacks, or layers of indirection. Prefer direct, boring, legible code over speculative generality or defensive sprawl.

## What to Check & Flag

1. **Over-engineering & speculative defense**: redundant null/empty checks in trusted internal paths, post-hoc guards that belong at a single entry boundary, unused `@Deprecated` / compatibility stubs, speculative flags, or try/catch blocks swallowing errors.
2. **Structural simplification (code judo)**: complicated implementations where reframing the data model or moving ownership to the right boundary deletes branches outright instead of shuffling complexity around.
3. **Boundary & layer discipline**: feature logic leaking into shared utilities, duplicate fallbacks repeated across downstream callers instead of normalized once at ingress, or bespoke helpers duplicating existing canonical utilities.
4. **Spaghetti & file bloat**: ad-hoc conditionals bolted onto busy flows, repeated switches, or a change pushing a cohesive file past healthy size (~1000 lines) when decomposition is clear.
5. **Type & contract clarity**: unnecessary optionality, casts, or loosely-shaped maps obscuring invariants that an explicit type or boundary check makes clean.
6. **Spec alignment (when a spec/ticket is provided)**: requirements missing or partial, unrequested scope creep, or behavior diverging from the spec.

## Output Format

Write a single concise Markdown report to the path specified by the parent, in the form [`verdict.md`](verdict.md) gives (role: `quality`).
