# Training Pipeline

## Pipeline Stages

1. Data Cleaning - src/data_cleaning.py
2. Data Splitting - src/DataSplit.py
3. Model Training - src/train_models.py
4. Model Registry - src/model_registry.py
5. Testing - tests/test_data_cleaning.py

## Quick Commands

```bash
# Full pipeline
python src/run_pipeline.py

# Skip completed stages
python src/run_pipeline.py --skip-cleaning --skip-splitting

# Train specific models
python src/run_pipeline.py --models ridge_regression lasso_regression

# DVC pipeline
dvc repro

# Run tests
uv run pytest tests/ -v
dvc repro test
```

## Adding New Models

Edit `config/models_config.yaml`:

```yaml
models:
  my_model:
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

Supported sklearn regressors work out of the box.

## Data Pipeline

### Cleaning (`src/data_cleaning.py`)
- Handles non-numeric values and missing data
- Validates temporal variables (season, year, month, hour, weekday)
- Weather variable corrections (temp, humidity, windspeed ranges)
- Outlier detection (IQR method, multiplier=2.5)
- Enforces casual + registered = cnt relationship
- Removes negative values and duplicates

Input: `data/raw/bike_sharing_modified.csv`
Output: `data/processed/bike_sharing_cleaned.csv`

### Splitting (`src/DataSplit.py`)
- One-hot encoding for categoricals (season, month, weekday, weather)
- MinMaxScaler for continuous features and target
- 70% train / 15% valid / 15% test split

Output: `data/processed/{train,valid,test}.csv`

### Testing (`tests/test_data_cleaning.py`)
- Validates missing value handling
- Checks data type conversions
- Enforces business logic: casual + registered = cnt
- Tests inconsistent count corrections
- Validates negative value handling

Run with: `uv run pytest tests/ -v` or `dvc repro test`

### Training (`src/train_models.py`)
- Loads models from config
- Median imputation for remaining NaN values
- GridSearchCV or RandomizedSearchCV per config
- Trains on train set, validates on valid set
- Final evaluation on test set
- Logs everything to MLflow
- Saves pickle files to `models/`

## Configuration Tips

### Search Method Selection
- **Grid**: Small param space (< 50 combinations)
- **Random**: Large param space or quick experiments

### Cross-Validation Folds
- 5 folds: Standard, good balance
- 3 folds: Faster, use for expensive models (RF, GBM)
- 10 folds: More robust, slower

### Parameter Grid Design
Start coarse, refine iteratively:
```yaml
# Iteration 1: Wide range, random search
alpha: [0.001, 0.1, 10, 1000]
n_iter: 20

# Iteration 2: Narrow around best, grid search
alpha: [0.5, 1.0, 2.0, 5.0]
search_method: "grid"
```

## Performance Monitoring

Check `models/model_comparison.csv` for quick comparison:
```bash
cat models/model_comparison.csv
```

Or use MLflow UI for detailed analysis:
```bash
mlflow ui --port 5000
```

Look for:
- Train/valid/test consistency
- Overfitting (large train-test gap)
- Best model by test RMSE

## DVC Integration

Pipeline defined in `dvc.yaml`:
```yaml
stages:
  train:
    cmd: python3 src/train_models.py config/models_config.yaml
    deps:
      - src/train_models.py
      - config/models_config.yaml
      - data/processed/{train,valid,test}.csv
    outs:
      - models/*.pickle
      - models/model_comparison.csv
```

Run with:
```bash
dvc repro train
```

## Team Workflow

1. **Experiments**: Everyone trains locally with MLflow
2. **Share Config**: Commit winning configs to git
3. **Share Models**: Add best models to DVC
4. **Production**: Promote to Production stage in registry

```bash
# After finding good model
dvc add models/modelo_ridge_regression.pickle
git add models/modelo_ridge_regression.pickle.dvc
git commit -m "Add Ridge regression v2"

python src/model_registry.py --promote bike_sharing_ridge_regression --stage Production
```

## Extending the Pipeline

### Add Preprocessing Step
1. Create script in `src/`
2. Add stage to `dvc.yaml`
3. Update dependencies

### Add Feature Engineering
Modify `src/DataSplit.py` or create `src/feature_engineering.py`

### Add Ensemble Methods
Configure in `models_config.yaml`:
```yaml
stacking_ensemble:
  enabled: true
  class: "StackingRegressor"
  module: "sklearn.ensemble"
  # Set base_estimators in code
```

## Debugging

### Missing Values Error
Check `src/train_models.py` imputation logic (median by default)

### GridSearchCV Too Slow
Switch to random search or reduce param grid

### Memory Issues
- Reduce cv_folds
- Reduce n_iter for random search
- Process data in smaller batches

### Model Not Registering
Verify MLflow tracking URI is accessible and `auto_register: true`
