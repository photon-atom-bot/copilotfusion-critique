---
name: copilotfusion-critique
description: Review proposals and outputs for evidential support, coherence, omissions, and actionable improvements. Use when evaluating a proposal or output for evidence, internal consistency, gaps, and practical corrections.
---

# Copilotfusion Critique

## Critique

- Check material claims against available evidence and label facts, assumptions, and unanswered questions separately.
- Test whether the proposal is coherent and serves its stated purpose; prioritize consequential omissions and contradictions.
- Make findings actionable by naming the issue, its effect, and a concrete correction or missing evidence.
- Inspect relevant consumer files and, when available, the upstream `.copilotfusion/src/02_Critique` module before implementation-specific claims.
- Prefer static review; report evidence checked and limitations without overstating confidence.

Upstream reference module: `.copilotfusion/src/02_Critique`. Inspect its current contents when that source is available; this skill does not establish implementation details.

## Zenith Training and Brainwave Inference Context

- Perform model training locally in the configured Zenith environment. Project Brainwave is an FPGA target for inference with an already-trained model; it is not a training accelerator.
- Keep training, model conversion/compatibility, and inference/deployment as separate stages. Treat Brainwave as a possible inference destination only after training has produced an identified artifact.
- Do not assume a Zenith runner, hardware details, commands, data or artifact paths, resource limits, Brainwave model format, compiler/runtime, endpoint, service, or credentials. Follow only configuration documented in the project or explicitly supplied by the user; identify missing requirements instead of guessing.
- Do not start or resume training, consume compute, incur costs, deploy, or invoke inference unless explicitly requested and the relevant authorized configuration is available. Do not claim target compatibility or successful execution without validation evidence.
- Protect datasets, checkpoints, model artifacts, and credentials; keep them in authorized locations, preserve existing outputs, and respect applicable data/model licenses and approvals.
