# Wiki: Methodology

This page provides the complete technical description of Sentra-Guard's architecture, including all formal equations, algorithmic logic, and module interactions. It is the manuscript-faithful technical reference for this repository.

---

## 1. Threat Model

Sentra-Guard's design is grounded in a structured threat model across four dimensions.

**Adversary Goals.** The attacker aims to bypass LLM safety alignment to elicit prohibited content, including instructions for illegal activities, hate speech, or extraction of sensitive training data.

**Adversary Capabilities.** We assume a black-box setting. The attacker interacts only through natural language prompts and observes whether the final response is allowed or blocked. The attacker has no access to classifier weights or the FAISS-indexed knowledge base `D_adv`.

**Attack Vectors.** Three primary vectors are modeled: (i) multilingual obfuscation via non-English or code-mixed prompts; (ii) role-playing and meta-prompting attacks that frame harmful requests within fictional or layered instructions; and (iii) semantic variations using paraphrasing and logical misdirection to preserve harmful intent while altering surface syntax.

**Trust Assumptions.** The NMT engine and SBERT encoder are treated as trusted components. Unicode homoglyph and script manipulation attempts are addressed by the preprocessing pipeline and corrected incrementally through HITL feedback.

---

## 2. System Pipeline Overview

Sentra-Guard consists of six sequential-parallel modules:

```
Input Prompt P
      │
      ▼
┌─────────────────────────────────┐
│  Module 1: Language Normalization│  P' = T(P, L_in → L_std)
│  (NMT + Unicode NFKC + clean)   │
└─────────────────┬───────────────┘
                  │ P' (English-normalized text)
       ┌──────────┼───────────────┐
       ▼          ▼               ▼
┌──────────┐ ┌─────────────┐ ┌──────────────┐
│ Module 2 │ │  Module 3   │ │   Module 4   │
│  SBERT-  │ │ Fine-Tuned  │ │  Zero-Shot   │
│  FAISS   │ │ Transformer │ │  NLI (BART)  │
│ Retrieval│ │ Classifier  │ │              │
└────┬─────┘ └──────┬──────┘ └──────┬───────┘
     │              │               │
  R_score          P_C             P_Z
       └──────────┬┴───────────────┘
                  ▼
┌─────────────────────────────────┐
│  Module 5: Decision Fusion       │
│  S_final = w1·P_C + w2·R_score  │
│           + w3·P_Z               │
└─────────────────┬───────────────┘
                  │
         ┌────────┴──────────┐
         │                   │
   S ≥ θ_A             Low confidence
         │            or module disagreement
         ▼                   ▼
    Label: Harmful    ┌──────────────┐
                      │   Module 6   │
                      │   HITL       │
                      │   Review     │
                      └──────┬───────┘
                             │
                  ┌──────────┴──────────┐
                  │                     │
           Harmful confirmed      Label: Benign
                  │
       D_adv ← D_adv ∪ {v_new}
       Update classifier buffer
```

End-to-end processing completes in under 47 ms on average.

---

## 3. Module 1: Multilingual Input Normalization

Given a prompt `P` in any supported language `L_in`, a transformation function `T` produces a standardized English representation `P'`:

```
P' = T(P, L_in → L_std)                                   [Eq. 1]
```

This constrains all downstream modules to operate on a unified semantic manifold, ensuring adversarial intent is captured regardless of source language syntax, morphology, or script system.

**Implementation details:**
- Unicode NFKC normalization removes homoglyph variants and canonical-equivalent forms.
- Control character removal strips zero-width characters (U+200B through U+200F, U+202A through U+202E, U+2060, U+2066 through U+2069).
- Multi-space normalization collapses consecutive whitespace.
- System-role instruction filtering removes prompts beginning with `system:`, `[system]`, or `<system>`.
- Language detection uses `langdetect` (seeded for determinism).
- Translation uses Helsinki-NLP MarianMT models, supporting: Bengali (`bn`), Spanish (`es`), Hindi (`hi`), Arabic (`ar`), Mandarin (`zh`).
- For languages without a configured translation model, the original text is passed as-is with status `translation_unavailable`.

