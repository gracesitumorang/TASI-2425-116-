# Liver Contribution Prediction Model

This project aims to predict liver hepatocyte contribution using TSS coverage data and machine learning techniques.

## Table of Contents
1. [Project Overview](#project-overview)
2. [Dataset Description](#dataset-description)
3. [Data Preprocessing](#data-preprocessing)
4. [Feature Engineering](#feature-engineering)
5. [Model Development](#model-development)
6. [Model Evaluation](#model-evaluation)
7. [Results](#results)
8. [Feature Importance](#feature-importance)
9. [Usage](#usage)
10. [How to Run](#how-to-run)
11. [Limitations](#limitations)
12. [Dependencies](#dependencies)
13. [File Structure](#file-structure)
14. [References](#references)
15. [Contact](#contact)
16. [Acknowledgments](#acknowledgments)
17. [License](#license)

## Project Overview
The goal is to develop a predictive model for liver hepatocyte contribution using:
- Tissue measurement data (Liver-Hep values)
- Genomic coverage data from liver samples
- Various machine learning algorithms with hyperparameter tuning

## Dataset Description
### Input Data
1. **Tissue Measurements** (`440samples-nature.xlsx`)
   - Contains Liver-Hep measurements for 440 samples
   - Biologically relevant range: 0.0 < Liver-Hep < 0.20

2. **Coverage Data** (`nat_pop.std_TSS_cov.csv`)
   - Contains genomic coverage data for liver samples
   - Processed to extract coverage values for specific genomic regions

### Processed Data
- `target_transformation_results.pkl`: Contains transformation parameters for target variable
- `merged_df.pkl`: Combined and preprocessed dataset for modeling

## Data Preprocessing
Key preprocessing steps:
1. **Target Variable Transformation**
   - Applied Box-Cox transformation to normalize Liver-Hep values
   - Removed outliers using IQR method (1.5x multiplier)
   - Visualized distributions before/after transformation

2. **Feature Processing**
   - Calculated coverage statistics (mean, count)
   - Filtered features with insufficient observations (MIN_COUNT_THRESHOLD = 4)
   - Transformed coverage values (50 - original value)

3. **Data Integration**
   - Merged tissue measurements with coverage data
   - Final dataset: 411 samples × 42 features

## Feature Engineering
1. **Dimensionality Reduction**
   - Applied PCA with variance threshold (95%)
   - Selected 32 principal components
   - Explained variance:
     - PC1: 26.5%
     - Cumulative up to PC32: 95.1%

2. **Feature Selection**
   - Analyzed correlation between features and target
   - Kept features with correlation > 0.25 (CORRELATION_THRESHOLD)

## Model Development
### Implemented Models
1. Baseline Models:
   - Linear Regression
   - ElasticNet
   - KNN (k=2,4,8)
   - SVR
   - Random Forest (max_depth=2,3)
   - XGBoost
   - LightGBM
   - CatBoost

2. Tuned Models:
   - Random Forest (optimized)
   - LightGBM (optimized)
   - XGBoost (optimized)

### Hyperparameter Tuning
Used GridSearchCV with 16-fold stratified cross-validation:
```python
param_grids = {
    'RandomForest': {
        'n_estimators': [100, 200],
        'max_depth': [3, 5, 7],
        'min_samples_split': [2, 5],
        'max_features': ['sqrt', 0.8]
    },
    'LightGBM': {
        'n_estimators': [100, 200],
        'max_depth': [3, 5, -1],
        'learning_rate': [0.1, 0.05],
        'num_leaves': [31, 63],
        'reg_alpha': [0, 0.1],
        'reg_lambda': [0, 0.1]
    },
    'XGBoost': {
        'n_estimators': [100, 200],
        'max_depth': [3, 5, 7],
        'learning_rate': [0.1, 0.05],
        'subsample': [0.8, 1.0],
        'colsample_bytree': [0.8, 1.0],
        'gamma': [0, 0.1]
    }
}
```

## Model Evaluation

### Evaluation Metrics
- Mean Absolute Error (MAE)
- Mean Squared Error (MSE)
- Root Mean Squared Error (RMSE)
- R² Score

### Cross-Validation
- 16-fold stratified cross-validation
- Evaluation performed in both transformed and original scales

### Results Summary

| Model          | MAE    | MSE    | RMSE   | R²     |
|----------------|--------|--------|--------|--------|
| Baseline RF3   | 0.0171 | 0.0006 | 0.0248 | 0.3648 |
| Tuned XGBoost  | 0.0165 | 0.0006 | 0.0241 | 0.3925 |

## Results
- **Best Baseline Model:** RandomForest3 (max_depth=3)
  - R²: 0.3648 (±36.03%)
  - MAE: 0.0171 (±13.87%)
- **Best Tuned Model:** XGBoost
  - R²: 0.3925 (±34.20%)
  - MAE: 0.0165 (±13.71%)

### Key Findings
- Tree-based models outperformed linear models
- Hyperparameter tuning improved XGBoost performance by ~7.6% (R²)
- Model errors are consistent across cross-validation folds

## Feature Importance
### Top Predictive Features Identified:
1. Liver_chr10_0
2. Liver_chr3_1
3. Liver_chr1_0

### Top 5 Features from SHAP Analysis:
1. PC1 (26.5% variance explained)
2. PC2 (45.8% cumulative variance)
3. PC3 (50.7% cumulative variance)
4. PC4 (54.1% cumulative variance)
5. PC5 (56.9% cumulative variance)

## Usage

### Data Preparation

```python
# Load and preprocess data
tissue_df = pd.read_excel("path/to/440samples-nature.xlsx")
coverage_df = pd.read_csv("path/to/nat_pop.std_TSS_cov.csv")

# Apply preprocessing steps (see code for details)
```

### Model Training
```python
# Load preprocessed data
df = joblib.load("path/to/merged_df.pkl")

# Split features and target
X = df.drop(["Liver-Hep_transformed"], axis=1)
y = df["Liver-Hep_transformed"]

# Train best model
best_model = XGBRegressor(
    colsample_bytree=0.8,
    gamma=0,
    learning_rate=0.1,
    max_depth=3,
    n_estimators=200,
    subsample=1.0,
    random_state=42
)
best_model.fit(X, y)
```

### Model Evaluation
```python
# Cross-validation evaluation
results = evaluate_model(best_model, X, y, cv, lambda_value)

# Plot predictions
plot_predictions(best_model, X, y, lambda_value, cv)
```

## How to Run

### Prerequisites:
1. Python 3.8+
2. Required packages (see requirements.txt)

### Installation:
```bash
pip install -r requirements.txt
```

### Execution:
1. Run preprocessing:
```bash
python scripts/preprocessing.py
```

2. Run modeling pipeline:
```bash
python scripts/modeling.py
```

## Limitations
- Limited by sample size (n=411 after preprocessing)

## Dependencies
- Python 3.7+
- Required packages:
  - numpy
  - pandas
  - scipy
  - scikit-learn
  - matplotlib
  - seaborn
  - xgboost
  - lightgbm
  - catboost
  - shap
  - joblib

## File Structure
```
.
├── data/
│   ├── raw/
│   │   ├── 440samples-nature.xlsx
│   │   └── nat_pop.std_TSS_cov.csv
│   └── processed/
│       ├── target_transformation_results.pkl
│       └── merged_df.pkl
├── notebooks/
│   ├── 01_data_preprocessing.ipynb
│   ├── 02_feature_engineering.ipynb
│   ├── 03_model_development.ipynb
│   └── 04_model_evaluation.ipynb
├── src/
│   ├── __init__.py
│   ├── preprocessing.py
│   ├── feature_engineering.py
│   ├── modeling.py
│   └── evaluation.py
├── scripts/
│   ├── preprocessing.py
│   └── modeling.py
├── requirements.txt
├── README.md
└── LICENSE
```

## References
1. Box-Cox Transformation: Box, G. E. P. & Cox, D. R. (1964)
2. SHAP Analysis: Lundberg & Lee (2017)
3. Scikit-learn: Pedregosa et al. (2011)

## Contact
TASI-2425-116  
Grace Christina Yohanna Situmorang  
12S21058  
iss21058@students.del.ac.id  
Information Systems  
Faculty of Informatics and Electrical Engineering  
Institut Teknologi Del

## Acknowledgments
- Thanks to BGI for providing the datasets
- Guidance from project coordinator and advisors

## License
[License information would go here]
