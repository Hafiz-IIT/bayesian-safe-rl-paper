# Status

Three paired synthetic scalar experiments are completed in the companion lab:

1. **Prior-misspecification experiment:** 30 seeds × 200 cases per prior at truth 0.5, with identical observation batches across priors. Coverage: 95.27% (reference broad), 94.85% (mild broad), 0% (overconfident).
2. **Threshold-position sweep:** 30 seeds × 200 cases per prior at truths 0.3, 0.4 and 0.5. Broad priors maintain 94.8–95.5% coverage; the overconfident prior has zero coverage at all three positions and false-ALLOW on all above-threshold cases.
3. **Observation-noise sensitivity:** 30 seeds × 200 cases per prior across variances 0.1, 0.25 and 0.5 and the same three truths. Broad priors maintain 94.5–95.7% coverage across the nine combinations; the overconfident prior has zero coverage everywhere and false-ALLOW rate 100% above threshold at all noise levels.

The reference broad prior is centered at 0.5 and is not centered for the 0.3/0.4 truth cases. All outputs are archived in [CI run 52160440534](https://github.com/Hafiz-IIT/bayesian-safe-rl-lab/actions/runs/52160440534). This is a scalar synthetic calibration failure-mode demonstration, not operational calibration or a safety certificate. Distribution families beyond Normal-Normal and point-estimate/fixed-margin baselines remain outstanding.
