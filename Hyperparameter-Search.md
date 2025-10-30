# Hyperparameter Search

## Setup

Edit `config/models_config.yaml` for each model:

```yaml
ridge_regression:
  search_method: "grid"  # or "random"
  n_iter: 20            # only needed for random
  param_grid:
    alpha: [0.001, 0.01, 0.1, 1.0, 10.0]
    fit_intercept: [true, false]
  cv_folds: 5
```

## GridSearchCV vs RandomizedSearchCV

**GridSearchCV**
- Tests all parameter combinations
- Good for small parameter spaces (under 50 combinations)
- Deterministic results
- Can be slow with many parameters

**RandomizedSearchCV**
- Samples n_iter random combinations
- Good for large parameter spaces
- Faster than grid for same coverage
- Set random_state=42 for reproducibility (already done)

## When to Use Each

Use grid when:
- Total combinations under 50
- Need to test every option
- Small models like linear regression

Use random when:
- Total combinations over 50
- Want faster results
- Exploring wide parameter ranges

## Choosing n_iter

Quick estimate: n_iter = square root of total combinations

Examples:
- 100 combinations: use n_iter=10 to 20
- 400 combinations: use n_iter=20 to 40
- 1000 combinations: use n_iter=30 to 60

Adjust based on time budget.

## Examples from Project

Linear Regression (grid):
```yaml
linear_regression:
  search_method: "grid"
  param_grid:
    fit_intercept: [true, false]
```
2 combinations, grid works fine

Ridge Regression (random):
```yaml
ridge_regression:
  search_method: "random"
  n_iter: 20
  param_grid:
    alpha: [0.001, 0.01, 0.1, 1.0, 10.0, 100.0, 1000.0]
    fit_intercept: [true, false]
    max_iter: [1000, 5000, 10000]
```
42 possible combinations, trying 20 random ones

## Two-Stage Approach

Stage 1 - Wide search with random:
```yaml
search_method: "random"
n_iter: 30
param_grid:
  alpha: [0.0001, 0.001, 0.01, 0.1, 1.0, 10.0, 100.0, 1000.0]
```

Check results, find best alpha is around 1.0

Stage 2 - Narrow search with grid:
```yaml
search_method: "grid"
param_grid:
  alpha: [0.5, 0.8, 1.0, 1.5, 2.0]
```

## Speed Tips

Reduce cv_folds:
- 5 folds is standard
- 3 folds for faster training
- Use 3 for expensive models like random forest

Reduce parameter grid:
- Remove unlikely values
- Use fewer steps in ranges
- Focus on parameters that matter most

## Monitoring Results

After training, check MLflow UI:
```bash
mlflow ui --port 5000
```

Look for:
- Which parameters the best models cluster around
- Whether best models are at grid edges (expand range if so)
- Train vs test performance (watch for overfitting)

## Adding New Models

Any sklearn regressor works:

```yaml
random_forest:
  enabled: true
  class: "RandomForestRegressor"
  module: "sklearn.ensemble"
  search_method: "random"
  n_iter: 50
  param_grid:
    n_estimators: [100, 200, 300]
    max_depth: [10, 20, 30, null]
    min_samples_split: [2, 5, 10]
  cv_folds: 3
```

The training script handles it automatically.

## Troubleshooting

**Search taking too long**
- Switch to random search
- Reduce n_iter
- Reduce cv_folds to 3
- Reduce parameter grid size

**Results at grid boundary**
- Expand parameter range in that direction
- Model might perform better with values outside current range

**High variance in results**
- Increase n_iter for random search
- Increase cv_folds for more stable estimates
- Check for data leakage or issues
