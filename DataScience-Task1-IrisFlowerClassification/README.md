# Iris Flower Classification

## 1. Project Overview

This project trains machine-learning classifiers to identify Iris Setosa, Iris Versicolor, and Iris Virginica from sepal and petal measurements. The notebook covers data inspection, visualization, model training, test-set evaluation, and cross-validation.

## 2. Project Objectives

1. Load the built-in Iris dataset.
2. Inspect the dataset and perform exploratory analysis.
3. Visualize distributions and relationships between measurements.
4. Train Logistic Regression and Random Forest classifiers.
5. Evaluate the models with classification metrics and confusion matrices.
6. Compare test-set performance and stratified cross-validation results.

## 3. Dataset Information

The project uses the Iris dataset bundled with `sklearn.datasets.load_iris()`. It contains 150 observations, four numerical input features (sepal length, sepal width, petal length, and petal width), and three target species. No external dataset file or download is required.

## 4. Technologies and Libraries Used

- Python 3
- NumPy
- Pandas
- Matplotlib
- Seaborn
- Scikit-learn
- Jupyter Notebook

## 5. Exploratory Data Analysis (EDA)

1. Inspect dataset shape, columns, and data types.
2. Check missing values and duplicate observations.
3. Review descriptive statistics and species counts.
4. Plot species distribution, a correlation heatmap, a pairplot, and feature boxplots.

## 6. Data Preparation and Feature Engineering

The four measurements are used as predictors and species is the target. The notebook identifies one duplicate observation and documents that it is retained rather than silently removed. Features are standardized within the Logistic Regression workflow; Random Forest is trained as a tree-based comparison model.

## 7. Model Development

### Logistic Regression

A baseline linear classifier trained using standardized measurements.

### Random Forest Classifier

An ensemble classifier that combines decision trees and provides model-based feature importance.

## 8. Model Evaluation

The models are evaluated on a stratified 80:20 train-test split using accuracy, macro precision, macro recall, macro F1-score, confusion matrices, and classification reports. Stratified 5-fold cross-validation is also performed.

## 9. Best Model Selection

Logistic Regression is selected because it achieved the higher test accuracy (93.33% versus 90.00%) and higher macro F1-score (93.33% versus 89.97%) in the executed notebook. It also achieved a slightly higher mean cross-validation accuracy (95.33% versus 94.67%).

## 10. Feature Analysis and Interpretation

Random Forest feature importance highlights petal width and petal length as the most influential measurements in that model. Feature importance describes model reliance and does not establish causation.

## 11. Conclusion

The project demonstrates a complete classification workflow using a built-in dataset. Logistic Regression performed best on the selected test split. The result is specific to the chosen split and model settings; cross-validation provides an additional check of consistency.

## 12. Project Structure

```text
OIBSIP/
└── DataScience-Task1-IrisFlowerClassification/
    ├── NehaPraveen_Task1.ipynb
    ├── README.md
    └── screenshots/
```

## 13. Project Screenshots

The `screenshots/` directory contains the notebook's generated outputs:

| File | Description |
|---|---|
| `species_distribution.png` | Counts for the three Iris species. |
| `correlation_heatmap.png` | Correlations between numerical measurements. |
| `pairplot.png` | Pairwise feature relationships grouped by species. |
| `boxplots.png` | Feature distributions by species. |
| `logistic_regression_cm.png` | Logistic Regression confusion matrix. |
| `random_forest_cm.png` | Random Forest confusion matrix. |
| `feature_importance.png` | Random Forest feature importance. |
| `model_comparison.png` | Test-set classifier comparison. |
| `cross_validation.png` | Accuracy across cross-validation folds. |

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
jupyter notebook DataScience-Task1-IrisFlowerClassification/NehaPraveen_Task1.ipynb
```

### Step 6: Run the Notebook

Run all cells from top to bottom. Keep any supplied CSV file in the task folder. The notebooks use the included local datasets; Task 1 uses Scikit-learn's built-in Iris dataset and does not require a CSV file.

## 15. Repository Information

- **GitHub Repository:** https://github.com/velata-exe/OIBSIP
- **Project Directory:** `DataScience-Task1-IrisFlowerClassification`
- **Notebook:** `NehaPraveen_Task1.ipynb`

## 16. Internship Information

- **Organization:** Oasis Infobyte
- **Program:** Data Science Internship
- **Program Code:** OIBSIP
- **Task Number:** Task 1
- **Project Title:** Iris Flower Classification

## 17. Acknowledgements

I would like to thank Oasis Infobyte for providing this internship opportunity and the opportunity to gain practical experience in data analysis, visualization, and machine learning. Dataset sources are acknowledged in the Dataset Information section.
