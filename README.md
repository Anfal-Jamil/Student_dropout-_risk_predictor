# Student Dropout-Risk Predictor

An early-warning system that predicts which students are at risk of falling behind, built as a prototype for SafeX's student success/retention initiatives pitch to university partners.

## 1. Project Overview

**Goal:** Predict whether a student is likely to be "at-risk" (final grade below passing) using academic, behavioral, and family-background features that are available *before* the final grade is known — so a university could intervene early with support.

**Approach:** Trained and compared two machine learning models (Logistic Regression and Random Forest) on a real student dataset, evaluated them with metrics appropriate for an imbalanced classification problem, and identified which features are the strongest predictors of risk.

## 2. Dataset

- **Source:** UCI Machine Learning Repository — Student Performance Data Set
  - Original: https://archive.ics.uci.edu/dataset/320/student+performance
  - Kaggle mirror: https://www.kaggle.com/datasets/larsen0966/student-performance-data-set
- **File used:** `student-por.csv` (Portuguese language course), 649 students
- **Features (~30):** demographics (age, sex, address), family background (parents' education/jobs, family size), academic factors (study time, past class failures, absences), and lifestyle/engagement factors (free time, going out, alcohol consumption, health, extracurricular activities)
- **Original target:** `G1`, `G2`, `G3` — period grades on a 0–20 scale

### Assumptions

- **At-risk definition:** A student is labeled **at-risk (1)** if their final grade `G3 < 10` (out of 20), and **not-at-risk (0)** otherwise. This threshold was chosen as a standard "failing grade" cutoff.
- **Data leakage prevention:** `G1`, `G2`, and `G3` were excluded from the model's input features, since they are either the source of the label or near-perfect proxies for it. Only features that would realistically be available *before* a final grade is issued (attendance, study habits, family background, etc.) were used, to keep the model a genuine *early*-warning tool rather than a restatement of the final grade.

## 3. Methodology

1. **Data cleaning & exploration (EDA):** Checked data types and missing values (none found), and visualized the class distribution, the relationship between absences/study time and risk, and a correlation heatmap across key numeric features.
2. **Data preparation:** Converted categorical features (e.g., sex, school, parental jobs) into numeric form using one-hot encoding. Split data into 80% training / 20% testing, stratified by the target to preserve class balance in both sets.
3. **Model training:** Trained two baseline classifiers — Logistic Regression and Random Forest — on the training set.
4. **Handling class imbalance:** The dataset is imbalanced (549 not-at-risk vs. 100 at-risk students, ~85/15 split). Baseline models achieved high accuracy but very low recall on the at-risk class (i.e., they missed most at-risk students). Retrained both models using `class_weight='balanced'` (and `balanced_subsample` for Random Forest) to penalize missed at-risk cases more heavily.
5. **Evaluation:** Compared all model variants using accuracy, precision, recall, and confusion matrices, with particular attention to recall on the at-risk class, since missing an at-risk student is more costly than a false alarm in this use case.
6. **Feature importance:** Extracted and visualized the top predictive features from the Random Forest model.

## 4. Results

| Model | Accuracy | Precision (at-risk) | Recall (at-risk) |
|---|---|---|---|
| Logistic Regression (baseline) | 83.8% | 0.40 | 0.10 |
| Random Forest (baseline) | 84.6% | 0.50 | 0.10 |
| **Logistic Regression (class-weighted)** | 77.7% | 0.36 | **0.60** |
| Random Forest (balanced_subsample) | 83.1% | 0.375 | 0.15 |

**Best model for this use case: Logistic Regression with balanced class weights.** Although its raw accuracy is lower, it correctly identifies 60% of at-risk students (12 out of 20 in the test set), compared to only 10–15% for the other variants. For an early-warning system, catching more at-risk students matters more than raw accuracy, since a missed at-risk student receives no intervention at all.

### Top predictive features (Random Forest)

1. Past class failures
2. School attended
3. Family relationship quality
4. Number of absences
5. Intention to pursue higher education
6. Frequency of going out with friends
7. Weekend alcohol consumption
8. Father's/mother's education level
9. Free time

Past academic failures and attendance are the strongest signals, followed by family and lifestyle factors.

## 5. Repository Contents

- `dropout_risk_predictor.ipynb` — full notebook: EDA, model training, evaluation, feature importance
- `README.md` — this file
- `Non-Technical_Report.md` — plain-language summary for university administrators
- `requirements.txt` — Python packages needed to run the notebook
- `.gitignore` — excludes checkpoint/cache/system files from version control
- `LICENSE` — MIT license
- `student-por.csv` — dataset used (or a link to it, if the file is too large / excluded via `.gitignore`)

## 6. How to Run This Project

1. Clone the repository: `git clone <repo-url>`
2. Install dependencies: `pip install -r requirements.txt`
3. Open `dropout_risk_predictor.ipynb` in Jupyter Notebook, JupyterLab, or Google Colab
4. Run all cells top to bottom (`Runtime → Run all` in Colab, or `Kernel → Restart & Run All` in Jupyter)

## 7. Limitations

- Single dataset from one region (Portugal), ~650 students — results may not generalize to other student populations without retesting.
- Model performance, while improved, is still limited (60% recall) — this is a **prototype**, not a production-ready decision system. It should be used to flag students for human review, not as an automatic decision-maker.
- No hyperparameter tuning or advanced resampling (e.g., SMOTE) was performed; these are natural next steps to further improve recall.

## 8. Tools Used

Python, pandas, scikit-learn, matplotlib, seaborn, Google Colab
