# Generalized JEPA (G-JEPA)

**[Wenhao Dou](https://github.com/dwh68)** · Technical report · Version 1.1.1 · 16 December 2026

**[Read the full report (PDF)](G-JEPA.pdf)** · [Zenodo DOI 10.5281/zenodo.25297930](https://doi.org/10.5281/zenodo.25297930) · [All versions on Zenodo](https://doi.org/10.5281/zenodo.25198542)

A microphone picks up applause while a camera sees only a few hands moving. How well can we predict the camera’s decision from the sound alone? How much of the disagreement comes from the observations, and how much from the predictor?

**G-JEPA** generalizes the Joint-Embedding Predictive Architecture to predict task decisions across modalities. The predictor can update the representation of the observed context. Its prediction describes the target objects. For each matched object, a shared readout gives one decision from the prediction and one from the target observation. The two decisions can agree even when the embeddings and confidence levels differ.

## Predictive uncertainty

G-JEPA defines one uncertainty measure for a fixed prediction direction and target object. Given the original context observation $X=x$, it is the lowest conditional risk of predicting the target decision $T_y$. For classification with zero–one loss,

$$
\mathcal U^G_{x\to y}(x)=1-\max_k \Pr(T_y=k\mid X=x).
$$

The report derives this quantity in Section 5, gives two ways to estimate it in Section 6 and works through examples in Section 7. A predictor can incur additional errors through encoding or decision making. Accuracy against ground truth is evaluated separately.

## Changes in version 1.1.1

- Section 2 specifies how predictions correspond to target objects. The downstream task uses the target prediction whether the context representation is updated or left unchanged.
- Section 3 distinguishes supervision against the same ground truth from agreement between paired decisions.
- Section 7 separates the contributions of encoding, target prediction and the probability readout to cross-entropy.

## Citation

Dou, W. (2026). *Generalized JEPA (G-JEPA)* (Version 1.1.1) [Technical report]. Zenodo. [DOI 10.5281/zenodo.25297930](https://doi.org/10.5281/zenodo.25297930)

[Previous version 1.1.0](https://doi.org/10.5281/zenodo.25295119) · [Version 1.0.0](https://doi.org/10.5281/zenodo.25198543)

© 2026 Wenhao Dou. [All rights reserved](LICENSE).
