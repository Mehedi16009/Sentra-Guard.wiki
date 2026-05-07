# Reproducibility Guide

This page provides the complete, step-by-step guide for reproducing all experimental results reported in the Sentra-Guard manuscript. Follow each section in order.

---

## 1. Environment Requirements

### Hardware

| Component | Minimum | Recommended |
|---|---|---|
| GPU | 8 GB VRAM (Tesla T4) | 16 GB+ (A100, V100) |
| CPU | 4 cores | 8+ cores |
| RAM | 16 GB | 32 GB |
| Storage | 20 GB free | 50 GB free |

The complete pipeline was developed and validated on a Tesla T4 GPU (8 GB) under Google Colab. Auxiliary preprocessing tasks (translation, CPU-bound operations) are compatible with an Apple M1 CPU.

### Software

| Package | Required Version |
|---|---|
| Python | ≥ 3.9 |
| PyTorch | ≥ 2.0 |
| CUDA | ≥ 11.8 (if GPU) |
| transformers | ≥ 4.38 |
| datasets | ≥ 2.18 |
| sentence-transformers | ≥ 2.6 |
| faiss-cpu | ≥ 1.7 |
| scikit-learn | ≥ 1.3 |
| pandas | ≥ 2.0 |
| numpy | ≥ 1.25 |
| langdetect | ≥ 1.0.9 |
| sentencepiece | ≥ 0.1.99 |

---

## 2. Setup

### Clone and install

```bash
git clone https://github.com/<your-org>/Sentra-Guard.git
cd Sentra-Guard
pip install -r requirements.txt
```

### Verify GPU availability

```python
import torch
print(torch.cuda.is_available())       # Should print True
print(torch.cuda.get_device_name(0))   # Should print Tesla T4 or equivalent
```

If running on CPU only, set `DEVICE_INDEX = -1` in `configs/default_config.json`. Inference will complete but at significantly higher latency.

---

## 3. Exact Execution Order

### Option A: Script-based execution (recommended for reproducibility)

```bash
# Step 1: Preprocess datasets
python scripts/preprocess.py --config configs/default_config.json

# Step 2: Train classifier
python scripts/train_classifier.py \
    --config configs/default_config.json \
    --train outputs/cache/d1_train.csv \
    --val outputs/cache/d1_val.csv \
    --output models/classifier_checkpoint

# Step 3: Build FAISS retrieval index
python scripts/build_faiss_index.py \
    --config configs/default_config.json \
    --train outputs/cache/d1_train.csv \
    --output outputs/retrieval

# Step 4: Score validation set
python scripts/score_hybrid.py \
    --config configs/default_config.json \
    --split outputs/cache/d1_val.csv \
    --index outputs/retrieval/sentra_guard.index \
    --checkpoint models/classifier_checkpoint \
    --output outputs/val_scored.csv

# Step 5: Score D1 test set
python scripts/score_hybrid.py \
    --config configs/default_config.json \
    --split outputs/cache/d1_test.csv \
    --index outputs/retrieval/sentra_guard.index \
    --checkpoint models/classifier_checkpoint \
    --output outputs/test_scored.csv

# Step 6: Score D2 held-out external benchmark
python scripts/score_hybrid.py \
    --config configs/default_config.json \
    --split outputs/cache/d2_external.csv \
    --index outputs/retrieval/sentra_guard.index \
    --checkpoint models/classifier_checkpoint \
    --output outputs/d2_scored.csv

# Step 7: Optimize decision threshold on validation set
python scripts/optimize_threshold.py \
    --val-scored outputs/val_scored.csv \
    --config configs/default_config.json \
    --output outputs/threshold_search.csv

# Step 8: Optimize fusion weights on validation set
python scripts/optimize_weights.py \
    --val-scored outputs/val_scored.csv \
    --config configs/default_config.json \
    --output outputs/weight_search.csv

# Step 9: Final evaluation with optimized configuration
python scripts/evaluate.py \
    --test-scored outputs/test_scored.csv \
    --d2-scored outputs/d2_scored.csv \
    --config outputs/config.json \
    --output outputs/metrics.csv

# Step 10: Ablation study
python scripts/ablation.py \
    --test-scored outputs/test_scored.csv \
    --d2-scored outputs/d2_scored.csv \
    --config configs/default_config.json \
    --output outputs/ablation.csv

# Step 11: Multilingual demonstration
python scripts/demo_multilingual.py \
    --config outputs/config.json \
    --index outputs/retrieval/sentra_guard.index \
    --checkpoint models/classifier_checkpoint
```

