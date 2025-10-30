# MLflow Setup

## Local Tracking

```bash
mlflow ui --port 5000
```

Tracking data stored in `mlruns/` (gitignored).

## Configuration

Edit `config/models_config.yaml`:

```yaml
mlflow:
  experiment_name: "bike_sharing_demand"
  tracking_uri: "file:./mlruns"  # Change for remote tracking
```

## What Gets Logged

Per training run:
- Hyperparameters (including search method, n_iter)
- Metrics: RMSE, MAE, R2, MAPE (train/valid/test)
- Artifacts: MLflow model, pickle file, param_grid JSON

## Model Registry

### List Models
```bash
python src/model_registry.py --list
```

### Compare Top Models
```bash
python src/model_registry.py --compare --top-n 10
```

### Promote Model
```bash
# To Staging
python src/model_registry.py --promote bike_sharing_ridge_regression --stage Staging

# To Production
python src/model_registry.py --promote bike_sharing_ridge_regression --version 2 --stage Production
```

### Auto-Promotion
```bash
python src/model_registry.py --auto-promote
```

Promotes best model to Staging if meets thresholds in config:
```yaml
registry:
  staging_threshold:
    rmse: 100
    r2: 0.5
```

## Loading Models

### From Registry
```python
import mlflow

model = mlflow.pyfunc.load_model("models:/bike_sharing_ridge_regression/Production")
predictions = model.predict(X_new)
```

### From Run ID
```python
model = mlflow.sklearn.load_model("runs:/abc123.../model")
```

### Pickle File
```python
import pickle

with open('models/modelo_ridge_regression.pickle', 'rb') as f:
    model = pickle.load(f)
```

## Remote Tracking (Optional)

For team collaboration, set up remote tracking server:

```bash
# Start server (one team member)
mlflow server --host 0.0.0.0 --port 5000

# Update config for all team members
mlflow:
  tracking_uri: "http://server-ip:5000"
```

Or use S3:
```yaml
mlflow:
  tracking_uri: "s3://your-bucket/mlruns"
```

## Experiment Organization

- One experiment per dataset/problem
- Use run names to identify model type
- Tag runs with metadata (data_version, purpose, author)
- Archive old experiments when no longer relevant

## Troubleshooting

**Port already in use:**
```bash
mlflow ui --port 5001
```

**Models not registering:**
Check `auto_register: true` in config

**Large artifact storage:**
Configure artifact location separately:
```bash
mlflow server --default-artifact-root s3://bucket/artifacts
```
