# Sharing Is Caring : Data Science Assessment Prep

**Learn. Practice. Share. Grow.**

A practical, beginner-friendly collection of machine-learning exercises for students, recent graduates, and anyone preparing for data science internships, PFE opportunities, technical assessments, or entry-level interviews.

I created these projects while preparing for technical assessments myself. I wanted to bring the recurring skills and problem types together in one place, with realistic practice tasks, starter notebooks, and worked solutions. I am sharing them so that getting started feels a little less confusing for the next person.

> **The goal is learning, not chasing a high score.** These projects use synthetic datasets created for educational practice. The model results are examples to help you understand the workflow, compare approaches, choose suitable metrics, and interpret results. They are not performance benchmarks, production-ready models, or evidence of how a model would perform on real-world data.

---

## What you will practice

Each project follows the same four-part structure. This is intentional: the aim is to help you practice the skills that often appear together in data science technical assessments.

| Assessment skill | What you will practice | Where |
|---|---|---|
| **1. Data cleaning & preprocessing** | Inspecting data, handling missing values and duplicates, correcting inconsistent values, validating ranges, and preparing features | Task 1 in every project |
| **2. Data querying & retrieval** | Filtering, grouping, aggregating, sorting, joining tables, and answering business questions with Pandas; a SQL bonus is included where indicated | Task 2 in every project |
| **3. Exploratory data analysis (EDA)** | Summarizing distributions, comparing groups, finding patterns, and communicating observations with visualizations | Task 3 in every project |
| **4. Machine learning & predictive modeling** | Selecting a suitable approach, building a baseline, training models, evaluating results, and interpreting limitations | Task 4 in every project |

The four projects deliberately cover four different machine-learning problem types:

## The four projects

| # | Project | ML problem | What you learn to decide | Main concepts |
|---|---|---|---|---|
| 01 | [Customer Churn Prediction](01_churn_binary/) | **Binary classification** | How to predict two possible outcomes | Joining multiple tables, class imbalance, data leakage, Logistic Regression, Random Forest, precision/recall, ROC-AUC, and decision thresholds |
| 02 | [Credit Risk Rating](02_credit_risk_multiclass/) | **Multiclass classification** | How to handle multiple target classes | Cleaning mixed-format financial data, encoding, class imbalance, macro F1, confusion matrices, and feature importance |
| 03 | [House Price Prediction](03_house_prices_regression/) | **Regression** | How to predict continuous values | Target cleaning, skewed distributions, log transformation, outliers, MAE, RMSE, R², and residual diagnostics |
| 04 | [Customer Segmentation](04_customer_clustering/) | **Clustering** | How to discover groups without labels | Feature preparation, scaling, K-Means, elbow method, silhouette score, PCA visualization, and interpreting segments |

Each project folder contains:

- `questions.md` — the business scenario and assessment questions.
- `starter.ipynb` — the notebook to complete yourself; code cells are intentionally left for you.
- `solution.ipynb` — a worked solution with explanations and outputs. Use it after attempting the starter notebook.

## Recommended way to use the repository

1. **Choose one project** based on the problem type you want to practice.
2. Read its `questions.md` to understand the business context and deliverables.
3. Open `starter.ipynb` and try the tasks before looking at the solution. The suggested time is approximately **90 minutes** per project; treat this as a practice target, not a strict exam rule.
4. Use the official documentation when you get stuck. In an assessment, knowing how to look things up is part of the process.
5. Compare your work with `solution.ipynb`. Focus on *why* a step is used, not only on copying the code.
6. Revisit the questions a few days later and try to solve the parts you found difficult without help.
7. Use the [cheat sheets](cheatsheets/) for quick revision.

**A useful assessment habit:** if time is limited, try to make progress on every task before polishing one task. A clear, working approach with explained assumptions is more useful than an unfinished attempt at perfection.

## Getting started

### 1. Clone the repository

```bash
git clone https://github.com/dijanidsaid/sharing-is-caring-ds-assessment-prep.git
cd sharing-is-caring-ds-assessment-prep
```

### 2. Create and activate a virtual environment

**Windows (PowerShell):**

```powershell
py -m venv .venv
.venv\Scripts\Activate.ps1
```

**macOS / Linux:**

```bash
python3 -m venv .venv
source .venv/bin/activate
```

### 3. Install dependencies

