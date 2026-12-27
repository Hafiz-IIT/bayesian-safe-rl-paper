# Scalar Bayesian Uncertainty Gates

**Status: research manuscript in preparation; not submitted or published.**

This repository contains a manuscript and protocol for a scalar Normal–Normal posterior interval gate with ALLOW/VERIFY/BLOCK decisions.

## Files
- `paper/main.tex` — manuscript source
- `paper/EXPERIMENT_PROTOCOL.md` — completed supplementary experiment and outstanding broader protocol
- `paper/claims.md` — claim ledger
- `paper/reproducibility.md` — companion commands and archived run
- `results/manifest.json` — experiment metadata and limitations

## Completed supplementary experiment

A 30-seed synthetic prior-misspecification experiment evaluated 6,000 cases per prior configuration. Coverage was 95.55% for the correctly centered broad prior, 94.97% for the mildly misspecified broad prior, and 0% for the overconfident misspecified prior. The latter produced a false-ALLOW rate of 100% in this declared setup. See [CI run 51772459386](https://github.com/Hafiz-IIT/bayesian-safe-rl-lab/actions/runs/51772459386).

## Build

Requires LaTeX with geometry, AMS math, booktabs and hyperref packages.

    make pdf
    make clean

## Evidence boundary

Scalar synthetic Normal–Normal diagnostic only. It does not establish operational calibration, sequential RL, formal safety or robotics deployment. The broader multi-noise, threshold-shift and distribution-shift study remains outstanding.

Companion code: https://github.com/Hafiz-IIT/bayesian-safe-rl-lab
