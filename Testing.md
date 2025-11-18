# Testing

## Overview

The project includes comprehensive automated testing integrated with DVC to ensure data quality, pipeline reliability, and API correctness. Tests are organized into unit tests, integration tests, and API tests.

## Test Structure

```
tests/
├── __init__.py
├── test_data_cleaning.py          # Unit tests: Data cleaning validation
├── test_data_split.py              # Unit tests: Data splitting and preprocessing
├── test_clean_utils.py             # Unit tests: Utility functions
├── test_imports.py                 # Unit tests: Import smoke tests
├── test_pipeline_integration.py    # Integration tests: End-to-end pipeline
└── test_api.py                     # API tests: FastAPI endpoints
```

## Running Tests

### Quick Command
```bash
# Run all tests with a single command
pytest -q
```

### Standalone Testing
```bash
# Run all tests with verbose output
uv run pytest tests/ -v

# Run all tests quietly (less output)
uv run pytest tests/ -q

# Run specific test file
uv run pytest tests/test_data_cleaning.py -v

# Run specific test function
uv run pytest tests/test_data_cleaning.py::test_casual_plus_registered_equals_cnt -v

# Run tests by marker (category)
uv run pytest -m unit           # Run only unit tests
uv run pytest -m integration    # Run only integration tests
uv run pytest -m api            # Run only API tests

# Run tests matching a pattern
uv run pytest -k "split"        # Run tests with 'split' in name
uv run pytest -k "not slow"     # Skip slow tests
```

### DVC Integration
```bash
# Run test stage only
uv run dvc repro test

# Run full pipeline including tests
uv run dvc repro
```

## Current Test Coverage

### Unit Tests

#### Data Cleaning Tests (`test_data_cleaning.py`)
- **test_missing_values_are_handled()**: Validates None → NaN conversion
- **test_non_numeric_values_converted_to_nan()**: Tests invalid string handling
- **test_data_types_after_conversion()**: Verifies type consistency
- **test_casual_plus_registered_equals_cnt()**: Validates count relationships
- **test_inconsistent_counts_are_fixed()**: Tests inconsistency correction
- **test_negative_values_are_converted_to_absolute()**: Validates absolute value conversion

#### Data Split Tests (`test_data_split.py`)
- **TestConvertColumnTypes**: Categorical and numeric type conversions
- **TestSplitData**: Train/valid/test splitting, proportions, reproducibility
- **TestScaleFeatures**: MinMax scaling, value ranges, scaler fitting
- **TestDataSplitIntegration**: Complete preprocessing pipeline flow

#### Clean Utils Tests (`test_clean_utils.py`)
- **TestCleanWeatherVar**: Out-of-range value handling, backfill logic
- **TestToInt**: Float to Int64 conversion with NaN handling
- **TestFixHour**: Hour assignment for 24/25 record scenarios
- **TestDetectOutliers**: IQR-based outlier detection with various thresholds

#### Import Tests (`test_imports.py`)
- Smoke tests for all module imports
- Validates code can be imported without errors

### Integration Tests

#### Pipeline Integration Tests (`test_pipeline_integration.py`)
- **TestDataCleaningPipeline**: Multi-step cleaning pipeline validation
- **TestDataSplitPipeline**: Complete split and scale workflow
- **TestEndToEndPipeline**: Raw data → cleaned → splits with file I/O
- **TestPipelineDataQuality**: Data quality checks throughout pipeline

These tests validate:
- Complete data flow from raw to processed
- Data cleaning maintains relationships (casual + registered = cnt)
- Splitting produces correct proportions (70/15/15)
- Scaling preserves data relationships
- No data leakage between splits
- Output is ready for model training

### API Tests

#### FastAPI Endpoint Tests (`test_api.py`)
- **TestCommonValidation**: Input validation logic
- **TestParseModelId**: Model ID parsing (name:version format)
- **TestAPIEndpointsWithMocking**: Predict, model info, list models (mocked)
- **TestAPIInputValidation**: Request/response schema validation
- **TestModelCaching**: Model caching behavior
- **TestAPIWithRealMLflow** (optional): Tests with real MLflow server

These tests validate:
- Prediction endpoint accepts valid features
- Invalid inputs return proper error codes (400, 422, 404)
- Model info endpoint returns metadata
- Model listing works correctly
- Model caching reduces MLflow calls
- Request/response schemas enforce data contracts

## DVC Test Stage

Defined in `dvc.yaml`:
```yaml
test:
  cmd: uv run pytest tests/ -v
  deps:
    - tests/test_data_cleaning.py
    - tests/test_data_split.py
    - tests/test_clean_utils.py
    - tests/test_pipeline_integration.py
    - tests/test_imports.py
    - src/data_cleaning.py
    - src/data_split.py
    - src/clean_utils.py
    - pytest.ini
```

