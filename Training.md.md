# Training

Sentra-Guard trains a supervised harmful prompt classifier.

## Backbone Model

```text
microsoft/deberta-v3-base
```

---

## Training Objective

Binary classification:

- harmful
- benign

---

## Hyperparameters

| Parameter | Value |
|---|---:|
| Epochs | 5 & 10 |
| Batch Size | 8 |
| Max Length | 64 |
| Learning Rate | 2e-5 |
| Optimizer | AdamW |

---

## Training Strategy

### Early Stopping

Stops training based on validation performance.

---

### Checkpoint Saving

Best model checkpoints are saved automatically.

---

### Deterministic Training

Fixed seed:

```text
42
```

Ensures reproducibility.

---

## Training Flow

```text
Load Data
   ↓
Tokenization
   ↓
Training
   ↓
Validation
   ↓
Checkpoint Save
```

---

## Saved Outputs

Training artifacts:

- model weights
- tokenizer state
- logs
- checkpoints
