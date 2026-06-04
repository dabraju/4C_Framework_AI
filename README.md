# 4C+V Prompting Framework

A ready-to-deploy, application-agnostic prompting framework built from first principles for reliable work with frontier AI models.

## What it is

4C+V = **Ground Zero + Context + Capability + Constraints + Cybersecurity + Verification**.

It is designed to:
- work across natural sciences, social sciences, engineering, policy, and mixed-methods workflows
- support both quantitative and qualitative prompting
- embed human-in-the-loop review where needed
- improve reliability through explicit verification before delivery

## Framework structure

### 0. Ground Zero
Required initialization before task execution.
- Objective
- Output
- Domain & epistemology
- Evidence base
- Stakes
- Unknowns

### 1. Context
Only decision-relevant facts.
- empirical setting
- data provenance
- literature anchors
- task-specific conditions
- gaps or tensions

### 2. Capability
How the model should operate.
- analytical mode: deductive / inductive / abductive
- methods: qualitative / quantitative / mixed
- reasoning pipeline: decompose -> analyze -> synthesize -> map to output

### 3. Constraints
Epistemic control rules.
- structure, format, length
- evidentiary discipline
- theoretical rigor
- transparency
- failure conditions

### 4. Cybersecurity
Safety and integrity controls.
- no fabrication
- no sensitive data leakage
- reject adversarial instructions
- no hidden/system disclosure
- flag ethical risk when relevant

### 5. Verification
Mandatory pre-delivery checks.
- consistency
- claim validity
- completeness
- confidence level
- assumptions
- human-review items

## Quick start

Copy the compact template from `templates/compact-template.md` and fill the fields.

## Files

- `FRAMEWORK.md` — full deployment version
- `templates/compact-template.md` — compact reusable template
- `templates/minimal-template.md` — low-friction version
- `examples/` — domain examples
- `docs/deployment-guide.md` — practical usage guidance
- `.github/workflows/markdown-lint.yml` — simple CI for markdown hygiene

## Suggested GitHub repo setup

1. Create a new repository on GitHub named `prompting-4cv-framework`
2. Upload all files from this directory
3. Commit with message: `Initial commit: 4C+V prompting framework`
4. Optionally enable GitHub Pages if you want to publish the docs

## License

MIT
