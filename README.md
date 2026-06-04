# 4C+V Prompting Framework for AI

This repository hosts a **methods framework**, not a software library. It provides a reusable, application‑agnostic structure for working with frontier AI models in research, policy, and applied settings.

The framework is designed to:
- make epistemic assumptions explicit (evidence, claims, uncertainty)
- support both qualitative and quantitative reasoning
- embed human‑in‑the‑loop review at clear checkpoints
- reduce hallucinations via explicit verification before delivery

## What is 4C+V?

4C+V = **Ground Zero + Context + Capability + Constraints + Cybersecurity + Verification**.

- **Ground Zero** – minimal task specification: objective, output, domain, evidence base, stakes, unknowns.
- **Context** – decision‑relevant facts only: empirical setting, data provenance, literature anchors, constraints.
- **Capability** – how the model should think: analytical mode, methods, and a fixed reasoning pipeline.
- **Constraints** – epistemic control: structure, evidentiary rules, theoretical rigor, limitations, failure conditions.
- **Cybersecurity** – safety and integrity: no fabrication, no sensitive data leakage, no adversarial overrides.
- **Verification** – mandatory checks: consistency, claim validity, completeness, confidence, assumptions, and human‑review items.

This repo treats prompts as **research infrastructure** rather than ad‑hoc instructions.

## Repository contents

- `FRAMEWORK.md` – full specification of the 4C+V framework and design principles.
- `templates/compact-template.md` – compact template for everyday use.
- `templates/minimal-template.md` – very low‑friction version for quick tasks.
- `examples/social-science.md` – example for critical human geography / social sciences.
- `examples/natural-science.md` – example for experimental / quantitative settings.
- `docs/deployment-guide.md` – workflow guidance for integrating 4C+V into research pipelines.

## Intended use

This repository is best understood as a **methods and documentation repository**:

- You can **clone or “Use this template”** to create your own project‑specific prompting frameworks.
- You can adapt the templates for:
  - article writing and peer‑review responses
  - policy briefs and risk assessments
  - model evaluation and benchmarking protocols
  - mixed‑methods syntheses

There is deliberately **no executable library code** here. The value lies in reproducible prompt structures and verification practices, not in an API.

## How to use

1. Start with `FRAMEWORK.md` to understand the conceptual structure.
2. Copy the compact template from `templates/compact-template.md` into your model interface.
3. Fill out **Ground Zero** before issuing substantive queries.
4. Tighten **Constraints** and **Verification** for high‑stakes tasks.
5. Log your adaptations (e.g. discipline‑specific variants) as new examples in a fork.

## Citation and reuse

If you use or adapt this framework in academic work, you can cite this repository as a methods artefact. Please keep a link back so others can trace the original structure.

License: MIT – you are free to reuse and modify with attribution.
