# Limitations and Ethics

## Current Limitations

Sentra-Guard has several limitations.

---

## Unicode Homoglyph Attacks

Adversarial unicode substitutions may evade detection.

Example:

- visually identical characters
- hidden substitutions

---

## Translation Errors

Low-resource language translation may introduce semantic drift.

Impact:

- retrieval degradation
- classifier uncertainty

---

## Static Threshold Sensitivity

Fixed thresholds may not generalize across all domains.

Potential issue:

- false positives
- false negatives

---

## Text-Only Scope

Current system only supports text prompts.

Not supported:

- image prompts
- audio prompts
- multimodal inputs

---

## No Generation-Time Monitoring

Detection occurs before generation.

Not supported:

- streaming output inspection
- token-level generation monitoring

---

# Ethical Scope

Sentra-Guard is intended for defensive security research.

Primary goals:

- harmful prompt detection
- attack mitigation
- robustness improvement

---

## Repository Safety Policy

This repository excludes:

- exploit-ready harmful generations
- offensive deployment tooling
- harmful automation workflows

---

## Responsible Use

Users should:

- evaluate responsibly
- avoid misuse
- comply with platform safety policies
