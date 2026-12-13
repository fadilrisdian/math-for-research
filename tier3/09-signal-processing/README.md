# Sampling, filters, spectral analysis

**Source:** Smith, The Scientist and Engineer's Guide to DSP  
**Status:** not started

## Read only

- Sampling and aliasing
- Digital filters
- Spectral analysis (Fourier transform)

## Build

DFT from scratch; a band-pass FIR filter for spike-band power; aliasing demo.

## Check

DFT matches `numpy.fft.fft`; filter frequency response matches `scipy.signal.freqz`.

## Checklist

- [ ] Read: Sampling and aliasing
- [ ] Read: Digital filters
- [ ] Read: Spectral analysis (Fourier transform)
- [ ] Notes written in my own words (Obsidian)
- [ ] Implementation from scratch (`*.py`)
- [ ] Test against NumPy/SciPy or an analytic result (`test_*.py`), passing
- [ ] Write-up in this README (from `TEMPLATE.md`)
- [ ] Status above set to done, root checklist ticked

When done, put the write-up (from `TEMPLATE.md`) above this checklist and keep the checklist.
