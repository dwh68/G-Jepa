# Generalized JEPA (G-JEPA)

**[Wenhao Dou](https://github.com/dwh68)** · Technical report · Version 1.0.0 · 14 December 2026

**[Read the full theory (PDF)](G-JEPA.pdf)** · [Zenodo archive](https://doi.org/10.5281/zenodo.25198543) · [All versions](https://doi.org/10.5281/zenodo.25198542)

**G-JEPA** generalizes the Joint-Embedding Predictive Architecture for multimodal learning. Each encoder aims to preserve the task information in its own observation. A predictor uses one modality to anticipate the decision supported by another. A shared task readout determines whether the predicted and target embeddings agree.

For example, a microphone picks up applause while a camera sees only a few hands moving. Both observations can support the same decision with different levels of confidence.

The theory covers pairs such as audio and video or images and point clouds, and extends to more than two modalities. It defines four learning criteria, distinguishes cross-modal disagreement from task error, and recovers classical JEPA as a special case.

## Citation

Dou, W. (2026). *Generalized JEPA (G-JEPA)* (Version 1.0.0) [Technical report]. Zenodo. [DOI 10.5281/zenodo.25198543](https://doi.org/10.5281/zenodo.25198543)

© 2026 Wenhao Dou. [All rights reserved](LICENSE).
