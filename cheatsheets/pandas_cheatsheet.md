# pandas cheat sheet for data assessments

`df` = a table, `df["col"]` = one column. Import: `import pandas as pd, numpy as np`.

## 1. Look at the data first (always)
```python
df = pd.read_csv("file.csv")
df.shape            # (rows, columns)
df.head()           # first 5 rows
df.info()           # types and non-null counts
df.describe()       # stats of numeric columns
df["col"].value_counts(dropna=False)     # counts per value, including missing
df.isna().sum()                          # missing values per column
(df.isna().mean() * 100).round(1)        # missing values in %
df.duplicated().sum()                    # number of duplicated rows
```

## 2. Select and filter
```python
df[["a", "b"]]                              # several columns (double brackets)
df[df["age"] >= 30]                         # filter rows
df[(df["age"] >= 30) & (df["city"] == "Rabat")]   # AND = &, OR = |, each condition in parentheses
df[df["city"].isin(["Rabat", "Agadir"])]
df.query("age >= 30 and city == 'Rabat'")   # same idea, written as text
df.sort_values("income", ascending=False).head(10)
df.nlargest(10, "income")
```

## 3. Cleaning
```python
df = df.drop_duplicates(subset="id")                    # one row per id
df["city"] = df["city"].str.strip().str.title()         # remove spaces, fix capitals
df["g"] = df["g"].str.lower().map({"m": "Male", "f": "Female"})   # recode with a dictionary
df["price"] = pd.to_numeric(df["price"], errors="coerce")  # bad values become NaN
df["x"] = df["x"].astype(int)                           # change type
df.loc[~df["age"].between(18, 100), "age"] = np.nan     # impossible values -> missing

# money stored as text like "$45,000"
df["inc"] = pd.to_numeric(df["inc"].astype(str).str.replace("$", "", regex=False).str.replace(",", "", regex=False), errors="coerce")

# missing values
df["age"] = df["age"].fillna(df["age"].median())
df["x"] = df["x"].fillna(df.groupby("type")["x"].transform("median"))   # median of the same group
df["c"] = df["c"].fillna("Unknown")
df = df.dropna(subset=["target"])          # never impute the target: drop those rows

# outliers (IQR rule)
q1, q3 = df["x"].quantile([0.25, 0.75]); iqr = q3 - q1
df["x"] = df["x"].clip(q1 - 1.5 * iqr, q3 + 1.5 * iqr)
```

### Dates with two formats (safe pattern)
```python
a = pd.to_datetime(df["d"], format="%Y-%m-%d", errors="coerce")
b = pd.to_datetime(df["d"], format="%d/%m/%Y", errors="coerce")
df["d"] = a.fillna(b)
```
Do not use `format="mixed", dayfirst=True` on data that also contains `YYYY-MM-DD`: day and month can be swapped.

## 4. New columns
```python
df["ratio"] = df["a"] / df["b"]
df["flag"] = np.where(df["x"] > 10, "high", "low")                  # if / else
df["g"] = np.select([df["x"] > 100, df["x"] > 50], ["A", "B"], default="C")   # several conditions, first True wins
df["grp"] = pd.cut(df["age"], bins=[0, 30, 50, 100], labels=["<30", "30-50", "50+"])   # fixed-width bins
df["q"] = pd.qcut(df["x"], 4, labels=["Q1", "Q2", "Q3", "Q4"])     # bins with the same number of rows
months = (pd.Timestamp("2025-01-01") - df["signup"]).dt.days // 30   # tenure in months
df["year"] = df["date"].dt.year; df["month"] = df["date"].dt.to_period("M")
```

## 5. Group and aggregate
```python
df.groupby("city")["sales"].mean()
df.groupby("city").agg(n=("id", "count"), avg=("sales", "mean"), total=("sales", "sum"))
df.groupby("city").size()                 # number of rows per group
df.groupby("city")["sales"].transform("mean")   # group value repeated on every row
df.groupby("city")["sales"].rank(ascending=False)  # rank inside each group
# keep groups with at least 100 rows (SQL HAVING)
t = df.groupby("city").agg(n=("id", "count"), m=("x", "mean")); t[t["n"] >= 100]
# first row per group after sorting
df.sort_values(["id", "n"], ascending=[True, False]).drop_duplicates("id")
```
If the target is 0/1, the group **mean is the rate** (churn rate, default rate...).

## 6. Merge (join)
```python
a.merge(b, on="id", how="left")      # keep every row of a
# how: "inner" (only matches), "left", "right", "outer"
a.merge(b, on="id", how="left", validate="one_to_many")   # stops you if the key relationship is not what you expect
```
After every merge, **check the number of rows**. A key duplicated in both tables multiplies rows.

## 7. Pivot, crosstab, time
```python
pd.crosstab(df["a"], df["b"], normalize="index")         # row percentages
df.pivot_table(index="city", columns="type", values="price", aggfunc="median")
s = df.groupby("month")["sales"].sum()
s.pct_change() * 100        # % change vs previous row
s.shift(1)                  # value of the previous row
s.rolling(3).mean()         # 3-period moving average
```

## 8. SQL <-> pandas
| SQL | pandas |
|---|---|
| `SELECT a, b` | `df[["a", "b"]]` |
| `WHERE x > 10` | `df[df["x"] > 10]` |
| `GROUP BY c, AVG(x)` | `df.groupby("c")["x"].mean()` |
| `HAVING COUNT(*) >= 100` | filter the aggregated table |
| `ORDER BY x DESC` | `sort_values("x", ascending=False)` |
| `LIMIT 10` | `.head(10)` |
| `COUNT(DISTINCT id)` | `df["id"].nunique()` |
| `LEFT JOIN` | `merge(..., how="left")` |
| `LAG(x)` / window functions | `shift(1)` / `groupby(...).rank()` / `rolling()` |

## 9. Frequent mistakes
- `and` / `or` between conditions: use `&` / `|` with parentheses.
- `df["x"].mean` without `()`.
- Forgetting `reset_index()` after `groupby` when you need the key as a column.
- Computing rates before removing duplicates.
- Filling missing values with a mean when the data is skewed: prefer the median.
