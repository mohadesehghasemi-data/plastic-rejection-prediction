# Plastic Rejection Rate Prediction

## Project Overview

This project focuses on predicting the rejection rate of individual production orders in a plastic molding manufacturing process using historical production data.

The objective is to estimate the percentage of rejected products for each order using information available before quality control.

## Business Problem

High rejection rates can lead to material waste, production inefficiency, and additional manufacturing costs.

Predicting rejection rates can help identify potentially problematic production orders and support better process monitoring.

## Target Variable

The target variable is the order-level rejection rate, calculated as:

\[
\text{Rejection Rate (\%)} =
\frac{\text{Producto\_rechazados}}{\text{Produccion\_total}}
\times 100
\]

The target is calculated separately for each production order.

The columns `Producto_rechazados` and `Produccion_total` are used to calculate the target and evaluate predictions. They are not used as model input features.

## Data Preparation

The project includes the following data preparation steps:

- Initial dataset inspection and data quality checks.
- Missing-value and duplicate-value analysis.
- Target variable calculation.
- Feature selection and leakage prevention.
- Numerical and categorical feature preprocessing.
- Extraction of date-related features.

Post-production and quality-outcome information is excluded from model inputs.

The availability of each process-related feature at prediction time should be confirmed with the manufacturing domain owner.

## Feature Categories

The selected input features include:

- Machine and production shift.
- Product name and product weight.
- Required production quantity.
- Mold cavities.
- Injection and holding pressure.
- Material and mold temperatures.
- Cycle and process timing parameters.
- Date-related features.

## Model Selection

### Baseline Model

The baseline predicts the mean rejection rate calculated from the training data for every order.

### Random Forest Regressor

RandomForestRegressor is used as the machine learning model.

The preprocessing workflow includes:

- SimpleImputer for missing values.
- OneHotEncoder for categorical features.
- ColumnTransformer for separate numerical and categorical preprocessing.
- Pipeline to combine preprocessing and model training.

### Implementation Note: CatBoost

The assignment suggested comparing a baseline model
with a machine learning model such as CatBoost.

During development, I attempted to install and import
CatBoost, but encountered technical compatibility
issues in my Windows/Anaconda environment.

To ensure project continuity, I implemented
RandomForestRegressor as an alternative machine
learning model.

Both Baseline and Random Forest were evaluated
using chronological data splitting and
Mean Absolute Error (MAE).

CatBoost was not successfully trained or evaluated
in this implementation.

All reported machine learning results refer to
Random Forest, not CatBoost.

## Time-Based Data Splitting

The dataset is divided chronologically:

- 70% of unique dates: Training set.
- 15% of unique dates: Validation set.
- 15% of unique dates: Test set.

Orders from the same calendar date are kept in the same split.

The test set contains the newest production orders and is reserved for final evaluation.

## Evaluation Metrics

The models are evaluated using:

- Mean Absolute Error (MAE) — primary metric.
- Mean Squared Error (MSE).
- Root Mean Squared Error (RMSE).
- R-squared (R²).

MAE is reported in percentage points of rejection rate.

### Final Test Results

### Final Test Results

The following results were obtained on the chronological test set.

| Model | MAE (percentage points) | MSE | RMSE | R2 |
|---|---:|---:|---:|---:|
| Baseline | 0.6894 | 0.6359 | 0.7974 | -0.0003 |
| Random Forest | 0.6907 | 0.6461 | 0.8038 | -0.0164 |

### Results Interpretation

Random Forest did not outperform the Baseline model
on the test dataset.

Its MAE was slightly higher than the Baseline MAE,
indicating no measurable improvement in prediction
accuracy in this implementation.

Both models produced negative R-squared values,
suggesting limited predictive performance on the
chronological test dataset.

Further feature investigation and error analysis
are needed to identify potential improvements.
| Model | MAE |
|---|---|
| Baseline | To be completed |
| Random Forest | To be completed |

No performance values are assumed or fabricated.

## Error Analysis

The project identifies test orders with the largest absolute prediction errors.

This analysis helps investigate cases where the model performs poorly and highlights production orders that may require further review.

Feature importance is also examined to understand which input variables the Random Forest model relies on most.

Feature importance does not imply causation.

## Project Structure

```text
plastic-rejection-prediction/
│
├── notebooks/
│   └── rejection_prediction_random_forest.ipynb
│
├── data/
│   └── modelo.xlsx  (not included)
│
├── results/
├── models/
├── reports/
│
├── README.md
├── requirements.txt
└── .gitignore
```

## Installation and Usage

1. Clone or download this repository.
2. Install the required Python packages:

```bash
pip install -r requirements.txt
```

3. Obtain authorized access to the original dataset.
4. Place the Excel file at `data/modelo.xlsx`.
5. Open the notebook:

```text
notebooks/rejection_prediction_random_forest.ipynb
```

6. Run the notebook cells in order.

The original production dataset is not included in this repository because publication permission has not been confirmed.

## Technologies Used

- Python
- Pandas
- NumPy
- Scikit-learn
- Random Forest
- Matplotlib
- Seaborn
- Jupyter Notebook

## Project Status

The Random Forest implementation and baseline comparison have been developed.

Final test metrics, prediction outputs, and the short analytical report should be verified before submission.