# Research roadmap

## Completed
- [x] Specify the scalar Normal–Normal posterior update and ALLOW/VERIFY/BLOCK interval gate.
- [x] Execute paired 30-seed prior-misspecification evaluation with common random numbers.
- [x] Execute paired below/at/above-threshold truth-position sweep.
- [x] Execute paired three-noise-level sensitivity sweep.
- [x] Preserve coverage, Wilson intervals, interval width, false-ALLOW/false-BLOCK and decision metrics.
- [x] Record the prior-centering caveat and limitations in the claims ledger.
- [x] Compile the manuscript in GitHub Actions.

## Remaining before submission
1. Add prior-predictive checks and compare posterior interval gates with point-estimate and fixed-margin baselines under matched data.
2. Evaluate non-Gaussian likelihoods, heavy-tailed noise, contamination and distribution shift.
3. Add sequential observations and dependence scenarios; distinguish per-case coverage from time-uniform guarantees.
4. Evaluate verification/blocking costs and threshold-sensitive operating points on a preregistered grid.
5. Independently reproduce the archived experiments from a clean environment and obtain independent Bayesian/statistical review.

## Evidence boundary
The current work is a scalar synthetic Normal–Normal failure-mode study. It does not implement sequential RL, operational calibration, formal safety, or a deployment-ready risk gate. The reference broad prior is miscentered for truth values 0.3 and 0.4. Do not describe the manuscript as submitted or published until that occurs.