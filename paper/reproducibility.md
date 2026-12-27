# Reproducibility

Canonical code: https://github.com/Hafiz-IIT/bayesian-safe-rl-lab

From a clone of the companion repository:

```bash
python -m unittest discover -s tests -v
python demo.py
python run_coverage_experiment.py
```

The CI workflow runs the tests, demo and 30-seed prior-misspecification experiment. The archived JSON output is attached to [workflow run 51772459386](https://github.com/Hafiz-IIT/bayesian-safe-rl-lab/actions/runs/51772459386) as `bayesian-interval-coverage-experiment`.

The experiment uses 6,000 cases per prior configuration and reports empirical coverage, Wilson intervals, interval width, miss direction and false-ALLOW rate. It is a synthetic scalar Normal–Normal diagnostic only; it does not establish operational calibration or safety.
