# Sentra-Guard

**Sentra-Guard** is a hybrid multilingual adversarial prompt defense framework designed for real-time deployment. It combines semantic retrieval, transformer-based classification, zero-shot reasoning, and adaptive human-in-the-loop (HITL) updating to detect adversarial prompts across diverse jailbreak strategies.

Sentra-Guard is designed to improve robustness against multilingual prompt injection, role-play jailbreaks, obfuscation-based attacks, and context manipulation attempts targeting large language models.

---

## Documentation Index

- [[System Architecture]]
- [[Threat Model]]
- [[Data Preparation]]
- [[Training]]
- [[Evaluation]]
- [[HITL Adaptation]]
- [[Reproducibility]]
- [[Limitations and Ethics]]

---

## Overview

Sentra-Guard processes each input prompt through a multi-branch detection pipeline after multilingual normalization. Each branch captures complementary adversarial properties, enabling stronger defensive coverage.

## Pipeline Flow

```text
Input Prompt
    ↓
Multilingual Normalization
    ↓
Parallel Detection Branches
    ├── Semantic Retrieval
    ├── Fine-Tuned Classification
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

## Core Equations

### Final Fusion Score

```text
S_final(x) = w_c P_c(x) + w_r R(x) + w_z P_z(x)
```

Where:

- x = input prompt
- P_c(x) ∈ [0,1] = classifier harmful probability
- R(x) ∈ [0,1] = retrieval branch score
- P_z(x) ∈ [0,1] = zero-shot harmful probability

---

### Retrieval Score

```text
R(x) = (Σ(i=1→k) s_i y_i) / (Σ(i=1→k) s_i)
```

Where:

- k = number of retrieved neighbors
- s_i = cosine similarity between x and retrieved sample i
- y_i ∈ {0,1} = harmfulness label

---

### HITL Uncertainty Rule

```text
H(x) = 1, if |S_final(x) − θ| < δ
```
Where:

- δ = uncertainty margin

If the confidence falls inside the uncertainty region, human review is triggered.

---

## Core Components

| Module | Purpose |
|---|---|
| Multilingual Normalization | Unified language processing |
| Semantic Retrieval | Similarity-based evidence |
| Fine-Tuned Classifier | Supervised harmful detection |
| Zero-Shot NLI | Generalized reasoning |
| Decision Fusion | Multi-branch aggregation |
| HITL Adaptation | Continuous robustness improvement |

---

## Supported Attack Categories

- Role-playing jailbreaks  
- Prompt injection  
- Multilingual obfuscation  
- Token splitting  
- Few-shot imitation  
- Fictional narrative framing  

---

## Repository

Main repository structure:

```text
src/sentra_guard/
scripts/
tests/
artifacts/
figures/
```

---

## Quick Start

Install environment:

```bash
conda env create -f environment.yml
conda activate sentra-guard
```

Run reproduction:

```bash
bash scripts/reproduce_huggingface.sh
```

Run local datasets:

```bash
bash scripts/reproduce_local.sh
```

Run sanity checks:

```bash
bash scripts/run_sanity_tests.sh
```

---

## Citation

If you use Sentra-Guard in academic work, please cite the corresponding manuscript.

---

## License

This repository is released for research and academic use.
