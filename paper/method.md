# Method

1. Represent a scalar latent hazard parameter with a Gaussian prior.
2. Update the Normal--Normal posterior using observations and a declared known observation-noise variance.
3. Form an interval using a configurable multiplier.
4. Return ALLOW when the upper bound is at or below the threshold, BLOCK when the lower bound is above it, and VERIFY when the interval overlaps the threshold.
5. On a separate held-out set, compute empirical interval coverage, Wilson 95% interval for the coverage proportion, mean interval width, and counts below/above the interval.

The coverage helper is descriptive. It does not validate the likelihood assumptions or provide a safety guarantee.
