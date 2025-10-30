# Dataset Documentation

## Overview

Bike sharing demand prediction using hourly rental data from Capital Bikeshare (Washington DC).

**Time Period:** 2011-2012
**Granularity:** Hourly records
**Task:** Regression (predict total bike rentals)

## Features

### Temporal Variables

| Feature | Type | Values | Description |
|---------|------|--------|-------------|
| season | Categorical | 1-4 | 1=Spring, 2=Summer, 3=Fall, 4=Winter |
| yr | Binary | 0-1 | 0=2011, 1=2012 |
| mnth | Categorical | 1-12 | Month of year |
| hr | Integer | 0-23 | Hour of day |
| weekday | Categorical | 0-6 | Day of week (0=Sunday) |
| holiday | Binary | 0-1 | 1 if US federal holiday |
| workingday | Binary | 0-1 | 1 if not weekend or holiday |

### Weather Variables

| Feature | Type | Range | Description |
|---------|------|-------|-------------|
| weathersit | Categorical | 1-4 | 1=Clear, 2=Mist, 3=Light Snow/Rain, 4=Heavy Rain |
| temp | Normalized | 0-1 | Temperature in Celsius, normalized |
| atemp | Normalized | 0-1 | Feels-like temperature, normalized |
| hum | Normalized | 0-1 | Humidity, normalized |
| windspeed | Normalized | 0-1 | Wind speed, normalized |

### Target Variables

| Feature | Type | Description |
|---------|------|-------------|
| casual | Integer | Casual user rentals |
| registered | Integer | Registered user rentals |
| cnt | Integer | Total rentals (casual + registered) |

**Important:** cnt = casual + registered (enforced during cleaning)

## Data Files

```
data/raw/bike_sharing_modified.csv       # Original with injected noise
data/processed/bike_sharing_cleaned.csv  # After cleaning
data/processed/train.csv                 # 70% - Training set
data/processed/valid.csv                 # 15% - Validation set
data/processed/test.csv                  # 15% - Test set
```

## Data Cleaning

Applied in `src/data_cleaning.py`:

1. **Non-numeric value handling** - Replaced error strings with NaN
2. **Temporal validation** - Fixed invalid season/year/month/hour/weekday values
3. **Weather bounds** - Corrected out-of-range weather variables
4. **Holiday correction** - Validated against US federal holidays
5. **Outlier treatment** - IQR method (multiplier=2.5), replaced with median
6. **Relationship enforcement** - Ensured casual + registered = cnt
7. **Negative value removal** - Dropped rows with negative counts
8. **Duplicate removal** - Removed duplicate records

After cleaning: 17,726 rows to 17,355 rows

## Preprocessing

Applied in `src/DataSplit.py`:

1. **Categorical encoding** - One-hot encoding for season, month, weekday, weathersit
2. **Scaling** - MinMaxScaler for temp, atemp, hum, windspeed, cnt
3. **Dropped features** - instant, dteday, casual, registered (redundant or not needed)

Final feature count: 31 features (after one-hot encoding)

## Data Split

- **Training:** 12,148 samples (70%)
- **Validation:** 2,603 samples (15%)
- **Test:** 2,604 samples (15%)

Split is random, stratification not used (continuous target).

## Known Issues

1. **Original data quality** - Modified dataset includes intentional noise for learning purposes
2. **Missing values** - Handled automatically during training (median imputation)
3. **Weathersit category 4** - Very rare, may cause issues with small samples
4. **Seasonality** - Strong patterns by hour and season, important for model performance

## Feature Importance Notes

Based on domain knowledge and initial EDA:

**High impact:**
- hr (hour of day) - Strong daily patterns
- season - Seasonal demand variation
- weathersit - Weather affects ridership
- temp/atemp - Temperature correlation with demand

**Medium impact:**
- workingday - Commuting patterns
- yr - Growth trend
- hum/windspeed - Weather factors

**Low impact:**
- holiday - Rare occurrence
- weekday - Moderate patterns

## Target Distribution

**Training set:**
- Mean: ~190 rentals/hour
- Min: 1 rental
- Max: ~900 rentals
- Distribution: Right-skewed, most hours have low-moderate demand

Models predict normalized cnt (0-1 scale), denormalize for interpretation.

## Usage Tips

**For modeling:**
- Hour and season are most predictive
- Consider interaction features (hour x workingday)
- Weather variables work best as continuous, not binned
- Target is count data but treated as continuous regression

**For interpretation:**
- Remember cnt is scaled (multiply predictions by scaler max)
- casual + registered should sum to cnt
- Check predictions don't go negative

## Data Access

```python
import pandas as pd

# Load processed data
train = pd.read_csv('data/processed/train.csv')
valid = pd.read_csv('data/processed/valid.csv')
test = pd.read_csv('data/processed/test.csv')

# Target column
target = 'cnt'
X_train = train.drop(columns=[target])
y_train = train[target]
```

## Source

Dataset adapted from UCI Machine Learning Repository:
Bike Sharing Dataset
https://archive.ics.uci.edu/ml/datasets/bike+sharing+dataset

Original paper: Fanaee-T, Hadi, and Gama, Joao, "Event labeling combining ensemble detectors and background knowledge", Progress in Artificial Intelligence (2013).
