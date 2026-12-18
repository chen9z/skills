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
3. Freeze the exact review scope from repo root (`cd "$(git rev-parse --show-toplevel)"`) before spawning reviewers:
   - **Commit range (`$FROM..$TO`)** (for a PR branch `$TO` against `$BASE`, compute `FROM=$(git merge-base "$BASE" "$TO")` first):
     ```sh
     git diff --binary "$FROM" "$TO" -- <scoped-paths> > "$RUN/scope.patch"
     ```
   - **Working tree** (committed + uncommitted + deletions + scoped untracked files, excluding pre-existing dirty files):
     ```sh
     # Without scoped untracked files:
     git diff --binary --merge-base "$BASE" -- <scoped-paths> > "$RUN/scope.patch"
     # With scoped untracked files (uses a temp index copy; never mutates the main index):
     cp "$(git rev-parse --git-path index)" "$RUN/index"
     GIT_INDEX_FILE="$RUN/index" git add -N -- <scoped-untracked-files>
     GIT_INDEX_FILE="$RUN/index" git diff --binary --merge-base "$BASE" -- <scoped-paths> > "$RUN/scope.patch"
     ```
   Confirm `test -s "$RUN/scope.patch"` (non-empty) before dispatching. Pass the same literal `$RUN/scope.patch`, ref/range, changed file list, and spec/acceptance criteria to every reviewer. Do not edit repo files while reviewers are running.

## 2. Parallel Dispatch, Brief Contract & Reuse

1. Use deterministic unique names (`<tag>-<HHMMSS>-a`, `<tag>-<HHMMSS>-b`; lowercase `[a-z0-9_-]`, <=32 chars) instead of dumping full `hc ls`. On `name_taken`, rename only the colliding seat.
2. Expand the literal parent address (e.g. `t11r`) in the parent shell and write the **literal value** into each brief (`hc send t11r "..."`). Never pass unexpanded `$HC_TERMINAL_ID` inside single quotes.
3. Resolve `<skill-dir>` from the skill list path (e.g. `~/.agents/skills/<name>`, do not `realpath` into space-containing generation hashes) and pass absolute rubric paths in each brief.
4. **Uniform brief contract** (required for every initial dispatch, R2 reuse, and replacement): include the literal parent address, this round's unique absolute report path (`$RUN/r<N>/<role>.md`), required first line `Run=<$RUN> Round=r<N> Role=<role> Verdict=<PASS|BLOCKED>` (or role summary), and instruction to send `hc send <literal-parent-id>` once when done.
5. Launch expected reviewers in parallel tool calls via `hc run --bg --json --name <name> --cwd <dir> <template> "<brief>"`. Record each returned `.address`.
6. Check `first_message.sent` on each result:
   - If `false`, run `hc get --json <addr>` and `hc read <addr> --lines 30`.
   - If `status.state` is already `working`, do NOT resend.
   - If `idle`/`done` and the prompt never arrived, resend the complete role instructions + brief once via `hc send <addr>`.
   - If blocked on an interactive trust/auth dialog, report blocked (do not blindly `--force`).
7. **Round 2 reuse**: send the follow-up to each still-alive seat via `hc send --wait <addr> "<brief>"` (parallel calls if multiple seats), specifying the new `$RUN/r2/<role>.md` path, `Round=r2`, delta/scope paths, prior findings, and `hc send <literal-parent-id>` upon completion.

## 3. Waiting & Completion Gate

1. Issue **one** `hc wait --children all` per tool call (or `hc wait <addr>` if unrelated long-running child tasks exist). Never use `sleep` or a shell `while` loop.
2. `hc wait` returns early on **any** incoming message (`reason: message`) or timeout (`reason: timeout`). When it returns, inspect received messages and check `hc get --json <addr>` for every expected seat.
3. Keep issuing a new `hc wait` call in the next turn **only while at least one expected seat is still `working`**.
4. Valid completion states are `done` and `idle` (never `blocked` or `error`). For each expected seat that is no longer `working`:
   - If its `$RUN/r<N>/<role>.md` exists, is non-empty, and its header matches the current `$RUN` and `r<N>`, accept it.
   - If the report is missing, inspect `hc read <addr> --lines 30` once; if output is on screen, remind the seat once via `hc send --wait` to write the report file. Otherwise treat the seat as **review incomplete** (never `PASS`, never fabricate findings, never loop `hc wait` on stopped seats).

## 4. Cleanup

Clean up **only** the `.address` values recorded for this run (including partial failures), using a semicolon so already-exited terminals are still removed:

```sh
hc kill <addr>; hc rm <addr>
```

Never sweep unrelated terminals from `hc ls`.
