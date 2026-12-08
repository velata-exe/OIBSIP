# Sales Prediction Using Python

## 1. Project Overview

This project develops regression models to predict product sales from advertising expenditure across TV, Radio, and Newspaper channels. It explores relationships in the Advertising dataset, compares regression models, and interprets the models’ feature contributions.

## 2. Project Objectives

1. Load and inspect the Advertising dataset.
2. Perform exploratory data analysis and visualize feature relationships.
3. Check missing values and duplicate records.
4. Analyze correlations between advertising channels and sales.
5. Train a Linear Regression baseline and a Random Forest Regressor.
6. Evaluate both models using MAE, RMSE, and R².
7. Analyze residuals and advertising-channel importance.

## 3. Dataset Information

The included `Advertising.csv` file contains 200 observations and four columns: `Tv`, `Radio`, `Newspaper`, and `Sales`. The first three columns are advertising expenditure features and `Sales` is the target. The notebook loads the local CSV and does not require an internet connection. The classic dataset is available from [An Introduction to Statistical Learning](https://www.statlearning.com/s/Advertising.csv).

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
2. Check missing values, duplicate records, and descriptive statistics.
3. Generate a pairplot for all numerical features.
4. Plot Sales against TV, Radio, and Newspaper individually.
5. Generate a correlation heatmap.

## 6. Data Preparation and Feature Engineering

The notebook removes duplicate records and checks for missing values. `Tv`, `Radio`, and `Newspaper` are used as independent variables, while `Sales` is the target. The data is split into training and testing sets using an 80:20 ratio and a fixed random state.

## 7. Model Development

### Linear Regression

Linear Regression is used as the baseline model and estimates a linear relationship between advertising expenditure and sales.

### Random Forest Regressor

Random Forest is used as an additional model. It combines decision trees and can capture non-linear patterns.

## 8. Model Evaluation

The models are evaluated using Mean Absolute Error (MAE), Root Mean Squared Error (RMSE), and R² on the held-out test set. The executed notebook produced these results:

| Model | MAE | RMSE | R² |
|---|---:|---:|---:|
| Linear Regression | 1.4608 | 1.7816 | 0.8994 |
| Random Forest | 0.6287 | 0.7572 | 0.9818 |

## 9. Best Model Selection

Random Forest Regressor was selected because it achieved lower MAE and RMSE and a higher R² score than Linear Regression on the saved test split. The selection is specific to this split and does not guarantee the same ranking on every dataset.

## 10. Feature Analysis and Interpretation

Linear Regression coefficients and Random Forest feature importance are examined. In the executed Random Forest model, TV had the highest importance, followed by Radio and Newspaper. These values describe model associations and predictive reliance; they do not prove that changing advertising expenditure causes sales to change.

## 11. Conclusion

The project demonstrates exploratory data analysis, visualization, regression modelling, model comparison, residual analysis, and feature interpretation. Random Forest performed better on the selected test split. The dataset is relatively small, and observed relationships should not be interpreted as causal effects.

## 12. Project Structure

```text
OIBSIP/
└── DataScience-Task5-SalesPrediction/
    ├── NehaPraveen_Task5.ipynb
    ├── Advertising.csv
    ├── README.md
    └── screenshots/
```

## 13. Project Screenshots

The `screenshots/` directory contains the notebook's generated outputs:

| File | Description |
|---|---|
| `pairplot.png` | Pairwise relationships between numerical features. |
| `scatter_plots.png` | Sales relationships with TV, Radio, and Newspaper. |
| `correlation_heatmap.png` | Correlations between advertising features and Sales. |
| `model_comparison.png` | Comparison of regression metrics. |
| `actual_vs_predicted.png` | Actual and predicted Sales values. |
| `residual_plot.png` | Residuals against predicted Sales. |
| `residual_distribution.png` | Distribution of residuals. |
| `feature_importance.png` | Random Forest feature importance. |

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
jupyter notebook DataScience-Task5-SalesPrediction/NehaPraveen_Task5.ipynb
```

### Step 6: Run the Notebook

Run all cells from top to bottom. Keep any supplied CSV file in the task folder. The notebooks use the included local datasets; Task 1 uses Scikit-learn's built-in Iris dataset and does not require a CSV file.

## 15. Repository Information

- **GitHub Repository:** https://github.com/velata-exe/OIBSIP
- **Project Directory:** `DataScience-Task5-SalesPrediction`
- **Notebook:** `NehaPraveen_Task5.ipynb`

## 16. Internship Information

- **Organization:** Oasis Infobyte
- **Program:** Data Science Internship
- **Program Code:** OIBSIP
- **Task Number:** Task 5
- **Project Title:** Sales Prediction Using Python

## 17. Acknowledgements

I would like to thank Oasis Infobyte for providing this internship opportunity and the opportunity to gain practical experience in data analysis, visualization, and machine learning. Dataset sources are acknowledged in the Dataset Information section.
