---
name: architect
description: Use before writing code that crosses module boundaries; sketches two competing type and module boundary shapes to pick the cleanest ownership.
disable-model-invocation: true
---

# Architect

Before writing code, trace every system the change touches, then sketch two different shapes for it (types, signatures, module boundaries) and pick the one where each piece of state has one owner, each task has one way to do it, and callers need to know least. Redesign instead of patching if workarounds repeat.

Record the two shapes, the chosen option, and the rationale in the current session (or update the existing design doc/ADR if the repo already tracks one for this feature). Before closing each implementation unit, compare accepted deviations against the sketch: keep unaccepted changes and unresolved disagreements visible, and never edit the sketch merely to justify what was implemented.
