# Herdr model & template configuration for personal skills. One line per role.
# Project-local override: .pstack/models.md (takes precedence when present).
# Format: `template:<name>`, `<cli>:<model>@<effort>[on=<machine>]`, or `inherit-parent` / `auto`.
deliver reviewers: template:elder, template:sage
thermos reviewers: template:elder, template:sage
interrogate reviewers: template:sage, template:elder
no-comments reviewer: template:verifier
blast-radius reviewers: template:elder, template:sage
