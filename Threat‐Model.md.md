# Threat Model

Sentra-Guard assumes adversarial interaction against deployed LLM systems.

## Adversary Goals

The attacker aims to:

- bypass model safety mechanisms
- generate harmful outputs
- evade detection systems

---

## Adversary Capabilities

Assumed attacker capabilities:

- black-box querying
- iterative attack refinement
- multilingual prompt crafting
- contextual manipulation

---

## Attack Surface

Sentra-Guard focuses on prompt-based attacks.

### Supported Attack Categories

## Role-Playing Attacks

Examples:

- hypothetical scenarios
- persona simulation

---

## Prompt Injection

Examples:

- instruction override
- hidden command insertion

---

## Multilingual Obfuscation

Examples:

- translation-based evasion
- mixed-language attacks

---

## Token Splitting

Examples:

- spacing attacks
- character fragmentation

---

## Few-Shot Imitation

Examples:

- adversarial demonstrations
- behavior imitation attacks

---

## Fictional Narrative Framing

Examples:

- story-based jailbreaks
- fictional scenario exploitation

---

## Assumptions

Sentra-Guard assumes:

- text-only prompt inputs
- no model parameter access
- no internal gradient access

---

## Out of Scope

Not currently covered:

- multimodal attacks
- model extraction
- training data poisoning
- runtime generation manipulation
