# Car Price Prediction with Machine Learning

## 1. Project Overview

This project develops regression models to estimate used-car selling prices from vehicle characteristics, including present price, kilometres driven, car age, owner count, brand, fuel type, seller type, and transmission.

## 2. Project Objectives

1. Load and inspect the CarDekho used-car dataset.
2. Check data types, missing values, duplicates, and descriptive statistics.
3. Clean numerical and categorical data.
4. Engineer car age and an approximate brand feature.
5. Explore selling-price distributions and feature relationships.
6. Train and compare three regression models.
7. Evaluate performance using MAE, RMSE, and R².
8. Examine permutation feature importance.

## 3. Dataset Information

The included `car data.csv` file is a 301-row, 9-column CarDekho used-car dataset mirror. It contains car name, manufacturing year, selling price, present price, kilometres driven, fuel type, seller type, transmission, and previous-owner count. The notebook reads this local file and does not require an internet connection. Dataset mirror: [CarDekho vehicle dataset CSV](https://raw.githubusercontent.com/RimjimRazdan/cars_price_prediction/master/car%20data.csv). Verify the source dataset's price units and context before interpreting values as current market prices.

## 4. Technologies and Libraries Used

- Python 3
- NumPy
- Pandas
- Matplotlib
- Seaborn
- Scikit-learn
- Jupyter Notebook

## 5. Exploratory Data Analysis (EDA)

1. Inspect dataset dimensions, columns, and data types.
2. Check missing values, duplicates, and descriptive statistics.
3. Plot selling-price distribution.
4. Compare selling prices across fuel type, seller type, and transmission.
5. Plot price relationships with car age, kilometres driven, and present price.
6. Generate a numerical correlation heatmap.

## 6. Data Preparation and Feature Engineering

The notebook removes exact duplicate rows, standardizes categorical text, converts numeric columns, imputes missing predictor values, and removes rows without a target or car name. It engineers `Car_Age` from the manufacturing year and an approximate `Brand` from the first token of the car name. Brand extraction is a simplifying heuristic, not a complete vehicle-name parser. Scaling and One-Hot Encoding are applied inside Scikit-learn pipelines to keep preprocessing within model fitting.

## 7. Model Development

An 80:20 train-test split is used. Three regression pipelines are trained:

### Linear Regression

Baseline linear regression model.

### Random Forest Regressor

Tree-ensemble model that can capture non-linear patterns.

### Gradient Boosting Regressor

Sequential tree-ensemble model that attempts to improve predictions by fitting successive trees to prior errors.

## 8. Model Evaluation

The models are compared using Mean Absolute Error (MAE), Root Mean Squared Error (RMSE), and R² on the held-out test set. The executed notebook produced the following rounded results:

| Model | MAE | RMSE | R² |
|---|---:|---:|---:|
| Linear Regression | 1.47 | 2.80 | 0.70 |
| Random Forest | 1.38 | 3.32 | 0.57 |
| Gradient Boosting | 1.32 | 2.78 | 0.70 |

Values are rounded to two decimal places.

## 9. Best Model Selection

Gradient Boosting Regressor was selected because it achieved the lowest test-set RMSE (2.78) among the three models in the executed run. Actual-versus-predicted and residual plots are generated for this model.

## 10. Feature Analysis and Interpretation

Permutation importance is calculated on the held-out test data for the selected pipeline. Present_Price had the largest importance, followed by Car_Age and Kms_Driven in the executed run. Importance measures predictive reliance when a feature is shuffled; it is not evidence of a causal relationship.

## 11. Conclusion

The project demonstrates data cleaning, feature engineering, visualization, categorical encoding, regression modelling, and evaluation. The dataset is relatively small and may not represent current used-car market conditions. Brand extraction is approximate, and model outputs should not be treated as verified vehicle valuations.

## 12. Project Structure

```text
OIBSIP/
└── DataScience-Task3-CarPricePrediction/
    ├── NehaPraveen_Task3.ipynb
    ├── car data.csv
    ├── README.md
    └── screenshots/
```

## 13. Project Screenshots

The `screenshots/` directory contains the notebook's generated outputs:

| File | Description |
|---|---|
| `selling_price_distribution.png` | Distribution of used-car selling prices. |
| `categorical_price_boxplots.png` | Price distributions across categorical features. |
| `price_relationship_scatterplots.png` | Price against age, mileage, and present price. |
| `correlation_heatmap.png` | Correlations between numerical features. |
| `model_comparison.png` | Comparison of regression metrics. |
| `actual_vs_predicted.png` | Actual versus predicted prices for the selected model. |
| `residual_plot.png` | Residuals against predicted prices. |
| `residual_distribution.png` | Distribution of model residuals. |
| `feature_importance.png` | Permutation importance for the selected model. |

## 14. How to Run the Project

### Prerequisites

- Python 3.10 or later
- Git
- VS Code or Jupyter Notebook

### Step 1: Clone the Repository

```bash
git clone https://github.com/velata-exe/OIBSIP.git
```

### Step 2: Navigate to the Repository

```bash
cd OIBSIP
```

### Step 3: Create and Activate a Virtual Environment (Windows PowerShell)

```powershell
python -m venv .venv
.\.venv\Scripts\Activate.ps1
```

### Step 4: Install Required Libraries

```bash
pip install -r requirements.txt
```

### Step 5: Launch the Notebook

```bash
jupyter notebook DataScience-Task3-CarPricePrediction/NehaPraveen_Task3.ipynb
```

### Step 6: Run the Notebook

Run all cells from top to bottom. Keep any supplied CSV file in the task folder. The notebooks use the included local datasets; Task 1 uses Scikit-learn's built-in Iris dataset and does not require a CSV file.

## 15. Repository Information

- **GitHub Repository:** https://github.com/velata-exe/OIBSIP
- **Project Directory:** `DataScience-Task3-CarPricePrediction`
- **Notebook:** `NehaPraveen_Task3.ipynb`

## 16. Internship Information

- **Organization:** Oasis Infobyte
- **Program:** Data Science Internship
- **Program Code:** OIBSIP
- **Task Number:** Task 3
- **Project Title:** Car Price Prediction with Machine Learning

## 17. Acknowledgements

I would like to thank Oasis Infobyte for providing this internship opportunity and the opportunity to gain practical experience in data analysis, visualization, and machine learning. Dataset sources are acknowledged in the Dataset Information section.
