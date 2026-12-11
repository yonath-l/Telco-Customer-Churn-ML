# Telco Customer Churn Prediction – CM2604 Machine Learning Coursework (Part 01)

[![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/yonath-l/Telco-Customer-Churn-ML/blob/main/notebooks/Telco_Churn_Classification.ipynb)

Binary classification project that predicts whether a telecom customer will **churn** (cancel their service),
using the public [Telco Customer Churn](https://www.kaggle.com/datasets/blastchar/telco-customer-churn) dataset (IBM sample data, 7,043 customers, 21 columns).

## Tasks covered
| Task | What was done | Where |
|------|---------------|-------|
| 1 – EDA | Data quality checks, class distribution, numeric & categorical analysis, correlation, 10 documented insights | Notebook §2–3, `figures/01–06` |
| 2 – Modelling | Cleaning, encoding, feature engineering, scaling; **KNN, Logistic Regression, Random Forest**; two experimental settings (default vs. GridSearchCV-tuned); evaluation with F1, recall, precision, ROC-AUC | Notebook §4–8, `figures/07–12`, `results/` |
| 3 – AI ethics | Sensitive-attribute handling, fairness check by gender / senior citizen, post-deployment plan | Notebook §9, report |

## Results (test set, 1,409 customers)
| Model | Setting | Accuracy | Precision | Recall | F1 | ROC-AUC |
|-------|---------|---------:|----------:|-------:|---:|--------:|
| KNN | Baseline | 0.752 | 0.536 | 0.497 | 0.516 | 0.764 |
| KNN | Tuned | 0.776 | 0.579 | 0.578 | 0.578 | 0.826 |
| Logistic Regression | Baseline | 0.806 | 0.658 | 0.561 | 0.606 | 0.842 |
| Logistic Regression | Tuned | 0.737 | 0.503 | 0.783 | 0.613 | 0.842 |
| Random Forest | Baseline | 0.789 | 0.629 | 0.503 | 0.559 | 0.821 |
| **Random Forest** | **Tuned** | 0.762 | 0.536 | 0.767 | **0.631** | 0.841 |

Best model: **tuned Random Forest** (highest F1 for the churn class).

## Repository structure
```
data/        WA_Fn-UseC_-Telco-Customer-Churn.csv   (raw dataset)
notebooks/   Telco_Churn_Classification.ipynb       (full analysis, executed with outputs)
figures/     all plots used in the report
results/     model_comparison.csv, fairness_check.csv
report/      coursework report (.docx)
```

## How to run
```bash
pip install -r requirements.txt
cd notebooks
jupyter notebook Telco_Churn_Classification.ipynb   # then Run All
```
All randomness uses `random_state=42`, so results are reproducible. Full run takes about 2 minutes.
