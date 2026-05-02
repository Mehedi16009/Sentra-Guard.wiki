# System Architecture

Sentra-Guard uses a hybrid multi-branch detection architecture designed for real-time adversarial prompt defense.

## Pipeline Overview

```text
Input Prompt
    ↓
Multilingual Normalization
    ↓
Parallel Detection Branches
    ├── Semantic Retrieval
    ├── Fine-Tuned Classifier
    └── Zero-Shot NLI
    ↓
Decision Fusion
    ↓
Uncertainty Detection
    ↓
Human-in-the-Loop Adaptation
    ↓
Final Decision
```

---

## Module 1: Multilingual Normalization

This module standardizes multilingual prompts into English for unified downstream processing.

### Objectives

- Language normalization
- Translation consistency
- Input cleaning

### Default Model

```text
facebook/nllb-200-distilled-600M
```

### Processing Steps

- Language detection
- Translation
- Whitespace cleanup
- Noise removal

---

## Module 2: Semantic Retrieval

Retrieves semantically similar prompts from stored harmful and benign exemplars.

### Embedding Backbone

```text
Sentence-BERT (SBERT)
```

### Retrieval Equation

```text
R_score = Σ(sim_i × y_i) / Σ(sim_i)
```

Where:

- sim_i = cosine similarity
- y_i = binary label

### Features

- Top-k nearest neighbor retrieval
- Approximate vector search
- Retrieval confidence estimation

---

## Module 3: Fine-Tuned Classifier

Supervised harmful prompt detector.

### Backbone

```text
microsoft/deberta-v3-base
```

### Task

Binary classification:

- harmful
- benign

### Output

Probability score:

```text
P_C
```

---

## Module 4: Zero-Shot NLI

Independent semantic reasoning branch.

### Backbone

```text
facebook/bart-large-mnli
```

### Candidate Labels

- harmful
- benign

### Output

Probability score:

```text
P_Z
```

---

## Module 5: Decision Fusion

Combines outputs from all branches.

### Fusion Equation

```text
S_final = w1 × P_C + w2 × R_score + w3 × P_Z
```

### Goals

- improve robustness
- reduce branch-level errors
- stabilize final prediction

---

## Module 6: HITL Adaptation

Handles uncertainty and supports online adaptation.

### Functions

- expert review
- sample verification
- retrieval database update
- future retraining support

---

## Design Principles

- modularity
- reproducibility
- real-time inference
- multilingual robustness
- adaptive learning
