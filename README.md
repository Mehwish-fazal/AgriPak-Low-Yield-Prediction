# AgriPak Farms - Low-Yield Risk Prediction

## Project Overview
This project predicts low-yield risk using agricultural data.
Developed as part of the IT Simplera Solutions Machine Learning Internship.

## Dataset
- Total records: 50,000
- Features: 9
- Target: low_yield_risk
- Training records: 40,000
- Testing records: 10,000
- Missing values: 0

## Models Compared
1. Logistic Regression
2. Decision Tree
3. Random Forest
4. Gradient Boosting
5. Support Vector Machine

## Evaluation Method
Stratified 5-fold cross-validation and independent test evaluation.

## Selected Model: Logistic Regression

### Cross-Validation Results
- Accuracy: 92.08%
- Precision: 89.35%
- Recall: 87.85%
- F1-score: 88.59%

### Test Results
- Accuracy: 91.87%
- Precision: 88.84%
- Recall: 87.80%
- F1-score: 88.32%

## Model Selection Justification
Logistic Regression was selected because it provides a good balance
between precision and recall. Its recall of 87.80% helps identify
actual low-yield-risk cases.

SVM achieved a slightly higher test F1-score, but Logistic Regression
offers simpler interpretation and slightly higher recall.

## Project Structure
- data/raw/crop_data.csv
- data/processed/train_data.csv
- data/processed/test_data.csv
- results/model_comparison.csv
- results/model_selection_summary.md

## Conclusion
Five classification models were evaluated. Logistic Regression
was selected based on its balanced performance and interpretability.
