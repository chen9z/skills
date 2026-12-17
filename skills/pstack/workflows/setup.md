# Setup pstack

Write the Herdr role configuration file ([`../models.md`](../models.md) inside `<pstack-dir>` by default so it syncs with the skills repo, or `.pstack/models.md` for a project-local override) that sets pstack's template, CLI, model, and reasoning effort per role.

## Steps

### 1. Detect available templates, CLIs, models, and reasoning levels

Read [`../env/herdr-app.md`](../env/herdr-app.md) in full and follow its discovery commands (`hc templates`, `pi --list-models`, `agy models`, `~/.codex/config.toml` / `models_cache.json`, `hc machine ls`).

Format each concrete runner spec in `../env/herdr-app.md` syntax (`template:<name>`, `<cli>:<model>@<effort>[on=<machine>]`, or `inherit-parent` / `auto`). Never write an unverified runner spec.

### 2. Load current state

Check `.pstack/models.md` (when updating an existing project-local config or when the user asked for project-scoped config) and [`../models.md`](../models.md). If the target config file already exists, read its `# budget` line and role values as the current choices. Drop any line whose role name is not one of the eleven standard roles in step 5, and tell the user which retired lines were dropped.

### 3. Budget, map, and confirm

**(a) Ask for a reasoning budget.** Use the runtime's structured multiple-choice question tool when available, otherwise plain text. Offer these three options with these exact labels, and name the current budget when an existing config records one. With no existing config, note that `large` matches the skill defaults.

- `large — xhigh reasoning`
- `medium — high reasoning`
- `small — medium reasoning`

**(b) Build the candidate role table.** Map the eleven standard roles from the detected catalog, preserving any user-customized role family/harness or alias (`inherit-parent`, `auto`) on a re-run:

- Deep code, prose, and judgment roles (`feature, refactoring`, `bug-fix`, `perf-issue`, `hillclimb`, `judgment and prose`): base target effort is `xhigh`, shifted down by budget (`large` = `xhigh`, `medium` = `high`, `small` = `medium`) on the ladder `xhigh` > `high` > `medium` > `low`. Pick the strongest coding/reasoning runner from the detected catalog.
- Mechanical, fan-out worker, and lightweight audit roles (`swarm workers`, `no-comments reviewer`): base target effort is `high`, shifted down by budget (`large` = `high`, `medium` = `medium`, `small` = `low`). Pick a strong, fast coding runner (`template:worker` for writable fan-out; `template:verifier` for verification/comment-audit slices).
- Diverse panel roles (`arena runners`, `interrogate reviewers`, `thermos reviewers`): list 2 to 3 runners across distinct model families/vendors (and distinct connected harnesses where supported), with base target effort `high` to `xhigh` shifted by budget. One subagent spawns per list entry.
- Cross-judge role (`arena cross-judge pool`): ordered preference list of 2+ strong models from distinct vendors so Arena can pick the first entry whose vendor differs from the parent session's model vendor (`inherit-parent` and `auto` never judge).

Clamp every runner's reasoning effort to `xhigh` at most, and if a chosen model's supported reasoning levels do not include the target level, pick the highest supported level at or below the target (or omit the reasoning token when the model exposes no configurable reasoning levels).

**(c) Show the roles and confirm.** Present the complete eleven-role table, flagging any entry that could not be matched from the detected catalog. Ask whether to accept as-is or customize specific roles (offering detected templates/runners at `<= xhigh` plus `inherit-parent` and `auto`, and allowing skill-level `<pstack-dir>/models.md` vs project-local `.pstack/models.md` placement).

### 4. Validate

Every non-alias runner spec must exist in the detected catalog (`hc templates` or installed `pi`/`agy`/`codex` models) with a supported reasoning level at `xhigh` or below. `inherit-parent` and `auto` always pass. If any chosen entry is unavailable, ask again before writing.

### 5. Write the configuration file

Write `<pstack-dir>/models.md` (or `.pstack/models.md` when project-scoped, creating parent directories as needed) idempotently by overwriting the whole file:

```markdown
# pstack model configuration (Herdr: pi / agy / codex). One line per role.
# Format: `template:<name>`, `<cli>:<model>@<effort>[on=<machine>]`, or `inherit-parent` / `auto`.
# defaults: 4
# budget: medium (high)
feature, refactoring: <primary-runner>
bug-fix: <primary-runner>
perf-issue: <primary-runner>
hillclimb: <primary-runner>
judgment and prose: <prose-runner>
arena runners: <panel-runner-1>, <panel-runner-2>, <panel-runner-3>
arena cross-judge pool: <judge-runner-vendor-a>, <judge-runner-vendor-b>
swarm workers: <worker-runner>
interrogate reviewers: <panel-runner-1>, <panel-runner-2>
thermos reviewers: <panel-runner-1>, <panel-runner-2>
no-comments reviewer: <audit-runner>
```

### 6. Confirm

Report the written file path. Re-running `/pstack setup` updates it in place.

### 7. Offer a verification skill (optional)

Check whether the project has a scripted way to drive the real app for proof (a `verify-*` skill, or an existing E2E/integration harness). If not, offer once: "Want a project-local verification skill so agents can drive the app the way a user does and prove changes work? I can generate one with `/pstack create-verification-skill`." On yes, read and follow [`./create-verification-skill.md`](./create-verification-skill.md). On no, move on.

### 8. Offer a formal verification skill (optional)

Check whether the project already has a formal verification skill (a project skill that runs a model checker, prover, or code verifier). If not, offer once: "Want a formal verification skill so agents can prove a key property holds across every case in scope, beyond what tests reach? I can generate one with `/pstack create-formal-verification-skill`." On yes, read and follow [`./create-formal-verification-skill.md`](./create-formal-verification-skill.md). On no, move on.
