# math-for-research

Working through the mathematics behind probabilistic machine learning and neural decoding, one section at a time. Each section has a short write-up in my own words and a small from-scratch implementation, tested against a trusted library.

Why: I'm an ML engineer moving toward research engineering in probabilistic ML (energy-based models, Monte Carlo) and intracortical BCI decoding. This repo is the dated record of that foundation work.

## Structure

```
tier1/  shared foundation: linear algebra, probability, statistics, optimization,
        information theory, statistical learning, probabilistic ML
tier2/  probabilistic computing: energy-based models, diffusion, MCMC
tier3/  neural decoding: signal processing, dynamical systems, encoding/decoding
```

Each section folder contains:

- `README.md` — the write-up (see `TEMPLATE.md`)
- `*.py` — the implementation, plain NumPy
- `test_*.py` — checks against NumPy/SciPy or a known analytic result

## Rules I follow

1. Read only the listed sections, finish Tier 1 before Tier 2/3.
2. Implement from scratch first; use libraries only to check the answer.
3. Every implementation has a test that would fail if I got the math wrong.
4. Write the explanation in my own words, short enough to read in five minutes.

## Run

```sh
uv sync
uv run pytest
```

## Checklist

A section is done when every box under it is ticked: read, notes, code, test, write-up.

### Tier 1 — shared foundation

- [ ] [01 Eigenvalues, eigenvectors, SVD](tier1/01-linear-algebra/) — Strang, Introduction to Linear Algebra
  - [ ] Eigenvalues and eigenvectors
  - [ ] Singular value decomposition
  - [ ] Code + test
  - [ ] Write-up
- [ ] [02 Conditional probability, Bayes, joint distributions, expectation](tier1/02-probability/) — Blitzstein & Hwang, Introduction to Probability
  - [ ] Conditional probability and Bayes' theorem
  - [ ] Joint distributions
  - [ ] Expectation
  - [ ] Code + test
  - [ ] Write-up
- [ ] [03 MLE, Bayesian inference, hypothesis testing](tier1/03-statistics/) — Wasserman, All of Statistics
  - [ ] Maximum likelihood estimation
  - [ ] Bayesian inference
  - [ ] Hypothesis testing
  - [ ] Code + test
  - [ ] Write-up
- [ ] [04 Unconstrained minimization](tier1/04-optimization/) — Boyd & Vandenberghe, Convex Optimization
  - [ ] Unconstrained minimization: gradient descent and its convergence
  - [ ] Code + test
  - [ ] Write-up
- [ ] [05 Entropy, KL divergence, mutual information](tier1/05-information-theory/) — Cover & Thomas, Elements of Information Theory (ch. 2)
  - [ ] Entropy, relative entropy and mutual information
  - [ ] Code + test
  - [ ] Write-up
- [ ] [06 Supervised learning overview, model assessment](tier1/06-statistical-learning/) — Hastie, Tibshirani & Friedman, Elements of Statistical Learning
  - [ ] Overview of supervised learning
  - [ ] Model assessment and selection
  - [ ] Code + test
  - [ ] Write-up
- [ ] [07 Bayesian statistics, latent variable models, variational inference](tier1/07-probabilistic-ml/) — Murphy, Probabilistic Machine Learning: An Introduction
  - [ ] Bayesian statistics
  - [ ] Latent variable models
  - [ ] Variational inference
  - [ ] Code + test
  - [ ] Write-up

### Tier 2 — probabilistic computing (Extropic)

- [ ] [08 Energy-based models, diffusion, Monte Carlo](tier2/08-ebm-diffusion-mcmc/) — Murphy, Probabilistic Machine Learning: Advanced Topics
  - [ ] Energy-based models
  - [ ] Diffusion and score-based models
  - [ ] Monte Carlo methods (MCMC, Langevin dynamics, HMC)
  - [ ] Code + test
  - [ ] Write-up

### Tier 3 — neural decoding (Neuralink)

- [ ] [09 Sampling, filters, spectral analysis](tier3/09-signal-processing/) — Smith, The Scientist and Engineer's Guide to DSP
  - [ ] Sampling and aliasing
  - [ ] Digital filters
  - [ ] Spectral analysis (Fourier transform)
  - [ ] Code + test
  - [ ] Write-up
- [ ] [10 Flows on the line, phase plane](tier3/10-dynamical-systems/) — Strogatz, Nonlinear Dynamics and Chaos
  - [ ] Flows on the line (ch. 2)
  - [ ] Phase plane analysis
  - [ ] Code + test
  - [ ] Write-up
- [ ] [11 Neural encoding and decoding](tier3/11-neural-decoding/) — Dayan & Abbott, Theoretical Neuroscience
  - [ ] Neural encoding and decoding
  - [ ] The decoding chapter (recovering a stimulus from spike trains)
  - [ ] Code + test
  - [ ] Write-up
