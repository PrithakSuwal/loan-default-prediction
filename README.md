# Loan Default Prediction

A comprehensive Machine Learning project to predict loan default risk using Python and scikit-learn.

## Project Overview

This project implements a complete machine learning pipeline for predicting whether a loan applicant will default. The analysis includes exploratory data analysis (EDA), feature engineering, and model comparison.

### Dataset Information
- **Rows:** ~255,000 loan records
- **Target Variable:** Default (0 = No Default, 1 = Default)

### Features

**Numerical Features:**
- Age, Income, LoanAmount, CreditScore, MonthsEmployed
- NumCreditLines, InterestRate, LoanTerm, DTIRatio

**Categorical Features:**
- Education, EmploymentType, MaritalStatus, LoanPurpose

**Binary Features:**
- HasMortgage, HasDependents, HasCoSigner

## Pipeline Overview

1. **Import Required Libraries** - Load all necessary packages
2. **Load Dataset** - Read and explore the CSV file
3. **Missing Data Handling** - Check and impute missing values
4. **Duplicate Data Handling** - Identify and remove duplicates
5. **Categorical Encoding** - Convert categorical variables
6. **Exploratory Data Analysis (EDA)** - Statistical analysis and visualizations
7. **Outlier Handling** - Detect and treat outliers
8. **Feature Engineering** - Create new features
9. **Feature Reduction** - Apply correlation analysis and PCA
10. **Model Building & Evaluation** - Train and compare multiple models

## Models Used

- Logistic Regression
- Random Forest Classifier

## Requirements

See `requirements.txt` for all dependencies.

### Key Libraries

- **pandas** - Data manipulation
- **numpy** - Numerical computing
- **scikit-learn** - Machine learning
- **matplotlib & seaborn** - Data visualization
- **scipy** - Statistical analysis

## Installation

1. Clone this repository
2. Create a virtual environment (optional but recommended):
   ```bash
   python -m venv env
   source env/Scripts/activate  # On Windows: env\Scripts\activate
   ```
3. Install dependencies:
   ```bash
   pip install -r requirements.txt
   ```

## Usage

Open and run the notebook in Jupyter:

```bash
jupyter notebook LOANPROJECT.ipynb
```

Or use JupyterLab:

```bash
jupyter lab LOANPROJECT.ipynb
```

## Project Structure

```
.
├── LOANPROJECT.ipynb          # Main analysis notebook
├── Loan_defaultcsv.csv        # Dataset
├── README.md                  # This file
├── requirements.txt           # Python dependencies
└── .gitignore                 # Git ignore rules
```

## Key Findings

- The notebook includes comprehensive data analysis, visualization, and model comparisons
- Feature importance analysis from Random Forest models
- Model performance evaluation using accuracy, ROC-AUC, and confusion matrices

## Author

Created as a machine learning case study for loan default prediction.

## License

This project is open source and available for educational purposes.

## Contact

For questions or contributions, feel free to reach out.