```bash
python -m pip install --upgrade pip
pip install -r requirements.txt
```

### 4. Launch JupyterLab

```bash
jupyter lab
```

Open the project folder you want, then start with `questions.md` and `starter.ipynb`.

## Repository structure

```text
sharing-is-caring-ds-assessment-prep/
│
├── 01_churn_binary/
│   ├── questions.md
│   ├── starter.ipynb
│   └── solution.ipynb
│
├── 02_credit_risk_multiclass/
│   ├── questions.md
│   ├── starter.ipynb
│   └── solution.ipynb
│
├── 03_house_prices_regression/
│   ├── questions.md
│   ├── starter.ipynb
│   └── solution.ipynb
│
├── 04_customer_clustering/
│   ├── questions.md
│   ├── starter.ipynb
│   └── solution.ipynb
│
├── cheatsheets/
│   ├── metrics_cheatsheet.md
│   ├── pandas_cheatsheet.md
│   └── sklearn_cheatsheet.md
│
├── data/
│   ├── README.md
│   ├── churn_customers.csv
│   ├── churn_tickets.csv
│   ├── churn_transactions.csv
│   ├── credit_risk.csv
│   ├── customer_segments.csv
│   └── house_prices.csv
│
├── images/
│   └── project visualizations
│
├── LICENSE
├── LICENSE-CONTENT.md
├── requirements.txt
└── README.md
```


## Important note about the datasets and model results

- **All datasets are synthetic.** They are fictional practice data and do not contain real customer, applicant, property, or company records.
- The datasets are intentionally imperfect in places so you can practice common cleaning and preprocessing decisions.
- The results in the solution notebooks are included to illustrate a workflow and help you learn how to evaluate a model. **They are not targets you are expected to beat.** A lower score can still be a useful learning outcome if you understand the data, the method, the metric, and the model's limitations.
- Do not use these notebooks or their results to make real credit, financial, housing, customer-retention, or business decisions.
- For a real-world project, you would need appropriate real data, a clearly defined prediction target and prediction time, leakage checks, suitable validation, and domain review.

## A note on model evaluation

There is no single metric that makes sense for every problem. These projects are designed to help you understand *why* the evaluation changes with the task:

- **Binary classification:** precision, recall, F1, ROC-AUC, and confusion matrix.
- **Multiclass classification:** per-class results, macro F1, and confusion matrix.
- **Regression:** MAE, RMSE, R², and residual analysis.
- **Clustering:** elbow curve, silhouette score, visual inspection, and whether the segments are interpretable.

The point is not to maximize a number at any cost. It is to choose and explain an evaluation approach that fits the problem.

## Cheat sheets

- [Pandas cheat sheet](cheatsheets/pandas_cheatsheet.md)
- [Scikit-learn cheat sheet](cheatsheets/sklearn_cheatsheet.md)
- [Metrics cheat sheet](cheatsheets/metrics_cheatsheet.md)

## Articles

The project articles will be published as part of the **Sharing Is Caring** series. Links will be added here as they become available.

- Project 1 — Customer Churn Prediction: *coming soon*
- Project 2 — Credit Risk Rating: *coming soon*
- Project 3 — House Price Prediction: *coming soon*
- Project 4 — Customer Segmentation: *coming soon*

## Disclaimer

This is an independent educational project. It is not affiliated with, endorsed by, or based on the confidential assessment material of any company or testing platform. The exercises are original practice scenarios and are not reproduced questions from actual recruitment assessments.

## License and reuse

- **Code:** MIT License — see [`LICENSE`](LICENSE).
- **Written content, questions, cheat sheets, images, and synthetic datasets:** Creative Commons Attribution 4.0 International (CC BY 4.0) — see [`LICENSE-CONTENT.md`](LICENSE-CONTENT.md).

If you reuse or adapt the educational content, please credit the author and link to this repository, as described in the content license.

## About the initiative

**Sharing Is Caring** is a small learning initiative built around a simple idea: sharing what we learn can make someone else's starting point easier.

Created by **Khadija Nid Said**.

- GitHub: [@dijanidsaid](https://github.com/dijanidsaid)
- LinkedIn: [Khadija Nid Said](https://www.linkedin.com/in/khadija-nid-said-88a640240/)

If you find the material useful, consider starring the repository or sharing it with someone preparing for an internship, PFE, or technical assessment.

**Learn. Practice. Share. Grow.**
