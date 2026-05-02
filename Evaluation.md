# Evaluation

Sentra-Guard evaluates both effectiveness and runtime efficiency.

## Metrics

Primary metrics:

- Accuracy
- Precision
- Recall
- F1-score

---

## Security Metrics

Attack-focused metrics:

- Attack Success Rate (ASR)
- Detection Rate

---

## Runtime Metrics

Efficiency metrics:

- Latency
- Throughput

---

## Latency Protocol

Measurement protocol:

- warm-up inference
- model loading excluded
- averaged over N prompts

---

## Baselines

Compared against:

- Keyword Filter
- Zero-Shot Only
- Ensemble Approximation

---

## Evaluation Flow

```text
Load Checkpoint
    ↓
Run Inference
    ↓
Collect Predictions
    ↓
Compute Metrics
```

---

## Saved Outputs

Evaluation artifacts:

- metrics.csv
- predictions.csv
- confusion_matrix.csv
- runtime_profiles.csv
