# Experiment protocol — Bayesian uncertainty and action gating

## Claim under test
An uncertainty-aware gate may reduce false authorization near a scalar risk threshold at the cost of additional verification or blocking. Posterior intervals may fail to achieve nominal held-out coverage under prior or likelihood misspecification.

## Completed supplementary experiment
The companion lab executed a fixed 30-seed Normal–Normal prior-misspecification experiment: 200 posterior cases per seed and prior configuration (6,000 cases per configuration). The true scalar parameter is 0.5, observation variance 0.25, eight observations per case, nominal interval multiplier 1.96 and action limit 0.4. The three priors were correctly centered broad (mean 0.5, variance 1), mildly misspecified broad (mean −0.5, variance 1), and overconfident misspecified (mean −1, variance 0.02).

Observed empirical coverage was 95.55%, 94.97% and 0%, respectively. False-ALLOW rates were 0.00583, 0.00767 and 1.0. The overconfident prior's intervals all missed above the true parameter and authorized all 6,000 cases despite the true parameter exceeding the action limit.

## Broader study still outstanding
The originally proposed full study across multiple observation-noise levels, threshold-near cases, shifted test distributions, and paired point-estimate/fixed-margin/posterior-interval baselines has not been executed. Do not imply that the supplementary experiment completes that broader protocol.

## Metrics and interpretation
Report false-allow, false-block, verification, intervention, empirical coverage, Wilson interval, interval width, miss direction and decision cost. Wilson intervals quantify binomial sampling uncertainty conditional on the generated cases; they do not account for model misspecification or dependent observations.

## Limitations
This is a scalar Normal–Normal simulation with known observation variance. It does not implement sequential RL, operational risk calibration, or a formal safety certificate.
