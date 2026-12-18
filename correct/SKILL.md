---
name: correct
description: Eliminate recurring agent mistake classes via architecture, types, lints/CI, tests, and rule tables.
disable-model-invocation: true
---

# Correct

The operator keeps correcting agents in this repo for the same mistakes. Change the repo so the next agent can't make them.

Assume every contributor is an agent that sees only the files it opened, copies the nearest example, and takes the shortest path that compiles. Design the repo so a change that looks right from one file is right for the whole repo.

## Find the mistake classes

Start from the concrete mistake the user just flagged, plus recent commits, reverts, review comments, agent instruction files (`AGENTS.md` / `CLAUDE.md`), and workaround comments when investigating broader patterns:
- On a first concrete occurrence with a clear repro, add the minimal regression proof/fix.
- Once a mistake class has happened twice (or when explicitly asked), promote it to a repo-level structural guardrail.

## Fix each class at the highest level that works

1. **Eliminate it with architecture.** Give each piece of state one owner and each task one supported way. Hide internals so the wrong import fails. Replace hand-synced lists with one source of truth. Delete old ways and dead code an agent would copy.
2. **Enforce it with types so the bad state can't be written.** If bad code still compiles, add a lint or CI check whose error names the file, type, or function to use instead. If the pattern is already common, fail only when a change adds more.
3. **Test the behavior.** Fix or delete any test that still passes when the behavior it checks breaks, or that fails when only the internals change.
4. **Write docs or agent rules last, only for judgment calls.** Nothing fails when an agent skips them.

## Fix and prove

Implement the smallest effective guardrail for the target class. Prove each new check fails on the past mistake and passes on the fixed code. Run the local verification command (if CI cannot be executed locally, state that honestly). Do **not** run `git commit`, `git push`, or trigger remote CI unless the user explicitly asks.

## Keep the rule table

Only for judgment calls or constraints not yet mechanically enforced, keep a concise table in the repo's authoritative agent instruction file (`AGENTS.md` / `CLAUDE.md`) pairing each rule with what enforces it. Drop a rule once its mistake can no longer happen.

**Reply:** each class with its evidence, the level you picked, why a higher level didn't work, and proof that the new check catches the past mistake.
