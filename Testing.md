# Testing

## Overview

The project includes automated testing integrated with DVC to ensure data quality and pipeline reliability.

## Test Structure

```
tests/
├── __init__.py
└── test_data_cleaning.py    # Data cleaning validation tests
```

## Running Tests

### Standalone Testing
```bash
# Run all tests
uv run pytest tests/ -v

# Run specific test file
uv run pytest tests/test_data_cleaning.py -v

# Run specific test function
uv run pytest tests/test_data_cleaning.py::test_casual_plus_registered_equals_cnt -v
```

### DVC Integration
```bash
# Run test stage only
uv run dvc repro test

# Run full pipeline including tests
uv run dvc repro
```

## Current Test Coverage

### Data Validation Tests

**test_missing_values_are_handled()**
- Validates that None values are properly converted to NaN
- Ensures missing data is handled gracefully

**test_non_numeric_values_converted_to_nan()**
- Tests that invalid strings (e.g., 'invalid') are converted to NaN
- Protects against data type errors

**test_data_types_after_conversion()**
- Verifies float columns remain float type
- Verifies integer columns are properly typed
- Ensures type consistency after cleaning

### Business Logic Tests

**test_casual_plus_registered_equals_cnt()**
- Validates core relationship: `casual + registered = cnt`
- Checks no negative values exist
- Verifies all counts are integers

**test_inconsistent_counts_are_fixed()**
- Tests correction of inconsistent count relationships
- Ensures data cleaning properly fixes violations

**test_negative_values_are_converted_to_absolute()**
- Validates negative values are converted to absolute values
- Ensures no negative counts remain after cleaning

## DVC Test Stage

Defined in `dvc.yaml`:
```yaml
test:
  cmd: uv run pytest tests/ -v
  deps:
    - tests/test_data_cleaning.py
    - src/data_cleaning.py
```

The test stage:
- Runs automatically when dependencies change
- Validates data cleaning logic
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

## Recommended Tests to Add

### Data Validation
- Season values in [1, 2, 3, 4]
- Hour values in [0-23]
- Month values in [1-12]
- Weekday values in [0-6]
- Weather situation in [1-4]

### Edge Cases
- Empty DataFrames
- All missing values in a column
- Duplicate row handling

### Model Testing
- Model output shapes
- Prediction ranges
- Model performance thresholds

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

## Debugging Test Failures

### View detailed output
```bash
uv run pytest tests/ -v -s
```

### Run single test with print statements
```bash
uv run pytest tests/test_data_cleaning.py::test_name -v -s
```

### Check test data
Add print statements to see intermediate values:
```python
def test_example():
    result = function(data)
    print(f"Result: {result}")  # Will show with -s flag
    assert condition
```


