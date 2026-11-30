# Sales Prediction Using Python

## Internship Details
- **Organization:** OASIS INFOBYTE
- **Internship Track:** Data Science
- **Task Number:** Task 5
- **Project Name:** Sales Prediction Using Python

## Project Overview
This project focuses on predicting product sales based on advertising expenditure across three media channels: TV, Radio, and Newspaper.

Machine learning regression algorithms are implemented to understand the relationship between advertising expenditure and sales and to predict sales values.

## Dataset
The project uses the Advertising dataset, which contains 200 observations and four columns:

| Feature   | Description                          |
|-----------|--------------------------------------|
| TV        | Advertising expenditure on TV        |
| Radio     | Advertising expenditure on Radio     |
| Newspaper | Advertising expenditure on Newspaper |
| Sales     | Product sales (target variable)      |

## Technologies Used
- Python
- Pandas
- NumPy
- Matplotlib
- Seaborn
- Scikit-learn
- Jupyter Notebook

## Project Workflow
1. Load and inspect the dataset.
2. Check missing values and descriptive statistics.
3. Perform Exploratory Data Analysis (EDA).
4. Create pairplots, scatter plots, and a correlation heatmap.
5. Split the dataset into training and testing sets.
6. Train Linear Regression and Random Forest Regressor models.
7. Evaluate model performance using MAE, RMSE, and R².
8. Select the best-performing model.
9. Perform residual analysis.
10. Analyze advertising channel feature importance.

## Machine Learning Models
### 1. Linear Regression
Used as the baseline regression model to estimate the relationship between advertising expenditure and sales.

### 2. Random Forest Regressor
An ensemble learning algorithm that combines multiple decision trees to predict sales.

## Model Evaluation

The models are evaluated using:
- Mean Absolute Error (MAE)
- Root Mean Squared Error (RMSE)
- R² Score

### Results

| Model                   | MAE    | RMSE   | R²     |
|-------------------------|-------:|-------:|-------:|
| Linear Regression       | 1.4608 | 1.7816 | 0.8994 |
| Random Forest Regressor | 0.6289 | 0.7577 | 0.9818 |

The Random Forest Regressor achieved better performance on the test dataset.

## Key Findings
- TV advertising had the highest feature importance in the Random Forest model.
- Radio advertising was the second most important feature.
- Newspaper advertising had comparatively low feature importance.
- Random Forest performed better than Linear Regression based on the test-set evaluation metrics.

## Project Structure
```text
DataScience-Task5-SalesPrediction/
│
├── NehaPraveen_Task5.ipynb
├── Advertising.csv
├── README.md
└── screenshots/
    ├── pairplot.png
    ├── scatter_plots.png
    ├── correlation_heatmap.png
    ├── model_comparison.png
    ├── actual_vs_predicted.png
    ├── residual_plot.png
    ├── residual_distribution.png
    └── feature_importance.png
```

## How to Run the Project

1. Clone the repository:
   git clone https://github.com/velata-exe/OIBSIP.git

2. Navigate to the project folder:
   cd OIBSIP/DataScience-Task5-SalesPrediction

3. Install the required libraries:
   pip install numpy pandas matplotlib seaborn scikit-learn jupyter

4. Launch Jupyter Notebook:
   jupyter notebook

5. Open `NehaPraveen_Task5.ipynb` and run all cells.

## Conclusion
This project demonstrates the application of regression algorithms for sales prediction using advertising expenditure data. The Random Forest Regressor achieved better test-set performance than Linear Regression.

The analysis highlights the importance of examining advertising channels and evaluating multiple machine learning models before selecting a predictive model.

## Author
Data Science Intern – OASIS INFOBYTE