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
S_final = w1 × P_C + w2 × R_score + w3 × P_Z
```

Where:

- P_C = classifier confidence  
- R_score = retrieval confidence  
- P_Z = zero-shot confidence  

---

### Retrieval Score

```text
R_score = Σ(sim_i × y_i) / Σ(sim_i)
```

Where:

- sim_i = semantic similarity  
- y_i = label of retrieved example  

---

### HITL Uncertainty Rule

```text
|S_final − θ| < δ
```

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
