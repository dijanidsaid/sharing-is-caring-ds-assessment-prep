# scikit-learn cheat sheet for data assessments

## The 8-step workflow
1. Define `X` (inputs) and `y` (target). Remove IDs and anything not known at prediction time (**leakage**).
2. **Split first**: `train_test_split` (use `stratify=y` for classification).
3. Build preprocessing inside a `Pipeline` / `ColumnTransformer`.
4. Train a **baseline** (Dummy) and a simple model (Logistic / Linear).
5. Compare models with **cross-validation on the training set**.
6. Tune one or two parameters (`GridSearchCV`), not ten.
7. Evaluate **once** on the test set with the right metric.
8. Explain: errors, important features, limits, business recommendation.

## Template (classification)
```python
from sklearn.model_selection import train_test_split, StratifiedKFold, cross_val_score, GridSearchCV
from sklearn.pipeline import Pipeline
from sklearn.compose import ColumnTransformer
from sklearn.impute import SimpleImputer
from sklearn.preprocessing import StandardScaler, OneHotEncoder
from sklearn.linear_model import LogisticRegression

X_train, X_test, y_train, y_test = train_test_split(X, y, test_size=0.2, stratify=y, random_state=42)

prep = ColumnTransformer([
    ("num", Pipeline([("imp", SimpleImputer(strategy="median")), ("sc", StandardScaler())]), num_cols),
    ("cat", Pipeline([("imp", SimpleImputer(strategy="most_frequent")),
                      ("oh", OneHotEncoder(handle_unknown="ignore"))]), cat_cols)])

model = Pipeline([("prep", prep), ("clf", LogisticRegression(max_iter=1000, class_weight="balanced"))])

cv = StratifiedKFold(5, shuffle=True, random_state=42)
print(cross_val_score(model, X_train, y_train, cv=cv, scoring="f1").mean())

model.fit(X_train, y_train)
pred = model.predict(X_test)
proba = model.predict_proba(X_test)[:, 1]      # probability of the positive class
```

## Why a Pipeline?
The median, the scaling values and the one-hot categories are learned **from the training data only** and then applied to
validation / test data. This is how you avoid data leakage, including inside cross-validation.

## Which model for which task
| Task | Start with | Then try |
|---|---|---|
| Binary / multiclass classification | `DummyClassifier`, `LogisticRegression` | `RandomForestClassifier`, `GradientBoostingClassifier` |
| Regression | `DummyRegressor`, `LinearRegression` / `Ridge` | `RandomForestRegressor`, `GradientBoostingRegressor` |
| Clustering | `KMeans` (after scaling) | `AgglomerativeClustering`, `DBSCAN`, `GaussianMixture` |

## Tuning
```python
grid = GridSearchCV(model, {"clf__C": [0.1, 1, 10]}, cv=cv, scoring="f1", n_jobs=-1)
grid.fit(X_train, y_train)          # train data only
grid.best_params_, grid.best_score_
best = grid.best_estimator_
```
`clf__C` means "parameter `C` of the pipeline step named `clf`".

## Regression with a skewed target
```python
y_log = np.log1p(y)                         # train on the log of the target
pred = np.expm1(model.predict(X_test))      # convert predictions back to the original scale
```

## Clustering template
```python
from sklearn.preprocessing import StandardScaler
from sklearn.cluster import KMeans
from sklearn.metrics import silhouette_score
Xs = StandardScaler().fit_transform(X)             # scale first: K-Means uses distances
for k in range(2, 11):
    labels = KMeans(k, n_init=10, random_state=42).fit_predict(Xs)
    print(k, silhouette_score(Xs, labels))         # also plot the inertia (elbow)
df["cluster"] = KMeans(5, n_init=10, random_state=42).fit_predict(Xs)
df.groupby("cluster").mean(numeric_only=True)      # profile each cluster, then give it a business name
```
Use `scaler.transform` (not `fit`) on new customers, with the same scaler.

## Leakage checklist
- Scaling / imputing / encoding before the split.
- Features computed from the target (`price_per_sqm` when predicting `price`).
- Features computed over a period that includes the outcome.
- Choosing a threshold or a model by looking at the test set.
- Same person in train and test, or random split on time-dependent data.
