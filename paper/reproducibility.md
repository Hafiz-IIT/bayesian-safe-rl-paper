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
