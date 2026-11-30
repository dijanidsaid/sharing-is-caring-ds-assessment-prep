# Metrics cheat sheet

## Classification
Confusion matrix: TP (true positive), TN, FP (false alarm), FN (missed positive).

| Metric | Formula / idea | Use it when |
|---|---|---|
| Accuracy | (TP + TN) / all | classes are balanced and errors cost the same |
| Precision | TP / (TP + FP): of the cases I flag, how many are right? | false alarms are expensive |
| Recall | TP / (TP + FN): of the real positives, how many did I find? | missing a positive is expensive |
| F1 | harmonic mean of precision and recall | you need one number for imbalanced classes |
| Macro F1 | average of F1 per class | multiclass, all classes matter equally |
| ROC-AUC | how well the model ranks positives above negatives (0.5 = random) | comparing models independently of a threshold |
| PR-AUC (average precision) | precision-recall trade-off | rare positive class |

- **Imbalance trap:** with 5% positives, predicting "negative" for everyone gives 95% accuracy and 0 recall.
- The default threshold 0.5 is not sacred. Choose a threshold from the business need (for example "catch at least 70% of churners"), using **training / cross-validated** predictions, then check it on the test set.
- Multiclass ROC-AUC: `roc_auc_score(y, proba, multi_class="ovr", average="macro")`.
- Always look at the confusion matrix: it shows WHICH classes get confused.

```python
from sklearn.metrics import (classification_report, confusion_matrix, f1_score,
                             roc_auc_score, average_precision_score, precision_recall_curve)
print(classification_report(y_test, pred))
roc_auc_score(y_test, proba)               # binary: probabilities of the positive class
f1_score(y_test, pred, average="macro")    # multiclass
```

## Regression
| Metric | Meaning |
|---|---|
| MAE | average absolute error, in the target's unit, easy to explain |
| RMSE | square root of the average squared error, punishes big errors more |
| R² | share of variance explained (1 = perfect, 0 = as good as predicting the mean, can be negative) |
| MAPE | average error in % (unstable when real values are close to 0) |

If you trained on `log1p(y)`, convert predictions back with `np.expm1` **before** reporting MAE / RMSE in real units.
Plot predicted vs actual and residuals vs predicted: residuals should look like random noise around 0.

## Clustering (no accuracy!)
| Tool | Meaning |
|---|---|
| Inertia (elbow) | total squared distance to the cluster centers; always decreases with k, look for the bend |
| Silhouette score | from -1 to 1, higher = better separated clusters |
| Adjusted Rand Index | agreement between two clusterings (compare two algorithms or two seeds) |
| Cluster profile | average of each variable per cluster, then a business name for each segment |

A good clustering is separated (silhouette), stable (same result across seeds), and **useful** (marketing can act on it).

## Quick answers for interviews
- **Precision vs recall?** Precision: of those I flagged, how many are right. Recall: of all real cases, how many I caught.
- **Why not only accuracy?** It hides failure on a rare class.
- **Why split before scaling?** So the test set does not influence what the preprocessing learns.
- **Why use a baseline?** To know whether the model learns anything beyond the obvious.
- **ROC-AUC vs PR-AUC?** PR-AUC is more informative when positives are rare.
