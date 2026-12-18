---
name: interrogate
description: Adversarial review of a design or diff via parallel Herdr reviewers keeping only findings proven by executable runs.
disable-model-invocation: false
---

# Interrogate

> Read [`../deliver/herdr/herdr.md`](../deliver/herdr/herdr.md) and [`../deliver/herdr/models.md`](../deliver/herdr/models.md) before spawning reviewers.

Adversaries try to break a change or a design. A finding survives only when a run proves it. Report the findings. Do not apply fixes.

## Frame

The scope is what the user names. Otherwise it is the branch diff from its merge base with the base branch, through the working tree. Restate the intent in your own words from the user's message, the commits, and any spec/PR description. Ask the user when the intent is unclear.

## Fan out (Herdr)

Read `interrogate reviewers` from `.pstack/models.md` or [`../deliver/herdr/models.md`](../deliver/herdr/models.md) (default: `template:sage, template:elder`).

1. For code diffs that need executable repros, prepare an isolated git worktree per adversary (with the scope's uncommitted changes copied in) so adversaries never dirty the main workspace. For a pure design/plan without code edits, pass `--cwd "$PWD"` as read-only.
2. Dispatch all adversaries in parallel via `hc run --bg --json` (check `first_message.sent` on each). Start every kickoff with `Read <herdr-dir>/worker.md and <herdr-dir>/herdr.md before anything else.`, then give the scope, the intent, the report path `/tmp/interrogate-<name>.md`, the return address `$HC_TERMINAL_ID`, and this brief:

> Break this change. Prove each finding with a run against the real code, such as a failing test, a repro script, or command output that shows the wrong behavior. For a design or plan, run a prototype or probe the current tree. Keep repros in your own worktree. Report each finding with a title, the exact command, the output it printed, and the output the intent requires. Leave out anything you did not run. That covers style, naming, structure, and risks that need a future change to matter. No findings is a valid result.

3. Wait via a single `hc wait`, read every adversary report, then clean up all spawned terminals (`hc kill <id> && hc rm <id>`) and temporary worktrees.

## Verify

Verify each reported finding by rerunning its command against the current workspace. Keep a finding only when the output shows the failure and the failure breaks the stated intent. Drop the rest. Merge findings that share a root cause.

Adversaries find different failures, so the verdict keeps every verified finding across all adversaries rather than picking only one adversary's list.

## Output

- **Intent**: the restatement.
- **Findings**: for each verified finding, the command, its output, how it breaks the intent, and the adversaries that found it. Say "no verified findings" when none survive.
- **Dropped**: for each adversary, the count of dropped findings and why.
