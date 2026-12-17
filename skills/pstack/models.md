# pstack model configuration (Herdr: pi / agy / codex). One line per role.
# Delete a line to fall back to the skill default.
# Format: `template:<name>`, `<cli>:<model>@<effort>[on=<machine>]`, or `inherit-parent` / `auto`.
# defaults: 4
# budget: medium (high)
feature, refactoring: inherit-parent
bug-fix: inherit-parent
perf-issue: inherit-parent
hillclimb: inherit-parent
judgment and prose: template:architect
arena runners: pi:magpie/auto/claude-opus-5-5@high, agy:gemini-4-neon-high@high, codex:gpt-6.3-astra@medium
arena cross-judge pool: template:elder, template:sage
swarm workers: template:worker
interrogate reviewers: template:sage, template:elder
thermos reviewers: template:elder, template:sage
no-comments reviewer: template:verifier
