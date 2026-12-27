# Experiment protocol — Bayesian uncertainty and action gating

## Claim under test
An uncertainty-aware gate may reduce false authorization near a scalar risk threshold at the cost of additional verification or blocking. Posterior intervals may fail to achieve nominal held-out coverage under prior or likelihood misspecification.

## Completed supplementary experiment
The companion lab executed a fixed 30-seed Normal–Normal prior-misspecification experiment: 200 posterior cases per seed and prior configuration (6,000 cases per configuration). The true scalar parameter is 0.5, observation variance 0.25, eight observations per case, nominal interval multiplier 1.96 and action limit 0.4. The three priors were correctly centered broad (mean 0.5, variance 1), mildly misspecified broad (mean −0.5, variance 1), and overconfident misspecified (mean −1, variance 0.02).

After correcting the design to use common random numbers, observed empirical coverage was 95.27%, 94.85% and 0%, respectively. False-ALLOW rates were 0.00483, 0.00817 and 1.0. For each seed, the same observation batches are reused across all priors.

## Completed paired threshold-position sweep

A second 30-seed sweep evaluates true values 0.3, 0.4 and 0.5 with action limit 0.4. Each truth/seed observation batch is reused unchanged across all prior configurations. Empirical coverage for the correctly centered broad prior is 95.32%, 95.42% and 95.55%; for the mildly misspecified broad prior it is 94.80%, 94.93% and 95.40%; the overconfident misspecified prior has 0% coverage at all three truth positions. At the above-threshold truth, false-ALLOW rates are 0.50%, 0.83% and 100%, respectively. At the below/at-threshold truths, false-BLOCK rates for the broad priors are 0.70%/2.30% and 0.40%/1.55%.

## Broader study still outstanding

Multiple observation-noise levels, distribution-shift families, and paired point-estimate/fixed-margin/posterior-interval baselines remain unexecuted. Do not imply that the two scalar experiments complete the broader protocol.

## Metrics and interpretation
Report false-allow, false-block, verification, intervention, empirical coverage, Wilson interval, interval width, miss direction and decision cost. Wilson intervals quantify binomial sampling uncertainty conditional on the generated cases; they do not account for model misspecification or dependent observations.

## Limitations
This is a scalar Normal–Normal simulation with known observation variance. It does not implement sequential RL, operational risk calibration, or a formal safety certificate.


## Completed observation-noise sensitivity sweep

A third paired experiment evaluates observation variances 0.1, 0.25 and 0.5 at truths 0.3, 0.4 and 0.5. Each variance/truth/seed batch is shared across all three prior configurations. The design uses 30 seeds, 200 cases per seed and eight observations per case (6,000 cases per prior/truth/noise combination).

Across all nine truth/noise combinations, the reference broad and mildly misspecified broad priors achieved 94.5–95.7% empirical coverage. At the above-threshold truth 0.5, false-ALLOW rates for reference/mild broad priors were 0.18%/0.18% at variance 0.1, 0.52%/1.00% at 0.25, and 0.72%/1.52% at 0.5. The overconfident prior had zero coverage at every truth/noise combination and false-ALLOW rate 100% at all above-threshold noise levels.

The reference broad prior has mean 0.5 and variance 1.0; it is correctly centered only at truth 0.5 and is a miscentered broad reference at truths 0.3 and 0.4. Archived results: [CI run 52160440534](https://github.com/Hafiz-IIT/bayesian-safe-rl-lab/actions/runs/52160440534).
