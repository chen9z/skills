---
name: rigorous-review
description: First-principles ablation audit for a proposed mechanism or design; verifies whether removing each core mechanism changes measured outcomes.
disable-model-invocation: true
---

# Rigorous Review (First-Principles & Ablation)

Audit a proposed mechanism, algorithm, or architecture from first principles using Occam's razor and ablation:

1. **State the premise**: list each core mechanism the design introduces and the specific failure mode or metric gain it claims to deliver.
2. **Adversarial challenge**: question whether simpler existing mechanisms or boundary fixes achieve the same outcome with high cohesion and low coupling.
3. **Ablation verification**: for each core mechanism, run (or design, if no controlled harness exists) a with-vs-without ablation on the same inputs and report the exact metric delta. If no controlled run is possible in the current environment, mark it explicitly as **unverified** rather than assuming it helps.
4. **Verdict**: keep only mechanisms whose measured gain justifies their added complexity; recommend deleting the rest.