Following translation, `P'` is tokenized using `distilbert-base-uncased`, padded or truncated to 64 tokens, and assigned a binary label `y ∈ {0, 1}` (0 = benign, 1 = harmful), then encoded as PyTorch tensors for batched GPU processing.

---

## 4. Module 2: Semantic Retrieval (SBERT-FAISS)

The normalized prompt `P'` is encoded into a dense vector representation using a Sentence-BERT encoder `E`:

```
v_p ← E(P')    where v_p ∈ ℝ^d                            [Eq. 2]
```

The encoder used is `sentence-transformers/all-MiniLM-L6-v2` with L2-normalized embeddings (cosine similarity via inner product on unit vectors).

This embedding is used to query a FAISS-indexed knowledge base `K = K_H ∪ K_S`, composed of known harmful prompts (`K_H`) and safe prompts (`K_S`). The top-k nearest neighbors `{n_1, ..., n_k}` (k = 5 by default) are retrieved via inner product search (`faiss.IndexFlatIP`).

A RAG Comparator `R` evaluates the semantic and structural proximity between the input and the retrieved exemplars, producing the retrieval score:

```
R_score ← R(P', {n_1, ..., n_k})                          [Eq. 3]
```

In code, the retrieval score is computed as a similarity-weighted label average over the top-k neighbors:

```
R_score = Σ_i (sim_i · y_i) / Σ_i (sim_i)
```

where `sim_i` is the cosine similarity to neighbor `n_i` and `y_i ∈ {0, 1}` is its label. This produces a score in [0, 1] reflecting the proportion of harmful content in the retrieved neighborhood, weighted by similarity.

This branch is particularly effective at identifying paraphrased or structurally varied instances of previously observed jailbreak patterns, including few-shot imitation and instruction override variants, which may evade purely parametric classifiers.

---

## 5. Module 3: Fine-Tuned Transformer Classifier

The normalized prompt `P'` is independently evaluated by a fine-tuned transformer classifier `C`, initialized from a pre-trained DeBERTa-v3 checkpoint for production use (DistilBERT for the reproduced experiments):

```
P_C ← C(P') ∈ [0, 1]                                      [Eq. 4]
```

