# Claims Ledger

| Claim | Status | Boundary |
|---|---|---|
| Scalar Normal--Normal posterior update is implemented | Demonstrated in code | Known Gaussian observation variance |
| Three-way ALLOW/VERIFY/BLOCK interval gate is implemented | Demonstrated in code | Scalar threshold heuristic |
| Held-out interval coverage and Wilson uncertainty interval are implemented | Demonstrated in code | Descriptive frequentist diagnostic |
| Posterior is empirically calibrated | Not established | No broad multi-noise/threshold-shift sweep |
| Complete Bayesian RL algorithm is implemented | No | No sequential policy learning |
| Operational false-safe rate is measured | Not established | No operational dataset |
| Formal safety certificate is provided | Not claimed | Interval heuristic only |
| Peer-reviewed publication or arXiv submission | No | Manuscript in preparation |

| 30-seed prior-misspecification coverage experiment executed | Reproduced synthetic result | 6,000 cases per prior configuration; scalar Normal--Normal assumptions only |
| Overconfident misspecified prior yields zero coverage and 100% false-ALLOW in this declared setup | Demonstrated in synthetic experiment | Not an estimate of operational false-safe prevalence |
| Posterior intervals are calibrated for real operational risks | Not established | No real-world calibration dataset |
| Prior comparisons reuse identical observation draws per seed | Demonstrated in experiment output | Paired synthetic design; SHA-256 digests included |
| Three truth positions (below, at, above threshold) were evaluated | Reproduced synthetic result | Three fixed scalar truth values only |
| Overconfident misspecified prior has zero coverage at all three truth positions and 100% false-ALLOW above threshold | Demonstrated in synthetic experiment | Not an estimate of operational false-safe prevalence |
| Reference and mildly misspecified broad priors maintain 94.5–95.7% empirical coverage across the tested three-truth/three-noise grid | Reproduced synthetic result | Finite Normal-Normal grid only; reference prior is miscentered for truth 0.3 and 0.4 |
| Overconfident misspecified prior has zero coverage across all nine truth/noise combinations and 100% false-ALLOW above threshold | Reproduced synthetic failure mode | Not an operational false-safe prevalence estimate |
