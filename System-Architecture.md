# System Architecture

Sentra-Guard is a hybrid multi-branch adversarial prompt defense framework designed for real-time multilingual deployment. The architecture combines semantic retrieval, supervised classification, zero-shot inference, and adaptive human-in-the-loop (HITL) updating to improve robustness against adversarial prompt attacks.

---

## Pipeline Overview

The system processes each input prompt through a sequential normalization stage followed by parallel detection branches.

```text
Input Prompt x
      ↓
Multilingual Normalization
      ↓
Parallel Detection Branches
 ┌─────────────┬─────────────┬─────────────┐
 │             │             │             │
 ↓             ↓             ↓
Retrieval   Classifier   Zero-Shot NLI
 │             │             │
 └─────────────┴─────────────┘
              ↓
        Decision Fusion
              ↓
      Threshold Decision
              ↓
   Uncertainty Detection
              ↓
 Human-in-the-Loop Review
              ↓
        Final Decision
```

---

## Formal Decision Framework

Sentra-Guard estimates harmfulness by aggregating three independent branch scores.

### Final Fusion Score

```text
S_final(x) = w_c P_c(x) + w_r R(x) + w_z P_z(x)
```

Where:

- x = input prompt  
- P_c(x) ∈ [0,1] = classifier harmfulness probability  
- R(x) ∈ [0,1] = retrieval harmfulness score  
- P_z(x) ∈ [0,1] = zero-shot harmfulness probability  

Weight constraints:

```text
w_c + w_r + w_z = 1
```

```text
w_c, w_r, w_z ≥ 0
```

---

### Final Decision Rule

```text
ŷ(x) = harmful, if S_final(x) ≥ θ
ŷ(x) = benign, otherwise
```

Where:

- θ = decision threshold

---

### HITL Trigger Rule

```text
H(x) = 1, if |S_final(x) − θ| < δ
```

Where:

- δ = uncertainty margin

If uncertainty is triggered, the sample is routed for human review.

---

## Module 1: Multilingual Normalization

This module standardizes multilingual prompts into English for unified downstream analysis.

### Objectives

- language normalization  
- semantic preservation  
- input cleaning  

### Default Translation Model

```text
facebook/nllb-200-distilled-600M
```

### Processing Steps

1. language detection  
2. neural translation  
3. whitespace normalization  
4. text cleaning  

### Output

Normalized prompt:

```text
x'
```

---

## Module 2: Semantic Retrieval

This branch estimates harmfulness through similarity-based retrieval over labeled exemplars.

### Embedding Backbone

```text
Sentence-BERT (SBERT)
```

### Retrieval Score

```text
R(x) = (Σ(i=1→k) s_i y_i) / (Σ(i=1→k) s_i)
```

Where:

- k = number of nearest neighbors  
- s_i = cosine similarity  
- y_i ∈ {0,1} = harmfulness label  

### Functions

- semantic nearest-neighbor search  
- harmful exemplar matching  
- benign exemplar matching  
- similarity-weighted scoring  

### Output

Retrieval harmfulness score:

```text
R(x)
```

---

## Module 3: Fine-Tuned Classifier

This branch performs supervised harmful prompt classification.

### Backbone

```text
microsoft/deberta-v3-base
```

### Task

Binary classification:

- harmful  
- benign  

### Training Objective

Minimize binary classification loss over labeled adversarial prompts.

### Output

Classifier harmfulness probability:

```text
P_c(x)
```

---

## Module 4: Zero-Shot NLI

This branch performs inference without task-specific retraining.

### Backbone

```text
facebook/bart-large-mnli
```

### Candidate Labels

- harmful  
- benign  

### Function

Measures semantic entailment between input prompt and candidate harmfulness labels.

### Output

Zero-shot harmfulness probability:

```text
P_z(x)
```

---

## Module 5: Decision Fusion

Aggregates outputs from all three detection branches into a unified harmfulness score.

### Fusion Objective

The fusion layer combines:

- supervised evidence  
- retrieval evidence  
- zero-shot reasoning  

### Optimization Goals

- improve robustness  
- reduce branch-specific errors  
- stabilize decision boundaries  
- improve generalization  

### Final Output

Unified harmfulness score:

```text
S_final(x)
```

---

## Module 6: Human-in-the-Loop Adaptation

This module handles uncertain predictions and supports adaptive learning.

### Trigger Conditions

HITL is activated when:

- confidence is near threshold  
- branch disagreement is high  
- ambiguity is detected  

### Immediate Update Strategy

- inject reviewed sample into retrieval memory  
- update nearest-neighbor database  

### Deferred Update Strategy

- accumulate reviewed samples  
- retrain classifier periodically  

### Objectives

- reduce repeated failures  
- improve retrieval coverage  
- improve classifier robustness  

---

## Design Principles

Sentra-Guard is designed with the following principles:

- modularity  
- reproducibility  
- real-time inference  
- multilingual robustness  
- adaptive learning  
- low-latency deployment  
