<div align="center">

![Project Banner](assets/banner.png)

# Transaction Segment Classification

![Python](https://img.shields.io/badge/Python-3.11-3776AB?style=flat-square&logo=python&logoColor=white)
![Scikit-Learn](https://img.shields.io/badge/scikit--learn-F7931E?style=flat-square&logo=scikit-learn&logoColor=white)
![License](https://img.shields.io/badge/License-MIT-green?style=flat-square)

</div>

Multi-class supervised classification trained on the four behavioral transaction segments discovered in [fraud-detection-clustering](https://github.com/miqdadbadjuber/fraud-detection-clustering). The inverted segment file (`dataset/data_clustering_inverse.csv`, 2,135 rows) is bundled locally so the notebook runs standalone.

## Features & Leak-Free Pipeline

Classifiers ingest ten transaction attributes (TransactionAmount, CustomerAge, TransactionDuration, LoginAttempts, AccountBalance, TransactionType, Location, Channel, CustomerOccupation, and AgeGroup) to predict segment labels 0 through 3 (Target). Numeric standardization and one-hot encoding run inside a scikit-learn Pipeline fitted solely on the 80% training split (1,708 rows) before scoring the 20% stratified holdout (427 rows).

## Model Comparison

| Model | Evaluation Setup | Test Accuracy | Macro F1 |
| :--- | :---: | :---: | :---: |
| Decision Tree Baseline | Stratified 80/20 | 0.9719 | 0.9752 |
| Random Forest Default | Stratified 80/20 | 0.9649 | 0.9710 |
| Tuned Random Forest (GridSearchCV) | 5-fold CV (depth 14, 100 trees, min split 2) | 0.9672 | 0.9724 |

<p align="center">
  <img src="assets/classification-evaluation.png" alt="Tuned Random Forest confusion matrix and top feature importances" width="780">
</p>

On the test confusion matrix, Cluster 1 (the high login-retry anomaly group, n = 15 holdout records) reaches 1.00 precision and 1.00 recall, led by Gini split importance on `TransactionAmount`, `AccountBalance`, `CustomerAge`, `AgeGroup_Young`, and `LoginAttempts`.

## Scope Note on Target Labels

Because `Target` comes from unsupervised K-Means assignments computed over numeric transaction metrics, test scores near 97% measure how closely supervised trees approximate those cluster boundaries rather than generalization against audited external fraud labels.

## Running Locally

```bash
pip install -r requirements.txt
jupyter notebook classification_analysis.ipynb
```

LICENSE: [MIT](LICENSE)
