# Project 1 - Telecom Customer Churn (BINARY CLASSIFICATION)

**Suggested time: 90 minutes. Python + pandas.**
**Files (in `../data/`):** `churn_customers.csv`, `churn_transactions.csv`, `churn_tickets.csv` (synthetic data)

## Business context
A telecom company wants to find customers who are likely to **leave (churn)** so the retention team can contact
them first. The target is `churned`: 1 = the customer left, 0 = the customer stayed.

## Tables
| Table | One row = | Main columns |
|---|---|---|
| `churn_customers` | one customer | customer_id, signup_date, age, region, plan, monthly_price, acquisition_channel, **churned** |
| `churn_transactions` | one customer in one billing month (2024) | customer_id, billing_month, amount_billed, data_gb, call_minutes |
| `churn_tickets` | one support ticket | ticket_id, customer_id, created_date, category, resolution_hours |

(The data is dirty on purpose: duplicates, mixed text formats, impossible values, missing values.)

---
## TASK 1 - Data Cleaning & Preprocessing
1.1 Load the three tables. Show shape, % missing per column (customers) and the number of duplicated rows.
1.2 Remove duplicate customers (one row per `customer_id`).
1.3 Standardize `plan` and `region` (spaces, capital letters). Replace a missing region by "Unknown".
1.4 Convert `signup_date` to a real date (two formats are mixed: YYYY-MM-DD and DD/MM/YYYY).
1.5 `age` has impossible values: keep 18-100, set the rest to missing, then fill with the median.
1.6 Fill the missing `monthly_price` with the median price of the SAME plan.
1.7 `amount_billed` has missing values in the transactions table. Why can you leave them as they are when you compute averages with pandas?

## TASK 2 - Data Querying with pandas
2.1 Number of customers and churn rate (%) per region, highest churn first.
2.2 Top 10 customers by total `amount_billed` in 2024.
2.3 Average resolution time per ticket category, only for categories with at least 100 tickets.
2.4 Monthly total revenue and the month-over-month % change.
2.5 For each customer with tickets, the ticket category raised most often (ties: alphabetical order).
2.6 Build ONE customer-level table: customers + number of tickets (0 if none), average bill, average data, average call minutes, number of billed months.
2.7 Bonus: write question 2.1 in SQL (with `sqlite3` in memory) and check you get the same numbers.

## TASK 3 - EDA & Visualization
3.1 Churn rate by plan (bar chart).
3.2 Churn rate by number of tickets (cap at "5+"). Show the number of customers in each group too.
3.3 Boxplots of tenure and average data usage, split by churn.
3.4 Correlation heatmap of the numeric variables.
3.5 Write 3 insights for the retention team.

## TASK 4 - Machine Learning: Binary Classification
4.1 Choose features and target. Which columns must NOT be used and why? (Hint: think about a feature that is computed over a period which includes the outcome.)
4.2 Stratified train/test split (80/20, fixed seed).
4.3 Build the preprocessing `Pipeline` (impute + scale numeric, one-hot categorical).
4.4 Compare Dummy, Logistic Regression and Random Forest with 5-fold CV (F1 and ROC-AUC).
4.5 Evaluate the best model on the test set: confusion matrix, precision, recall, F1, ROC-AUC, PR-AUC.
4.6 Business threshold: the team wants to catch at least 70% of churners. Choose the threshold using cross-validated
    probabilities on the TRAIN set (not the test set!) and evaluate it on the test set.
4.7 Show the most influential features.
4.8 Give 2 business recommendations and 2 limits of the model.

---
## Self-check
- Duplicates removed before computing rates? No leakage in features and preprocessing?
- Baseline compared? Accuracy NOT the only metric (27% of customers churn)?
- Threshold chosen without looking at the test set?

> **Learning objective:** This is a practice exercise using synthetic data, not a competition to obtain the highest score. The model results are included to help you understand the workflow, evaluation metrics, and limitations. They are not real-world performance benchmarks, and a modest score can still be a valuable learning outcome.
