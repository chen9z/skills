---
name: no-comments
description: Run Comment Sicko review via Herdr subagent to strip non-exempt comments and fix or encode MUST KILL targets.
disable-model-invocation: false
---

# No comments

> Read [`../deliver/herdr/herdr.md`](../deliver/herdr/herdr.md) and [`../deliver/herdr/models.md`](../deliver/herdr/models.md) before spawning Comment Sicko.

Spawn a fresh Herdr reviewer using [`comment-sicko.md`](comment-sicko.md). Act on accepted findings.

Defer to Comment Sicko's fresh perspective.

## Scope

Use the caller's files or diff. Otherwise use the current diff against the base branch, default `main` or `master`, including the working tree.

## Steps

1. Look up `no-comments reviewer` in `.pstack/models.md` or [`../deliver/herdr/models.md`](../deliver/herdr/models.md) (default: `template:verifier`). Dispatch a fresh Herdr terminal via `hc run --bg --json --cwd "$PWD"` (check `first_message.sent`). Start the kickoff with `Read <herdr-dir>/worker.md and <herdr-dir>/herdr.md before anything else.`, point it to [`comment-sicko.md`](comment-sicko.md) and the scope, and ask it to write its report to `/tmp/no-comments-report.md` and `hc send "$HC_TERMINAL_ID"`. Do not soften or restate Comment Sicko's rules.
2. Wait via a single `hc wait`, read the report and diff, and clean up the child terminal (`hc kill <id> && hc rm <id>`).
3. Inspect its report and diff. Reject application-code edits, scope escapes, exception-protected deletions, misstated `MUST KILL` reasons, and flags that treat kept intentional code as guilty. Reshape flags on our-code surprises stay actionable. Do not restore those comments. A keep survives only with proof it is about something we cannot change. Audit missed scoped lint and compiler suppressions. Correctness or safety suppressions stay actionable `MUST KILL`s. Restore deletions only with exact exceptions and scoped proof. Before accepting thin `IMPORTANT` or `do not remove` kills or keeps, trace their symbol or check git history (`/why`). If a kill is ambiguous, do not restore. If a keep is refuted or still ambiguous, delete it.

   A `HOLD` that names a rule of a dependency, platform, vendor, or protocol and where to check it is not an ambiguous keep. Leave it in place and report it open. Any other `HOLD` is an ambiguous keep. Reject a kill of a comment that states such a rule unless the report cites a documentation page or source file that refutes the rule or shows it binds something else. Restore that comment as a `HOLD`, even where an ambiguous kill would otherwise stay deleted.
4. Fix trivial accepted flags directly by deleting a dead path, dropping a parameter, or using the real API. If any fix needs a shape, run `/architect` once for the accepted set and surrounding code. Stop at the sketch. Step 5 implements.
5. Implement the smallest root-cause fix in scope. Remove every named workaround. If the root cause is out of scope, land the smallest in-scope fix and report the rest open. Never bolt on symptom guards.
6. Constraint comments say `do not remove`, `do not change wording`, or `talk to X before changing`. Leave keeps about things we cannot change. Offer the cheapest in-scope type, runtime, test, or CI lint to enforce the constraint; if the user approves, encode then delete.
7. Rerun affected tests and report the deletion count, restored comments, `HOLD` comments, fixes, encoding offers, and any open work.
