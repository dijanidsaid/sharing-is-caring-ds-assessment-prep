# Project 2 - Credit Risk Rating (MULTICLASS CLASSIFICATION)

**Suggested time: 90 minutes. Python + pandas only (no SQL).**
**File:** `../data/credit_risk.csv` (about 3,000 rows, one row per loan applicant)

## Business context
A bank wants to automatically rate loan applicants as **Low**, **Medium** or **High** risk
so that credit officers can focus on the risky files. You are the data scientist.

## Columns
| Column | Meaning |
|---|---|
| applicant_id | unique applicant id |
| application_date | date of application |
| age, gender, marital_status, education | personal information |
| employment_type, years_employed | professional information |
| annual_income | yearly income |
| loan_amount, loan_term_months | requested loan |
| credit_history_years, num_late_payments, existing_loans | credit behaviour |
| debt_to_income | yearly repayment / annual income |
| home_ownership, city | other information |
| **risk_level** | **TARGET: Low / Medium / High** |

(The file is dirty on purpose: duplicates, mixed text formats, strings in numeric columns, impossible values, missing values.)

---
## TASK 1 - Data Cleaning & Preprocessing (20 min)
1.1 Load the file. Show shape, data types, % of missing values per column, and the number of duplicated rows.
1.2 Remove duplicates (an applicant must appear once). Report how many rows were removed.
1.3 `annual_income` is stored as text for some rows (like "$45,000"). Convert the column to numbers.
    Values <= 0 or above 5,000,000 are invalid: set them to missing.
1.4 Standardize the text columns: `gender` (Male/Female), `employment_type`, `city`, `risk_level` (Low/Medium/High).
1.5 Convert `application_date` to a real date (the dates have mixed formats).
1.6 `age` has impossible values. Keep only ages between 18 and 100, others become missing.
1.7 Handle missing values:
    - `annual_income`: median of the same `employment_type`
    - `age`, `credit_history_years`: overall median
    - `education`: the label "Unknown"
    - `debt_to_income`: recompute where missing with the formula (loan_amount / loan_term_months * 12) / annual_income
1.8 Cap extreme values of `loan_amount` and `annual_income` using the IQR rule. Confirm there is no missing value left.

## TASK 2 - Data Querying & Manipulation with pandas (20 min)
2.1 Count and % of applicants per risk level.
2.2 Average `loan_amount`, `annual_income` and `num_late_payments` per risk level.
2.3 Top 5 cities by share of High-risk applicants (only cities with at least 100 applicants).
2.4 Table (percentages by row) crossing `employment_type` and `risk_level`.
2.5 Create `loan_to_income = loan_amount / annual_income`. How many applicants have loan_to_income > 1.5
    AND at least 2 late payments? What share of them is High risk?
2.6 Number of applications per month, and the month-over-month % change.
2.7 For each city, the applicant with the largest loan (show city, applicant_id, loan_amount).
2.8 Create `income_vs_city_avg` = applicant income / average income of their city (use a groupby + merge, or transform).
    Then rank applicants inside each city by `loan_amount` (rank 1 = biggest loan).

## TASK 3 - EDA & Visualization (20 min)
3.1 Descriptive statistics of the numeric columns, split by risk level.
3.2 Boxplot of `annual_income` by risk level.
3.3 Bar chart: risk level distribution by `employment_type`.
3.4 Correlation heatmap of the numeric variables (include risk as 0/1/2).
3.5 Histogram of `loan_amount`; report its skewness and say if you would transform it.
3.6 Write 3 insights for the credit manager.

## TASK 4 - Machine Learning: Multiclass Classification (30 min)
4.1 Prepare X (features) and y (target, encoded Low=0, Medium=1, High=2). Which columns must NOT be used and why?
4.2 Stratified train/test split (80/20) with a fixed seed.
4.3 Build a preprocessing Pipeline (impute + scale numeric, one-hot encode categorical).
4.4 Compare 4 models with 5-fold CV using **macro F1**: Dummy baseline, Logistic Regression, Random Forest, Gradient Boosting.
4.5 Tune the best tree model with GridSearchCV (small grid).
4.6 Evaluate on the test set: accuracy, macro F1, confusion matrix, classification report, ROC-AUC (one-vs-rest).
4.7 Plot the confusion matrix. Which class is the hardest to predict?
4.8 Show the 8 most important features.
4.9 Predict the risk of a new applicant you invent, with the class probabilities. Give 2 business recommendations.

---
## Self-check
- Duplicates removed BEFORE computing any rate? Text cleaned BEFORE groupby?
- Split BEFORE fitting any imputer/scaler (no leakage)?
- Macro F1 used (not only accuracy)? Confusion matrix interpreted?
- Every task attempted? Partial credit counts.

> **Learning objective:** This is a practice exercise using synthetic data, not a competition to obtain the highest score. The model results are included to help you understand the workflow, evaluation metrics, and limitations. They are not real-world performance benchmarks, and a modest score can still be a valuable learning outcome.
