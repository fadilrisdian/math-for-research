# Entropy, KL divergence, mutual information

**Source:** Cover & Thomas, Elements of Information Theory (ch. 2)  
**Status:** not started

## Read only

- Entropy, relative entropy and mutual information

## Build

Functions for entropy, KL and mutual information of discrete distributions; MI between a stimulus and simulated spike counts.

## Check

Matches `scipy.stats.entropy`; identities hold (I(X;Y) = H(X) − H(X|Y) ≥ 0, KL ≥ 0).

## Checklist

- [ ] Read: Entropy, relative entropy and mutual information
- [ ] Notes written in my own words (Obsidian)
- [ ] Implementation from scratch (`*.py`)
- [ ] Test against NumPy/SciPy or an analytic result (`test_*.py`), passing
- [ ] Write-up in this README (from `TEMPLATE.md`)
- [ ] Status above set to done, root checklist ticked

When done, put the write-up (from `TEMPLATE.md`) above this checklist and keep the checklist.
