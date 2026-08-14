# LoanTap – Personal Loan Default Prediction

## Project Overview

Machine learning project developed to predict personal loan default risk and support data-driven credit underwriting decisions.

The project uses **Logistic Regression** and **SMOTE** to handle class imbalance and evaluates model performance using classification and risk-focused metrics.

## Key Objectives

* Analyze borrower and loan characteristics
* Perform exploratory data analysis
* Preprocess and engineer features
* Build a Logistic Regression classification model
* Address class imbalance using SMOTE
* Evaluate model performance using Precision, Recall, F1-score and ROC-AUC
* Identify important factors associated with loan default risk
* Generate business recommendations for credit-risk management

## Technologies

* Python
* Pandas
* NumPy
* Matplotlib
* Seaborn
* Scikit-learn
* Imbalanced-learn
* Jupyter Notebook

## Model

**Logistic Regression**

SMOTE (Synthetic Minority Over-sampling Technique) was used to address class imbalance in the training data.

## Results

The SMOTE-based model improved the ability to identify the default class:

* Default Recall: **30% → 69%**
* Default F1-score: **42% → 49%**

While overall accuracy decreased, the improvement in default recall is important from a credit-risk perspective because identifying potential defaulters is a key business objective.

## Business Impact

The analysis provides insights that can help lenders improve:

* Credit-risk assessment
* Loan approval decisions
* Default identification
* Risk-based underwriting strategies

## Project Structure

```text
LoanTap-Personal-Loan-Default-Prediction/
│
├── LoanTap_LR_vignesh_.ipynb
├── README.md
├── requirements.txt
└── .gitignore
```

## Author

**Vignesh S**
