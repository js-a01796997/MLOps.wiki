# MLOps Project - Bike Sharing Demand

Automated training pipeline with MLflow experiment tracking and model registry.

## Initial Setup

### Install UV Package Manager

**macOS/Linux:**
```bash
curl -LsSf https://astral.sh/uv/install.sh | sh
```

**Windows:**
```powershell
powershell -ExecutionPolicy ByPass -c "irm https://astral.sh/uv/install.ps1 | iex"
```

More installation options: https://docs.astral.sh/uv/getting-started/installation/

### Setup Project

```bash
# Clone repo
git clone <repo-url>
cd MLOps

# Install dependencies
uv sync

# Pull data with DVC
dvc pull
```

This creates a virtual environment and installs all dependencies from `pyproject.toml`.

## Quick Start

**Run full pipeline:**
```bash
python src/run_pipeline.py
```

**View experiment results:**
```bash
mlflow ui --port 5000
```
Open http://localhost:5000

**Train specific models:**
```bash
python src/run_pipeline.py --models ridge_regression lasso_regression
```

**Using DVC:**
```bash
dvc repro
```

**Run tests:**
```bash
uv run pytest tests/ -v
# Or through DVC
dvc repro test
```

## Project Structure

```
MLOps/
├── config/
│   └── models_config.yaml     # Model configurations
├── src/
│   ├── data_cleaning.py       # Data cleaning
│   ├── DataSplit.py           # Train/valid/test split
│   ├── train_models.py        # Model training
│   └── model_registry.py      # Registry management
├── tests/
│   └── test_data_cleaning.py  # Automated tests
├── data/
│   ├── raw/                   # Original data (DVC tracked)
│   └── processed/             # Processed data (DVC tracked)
├── models/                    # Trained models
├── mlruns/                    # MLflow experiments (gitignored)
└── dvc.yaml                   # DVC pipeline
```

## Pipeline Stages

1. **Data Cleaning** - Handle missing values, outliers, validate relationships
2. **Data Splitting** - One-hot encoding, scaling, 70/15/15 split
3. **Model Training** - GridSearch or RandomSearch with MLflow tracking
4. **Model Registry** - Version and promote models
5. **Testing** - Automated tests for data quality and business logic validation

## Configuration

Edit `config/models_config.yaml`:

```yaml
models:
  ridge_regression:
    enabled: true
    search_method: "random"  # or "grid"
    n_iter: 20
    param_grid:
      alpha: [0.001, 0.01, 0.1, 1.0, 10.0]
      fit_intercept: [true, false]
    cv_folds: 5
```

## Key Commands

**Model comparison:**
```bash
python src/model_registry.py --compare
```

**Promote model to staging:**
```bash
python src/model_registry.py --promote bike_sharing_ridge_regression --stage Staging
```

**Promote to production:**
```bash
python src/model_registry.py --promote bike_sharing_ridge_regression --stage Production
```

## Loading Trained Models

```python
import mlflow

# From registry (recommended)
model = mlflow.pyfunc.load_model("models:/bike_sharing_ridge_regression/Production")
predictions = model.predict(X_new)

# From pickle file
import pickle
with open('models/modelo_ridge_regression.pickle', 'rb') as f:
    model = pickle.load(f)
```

## Hyperparameter Search

**Grid Search** - Use for small parameter spaces (under 50 combinations)
**Random Search** - Use for large parameter spaces, faster

Set per model in config:
```yaml
search_method: "random"  # or "grid"
n_iter: 20              # only for random
```

Choosing n_iter: approximately sqrt(total combinations) to 2*sqrt(total combinations)

## MLflow Tracking

All runs automatically logged with:
- Hyperparameters
- Metrics: RMSE, MAE, R2, MAPE (train/valid/test)
- Model artifacts
- Search method used

## Team Workflow

1. Pull latest code and data: `git pull && dvc pull`
2. Make changes to config or code
3. Train models: `python src/train_models.py`
4. Review in MLflow UI
5. If good results, commit config: `git add config/ && git commit -m "Update model config"`
6. Promote best model: `python src/model_registry.py --promote <model_name> --stage Production`

## Adding New Models

Just add to config:
```yaml
models:
  xgboost:
    enabled: true
    class: "XGBRegressor"
    module: "xgboost"
    search_method: "random"
    n_iter: 30
    param_grid:
      n_estimators: [100, 200]
      learning_rate: [0.01, 0.1]
      max_depth: [3, 5, 7]
    cv_folds: 3
```

Any sklearn-compatible regressor works.

## Troubleshooting

**MLflow UI not starting:**
```bash
mlflow ui --port 5001  # Try different port
```

**Models training slowly:**
- Use `search_method: "random"` with lower `n_iter`
- Reduce `cv_folds` to 3
- Reduce parameter grid size

**Missing values error:**
Training script handles this automatically with median imputation.

**DVC issues:**
```bash
dvc status      # Check pipeline status
dvc repro -f    # Force rerun
```

## Documentation

- **[MLflow Setup](MLflow-Setup)** - Detailed MLflow configuration and registry usage
- **[Training Pipeline](Training-Pipeline)** - Complete pipeline documentation
- **[Hyperparameter Search](Hyperparameter-Search)** - Grid vs Random search guide
- **[Testing](Testing)** - Automated testing and validation guide
- **[Dataset](Dataset)** - Dataset description and schema

## Current Models

- Linear Regression (baseline)
- Ridge Regression
- Lasso Regression
- ElasticNet

All use 5-fold cross-validation. Ridge, Lasso, and ElasticNet use RandomizedSearchCV for efficiency.
