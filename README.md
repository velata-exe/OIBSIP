# OIBSIP — Data Science Internship Projects

This repository contains three completed project notebooks developed as part of the Oasis Infobyte (OIBSIP) Data Science Internship. Each task folder includes its Jupyter Notebook, a task-specific README, and relevant screenshots. Tasks that use external CSV datasets include a local copy so the notebooks can run without downloading data at execution time.

## Completed Projects

| Task | Project | Main techniques | Project folder |
|---|---|---|---|
| Task 1 | Iris Flower Classification | EDA, classification, Logistic Regression, Random Forest, cross-validation | [`DataScience-Task1-IrisFlowerClassification/`](DataScience-Task1-IrisFlowerClassification/) |
| Task 3 | Car Price Prediction with Machine Learning | Data cleaning, feature engineering, encoding, regression, permutation importance | [`DataScience-Task3-CarPricePrediction/`](DataScience-Task3-CarPricePrediction/) |
| Task 5 | Sales Prediction Using Python | EDA, Linear Regression, Random Forest, residual analysis, feature importance | [`DataScience-Task5-SalesPrediction/`](DataScience-Task5-SalesPrediction/) |

The Data Science track requires at least three of the five listed tasks; this repository contains three task projects.

## Repository Structure

```text
OIBSIP/
├── README.md
├── requirements.txt
├── .gitignore
├── DataScience-Task1-IrisFlowerClassification/
│   ├── NehaPraveen_Task1.ipynb
│   ├── README.md
│   └── screenshots/
├── DataScience-Task3-CarPricePrediction/
│   ├── NehaPraveen_Task3.ipynb
│   ├── car data.csv
│   ├── README.md
│   └── screenshots/
└── DataScience-Task5-SalesPrediction/
    ├── NehaPraveen_Task5.ipynb
    ├── Advertising.csv
    ├── README.md
    └── screenshots/
```

## Technologies

- Python 3.10 or later
- NumPy and Pandas
- Matplotlib and Seaborn
- Scikit-learn
- Jupyter Notebook / IPython

## Setup and Installation

### 1. Clone the repository

```bash
git clone https://github.com/velata-exe/OIBSIP.git
cd OIBSIP
```

### 2. Create and activate a virtual environment (Windows PowerShell)

```powershell
python -m venv .venv
.\.venv\Scripts\Activate.ps1
```

### 3. Install dependencies

```bash
python -m pip install --upgrade pip
pip install -r requirements.txt
```

## Running the Projects

Launch the notebook for the task you want to review:

```bash
jupyter notebook DataScience-Task1-IrisFlowerClassification/NehaPraveen_Task1.ipynb
jupyter notebook DataScience-Task3-CarPricePrediction/NehaPraveen_Task3.ipynb
jupyter notebook DataScience-Task5-SalesPrediction/NehaPraveen_Task5.ipynb
```

Run cells from top to bottom. Task 1 uses Scikit-learn's built-in Iris dataset. Tasks 3 and 5 read the CSV files included in their respective project folders. Do not move those CSV files away from their notebooks' task folders.

## Reproducibility and Notes

- The notebooks use fixed random seeds for their train-test splits and stochastic models where applicable.
- Model scores are tied to the included datasets, code, library versions, and selected train-test splits.
- The CarDekho dataset is a historical public dataset mirror and should not be treated as a live used-car valuation source.
- Feature importance and model coefficients describe patterns learned from the data; they do not establish causation.
- Each project README documents its dataset, workflow, results, screenshots, and limitations.

## Internship Information

- **Organization:** Oasis Infobyte
- **Program:** Data Science Internship
- **Program Code:** OIBSIP
- **Repository:** `OIBSIP`

## Acknowledgements

I would like to thank Oasis Infobyte for the internship opportunity and the opportunity to apply data analysis, visualization, and machine-learning concepts to practical projects. Dataset sources are identified in the individual project READMEs.
