# Shared Herdr Fan-Out Protocol

Shared operational contract for Herdr-backed review skills (`deliver`, `thermos`, `interrogate`, `blast-radius`). Do not duplicate `hc --skill`; run `hc --skill` or `hc templates` only when an `hc` command fails.

## 1. Pre-Flight & Isolation

1. Verify Herdr session identity before spawning anything:
   ```sh
   test -n "$HC_TERMINAL_ID" && hc get --json "$HC_TERMINAL_ID"
   ```
   If `$HC_TERMINAL_ID` is empty (running outside Herdr), stop and report that Herdr cross-model review is unavailable. Never spawn orphan child terminals without a return address.
2. Create an isolated run directory per invocation and per round:
   ```sh
   RUN=$(mktemp -d /tmp/skills-review.XXXXXXXX)
   mkdir -p "$RUN/r1"
   echo "$RUN"
   ```
   Because each shell tool call runs in a fresh shell, reuse the **literal** expanded `$RUN` path (and literal `$BASE` / commit refs) in all later commands and briefs. Never reuse hardcoded global `/tmp/*.md` paths across rounds or repos.
3. Freeze the exact review scope (including untracked new files and deletions) before spawning reviewers:
   ```sh
   { git diff --merge-base "$BASE"; git ls-files --others --exclude-standard -z | xargs -0 -I{} git diff --no-index /dev/null {}; } > "$RUN/scope.patch"
   ```
   Pass the same `$RUN/scope.patch`, `$BASE`, changed file list, and spec/acceptance criteria to every reviewer. Do not edit repo files while reviewers are running.

## 2. Parallel Dispatch & Recovery

1. Use deterministic unique names (`<tag>-<HHMMSS>-a`, `<tag>-<HHMMSS>-b`; lowercase `[a-z0-9_-]`, <=32 chars) instead of dumping full `hc ls`. On `name_taken`, rename only the colliding seat.
2. Expand the literal parent address (e.g. `t11r`) in the parent shell and write the **literal value** into each brief (`hc send t11r "..."`). Never pass unexpanded `$HC_TERMINAL_ID` inside single quotes.
3. Resolve `<skill-dir>` from the skill list path (e.g. `~/.agents/skills/<name>`, do not `realpath` into space-containing generation hashes) and pass absolute rubric paths in each brief.
4. Launch both reviewers in parallel tool calls via `hc run --bg --json --name <name> --cwd <dir> <template> "<brief>"`. Record each returned `.address`.
5. Check `first_message.sent` on each result:
   - If `false`, run `hc get --json <addr>` and `hc read <addr> --lines 30`.
   - If `status.state` is already `working`, do NOT resend.
   - If idle and the prompt never arrived, resend the complete role instructions + brief once via `hc send <addr>`.
   - If blocked on an interactive trust/auth dialog, report blocked (do not blindly `--force`).

## 3. Waiting & Completion Gate

1. Issue **one** `hc wait --children all` per tool call (or `hc wait <addr>` if unrelated long-running child tasks exist). Never use `sleep` or a shell `while` loop.
2. `hc wait` returns early on **any** incoming message (`reason: message`) or default timeout (`reason: timeout`). When it returns, inspect received messages and check `hc get --json <addr>` for every recorded seat.
3. Keep issuing a new `hc wait` call in the next turn until **every expected report file under `$RUN/r<N>/` exists and is non-empty AND every recorded `.address` is no longer `working`**.
4. Treat any missing report, crashed seat, or unrecovered launch failure as **review incomplete** (never `PASS`, never fabricate findings). Verify report headers match the current `$RUN` and round before synthesizing.

## 4. Cleanup

Clean up **only** the `.address` values recorded for this run (including partial failures), using a semicolon so already-exited terminals are still removed:

```sh
hc kill <addr>; hc rm <addr>
```

Never sweep unrelated terminals from `hc ls`.