The test stage:
- Runs automatically when dependencies change
- Validates data cleaning, splitting, and preprocessing logic
- Tests utility functions used throughout the pipeline
- Includes integration tests for end-to-end flows
- Integrates with the overall pipeline

## Adding New Tests

### 1. Create Test Function

Add to `tests/test_data_cleaning.py`:
```python
def test_your_validation():
    """Test description"""
    # Create test data
    data = {...}
    df = pd.DataFrame(data)

    # Apply function
    result = your_function(df)

    # Assert expected behavior
    assert condition, "Error message"
```

### 2. Update DVC Dependencies (if needed)

If testing new source files, update `dvc.yaml`:
```yaml
test:
  cmd: uv run pytest tests/ -v
  deps:
    - tests/test_data_cleaning.py
    - tests/test_new_file.py        # Add new test file
    - src/data_cleaning.py
    - src/new_module.py              # Add new source file
```

### 3. Run Tests

```bash
uv run pytest tests/ -v
uv run dvc repro test
```

## Test Categories and Markers

Tests are organized using pytest markers defined in `pytest.ini`:

- **@pytest.mark.unit**: Unit tests for individual functions
- **@pytest.mark.integration**: Integration tests for pipeline flows
- **@pytest.mark.api**: API endpoint tests
- **@pytest.mark.slow**: Tests that take significant time
- **@pytest.mark.mlflow**: Tests requiring MLflow server
- **@pytest.mark.requires_data**: Tests requiring actual data files

## Pytest Configuration

The project uses `pytest.ini` for configuration:
- Verbose output by default
- Short traceback format
- Test discovery in `tests/` directory
- Marker validation enabled
- Warning suppression for cleaner output

## Test Coverage Summary

| Category | Files | Focus Area |
|----------|-------|------------|
| Unit Tests | 4 files | Individual functions and modules |
| Integration Tests | 1 file | End-to-end pipeline flows |
| API Tests | 1 file | FastAPI endpoints and validation |
| **Total** | **6 test files** | **100+ test cases** |

### Coverage Areas

The test suite covers the following areas:

- Data loading and type conversion
- Missing value handling
- Data cleaning and validation
- Outlier detection and removal
- Count variable relationships (casual + registered = cnt)
- Data splitting (train/valid/test)
- Feature scaling (MinMaxScaler)
- Categorical encoding (one-hot)
- End-to-end pipeline flow
- API request/response validation
- Model prediction inference
- Model caching behavior

## Test Best Practices

1. **Keep tests simple and focused** - One concept per test
2. **Use descriptive names** - Test function names should explain what they test
3. **Include assertions with messages** - Makes failures easier to debug
4. **Test edge cases** - Empty data, all nulls, extreme values
5. **Update tests with code changes** - Keep tests in sync with implementation

## Continuous Integration

Tests run as part of the DVC pipeline, ensuring:
- Data quality is validated before training
- Changes don't break existing functionality
- Pipeline reproducibility

## Key Test Validations

The test suite validates the following critical aspects:

### 1. Preprocessing Functions

The tests verify that preprocessing functions handle data correctly:

- Type conversion from strings to numbers and dates
- Missing value imputation strategies
- Categorical variable encoding
- Feature scaling to the [0, 1] range

### 2. Data Quality

Tests ensure data quality is maintained throughout the pipeline:

- No infinite values in numeric columns
- Count relationships are preserved: casual + registered = cnt
- No negative values remain in count columns
- All values fall within valid ranges (temp/hum in [0,1], season in [1-4], etc.)

### 3. Pipeline Flow

Integration tests verify the complete data flow:

- Raw data is successfully transformed into cleaned data
- Cleaned data is properly split into train/valid/test sets
- File I/O operations work correctly
- At least 80% of rows are retained after cleaning

### 4. Model Inference

API tests validate the inference endpoints:

- Prediction endpoint returns valid numerical predictions
- Input validation catches errors before they reach the model
- Model caching reduces redundant MLflow server calls
- Appropriate HTTP error codes are returned (400 for bad requests, 404 for missing models, 422 for validation errors, 500 for server errors)

## Debugging Test Failures

### View detailed output
```bash
uv run pytest tests/ -v -s
```

### Run single test with print statements
```bash
uv run pytest tests/test_data_cleaning.py::test_name -v -s
```

### Show test execution summary
```bash
uv run pytest tests/ -v --tb=short
```

### Run last failed tests only
```bash
uv run pytest --lf
```

### Check test data
Add print statements to see intermediate values:
```python
def test_example():
    result = function(data)
    print(f"Result: {result}")  # Will show with -s flag
    assert condition
```

## Running Specific Test Groups

```bash
# Run only fast tests (exclude slow tests)
uv run pytest -m "not slow"

# Run unit tests only
uv run pytest -m unit

# Run integration and API tests
uv run pytest -m "integration or api"

# Run tests for a specific module
uv run pytest tests/test_data_split.py -v

# Run tests matching pattern
uv run pytest -k "scale" -v  # All tests with 'scale' in name
```


