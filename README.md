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

## Progress

### Tier 1
| # | Topic | Source | Status |
|---|-------|--------|--------|
| 01 | Eigenvalues, eigenvectors, SVD | Strang | not started |
| 02 | Conditional probability, Bayes, joint distributions, expectation | Blitzstein & Hwang | not started |
| 03 | MLE, Bayesian inference, hypothesis testing | Wasserman | not started |
| 04 | Unconstrained minimization | Boyd & Vandenberghe | not started |
| 05 | Entropy, KL divergence, mutual information | Cover & Thomas | not started |
| 06 | Supervised learning overview, model assessment | Hastie, Tibshirani & Friedman | not started |
| 07 | Bayesian statistics, latent variable models, variational inference | Murphy | not started |

### Tier 2
| # | Topic | Source | Status |
|---|-------|--------|--------|
| 08 | Energy-based models, diffusion, MCMC | Murphy (Advanced) | not started |

### Tier 3
| # | Topic | Source | Status |
|---|-------|--------|--------|
| 09 | Sampling, filters, spectral analysis | Smith | not started |
| 10 | Flows on the line, phase plane | Strogatz | not started |
| 11 | Neural encoding and decoding | Dayan & Abbott | not started |
