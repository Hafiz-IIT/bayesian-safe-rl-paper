# Scalar Bayesian Uncertainty Gates

**Status: research manuscript in preparation; not submitted or published.**

This repository contains a manuscript and protocol for a scalar Normal–Normal posterior interval gate with ALLOW/VERIFY/BLOCK decisions.

## Files
- `paper/main.tex` — manuscript source
- `paper/EXPERIMENT_PROTOCOL.md` — completed paired experiments and outstanding broader protocol
- `paper/claims.md` — claim ledger
- `paper/reproducibility.md` — companion commands and archived runs
- `results/manifest.json` — experiment metadata and limitations

## Completed experiments

1. **Prior-misspecification study:** 30 seeds × 200 cases × three priors at true value 0.5, using identical observation draws across priors. Coverage was 95.27% for the correctly centered broad prior, 94.85% for the mildly misspecified broad prior, and 0% for the overconfident misspecified prior.
2. **Threshold-position sweep:** 30 seeds × 200 cases × three truth positions (0.3, 0.4, 0.5) × three priors, again using shared draws. Broad priors maintained 94.8–95.5% coverage; the overconfident prior had zero coverage at every truth position and false-ALLOW on all 6,000 above-threshold cases.

See [CI run 52156648950](https://github.com/Hafiz-IIT/bayesian-safe-rl-lab/actions/runs/52156648950).

## Evidence boundary

Scalar synthetic Normal–Normal diagnostics only. They do not establish operational calibration, sequential RL, formal safety or robotics deployment. Multi-noise and distribution-shift studies and point-estimate/fixed-margin baselines remain outstanding.

Companion code: https://github.com/Hafiz-IIT/bayesian-safe-rl-lab
