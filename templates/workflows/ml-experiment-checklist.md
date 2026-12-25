# ML experiment checklist

Lock the dataset split and baseline, track config and seeds, monitor training/validation metrics, run controlled ablations, and preserve the best reproducible checkpoint.

## Checklist

- [ ] Validate labels, splits, leakage and preprocessing.
- [ ] Record seed, code version, config and dataset version.
- [ ] Establish a simple baseline.
- [ ] Track loss, task metrics and resource use.
- [ ] Change one factor per experiment and retain results.