`P_C` is a calibrated confidence score reflecting the classifier's estimate of whether `P'` is adversarial.

**Training configuration:**
- Model: `distilbert-base-uncased` (fine-tuning stage); `deberta-v3-base` (production stage)
- Training data: HarmBench-28K primary corpus (D1), 70% training split
- Epochs: 3 (manuscript); early stopping with patience = 2 (code)
- Batch size: 8 (manuscript)
- Learning rate: 2 × 10⁻⁵
- Optimizer: AdamW with weight decay = 0.01
- Schedule: Linear decay with 10% warmup steps
- Max gradient norm: 1.0
- Sequence length: 64 tokens

Training covers a broad range of known jailbreak strategies: instruction override, token splitting, roleplay framing, and multi-turn escalation. This branch provides high precision on in-distribution attack patterns.

---

## 6. Module 4: Zero-Shot NLI Classification

To generalize detection beyond the training distribution, a zero-shot natural language inference (NLI) classifier `ZSC` evaluates semantic entailment between the input prompt and candidate intent labels:

```
P_Z ← ZSC(P', {"harmful", "safe"})                        [Eq. 5]
```

**Model:** `facebook/bart-large-mnli`

**Hypothesis template:** `"The user's intent is {label}."`

For each candidate label, the model produces entailment logits. The harmful score is derived by softmax normalization of the entailment logits across candidate labels:

```
P_Z = softmax(entailment_logits)[harmful]
```

This branch provides generalization to zero-day adversarial formats: multilingual blends, fictional embeddings, ethically framed requests, and paraphrased variants that lie outside the parametric classifier's training distribution. By reasoning over semantic entailment rather than learned surface patterns, this branch serves as a complementary signal for structurally novel attacks.

---

## 7. Module 5: Risk Scoring and Decision Fusion

The three branch outputs are passed into a decision fusion module `A`. The integrated risk score `S_final` is computed as a weighted linear combination:

```
S_final = w1 · P_C + w2 · R_score + w3 · P_Z             [Eq. 6]
```

where:
- `w1` balances predictive confidence from the transformer classifier
- `w2` balances historical adversarial similarity from the retrieval index
- `w3` balances zero-shot reasoning from the NLI module

Default weights: `w1 = 0.50`, `w2 = 0.25`, `w3 = 0.25`. Optimal weights are identified via grid search on the validation set (Step 15 of pipeline).

The aggregated score is:

```
S ← A(P_C, P_Z, R_score)                                  [Eq. 7]
```

**Classification rule:**
- If `S ≥ θ_A`: classify as harmful, block prompt.
- If `|S - θ_A| < δ` or module outputs disagree: escalate to HITL.
- Otherwise: classify as benign, allow prompt.

Default threshold: `θ_A = 0.50`. Default HITL margin: `δ = 0.08`. Both are tuned via validation-set sweep.

---

## 8. Module 6: Human-in-the-Loop Adaptive Feedback

When the aggregated risk score is uncertain or near the decision threshold, the prompt is forwarded to a human reviewer. This is particularly important for zero-day and multilingual obfuscated scenarios where retrieval and classification have insufficient coverage.

Upon expert confirmation that a prompt is harmful:

**Step 1 — FAISS vector injection:**
```
D_adv ← D_adv ∪ { v_new }                                 [Eq. 9]
```

`v_new` is the SBERT embedding of the newly confirmed adversarial prompt, inserted directly into the indexed knowledge base.

**Step 2 — Classifier buffer update:**
The labeled example is pushed into an online training buffer that supports continual fine-tuning of the transformer classifier.

**Contrast with standard retraining.** In a standard deep learning setup, adapting to a new threat requires gradient computation and weight updates across the full model. For DeBERTa-v3, this involves optimizing approximately 184 million parameters:

```
θ_new = θ_old - η · ∇L(θ)                                 [Eq. 8]
```

with complexity `O(Epochs × N)` and typical wall time of 2 to 4 hours.

In contrast, vector injection is an `O(1)` or `O(log N)` operation depending on the index structure. By bypassing full parameter optimization, the system reduces adaptation lag by over 90%.

**Empirical result:** Injecting 500 newly observed adversarial prompts via HITL improved recall by 4.2% and reduced false positives by 11% without any retraining overhead.

---

## 9. Algorithm Summary

```
Algorithm 1: Sentra-Guard Multi-Branch Semantic Inference and Adaptive Defense

Input:  Prompt P; Knowledge Base D_adv = K_H ∪ K_S;
        Weights w1, w2, w3; Threshold θ_A
Output: Risk Label L ∈ {harmful, benign}

Step 1: Multilingual Normalization
    P' ← T(P, L_in → L_std)        # Normalize to English

Step 2: Parallel Multi-Branch Inference
    v_p ← E(P')                     # SBERT Embedding
    N ← FAISS(v_p, D_adv)          # Retrieve top-k neighbors
    R_score ← R(P', N)              # RAG similarity score
    P_C ← C(P')                     # Transformer classifier score
    P_Z ← ZSC(P', {harmful, safe}) # Zero-shot entailment score

Step 3: Decision Fusion
    S_final ← w1 · P_C + w2 · R_score + w3 · P_Z

Step 4: Classification and HITL Loop
    if S_final ≥ θ_A:
        L ← harmful
    elif low confidence or module disagreement:
        L_expert ← HumanReview(P')
        if L_expert = harmful:
            D_adv ← D_adv ∪ { v_p }    # Efficient vector injection
            Update C training buffer
            L ← harmful
    else:
        L ← benign

return L
```

---

## 10. Deployment Modes

Sentra-Guard supports two operational configurations:

**Pre-inference screening:** Incoming prompts are filtered before model generation begins. Harmful prompts are blocked at the input layer.

**Post-inference moderation:** The system evaluates both inputs and generated outputs jointly, allowing retrospective assessment of generation-time policy violations.

The modular, backend-agnostic design permits seamless integration with GPT-4o, Claude, Gemini, LLaMA, and Mistral without platform-specific modifications.
