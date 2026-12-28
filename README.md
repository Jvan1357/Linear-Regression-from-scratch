# Linear Regression from Scratch (NumPy)

Batch gradient descent on the California Housing data (20,640 districts, 1990 census).
70/15/15 split (seed 42); preprocessing statistics fitted on training rows only.

## Validation ablation
| Experiment | RMSE ($k) | R2 |
|---|---|---|
| Baseline (train mean) | 115.00 | -0.000 |
| Raw (unscaled) | 128.03 | -0.240 |
| Standardized | 68.00 | 0.650 |
| Std + drop capped targets | 68.62 | 0.644 |
| Std + clip 1-99% | 66.27 | 0.668 |
| Std + ratio features | 67.61 | 0.654 |
| Std + ratios + clip | 63.63 | 0.694 |

## Test result (Std + ratios + clip)
- RMSE: $65.02k, R2: 0.681
- 43.5% lower RMSE than predicting the training mean ($115.17k)

## Limitations
- The target is capped at about $500k, so expensive homes are under-predicted.
- A linear model cannot capture non-linear location effects.
- Data is from 1990; this is a learning project, not a pricing tool.

## Files
- `linear_regression_from_scratch.ipynb`: training, ablation and diagnostics
- `index.html`: in-browser trainer for your own CSV (simpler preprocessing than the notebook, predicts numbers only)
- `estimator.html`: California house value estimator using the notebook's weights

## Run
Open the notebook in Google Colab and choose Runtime > Run all.
Open either HTML file in a web browser.
