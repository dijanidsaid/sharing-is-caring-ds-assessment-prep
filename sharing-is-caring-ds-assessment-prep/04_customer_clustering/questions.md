# Project 4 - Customer Segmentation (CLUSTERING)

**Suggested time: 90 minutes. Python + pandas only (no SQL).**
**File:** `../data/customer_segments.csv` (about 2,500 rows, one row per retail customer)

## Business context
A retail chain wants to group its customers into **segments** with similar behaviour, so that marketing can
design a different offer for each segment. There is **no target column**: this is unsupervised learning.

## Columns
| Column | Meaning |
|---|---|
| customer_id | unique id |
| signup_date | date the customer joined |
| age, gender, city | demographics |
| annual_income_k | yearly income in thousands |
| spending_score | score from 1 (low) to 100 (high) given by the store |
| visits_per_month | average number of visits per month |
| avg_basket_value | average amount spent per visit |
| online_share | share of purchases made online (0 to 1) |
| days_since_last_purchase | recency |
| favorite_category | Fashion / Grocery / Electronics / Home / Beauty |
| loyalty_member | Yes / No |

(The file is dirty on purpose: duplicates, mixed text formats, impossible values, extreme outliers, missing values.)

---
## TASK 1 - Data Cleaning & Preprocessing (20 min)
1.1 Load the file. Show shape, data types, % missing per column, number of duplicated rows.
1.2 Remove duplicate customers (one row per `customer_id`).
1.3 Standardize text: `gender` (Male/Female), `city`, `favorite_category` (missing -> "Unknown"),
    `loyalty_member` (convert to 1/0).
1.4 Convert `signup_date` to a real date (two formats are mixed: YYYY-MM-DD and DD/MM/YYYY).
1.5 Impossible values: `age` outside 18-90 and `spending_score` outside 1-100 become missing.
1.6 Impute: `age`, `spending_score`, `annual_income_k`, `avg_basket_value` with the median.
1.7 Cap the extreme values of `avg_basket_value` with the IQR rule. Why must we handle outliers BEFORE clustering?
1.8 Create `tenure_months` (reference date 2025-01-01) and `monthly_spend` = visits_per_month x avg_basket_value.
    Confirm there is no missing value left.

## TASK 2 - Data Querying & Manipulation with pandas (20 min)
2.1 Per city: number of customers, average income, average spending score.
2.2 Compare loyalty members and non-members: average basket, visits per month, monthly spend.
2.3 Table of `favorite_category` by `gender` (row percentages).
2.4 Pareto: what share of total `monthly_spend` comes from the top 10% of customers?
2.5 RFM scores: score 1-5 (qcut into quintiles) for Recency (low days = good), Frequency (visits) and Monetary (monthly_spend).
    Add them in `rfm_total` and group into Low (<=6) / Mid (7-10) / High (>=11). Count customers per group.
2.6 Signups per year and the average `spending_score` per signup year.
2.7 Age groups (18-25, 26-35, 36-45, 46-60, 60+): average online_share and spending_score per group.
2.8 Use `np.select` to create `behavior`: "Lapsed" if recency > 120 days, "Online-first" if online_share > 0.6,
    "Frequent" if visits >= 8, otherwise "Regular". Count each behavior and show the share of loyalty members in each.

## TASK 3 - EDA & Visualization (20 min)
3.1 Descriptive statistics of the numeric variables. Compare the scales (standard deviations).
3.2 Histograms of the 7 numeric behaviour variables.
3.3 Scatter plot: `annual_income_k` vs `spending_score`. Do you see groups?
3.4 Correlation heatmap.
3.5 Boxplot of `days_since_last_purchase` by `favorite_category`.
3.6 Why is feature scaling mandatory for K-Means? How many segments do you expect from the plots?

## TASK 4 - Machine Learning: Clustering (30 min)
4.1 Choose the clustering features (age, annual_income_k, spending_score, visits_per_month, avg_basket_value, online_share,
    days_since_last_purchase) and scale them with StandardScaler. Why not use `customer_id`?
4.2 Elbow method (inertia) and silhouette score for k = 2..10. Choose k and justify.
4.3 Fit the final K-Means model and add the cluster to the table. Report the size of each cluster.
4.4 Profile the clusters (mean of each variable) and give each cluster a business name.
4.5 Visualize the clusters in 2D with PCA. How much variance do the 2 components keep?
4.6 Compare with Agglomerative Clustering (same k) using the Adjusted Rand Index.
4.7 Check stability: rerun K-Means with 5 different seeds and compare with ARI.
4.8 Assign a new customer to a segment and give one marketing action per segment.

---
## Self-check
- Scaled BEFORE clustering? Outliers handled BEFORE scaling?
- k chosen with elbow AND silhouette AND business sense?
- Clusters named from their profile (not just "cluster 0")?
- Did you say that clustering has no "accuracy" and explain how you judged quality?

> **Learning objective:** This is a practice exercise using synthetic data, not a competition to obtain the highest score. The model results are included to help you understand the workflow, evaluation metrics, and limitations. They are not real-world performance benchmarks, and a modest score can still be a valuable learning outcome.
