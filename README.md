# Comparative Analysis of RUS, SMOTE, and ADASYN in Fraud Detection

## Summary
This study compares Random Undersampling (RUS), SMOTE, and ADASYN with a no-resampling baseline at three imbalance levels (1:100, 1:500, 1:1000) and three target ratios (1:10, 1:5, 1:1), using Logistic Regression and XGBoost. Resampling is applied to training data only, and PR-AUC is the primary metric. In these experiments, SMOTE generally did not improve PR-AUC, while ADASYN and RUS performed worse than the baseline.

## Datasets
Datasets are not included in this repository.
- [ULB Credit Card Fraud](https://www.kaggle.com/datasets/mlg-ulb/creditcardfraud)
- [PaySim](https://www.kaggle.com/datasets/ealaxi/paysim1)

## How to run
1. Download both datasets from Kaggle.
2. Install dependencies: `pip install -r requirements.txt`
3. Open `fraud_resampling_experiments.ipynb`, set the dataset paths, and run all cells.

## Files
- `fraud_resampling_experiments.ipynb`: experiment code
- `per_run_results.csv`: metrics and computation time for each of the 2,700 runs
- `requirements.txt`: library versions

## Reproducibility
Random seed 42; 5-fold stratified cross-validation repeated 3 times. Computation time depends on hardware.
