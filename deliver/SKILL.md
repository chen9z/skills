---
name: deliver
description: "Single-CLI end-to-end delivery pipeline: TDD implement, deslop, parallel Herdr dual-track review (correctness + quality/spec, max 2 rounds), and verified handoff."
disable-model-invocation: true
---

# Deliver

Take a request to a verified handoff without stopping: implement with tests, clean the diff, get independent Herdr (`hc`) review, report evidence. Stop to ask only when the target is ambiguous or before an irreversible action (deleting data, force-pushing a shared branch, publishing).

Let `<skill-dir>` be this skill folder's path as listed (e.g. `~/.agents/skills/deliver`; do not `realpath`).

## 0. Frame

Restate the goal, what is out of scope, and the smallest change that meets it. Read the repo's `AGENTS.md` / `CLAUDE.md` and any spec the user points to. Record the base ref (`$BASE`) and the files already dirty, so nothing later touches them.

## 1. Implement

Name the data shapes and who owns each piece of state before writing stateful or cross-module code. Where behavior is testable, write the failing test first, confirm it fails for the intended reason, then make the smallest change that passes. Run the affected tests, build and lint.

Done when every point of the request has passing evidence, or a note on why it has none.

## 2. Deslop

Apply [`../deslop/SKILL.md`](../deslop/SKILL.md) to the hunks this delivery introduced, then rerun the checks.

## 3. Review

Seats by changed lines (added + deleted, untracked files included):
- 0: docs or config only, no behavior change.
- 1 (`elder`): under 30 lines, not touching auth, concurrency, data migration or external contracts.
- 2 (`elder` + `sage`): everything else.

Dispatch, wait and collect per [`herdr-protocol.md`](herdr-protocol.md). Each round reviews a fixed snapshot, so you can keep fixing while seats run:

```sh
idx=$(mktemp); cp "$(git rev-parse --git-path index)" "$idx"
GIT_INDEX_FILE=$idx git add -A -- <changed-files>
SNAP=$(git commit-tree "$(GIT_INDEX_FILE=$idx git write-tree)" -p HEAD -m review-snapshot); rm "$idx"
```

Every brief holds:
- **Code**: `git diff $BASE $SNAP -- <changed-files>`; read files with `git show $SNAP:<path>`, not the working tree.
- **Request**: the user's own words and their answers to your questions, quoted verbatim, or the path of the spec they gave. Missing or extra behavior is judged against this.
- **Your decisions**: behavior you added that the request did not ask for, listed as such. Findings against them are non-blocking.
- **Rubric**: `elder` reads `<skill-dir>/review-correctness.md`; `sage` reads `<skill-dir>/review-quality.md` plus the repo's `AGENTS.md`. The template pass bar overrides rubric prose: only real bugs, failing checks, violations of the request, or newly introduced over-defense, duplication or boundary leaks block; refactoring outside the diff does not.
- **Report path**: `$RUN/r<N>/<role>.md`.

Round 2, at most once: fix the blockers, take a new snapshot, and send only the seats that blocked their findings and `git diff $SNAP1 $SNAP2`. They check whether those blockers are resolved and whether the fix introduced a new bug.

When blockers remain after round 2, or a fix would add over ~100 lines to one file or a mechanism the request did not ask for, take the smaller fix or none and hand off with it listed as unresolved. A seat without a valid report makes the review incomplete, never `PASS`.

## 4. Handoff

Report:
- What changed (file links) and the evidence for each point of the request.
- Commands run with their counts; verdicts per round, seats used, the `$RUN` path; anything unresolved or not re-reviewed.
- Your own decisions from step 3, so the user can drop any.
- Working directly on `main` / `master`, if so; recurring mistake classes worth `/correct`.

Do not commit or push unless asked.
