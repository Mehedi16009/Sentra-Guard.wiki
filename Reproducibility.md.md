# Reproducibility

Sentra-Guard is designed for reproducible experimentation.

## Fixed Random Seed

Global seed:

```text
42
```

Used for:

- Python
- NumPy
- PyTorch

---

## Deterministic Execution

Enabled settings:

- deterministic CUDA
- deterministic PyTorch

---

## Saved Artifacts

Outputs saved under:

```text
artifacts/
```

Contents:

- checkpoints
- metrics
- predictions
- logs
- config files

---

## Cached Outputs

Cached preprocessing:

```text
artifacts/cache/
```

Benefits:

- faster reruns
- consistent splits

---

## Reproduction Commands

### Hugging Face Pipeline

```bash
bash scripts/reproduce_huggingface.sh
```

---

### Local Dataset Pipeline

```bash
bash scripts/reproduce_local.sh
```

---

### Sanity Tests

```bash
bash scripts/run_sanity_tests.sh
```

---

## Recommended Hardware

Minimum:

- NVIDIA Tesla T4

Recommended:

- NVIDIA A100
