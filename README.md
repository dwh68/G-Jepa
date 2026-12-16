# Generalized JEPA (G-JEPA)

**[Wenhao Dou](https://github.com/dwh68)** · Technical report · Version 1.1.0 · 16 December 2026

**[Read the full report (PDF)](G-JEPA.pdf)** · [Zenodo archive](https://doi.org/10.5281/zenodo.25295119) · [All versions on Zenodo](https://doi.org/10.5281/zenodo.25198542)

A microphone picks up applause while a camera sees only a few hands moving. How well can we predict the camera’s decision from the sound alone? How much of the disagreement comes from the observations, and how much from the predictor?

**G-JEPA** generalizes the Joint-Embedding Predictive Architecture to predict task decisions across modalities. The predictor updates the context representation and predicts an embedding for the target. A shared readout compares the decisions supported by the prediction and the target. The two embeddings may preserve different evidence and confidence levels.

## Predictive uncertainty

G-JEPA defines one uncertainty measure for each direction of prediction. Given the original context observation $X=x$, it is the lowest conditional risk of predicting the target decision $T_y$. For classification with zero–one loss,

$$
\mathcal U^G_{x\to y}(x)=1-\max_k \Pr(T_y=k\mid X=x).
$$

The report derives this quantity in Section 5, gives two ways to estimate it in Section 6 and works through examples in Section 7. A predictor can incur additional errors through encoding or decision making. Accuracy against ground truth is evaluated separately.

## Changes in version 1.1.0

- The task information constraint for the context now covers both encoding and the predictor’s update. An identity update recovers the original constraint.
- Predictive uncertainty is conditioned on the original observation. The report separates it from the excess risk of the inference rule.
- New examples illustrate how identical disagreement rates can arise from different losses of information.

## Citation

Dou, W. (2026). *Generalized JEPA (G-JEPA)* (Version 1.1.0) [Technical report]. Zenodo. [DOI 10.5281/zenodo.25295119](https://doi.org/10.5281/zenodo.25295119)

[Previous version 1.0.0](https://doi.org/10.5281/zenodo.25198543)

© 2026 Wenhao Dou. [All rights reserved](LICENSE).
