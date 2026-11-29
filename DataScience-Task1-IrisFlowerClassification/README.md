# Iris Flower Classification

## 1. Project Overview

This project focuses on classifying Iris flower species using machine learning techniques.

The project uses the built-in Iris dataset from Scikit-learn and compares two classification algorithms:

- Logistic Regression
- Random Forest

The objective is to predict the species of an Iris flower based on its physical measurements.

## 2. Project Objectives

- Load and understand the Iris dataset.
- Perform Exploratory Data Analysis (EDA).
- Identify missing values and duplicate records.
- Visualize feature distributions and relationships.
- Analyze correlations between numerical features.
- Perform feature selection analysis.
- Train multiple machine learning classification models.
- Evaluate and compare model performance.
- Identify the best-performing model.

## 3. Dataset Information

The Iris dataset contains 150 observations, four numerical features, and three target classes.

### Features

| Feature      | Description               |
|--------------|---------------------------|
| Sepal Length | Length of the sepal in cm |
| Sepal Width  | Width of the sepal in cm  |
| Petal Length | Length of the petal in cm |
| Petal Width  | Width of the petal in cm  |

### Target Classes

- Iris Setosa
- Iris Versicolor
- Iris Virginica

Each species contains 50 observations.

The dataset is loaded directly from Scikit-learn using `load_iris()`.

## 4. Technologies and Libraries Used

- Python
- NumPy
- Pandas
- Matplotlib
- Seaborn
- Scikit-learn
- Jupyter Notebook

## 5. Exploratory Data Analysis

The following analysis was performed:

1. Dataset shape and structure inspection.
2. Data type verification.
3. Missing-value analysis.
4. Duplicate record inspection.
5. Statistical summary using `describe()`.
6. Species distribution visualization.
7. Correlation heatmap.
8. Pairplot visualization.
9. Boxplot analysis.

### Key Observations

- The dataset contains 150 observations and five columns.
- No missing values were found.
- One duplicate observation was identified and retained.
- All three species have equal representation.
- Petal length and petal width show a strong positive correlation.
- Petal measurements provide particularly useful information for distinguishing species.

## 6. Feature Selection

Based on the exploratory data analysis and Random Forest feature importance:

- Petal width: 43.72%
- Petal length: 43.15%
- Sepal length: 11.63%
- Sepal width: 1.50%

Petal length and petal width were identified as the most influential features.

All four features were retained for the initial model training.

## 7. Model Development

The dataset was divided into training and testing sets using an 80:20 split.

- Training samples: 120
- Testing samples: 30

Stratified sampling was used to maintain the class distribution.

Two classification algorithms were implemented:

### Logistic Regression

Logistic Regression was trained using standardized numerical features.

### Random Forest

Random Forest was trained using 100 decision trees.

## 8. Model Evaluation

The models were evaluated using:

- Accuracy
- Precision
- Recall
- F1-score
- Confusion Matrix
- Classification Report

### Test Set Performance

| Evaluation Metric | Logistic Regression | Random Forest |
|-------------------|--------------------:|--------------:|
| Accuracy          | 93.33%              | 90.00%        |
| Precision         | 93.33%              | 90.24%        |
| Recall            | 93.33%              | 90.00%        |
| F1-score          | 93.33%              | 89.97%        |

### Cross-Validation Performance

Stratified 5-fold cross-validation was performed to evaluate model consistency.

| Model               | Mean Accuracy | Standard Deviation |
|---------------------|--------------:|-------------------:|
| Logistic Regression | 95.33%        | 4.52%              |
| Random Forest       | 94.67%        | 2.67%              |

## 9. Best Model Selection

Logistic Regression was selected as the best-performing model.

Reasons:

- Achieved 93.33% accuracy on the test dataset.
- Achieved a 93.33% macro F1-score.
- Obtained a mean cross-validation accuracy of 95.33%.
- Outperformed Random Forest in mean cross-validation accuracy.

Random Forest demonstrated slightly lower variation across the five cross-validation folds.

## 10. Conclusion

The Iris Flower Classification project successfully demonstrates the application of exploratory data analysis and supervised machine learning to a multiclass classification problem.

Both Logistic Regression and Random Forest achieved strong classification performance.

Logistic Regression achieved the best overall results in the selected test split and cross-validation evaluation.

The analysis also demonstrated that petal length and petal width are particularly useful features for distinguishing Iris flower species.

## 11. Project Structure

OIBSIP/
│
├── .gitignore
├── requirements.txt
├── README.md
│
└── DataScience-Task1-IrisFlowerClassification/
    ├── Iris_Flower_Classification.ipynb
    ├── README.md
    └── screenshots/
        ├── species_distribution.png
        ├── correlation_heatmap.png
        ├── pairplot.png
        ├── boxplots.png
        ├── logistic_regression_cm.png
        ├── random_forest_cm.png
        ├── feature_importance.png
        ├── model_comparison.png
        └── cross_validation.png


## 12. Project Screenshots

The following visualizations and evaluation outputs were generated during the project.

| Screenshot                 | Description                                                                     |
|----------------------------|---------------------------------------------------------------------------------|
| species_distribution.png   | Shows the number of observations belonging to each Iris species.                |
| correlation_heatmap.png    | Visualizes correlations between the four numerical features.                    |
| pairplot.png               | Displays pairwise relationships between features, differentiated by species.    |
| boxplots.png               | Shows feature distributions and potential outliers for each species.            |
| logistic_regression_cm.png | Confusion matrix showing Logistic Regression predictions.                       |
| random_forest_cm.png       | Confusion matrix showing Random Forest predictions.                             |
| feature_importance.png     | Displays the relative importance of features in the Random Forest model.        |
| model_comparison.png       | Compares Accuracy, Precision, Recall, and F1-score across both classifiers.     |
| cross_validation.png       | Compares classification accuracy across five stratified cross-validation folds. |

All screenshots are available in the `screenshots/` directory.


## 13. How to Run the Project

Follow these steps to run the Iris Flower Classification project locally.

### Prerequisites

- Python 3.x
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

### Step 3: Create a Virtual Environment

```bash
python -m venv .venv
```

### Step 4: Activate the Virtual Environment

For Windows PowerShell:

```powershell
.\.venv\Scripts\Activate.ps1
```

### Step 5: Install Required Libraries

Install the project dependencies using the requirements file:

```bash
pip install -r requirements.txt
```

### Step 6: Launch the Jupyter Notebook

Open the project notebook:

```bash
jupyter notebook DataScience-Task1-IrisFlowerClassification/Iris_Flower_Classification.ipynb
```

Alternatively, open the notebook directly in Visual Studio Code and select the `.venv` Python kernel.

### Step 7: Execute the Notebook

Run the notebook cells sequentially to perform data exploration, visualization, model training, and evaluation.

---

## 14. Repository Information

**GitHub Repository:**  
https://github.com/velata-exe/OIBSIP

**Project Directory:**  
DataScience-Task1-IrisFlowerClassification

**Notebook:**  
Iris_Flower_Classification.ipynb

---

## 15. Internship Information

- **Organization:** Oasis Infobyte
- **Program:** Data Science Internship
- **Internship ID/Program:** OIBSIP
- **Task Number:** Task 1
- **Project Title:** Iris Flower Classification

---

## 16. Acknowledgements

I would like to thank Oasis Infobyte for providing this internship opportunity and the opportunity to gain practical experience in data analysis, visualization, and machine learning.

The Iris dataset used in this project is provided by Scikit-learn.
