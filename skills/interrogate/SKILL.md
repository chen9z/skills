---
name: interrogate
description: Adversarial review of a design or diff via parallel Herdr reviewers keeping only findings proven by executable runs.
disable-model-invocation: true
---

# Interrogate

Adversaries try to break a change or a design via Herdr (`hc`). A finding survives only when an executable run proves it. Report the findings; do not apply fixes to the main workspace.

Follow [`../deliver/herdr-protocol.md`](../deliver/herdr-protocol.md) for pre-flight (`$HC_TERMINAL_ID`), `$RUN` directory creation, literal parent address, `first_message.sent` recovery, multi-turn `hc wait` convergence, and `; hc rm` cleanup.

## Frame

The scope is what the user names. Otherwise it is the branch diff from its merge base with the base branch, through the working tree (including untracked files). Restate the intent in your own words from the user's message, commits, and any spec. Ask the user when the intent is unclear.

## Fan out (Herdr)

Use default templates `sage` and `elder` (check `hc templates` only if a template fails).

1. **Prepare isolated environments**:
   - **Commit range (`$FROM..$TO`)**: create one detached git worktree per adversary under `$RUN/wt-<name>` directly at `$TO` (do NOT overlay local working-tree edits).
   - **Working tree diff**: create one detached git worktree per adversary under `$RUN/wt-<name>` from the same fixed `HEAD`, apply uncommitted tracked changes via `git diff --binary HEAD -- <scoped-paths>`, and copy scoped untracked files (`git ls-files --others --exclude-standard -- <scoped-paths>`, excluding ignored caches/credentials).
   - For both code modes, explicitly authorize each adversary to write temporary repro scripts/tests inside its assigned worktree and its report to `$RUN/r1/<name>.md`.
   - **Pure design/plan (no code edits)**: pass `--cwd "$PWD"` as strict read-only for non-destructive probes only, writing reports to `$RUN/r1/<name>.md` (if a writable prototype is needed, allocate an isolated worktree explicitly).
2. Dispatch all adversaries in parallel via `hc run --bg --json --cwd "$WORKTREE_OR_PWD"`, following the uniform brief contract in [`../deliver/herdr-protocol.md`](../deliver/herdr-protocol.md) (literal parent address, scope/ref, intent, `$RUN/r1/<name>.md`, required header `Run=<$RUN> Round=r1 Role=<name>`) plus this brief:

> Break this change. Prove each finding with a run against the real code, such as a failing test, a repro script, or command output that shows the wrong behavior. For a design or plan, run a non-destructive probe against the current tree (or prototype inside your assigned worktree). Keep repros in your own worktree. Report each finding with a title, the exact command, the output it printed, and the output the intent requires. Leave out anything you did not run. That covers style, naming, structure, and risks that need a future change to matter. No findings is a valid result.

3. Wait per [`../deliver/herdr-protocol.md`](../deliver/herdr-protocol.md) until all adversaries finish in `done` or `idle` with valid reports. Do **NOT** delete worktrees yet.

## Verify (BEFORE Cleanup)

1. For each reported finding, inspect the command and any repro file inside the adversary's worktree first (confirm the code under test was not tampered with).
2. Rerun the exact command inside that adversary's isolated worktree (or the original read-only cwd in pure-design mode when no worktree was allocated; never pollute the main workspace). Keep a finding only when the output proves the failure and the failure breaks the stated intent. Archive surviving repro scripts into `$RUN/repro/`. Drop the rest. Merge findings that share a root cause.
3. If a command cannot run due to missing local environment/dependencies, mark it **unverified** (neither proven nor dismissed).
4. **After verification finishes**, clean up all spawned terminals (`hc kill <addr>; hc rm <addr>`) and remove temporary worktrees (`git worktree remove --force "$wt"`).

## Output

- **Intent**: the restatement.
- **Findings**: for each verified finding, the command, its output, archived repro path, how it breaks the intent, and which adversaries found it. Say "no verified findings" when none survive.
- **Unverified / Dropped**: count and reason per adversary.
