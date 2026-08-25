# Cardiac Nexus Lab

**Multimodal deep learning and explainable AI for early cardiovascular disease detection.**

Cardiac Nexus is a research initiative building AI models that predict cardiovascular disease risk from clinical data — starting with electrocardiograms (ECG), and progressing toward a full multimodal system that combines ECG, cardiac imaging (MRI), and electronic health records (EHR). Every model we build is paired with explainable AI (XAI) methods, so predictions come with a clinically interpretable reason, not just a probability.

We believe predictive healthcare tools only earn trust when clinicians can see *why* a model made a call. That principle drives every stage of this project — from dataset selection to architecture to deployment.

## What we're building

| Stage | Modality | Status |
| --- | --- | --- |
| 1 | ECG (12-lead, PTB-XL) | 🟢 In progress — baseline + multi-label classification |
| 2 | ECG explainability (Integrated Gradients) | ⚪ Planned |
| 3 | EHR / tabular clinical data | ⚪ Planned |
| 4 | Cardiac MRI | ⚪ Planned |
| 5 | Multimodal fusion (cross-attention) | ⚪ Planned |
| 6 | Web-based inference demo | ⚪ Planned |

We are deliberately sequencing this: each modality is validated on its own, with real metrics and real interpretability, before being fused with the next. No stage is skipped for the sake of scope.

## Repositories

- **[nexus-ai-engine](https://github.com/Cardiac-Nexus-Lab/nexus-ai-engine)** — research and engineering workspace: data pipelines, model training, evaluation, and explainability notebooks.
- **[nexus-web-portal](https://github.com/Cardiac-Nexus-Lab/nexus-web-portal)** — the user-facing web interface for interacting with trained models and viewing explainable predictions.
- **[nexus-research-docs](https://github.com/Cardiac-Nexus-Lab/nexus-research-docs)** — experiment records, literature notes, ethical/regulatory documentation, and project planning.

## Principles

- **Public data first.** Models are pre-trained and validated on open, well-documented datasets (e.g. [PTB-XL](https://physionet.org/content/ptb-xl/)) before any consideration of private clinical data.
- **Explainability is not an afterthought.** Every predictive model ships with a matching interpretability method — Integrated Gradients for signals, Grad-CAM for imaging, SHAP for tabular data.
- **Honest reporting.** We report calibration, cross-dataset validation, and limitations alongside every result — not just headline accuracy numbers.
- **Research tool, not a diagnostic device.** Nothing produced here is intended to replace clinical judgment. Any eventual deployment is scoped as a decision-support aid for clinicians, not an autonomous diagnostic system.

## Status

This project is in active early-stage research. Follow progress in [nexus-ai-engine](https://github.com/Cardiac-Nexus-Lab/nexus-ai-engine) and [nexus-research-docs](https://github.com/Cardiac-Nexus-Lab/nexus-research-docs).
