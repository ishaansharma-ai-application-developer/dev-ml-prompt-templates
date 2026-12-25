# PyTorch training failure diagnosis

Investigate NaN loss, overfitting, unstable training, data leakage and reproducibility.

## Prompt

```text
Act as an experienced PyTorch ML engineer. Diagnose the training problem below systematically. Check for NaN/Inf sources, learning-rate and gradient instability, loss/label shape or dtype mismatches, normalization issues, train/eval mode errors, data leakage, split contamination, class imbalance, and overfitting. Separate likely causes from tests that would confirm them. Give a prioritized debugging sequence with small diagnostic snippets, expected observations, and safe experiment changes. Recommend metrics and plots that distinguish optimization failure from data problems. Preserve reproducibility with seeds and recorded config. Do not suggest changing many variables at once.

Model and training loop:
[paste relevant code]

Dataset, splits and preprocessing:
[describe]

Observed curves, logs and failure:
[paste details]
```
