# Credit Risk Assessment Using Machine Learning

Course project predicting whether a credit card client will default next month, using the UCI "Default of Credit Card Clients" dataset. The method follows Gan, Y., Luo, H., & Wei, W. (2025), *Credit Risk Management Based on Decision Tree Model*, Advances in Economics, Management and Political Sciences, 185, 84-92. DOI: 10.54254/2754-1169/2025.LH23948

## Dataset
- Source: https://archive.ics.uci.edu/dataset/350/default+of+credit+card+clients
- 30,000 clients, 23 features and a binary target (default next month). About 22.1% of clients default.
- The data file is not included in this repository. Download it and place `default of credit card clients.xls` in `data/raw/`.

## Project structure
```
data/raw/            original dataset (not tracked by Git)
notebooks/           main notebook: credit_risk_assessment.ipynb
reports/figures/     charts used in the report
models/              saved models
requirements.txt     Python libraries
```

## How to run
1. Create and activate a virtual environment: `python -m venv .venv`, then `.venv\Scripts\Activate.ps1` (Windows).
2. Install the libraries: `pip install -r requirements.txt`.
3. Put the dataset in `data/raw/`.
4. Open `notebooks/credit_risk_assessment.ipynb` and run all cells.

## Method (follows the paper)
1. Dataset overview and EDA: default rate, gender, education, correlations, age groups, repayment status.
2. Cleaning: ID dropped, 35 duplicate rows removed, undocumented EDUCATION and MARRIAGE codes merged into "others", outliers kept.
3. Feature engineering: sex and marital status combined into six categories; the smallest group (232 clients) excluded, as in the paper. Categories one-hot encoded.
4. Stratified 80/20 train/test split (the paper does not report its ratio).
5. Basic decision tree and depth comparison (2, 3, 5).
6. Grid search with 5-fold cross-validation over max_depth, min_samples_split and min_samples_leaf, with and without class weights.
7. Final tree: confusion matrix, tree plot and feature importance.
8. Comparison with logistic regression, random forest and SVM (as in the paper's Table 2), plus gradient boosting as an extra that is not in the paper.

## Results (test set)
| Model | Accuracy | Recall | F1 | ROC-AUC |
|---|---|---|---|---|
| Decision tree (final, class weighted) | 0.772 | 0.585 | 0.533 | 0.761 |
| Logistic regression | 0.696 | 0.636 | 0.481 | 0.728 |
| Random forest | 0.775 | 0.603 | 0.542 | 0.783 |
| SVM | 0.776 | 0.580 | 0.534 | 0.761 |
| Gradient boosting (extra) | 0.765 | 0.623 | 0.540 | 0.782 |

[WRITE: your 2 or 3 key findings, in your own words.]

## Comparison with the paper
[WRITE: what matches and what does not, and why.]

## Limitations
[WRITE: your own notes on what could be wrong or incomplete.]