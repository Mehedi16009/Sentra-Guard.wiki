# HITL Adaptation

Human-in-the-loop adaptation handles uncertain cases.

## Motivation

Some adversarial prompts are ambiguous.

Automated systems may require expert intervention.

---

## Trigger Condition

HITL activates when:

```text
H(x) = 1, if |S_final(x) − θ| < δ

```

Where:

- θ = decision threshold
- δ = uncertainty margin

---

## Trigger Types

- near-threshold confidence
- high branch disagreement
- semantic ambiguity

---

## Immediate Adaptation

Fast update strategy:

- inject reviewed sample into retrieval database
- update nearest-neighbor memory

---

## Deferred Adaptation

Long-term update strategy:

- collect reviewed samples
- retrain classifier periodically

---

## Benefits

- adaptive robustness
- reduced repeated failures
- better generalization
