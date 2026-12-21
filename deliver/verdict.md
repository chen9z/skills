# Review Verdict

Every reviewer uses this one bar, whatever its role or focus: `elder`, `sage`, `thermos`, or an ad-hoc review brief. The role decides where to look; this file decides what blocks.

The report's first line is `PASS` or `BLOCK`.

## BLOCK

A finding blocks only when code the change added, modified or deleted causes it, and it is one of:

- **P0**: data loss or corruption, a security or isolation breach, or a crash on a main path.
- **P1**: a real regression or broken caller/contract; a failing build, test or lint; an acceptance criterion missing or implemented wrong; newly introduced over-defense, duplicate fallback or boundary leak; a violation of a documented repo rule (`AGENTS.md` / `CLAUDE.md`).

Each blocking finding gives `file:line`, the concrete trigger, the impact, and the minimal fix. Trace callers and callees yourself before reporting.

## Not blocking (P2)

Everything else, listed briefly under its own heading: pre-existing debt, refactors outside the diff, style, edge cases without a concrete trigger, and anything the spec lists as out of scope.

## Later rounds

A re-review blocks only on an earlier blocker that is still unresolved, or a bug the fix itself introduced. New findings in code the fix did not touch are P2.
