# Status

The companion lab has completed two 30-seed synthetic experiments:
1. Prior-misspecification comparison at true value 0.5, with 6,000 cases per prior and common observation draws across prior configurations. Coverage: 95.27% (correct broad), 94.85% (mild broad), 0% (overconfident).
2. Paired threshold-position sweep at true values 0.3, 0.4 and 0.5, with 6,000 cases per prior/truth combination. The broad priors maintain 94.8–95.5% coverage; the overconfident prior has 0% coverage at all three truth positions and false-ALLOW on all above-threshold cases.

The paired results are archived in [CI run 52156648950](https://github.com/Hafiz-IIT/bayesian-safe-rl-lab/actions/runs/52156648950). This is a scalar synthetic calibration failure-mode demonstration, not operational calibration or a safety certificate. Multi-noise and distribution-shift sweeps and point-estimate/fixed-margin baselines remain outstanding. No sequential RL algorithm or peer-reviewed publication is claimed.
