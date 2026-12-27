# Reproducibility

Canonical code: https://github.com/Hafiz-IIT/bayesian-safe-rl-lab

From a clone of the companion repository:

```bash
python -m unittest discover -s tests -v
python demo.py
python run_coverage_experiment.py
```

The CI workflow runs the tests, demo, common-random-number prior-misspecification experiment and paired below/at/above-threshold sweep. The archived JSON outputs are attached to [workflow run 52156648950](https://github.com/Hafiz-IIT/bayesian-safe-rl-lab/actions/runs/52156648950).

The experiment uses 6,000 cases per prior configuration and reports empirical coverage, Wilson intervals, interval width, miss direction and false-ALLOW rate. It is a synthetic scalar Normal–Normal diagnostic only; it does not establish operational calibration or safety.


## Observation-noise sensitivity sweep

The same command runs all three paired experiments:

```bash
python run_coverage_experiment.py
```

It writes `results/noise_sensitivity_sweep.json` in addition to the primary prior-misspecification and threshold-position outputs. The sweep varies observation variance over 0.1, 0.25 and 0.5, and truth over 0.3, 0.4 and 0.5. Archived output: [CI run 52160440534](https://github.com/Hafiz-IIT/bayesian-safe-rl-lab/actions/runs/52160440534).
