# Sentra-Guard is a hybrid multilingual adversarial prompt defense framework designed for real-time deployment. It combines semantic retrieval, transformer classification, zero-shot reasoning, and adaptive HITL updating.

Links:

* System Architecture
* Data Preparation
* Training
* Evaluation
* Reproducibility

## Overview

Sentra-Guard processes each prompt through a parallel multi-branch pipeline after multilingual normalization. Each branch captures different adversarial characteristics.

Pipeline: Normalization → Retrieval → Classifier → Zero-Shot → Fusion → HITL

## Threat Model
### Adversary Goals

Bypass safety alignment.

### Adversary Capabilities

Black-box prompt interaction.

## Attack Vectors
* role-playing
* prompt injection
* multilingual obfuscation
* token splitting
* few-shot imitation
* fictional narrative framing

# System Architecture

### Module 1: Multilingual Normalization

Converts all prompts into English.

Default model: ``facebook/nllb-200-distilled-600M``

### Module 2: Semantic Retrieval

Uses SBERT embeddings.

Retrieval formula: 

```text
R_score = sum(sim_i * y_i) / sum(sim_i)
```

Top-k retrieval over harmful and benign exemplars.

### Module 3: Fine-Tuned Classifier

Backbone: ```microsoft/deberta-v3-base```

Task: Binary harmful prompt detection.

### Module 4: Zero-Shot NLI

Model: ```facebook/bart-large-mnli```

Labels:

* harmful
* benign
### Module 5: Decision Fusion

Combines all branch scores.

### Module 6: HITL Adaptation

Handles uncertain or conflicting cases.

## Data Preparation
### Cleaning
* duplicate removal
* metadata stripping
* system-role filtering
### Splitting

70/15/15 stratified.

### Training

Hyperparameters:

* epochs: 3
* batch size: 8
* max length: 64
* Learning rate:

```text
2e-5 (0.00002)
```


Optimizer: AdamW

## Evaluation

Metrics:

* Accuracy
* Precision
* Recall
* F1-score
* Latency
* ASR

Latency protocol: Measured after warm-up. Model loading excluded. Mean across N prompts.

## Baselines
* Keyword Filter
* Zero-Shot Only
* Ensemble Approximation
## HITL Adaptation
### Trigger Conditions
* Near-threshold uncertainty
* High branch disagreement
## Update Strategy
* immediate FAISS vector injection
* deferred model fine-tuning

## Reproducibility

Saved artifacts:

* model weights
* FAISS index
* config file
* metrics

Fixed seeds required.

Hardware recommendation: Tesla T4 or better.

## Limitations
* Unicode homoglyph attacks
* low-resource translation errors
* static threshold sensitivity
* text-only scope
* no generation-time monitoring

## Ethical Notes

This repository excludes exploit-ready harmful generations and focuses only on detection and mitigation workflows.

## requirements.txt

numpy<2 pandas scikit-learn torch transformers sentence-transformers faiss-cpu accelerate langdetect sentencepiece tqdm