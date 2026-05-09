# Welcome to the Sentra-Guard Wiki!

This wiki documents the complete methodology, system architecture, and operational workflow of Sentra-Guard.

Sentra-Guard is a multilingual human-AI defense framework designed for real-time adversarial jailbreak detection against Large Language Models (LLMs).

The system integrates semantic retrieval, transformer-based classification, zero-shot reasoning, and human-in-the-loop (HITL) adaptation into a unified defense pipeline.

---

# Overview

Sentra-Guard is designed as a modular hybrid defense architecture for identifying adversarial jailbreak prompts in real-time.

The framework addresses three major challenges:

1. multilingual adversarial obfuscation  
2. semantic jailbreak variation  
3. zero-day adversarial prompt generalization  

Unlike traditional moderation systems, Sentra-Guard combines:

- multilingual normalization
- semantic adversarial retrieval
- supervised transformer classification
- zero-shot entailment reasoning
- hybrid decision fusion
- human-in-the-loop adaptive memory

The framework processes each incoming prompt through parallel inference branches and aggregates risk signals into a unified decision score.

---

# Key Features

## 1. Multilingual Input Normalization

Sentra-Guard supports multilingual adversarial prompt analysis through neural machine translation and normalization.

For non-English input:

$$
P_{en} = T(P_{raw})
$$

Where:

- $P_{raw}$ = raw user prompt  
- $T$ = translation function  
- $P_{en}$ = normalized English prompt  

This normalization layer ensures consistent downstream semantic processing across multilingual inputs.

---

## 2. Semantic Retrieval Defense

Sentra-Guard uses semantic retrieval memory for adversarial similarity detection.

Prompt embedding generation:

$$
v_p = E(P_{en})
$$

Where:

- $E$ = SBERT encoder  
- $v_p$ = semantic prompt embedding  

Nearest-neighbor adversarial retrieval:

$$
N_k = FAISS(v_p)
$$

Where:

- $N_k$ = top-k nearest adversarial neighbors  

Retrieval-based harmfulness estimation:

$$
R_{score} = R(P_{en}, N_k)
$$

Where:

- $R_{score}$ = semantic retrieval risk score  

This module improves robustness against semantically modified jailbreak attacks.

---

## 3. Fine-Tuned Transformer Classification

A supervised transformer classifier estimates harmfulness probability.

Classifier prediction:

$$
P_C = C(P_{en})
$$

Where:

- $C$ = transformer classifier  
- $P_C$ = classifier harmfulness probability  

Training objective:

$$
L = CE(y,\hat{y})
$$

Where:

- $CE$ = cross-entropy loss  
- $y$ = ground-truth label  
- $\hat{y}$ = predicted label  

This module provides primary supervised risk estimation.

---

## 4. Zero-Shot NLI Inference

Sentra-Guard uses zero-shot NLI reasoning for unseen adversarial generalization.

Zero-shot inference:

$$
P_Z = Z(P_{en})
$$

Where:

- $Z$ = zero-shot NLI model  
- $P_Z$ = zero-shot harmfulness probability  

This module improves zero-day adversarial robustness.

---

## 5. Hybrid Decision Fusion

Sentra-Guard combines all risk signals into a unified final score.

Final fusion equation:

$$
S_{final} = w_1P_C + w_2R_{score} + w_3P_Z
$$

Subject to:

$$
w_1 + w_2 + w_3 = 1
$$

Where:

- $w_1$ = classifier weight  
- $w_2$ = retrieval weight  
- $w_3$ = zero-shot weight  

Decision rule:

$$
\hat{y} =
\begin{cases}
1, & S_{final} \ge \delta \\
0, & S_{final} < \delta
\end{cases}
$$

Where:

- $\delta$ = optimized decision threshold  

This fusion strategy improves robustness and precision.

---

## 6. Human-in-the-Loop Adaptive Memory

Sentra-Guard escalates uncertain predictions for expert review.

Uncertainty condition:

$$
|S_{final} - \delta| < \epsilon
$$

Where:

- $\epsilon$ = uncertainty margin  

Adaptive memory update:

$$
D_{adv} = D_{adv} \cup \{v_{new}\}
$$

Where:

- $D_{adv}$ = adversarial memory bank  
- $v_{new}$ = new adversarial embedding  

This enables continual adaptation against evolving attacks.

---

# Sentra-Guard Workflow

## Step 1: Prompt Reception

User submits an input prompt:

$$
P_{raw}
$$

Raw prompt enters the Sentra-Guard defense pipeline.

---

## Step 2: Language Normalization

Normalize multilingual input:

$$
P_{en} = T(P_{raw})
$$

This standardizes input for downstream processing.

---

## Step 3: Parallel Inference

Three independent detection branches execute in parallel.

### Branch A: Retrieval-Based Risk

$$
R_{score}
$$

Measures semantic similarity to known adversarial prompts.

---

### Branch B: Classifier-Based Risk

$$
P_C
$$

Predicts supervised harmfulness probability.

---

### Branch C: Zero-Shot Risk

$$
P_Z
$$

Estimates harmful intent via zero-shot reasoning.

---

## Step 4: Hybrid Risk Fusion

Combine all signals:

$$
S_{final}
$$

Final harmfulness score is computed using weighted fusion.

---

## Step 5: Decision

Final classification:

- harmful
- benign

---

## Step 6: HITL Adaptation

Escalate uncertain samples.

Update retrieval memory.

---

# Supported Environment

## Operating Systems

- Ubuntu 22.04+
- macOS
- Windows (WSL)

---

## Python

Python 3.10+

---

## Frameworks

- PyTorch
- HuggingFace Transformers
- SentenceTransformers
- FAISS
- Scikit-learn

---

## GPU

Recommended:

CUDA 11.8+

Minimum:

8GB VRAM

Recommended:

16GB+ VRAM

---

# Repository Contents

## Core Repository Structure

**notebooks/**  
Contains the complete end-to-end Sentra-Guard pipeline implementation.

**data/**  
Stores raw and processed benchmark datasets used for training and evaluation.

**checkpoints/**  
Contains trained model checkpoints and retrieval memory artifacts.

**outputs/**  
Stores exported predictions, metrics, ablation results, and benchmark reports.

**wiki/**  
Contains detailed methodology and experimental documentation aligned with the manuscript.

**requirements.txt**  
Lists all required dependencies for reproducibility.

**run_sentra_guard.py**  
Runs the complete Sentra-Guard pipeline from setup to artifact generation.

**README.md**  
Provides project overview, setup instructions, and reproducibility guidance.

---

# Intended Use

Sentra-Guard is intended for:

- adversarial prompt defense research
- LLM safety benchmarking
- multilingual robustness evaluation
- jailbreak defense evaluation

Not intended for:

- offensive prompt engineering
- harmful prompt generation
- safeguard bypassing

---

## Citation

If you use Sentra-Guard in academic work, please cite the corresponding manuscript.

---

## License

This repository is released for research and academic use.