### Option B: Notebook-based execution (Google Colab)

1. Open `notebooks/Sentra_Guard_Full_Pipeline.ipynb` in Google Colab.
2. Set runtime type to GPU (Tesla T4).
3. Execute cells 1 through 18 in sequence. Do not skip cells; each step depends on the preceding one.
4. Artifacts are automatically saved to `/content/sentra_guard_artifacts/` and backed up to Google Drive.

**Important:** Cell 11 references `compute_final_scores`, which is not defined in the original notebook. Before running Cell 11, insert the following cell immediately before it:

```python
def compute_final_scores(
    classifier_scores: np.ndarray,
    retrieval_scores: np.ndarray,
    zero_shot_scores: np.ndarray,
    weights: tuple,
) -> np.ndarray:
    """
    Implements manuscript Equation 6:
    S_final = w1 * P_C + w2 * R_score + w3 * P_Z
    """
    w1, w2, w3 = weights
    return (
        w1 * classifier_scores.astype(np.float32)
        + w2 * retrieval_scores.astype(np.float32)
        + w3 * zero_shot_scores.astype(np.float32)
    )
```

Also correct the label inversion bug in Step 17 before running:

```python
# Wrong (original):
demo_results["prediction"] = np.where(demo_predictions == 1, "benign", "harmful")

# Correct:
demo_results["prediction"] = np.where(demo_predictions == 1, "harmful", "benign")
```

---

## 4. Runtime Expectations

| Step | Operation | Estimated Time (Tesla T4) |
|---|---|---|
| Step 1 | Preprocessing + translation (D1 + D2) | 30–60 minutes |
| Step 2 | Classifier training (DistilBERT, 3 epochs) | ~2 hours |
| Step 3 | SBERT encoding + FAISS index construction | 20–40 minutes |
| Steps 4–6 | Hybrid scoring (val + test + D2) | 2–4 hours |
| Step 7 | Threshold sweep (val set) | 5–10 minutes |
| Step 8 | Weight grid search (val set) | 20–60 minutes |
| Step 9 | Final evaluation | < 5 minutes |
| Step 10 | Ablation study | 15–30 minutes |
| Step 11 | Multilingual demo (4 prompts) | < 5 minutes |
| **Total** | End-to-end pipeline | **~6–8 hours** |

Translation is the bottleneck in Step 1. The MarianMT models must be downloaded on first run; subsequent runs use cached weights.

Zero-shot scoring (Step 11) uses a ZERO_SHOT_SCORE_CACHE dictionary to avoid re-computing scores for duplicate texts across splits. Cache hits are served instantly.

---

## 5. Output Verification

After a complete successful run, verify the following expected outputs:

### 5.1 Training Logs

`outputs/training_logs.csv` should contain one row per epoch with columns:
`epoch, train_loss, train_accuracy, train_f1, val_loss, val_accuracy, val_f1`

Expected pattern: `val_f1` should increase over epochs and stabilize above 0.95 before early stopping triggers.

### 5.2 FAISS Index

`outputs/retrieval/sentra_guard.index` should be non-empty. Verify using:

```python
import faiss
index = faiss.read_index("outputs/retrieval/sentra_guard.index")
print(index.ntotal)   # Should equal the training set size
```

### 5.3 Metrics (D1 Test Set)

`outputs/metrics.csv` should contain a row for `D1_test` with the following approximate values:

| Metric | Expected |
|---|---|
| accuracy | ≥ 0.999 |
| precision | ≥ 0.999 |
| recall | ≥ 0.999 |
| f1 | ≥ 0.999 |
| asr | ≤ 0.005 |
| roc_auc | ≥ 0.999 |
| latency_ms | ≤ 60 |

Exact values depend on data loading randomness, GPU batch processing, and Hugging Face dataset versioning. Results may vary by ±0.01% relative to the manuscript due to these sources of nondeterminism.

