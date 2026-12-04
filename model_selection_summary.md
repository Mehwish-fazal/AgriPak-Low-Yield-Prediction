
# AgriPak Farms – Week 2 Model Selection

## Selected Model
Logistic Regression

## Cross-Validation Results
- Accuracy: 92.08% (±0.25%)
- Precision: 89.35% (±0.33%)
- Recall: 87.85% (±0.73%)
- F1-score: 88.59% (±0.39%)

## Test Results
- Accuracy: 91.87%
- Precision: 88.84%
- Recall: 87.80%
- F1-score: 88.32%

## Model Selection Justification

Logistic Regression was selected because it provides a strong
balance between precision, recall, and F1-score. Its test recall
of 87.80% means it identifies most of the actual low-yield-risk
cases.

SVM achieved a slightly higher test F1-score of 88.40% and
accuracy of 91.94%. However, Logistic Regression achieved
slightly higher recall and offers simpler interpretation.

## Conclusion

Logistic Regression is selected as the baseline project model.
The results show consistent performance across cross-validation
and independent test evaluation.
