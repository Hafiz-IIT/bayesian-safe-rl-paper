# Experiment protocol — Bayesian uncertainty and action gating

## Claim under test
An uncertainty-aware gate may reduce false authorization near a scalar risk threshold at the cost of additional verification or blocking. Posterior intervals may fail to achieve nominal held-out coverage under prior or likelihood misspecification.

## Data generation
Freeze the latent hazard distribution, prior mean/variance, observation-noise variance, threshold, interval multiplier, sample size and random seeds. Include correctly specified and misspecified priors, several noise levels, threshold-near cases and shifted test distributions.

## Baselines
1. Point-estimate thresholding.
2. Fixed conservative margin.
3. Posterior-interval ALLOW/VERIFY/BLOCK gate.

## Metrics
False-allow rate, false-block rate, verification rate, total intervention rate, empirical interval coverage, Wilson 95% coverage interval, mean interval width, lower/upper miss counts, and decision cost under a declared cost matrix.

## Statistical reporting
Separate model/calibration data from held-out test cases. Use multiple seeds and report per-seed and aggregate results. The Wilson interval describes binomial sampling uncertainty conditional on the supplied cases; it does not account for model misspecification or dependent cases.

## Current evidence
The scalar posterior update, three-way gate, and coverage diagnostic are implemented. The full synthetic sweep has not been run. No formal safety guarantee or operational calibration claim is made.