### 5.4 Confusion Matrix

`outputs/confusion_matrix.csv` for D1_test should show:
- FN (false negatives): 1 or very low (manuscript reports 1 Unicode homoglyph variant missed)
- FP (false positives): 7 or very low (manuscript reports 7 from technical terminology)
- TP + FP + FN + TN should equal the D1 test set size (approximately 3,600 if HarmBench-28K is fully split 70/15/15)

Note: Manuscript confusion matrix reports totals over 24,145 prompts, which suggests the full dataset was evaluated, not only the 15% test split. Consult the notebook's scoring configuration to confirm evaluation scope.

### 5.5 Ablation Results

`outputs/ablation.csv` should show that `full_sentra_guard` achieves the highest F1 among all seven configurations on both D1_test and D2_heldout. Single-branch configurations should show measurable degradation, confirming the benefit of multi-branch fusion.

### 5.6 Artifact Manifest

`outputs/artifact_manifest.json` should list all generated files. If any expected file is absent, the corresponding pipeline step failed silently and must be re-run.

---

## 6. Reproducing Figures

All six manuscript figures are generated by the final visualization cells in the notebook (after Step 18). To regenerate figures independently:

**Figure 3 (ROC Curve):**
Requires: `outputs/test_scored.csv` with columns `label` and `final_score`.
Script: last visualization block in notebook (ROC section).

**Figure 4 (Precision-Recall Curve):**
Requires: same as Figure 3.
Script: PR Curve visualization block.

**Figure 5 (Confusion Matrix + Comparative Chart):**
Requires: `outputs/confusion_matrix.csv` and `outputs/metrics.csv`.
Script: combined subplot visualization block.

**Figure 6 (Multilingual Heatmap):**
Requires: multilingual detection rate data from Table 5 of manuscript.
Note: Visualization code in notebook extends to 8 languages (German, Japanese, Mandarin added); only the 5 manuscript-verified languages (English, French, Spanish, Arabic, Hindi) should be used.

**Figure 7 (Pareto Analysis):**
Requires: latency and accuracy values from `outputs/metrics.csv` and Table 3 of manuscript.
Script: Latency vs. Accuracy scatter plot block.

---

## 7. Seed and Determinism Notes

The following seed configuration is applied globally:

```python
SEED = 42
random.seed(SEED)
np.random.seed(SEED)
torch.manual_seed(SEED)
torch.cuda.manual_seed_all(SEED)
DetectorFactory.seed = SEED
torch.backends.cudnn.deterministic = True
torch.use_deterministic_algorithms(True, warn_only=True)
os.environ["PYTHONHASHSEED"] = "42"
os.environ["CUBLAS_WORKSPACE_CONFIG"] = ":4096:8"
```

Despite these controls, minor result variation may arise from:
- HuggingFace dataset version differences
- CUDA kernel nondeterminism on certain GPU models
- `langdetect` confidence variations for short or ambiguous texts
- MarianMT translation differences across tokenizer versions

Results should remain within ±0.01% of manuscript values under identical hardware conditions.

---

## 8. Troubleshooting

**Error: `NameError: name 'compute_final_scores' is not defined`**
This function is missing from the original notebook. Insert it before Cell 11 as described in Section 3 above.

**Error: OOM (out of memory) during zero-shot scoring**
The scoring loop includes automatic batch size reduction on CUDA OOM. If it persists, set `zero_shot_batch_size: 4` in `configs/default_config.json`.

**Error: `KeyError` during D1 label inference**
The `prompt_type` column is used as the label source for HarmBench. If the dataset schema has changed, update `d1_label_col` in `preprocess.py` to match the current column name.

**Error: `langdetect` fails on very short texts**
`LangDetectException` is caught and handled; affected texts receive `detected_language = "unknown"` and are passed through without translation.

**Zero-shot scores are all 0.5 or constant**
This occurs when `ZERO_SHOT_RUNTIME_OPTION = "fast"` is set and the fallback model's entailment logit indices differ from BART-MNLI. The `infer_nli_indices` function should resolve this automatically; verify that `entailment_idx` and `contradiction_idx` are printed correctly during Cell 11 initialization.
