# Breast Cancer Classification

This project classifies breast tumors as malignant or benign using the scikit-learn breast cancer dataset.

## Workflow

- Explore feature distributions
- Split the data into stratified training and test sets
- Compare logistic regression and random forest using 5-fold cross-validation
- Optimize for malignant recall
- Evaluate the selected model on a held-out test set
- Save the trained model as `breast_cancer_model.joblib`

## Results

- Selected model: logistic regression
- Test accuracy: 95.61%
- Malignant recall: 97.62%
- Malignant ROC AUC: 99.54%
- Confusion matrix: 41 malignant tumors correctly identified, 1 missed; 68 benign tumors correctly identified, 4 false positives

## Files

- `breast_cancer.ipynb`: complete executable notebook
- `breast_cancer_model.joblib`: trained logistic regression pipeline
- `feature_distributions.png`: malignant versus benign feature distributions
- `model_evaluation.png`: confusion matrix and ROC curve
