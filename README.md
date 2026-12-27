# Scalar Bayesian Uncertainty Gates

**Status: research manuscript in preparation; not submitted or published.**

This repository contains a manuscript and protocol for a scalar Normal–Normal posterior interval gate with ALLOW/VERIFY/BLOCK decisions.

## Completed experiments

1. **Prior-misspecification:** 30 seeds × 200 cases per prior at truth 0.5, with shared observation draws. Coverage was 95.27% for the reference broad prior, 94.85% for the mildly misspecified broad prior, and 0% for the overconfident prior.
2. **Threshold-position sweep:** truths 0.3, 0.4 and 0.5 with shared draws. Broad priors maintained 94.8–95.5% coverage; the overconfident prior had zero coverage at all positions and false-ALLOW on all above-threshold cases.
3. **Observation-noise sensitivity:** variances 0.1, 0.25 and 0.5 across the same three truths. Broad priors maintained 94.5–95.7% coverage across the nine combinations; the overconfident prior had zero coverage everywhere and false-ALLOW rate 100% above threshold at every noise level.

All three experiments use 30 seeds, 200 cases per seed and eight observations per case, with common random numbers across prior configurations. [Archived CI run 52160440534](https://github.com/Hafiz-IIT/bayesian-safe-rl-lab/actions/runs/52160440534).

## Evidence boundary

Scalar synthetic Normal–Normal diagnostics only. The reference broad prior is centered at 0.5 and is not centered for truths 0.3 or 0.4. These experiments do not establish operational calibration, sequential RL, formal safety or robotics deployment. Other likelihood families, distribution shift and point-estimate/fixed-margin baselines remain outstanding.

Companion code: https://github.com/Hafiz-IIT/bayesian-safe-rl-lab
