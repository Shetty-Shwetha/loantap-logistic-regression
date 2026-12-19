
# LoanTap – Personal Loan Default Risk Analysis

A credit risk analysis project focused on identifying potential loan defaulters using historical personal loan data and Logistic Regression.

## Business Problem

LoanTap needs to assess borrower risk and identify applicants who are more likely to default on their personal loans.

This project analyzes borrower financial profiles, loan characteristics, and credit history to understand default patterns and develop a predictive model that can support risk-based lending decisions.

## Dataset Overview

The dataset contains **396,030 loan records** and **27 features** describing borrower profiles, loan characteristics, and credit history.

**Target Variable:** `loan_status`

- Fully Paid: 80.39%
- Charged Off: 19.61%

Key feature categories include:

- **Loan Details:** Loan amount, interest rate, installment, and loan term.
- **Borrower Profile:** Annual income, employment length, and home ownership.
- **Credit History:** Credit grade, sub-grade, debt-to-income ratio, revolving balance, and credit utilization.

The target variable was encoded as:
- `0` – Fully Paid
- `1` – Charged Off


## Tools & Technologies

- **Programming Language:** Python
- **Data Analysis:** Pandas, NumPy
- **Data Visualization:** Matplotlib, Seaborn
- **Machine Learning:** Scikit-learn
- **Statistical Analysis:** Statsmodels, SciPy
- **Development Environment:** VS Code, Jupyter Notebook
- **Version Control:** Git, GitHub


## Analytical Approach

1. **Data Exploration:** Analyzed borrower profiles, loan characteristics, repayment patterns, and default rates.
2. **Data Preprocessing:** Handled missing values, capped selected outliers, encoded categorical variables, and engineered credit history features.
3. **Feature Scaling:** Applied StandardScaler to prepare numerical features for Logistic Regression.
4. **Model Development:** Built a Logistic Regression classification model using a stratified train-test split.
5. **Model Evaluation:** Evaluated performance using accuracy, precision, recall, specificity, F1-score, and ROC-AUC.
6. **Threshold Optimization:** Used Precision-Recall analysis to identify a classification threshold that improved default detection.
7. **Business Interpretation:** Analyzed model coefficients and translated findings into credit risk recommendations.


## Key Business Findings

- **Credit Grade:** Default rates increased from 6.29% for Grade A to 47.84% for Grade G.
- **Loan Tenure:** 60-month loans had a 31.94% default rate, compared with 15.77% for 36-month loans.
- **Debt-to-Income Ratio:** Higher DTI was positively associated with predicted default risk.
- **Annual Income:** Higher annual income showed a negative association with predicted default risk.
- **Credit Utilization:** Revolving credit utilization showed a positive association with predicted default risk.

These findings highlight the importance of credit quality, loan tenure, and borrower repayment capacity in assessing personal loan default risk.

## Model Performance

The model showed similar performance on training and testing data, with accuracy of 80.57% and 80.56%, respectively. This indicates no strong evidence of overfitting.
A Logistic Regression model was evaluated using a stratified 80:20 train-test split.

### Baseline Performance (Threshold = 0.50)

| Metric | Test Performance |
|---|---:|
| Accuracy | 80.56% |
| Precision | 52.70% |
| Recall | 8.59% |
| Specificity | 98.12% |
| F1-score | 14.77% |
| ROC-AUC | 0.7117 |

### Optimized Performance (Threshold = 0.1954)

| Metric | Test Performance |
|---|---:|
| Accuracy | 66.61% |
| Precision | 32.28% |
| Recall | 63.98% |
| Specificity | 67.25% |
| F1-score | 42.91% |

**Key Takeaway:** Lowering the classification threshold improved default detection, increasing recall from 8.59% to 63.98%. This came at the cost of lower precision and specificity, resulting in more false positive predictions.

The selected threshold maximized the F1-score and is not necessarily the optimal threshold for actual lending decisions.

## Feature Importance

Logistic Regression coefficients were analyzed to identify the features with the strongest influence on predicted default risk.

| Feature | Coefficient |
|---|---:|
| sub_grade | +0.6946 |
| int_rate | -0.2364 |
| annual_inc | -0.2232 |
| dti | +0.1890 |
| term | +0.1828 |
| open_acc | +0.1307 |
| revol_util | +0.1119 |

### Key Insights

- Credit sub-grade had the highest absolute coefficient.
- Higher DTI was associated with increased predicted default risk.
- Annual income showed a negative association with predicted default risk.
- Loan term and revolving credit utilization also influenced model predictions.

Coefficient values represent conditional relationships, not causal effects.

## Business Recommendations

- **Risk-Based Underwriting:** Use credit grade and sub-grade to identify higher-risk applications for additional review.
- **Repayment Capacity:** Evaluate borrower income, DTI, and existing credit obligations before determining loan eligibility and amount.
- **Loan Tenure:** Apply additional affordability checks to longer-term loans.
- **Early Risk Monitoring:** Monitor revolving credit utilization and repayment behavior to identify potential warning signals.
- **Decision Support:** Use model predictions to prioritize applications for manual review rather than automatically rejecting borrowers.

## Model Limitations

- The classification threshold was selected using test-set results. A separate validation set should be used for threshold selection to obtain an unbiased final test evaluation.
- Logistic Regression provides a baseline and may not capture complex non-linear relationships.
- The optimized threshold maximizes F1-score, not lending profitability.
- A cost-based threshold should consider expected credit losses, recoveries, and the opportunity cost of rejecting good borrowers.
- Correlated predictors can affect coefficient interpretation.
- Further validation across different loan periods and borrower segments is required before production use.

## Conclusion

This project demonstrates how Logistic Regression can be applied to personal loan default risk analysis. By combining borrower-level insights, model evaluation, and threshold optimization, the analysis provides a baseline approach to identifying potential credit risks and supporting data-driven lending decisions.


## How to Run the Project

### 1. Clone the Repository

```bash
git clone https://github.com/Shetty-Shwetha/loantap-logistic-regression.git
cd loantap-logistic-regression
```

### 2. Create a Virtual Environment

```bash
python -m venv .venv
```

Activate it on Windows:

```bash
.venv\Scripts\activate
```

### 3. Install Dependencies

```bash
pip install -r requirements.txt
```

### 4. Run the Notebook

Open the project in VS Code and run:

`notebooks/LoanTap_Analysis.ipynb`

