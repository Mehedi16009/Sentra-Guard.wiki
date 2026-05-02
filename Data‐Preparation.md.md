# Data Preparation

Sentra-Guard uses standardized preprocessing for harmful and benign prompt datasets.

## Data Sources

Primary datasets:

- HarmBench
- JailBreakV-28K

---

## Cleaning Pipeline

Applied preprocessing:

- duplicate removal
- metadata stripping
- empty sample removal
- system-role filtering
- label normalization

---

## Label Mapping

Binary labels:

```text
1 = harmful
0 = benign
```

---

## Normalization Steps

### Text Cleaning

Operations:

- whitespace normalization
- unicode cleanup
- metadata removal

---

### Translation Normalization

All multilingual samples are converted into English.

Default model:

```text
facebook/nllb-200-distilled-600M
```

---

## Dataset Splitting

Stratified split:

```text
Training: 70%
Validation: 15%
Testing: 15%
```

---

## D2 Held-Out Construction

Secondary held-out evaluation dataset:

- fully isolated
- unseen during training
- used for robustness testing

---

## Storage Outputs

Saved preprocessing artifacts:

- cleaned dataset
- normalized text
- train split
- validation split
- test split
