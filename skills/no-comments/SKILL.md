---
name: no-comments
description: Run Comment Sicko review via Herdr subagent to strip non-exempt comments and fix or encode MUST KILL targets.
disable-model-invocation: false
---

# No comments

Let `<skill-dir>` be the absolute path of the folder containing this `SKILL.md`. Always pass the resolved absolute path `<skill-dir>/comment-sicko.md` to the child terminal.

Spawn a fresh Herdr (`hc`) subagent using [`comment-sicko.md`](comment-sicko.md). Act on accepted findings.

Defer to Comment Sicko's fresh perspective.

## Scope

Use the caller's files or diff. Otherwise use the current diff against the base branch, default `main` or `master`, including the working tree.

## Steps

1. Check `hc ls` for a unique name and choose a runner from `.pstack/models.md` or `hc templates` (consult `hc --skill` only on error), then dispatch:
   ```sh
   hc run --bg --json --name <unique> --cwd "$PWD" <template> "<brief>"
   ```
   Verify `first_message.sent` is `true` (if `false`, `hc read <id> --lines 30` first). In the brief: point it to `<skill-dir>/comment-sicko.md` and the scope, explicitly authorize editing comment lines only in the scoped files (forbid application-code edits and nested subagents), and ask it to write its report to `/tmp/no-comments-report.md` and report once via `hc send "$HC_TERMINAL_ID"`. Do not soften or restate Comment Sicko's rules.
2. Wait with one single `hc wait <id>` (no shell loop or `sleep`), read the report and diff, and immediately clean up the child terminal (`hc kill <id> && hc rm <id>`).
3. Inspect its report and diff. Reject application-code edits, scope escapes, exception-protected deletions, misstated `MUST KILL` reasons, and flags that treat kept intentional code as guilty. Reshape flags on our-code surprises stay actionable. Do not restore those comments. A keep survives only with proof it is about something we cannot change. Audit missed scoped lint and compiler suppressions. Correctness or safety suppressions stay actionable `MUST KILL`s. Restore deletions only with exact exceptions and scoped proof. Before accepting thin `IMPORTANT` or `do not remove` kills or keeps, trace their symbol or check git history (`/why`). If a kill is ambiguous, do not restore. If a keep is refuted or still ambiguous, delete it.

   A `HOLD` that names a rule of a dependency, platform, vendor, or protocol and where to check it is not an ambiguous keep. Leave it in place and report it open. Any other `HOLD` is an ambiguous keep. Reject a kill of a comment that states such a rule unless the report cites a documentation page or source file that refutes the rule or shows it binds something else. Restore that comment as a `HOLD`, even where an ambiguous kill would otherwise stay deleted.
4. Fix trivial accepted flags directly by deleting a dead path, dropping a parameter, or using the real API. If any fix needs a shape, run `/architect` once for the accepted set and surrounding code. Stop at the sketch. Step 5 implements.
5. Implement the smallest root-cause fix in scope. Remove every named workaround. If the root cause is out of scope, land the smallest in-scope fix and report the rest open. Never bolt on symptom guards.
6. Constraint comments say `do not remove`, `do not change wording`, or `talk to X before changing`. Leave keeps about things we cannot change. Offer the cheapest in-scope type, runtime, test, or CI lint to enforce the constraint; if the user approves, encode then delete.
7. Rerun affected tests and report the deletion count, restored comments, `HOLD` comments, fixes, encoding offers, and any open work.
