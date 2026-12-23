# Generalized JEPA (G-JEPA)

**[Wenhao Dou](https://github.com/dwh68)** · Technical report · Version 1.3.0 · 23 December 2026

**[Read the full report (PDF)](G-JEPA.pdf)** · [Zenodo DOI 10.5281/zenodo.25573380](https://doi.org/10.5281/zenodo.25573380) · [All versions on Zenodo](https://doi.org/10.5281/zenodo.25198542)

A camera and a microphone record the same audience. The microphone picks up applause, but the camera sees only a few moving hands. What should each representation retain when either sensor may have to answer the same question on its own?

**G-JEPA aims to learn a multimodal latent space in which each modality performs as well as its own observations allow and a cross-modal predictor maximizes agreement with the target on the same task.** In the ideal case, the predicted embedding and the target embedding yield the same optimal decision for each object through a shared readout. The embeddings themselves may differ.

The task state shared by the modalities is the **task anchor**. It is chosen to suit the downstream use. It fixes what each branch should retain and the level at which decisions are compared.

## When can both goals be met?

If the lowest achievable task risks differ across modalities, individually optimal decisions must disagree on some objects. Agreement alone can also reward two identical mistakes. G-JEPA limits task information loss and task risk on each branch. Within those limits, it trades disagreement against the extra information the predictor draws from the target during pairing.

The distinction matters at inference. A paired predictor can use the current target decision. A predictor working from the context alone can reproduce the same decision frequencies without knowing which samples to correct.

In the binary example in [Section 12](G-JEPA.pdf#page=13), the context representation stays unchanged throughout.

| Decision rule | Paired task error | Inference task error |
| --- | ---: | ---: |
| Reference | 26.0% | 26.0% |
| Match decision frequencies under a 28.4% inference error limit | 22.0% | 28.4% |
| Choose the inference rule independently under the same limit | 18.0% | 26.0% |

These values follow from the specified probability model. They illustrate how matching can affect inference even when the context update loses no information.

## Changes in version 1.3.0

- **Section 2** lets the task state be chosen to suit the downstream use and calls it the task anchor of the two branches. The two observations may give different posteriors for it.
- **Section 16** gives four anchors and the conditions each one needs. The anchors are the two complete observations, voxel semantics, an expert’s action and voxel semantics at the next time step.
- **Proposition 3** compares an anchor with a coarser one. Limits on information loss carry over. Agreement between optimal decisions may not, while agreement on class probabilities does.

## Changes in version 1.2.0

- **Sections 1–5** define task uncertainty on each branch as the current model’s expected loss against ground truth given that branch’s observation. Section 14 distinguishes this risk from the minimum cost of predicting the target decision studied in version 1.1.1.
- **Sections 6–9** give conditions that exclude constant decisions, identify the minimum auxiliary information for a prescribed decision law and bound inference risk with and without matching.
- **Sections 10–13** solve finite decision problems and work through binary and Gaussian examples with risk limits.
- **Sections 14–16 and Appendices A–E** cover risk estimation, the reduction to classical JEPA, closed forms for special cases and a numerical error bound for finite problems.

## Citation

Dou, W. (2026). *Generalized JEPA (G-JEPA)* (Version 1.3.0) [Technical report]. Zenodo. [DOI 10.5281/zenodo.25573380](https://doi.org/10.5281/zenodo.25573380)

[Version 1.2.0](https://doi.org/10.5281/zenodo.25420055) · [Version 1.1.1](https://doi.org/10.5281/zenodo.25297930) · [Version 1.1.0](https://doi.org/10.5281/zenodo.25295119) · [Version 1.0.0](https://doi.org/10.5281/zenodo.25198543)

© 2026 Wenhao Dou. [All rights reserved](LICENSE).
