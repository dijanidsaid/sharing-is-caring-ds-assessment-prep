# Project 3 - House Price Prediction (REGRESSION)

**Suggested time: 90 minutes. Python + pandas only (no SQL).**
**File:** `../data/house_prices.csv` (about 3,500 rows, one row per property listing)

## Business context
A real-estate platform wants an automatic **price estimator** for new listings, and wants to understand
what drives prices in five Moroccan cities. You are the data scientist.

## Columns
| Column | Meaning |
|---|---|
| listing_id | unique listing id |
| listing_date | date the listing was published |
| city, neighborhood | location (neighborhood code like CAS-Z1) |
| property_type | Apartment / Villa / Studio / Riad |
| bedrooms, bathrooms, area_sqm | size |
| year_built, floor | building information |
| has_parking, has_elevator | amenities |
| condition | New / Good / To renovate |
| distance_to_center_km | distance to the city center |
| **price_mad** | **TARGET: asking price in MAD** |

(The file is dirty on purpose: duplicates, mixed text formats, impossible values, typos in prices, missing values.)

---
## TASK 1 - Data Cleaning & Preprocessing (20 min)
1.1 Load the file. Show shape, data types, % missing per column, number of duplicated rows.
1.2 Remove duplicate listings (one row per `listing_id`).
1.3 Standardize text: `city`, `property_type` (strip + capitalize). Convert `has_parking` and `has_elevator` to 1/0
    (values include Yes, YES, No, NO, 1, 0).
1.4 Convert `listing_date` to a real date (two formats are mixed: YYYY-MM-DD and DD/MM/YYYY).
1.5 The TARGET has invalid values (zero, negative, tiny numbers). Remove those rows (price <= 50,000 MAD).
    Explain in a comment why you should never impute the target.
1.6 Impossible values: `area_sqm` outside 15-1000 and `year_built` outside 1900-2024 become missing.
1.7 Impute: `area_sqm` and `bedrooms` with the median of the same `property_type`; `distance_to_center_km` with the median of the same `city`;
    `condition` with the most frequent value; `year_built` with the overall median.
1.8 Create `price_per_sqm`, `property_age` (2024 - year_built) and `listing_month`.
    Detect price typos (prices x10): remove rows where `price_per_sqm` is outside the IQR limits **of its city**.
    Confirm no missing value is left and report the final number of rows.

## TASK 2 - Data Querying & Manipulation with pandas (20 min)
2.1 Per city: number of listings, mean price, median price, median price per sqm (sorted by median price per sqm).
2.2 Pivot table: median price by `city` (rows) and `property_type` (columns).
2.3 The 10 most expensive listings. How many Villas in Marrakech cost more than 5,000,000 MAD? (use `query`)
2.4 Median `price_per_sqm` by `condition`. By how many % is "New" more expensive than "To renovate"?
2.5 Median price per month and its 3-month rolling average.
2.6 Cut `area_sqm` into 4 groups of equal size (quartiles). Average `price_per_sqm` per group.
2.7 Top 5 neighborhoods by median `price_per_sqm` (at least 30 listings). Then create `price_vs_neighborhood`
    = listing price per sqm / median price per sqm of its neighborhood (groupby + merge or transform).
2.8 Label a listing "Luxury" if its price is above the 90th percentile of ITS city, else "Standard". Count labels per city.

## TASK 3 - EDA & Visualization (20 min)
3.1 Histogram of price and of log(price). Compare skewness. Which one would you model?
3.2 Scatter plot: `area_sqm` vs `price_mad`, colored by city.
3.3 Boxplots of `price_per_sqm` by city and by condition.
3.4 Correlation heatmap of the numeric variables.
3.5 Bar chart: median price by number of bedrooms.
3.6 Write 3 insights for the business team.

## TASK 4 - Machine Learning: Regression (30 min)
4.1 Prepare X and y. Use `log1p(price)` as target and explain why. Which columns must NOT be used (careful: `price_per_sqm`)?
4.2 Train/test split (80/20, fixed seed).
4.3 Preprocessing pipeline (impute + scale numeric, one-hot categorical).
4.4 Compare 5 models with 5-fold CV (RMSE and MAE): Dummy baseline, Linear Regression, Ridge, Random Forest, Gradient Boosting.
4.5 Tune the best model with GridSearchCV.
4.6 Evaluate on the test set IN MAD (convert back from log): MAE, RMSE, R2, MAPE.
4.7 Plots: predicted vs actual, and residuals vs predicted. What do they tell you?
4.8 Show the top 10 feature importances.
4.9 Estimate the price of a new listing you invent. Give 2 recommendations and 2 model limits.

---
## Self-check
- Target NOT imputed? `price_per_sqm` NOT used as a feature (leakage)?
- Metrics reported on the real price scale, not only on the log scale?
- Baseline compared? Residuals interpreted?

> **Learning objective:** This is a practice exercise using synthetic data, not a competition to obtain the highest score. The model results are included to help you understand the workflow, evaluation metrics, and limitations. They are not real-world performance benchmarks, and a modest score can still be a valuable learning outcome.
