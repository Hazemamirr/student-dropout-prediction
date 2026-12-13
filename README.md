# Predicting Student Dropout and Academic Success

Machine Learning course project. We classify university students as **Dropout**, **Enrolled** or **Graduate**.

**Notebook:** [Student_Dropout_EDA_Preprocessing.ipynb](Student_Dropout_EDA_Preprocessing.ipynb) (outputs included)

## Contents
1. Data exploration (EDA)
2. Stratified train/test split, feature selection and preprocessing without leakage
3. Two tuned models: SVM and Decision Tree
4. Dimensionality reduction with PCA, and its effect on both models

## Results

| Model | Columns used | CV macro-F1 | Test accuracy | Test macro-F1 |
|---|---|---|---|---|
| **SVM (selected)** | 99 | **0.719** | 0.729 | 0.694 |
| SVM + PCA | 49 | 0.708 | 0.733 | 0.699 |
| Decision Tree | 99 | 0.672 | 0.711 | 0.642 |
| Decision Tree + PCA | 33 | 0.617 | 0.610 | 0.594 |

The model is selected by cross-validation on the training set, not by its test score.

## Run it
`pip install pandas numpy matplotlib scikit-learn jupyter`, then open the notebook and choose **Run All**.

## Dataset
[Predict Students' Dropout and Academic Success](https://archive.ics.uci.edu/dataset/697/predict+students+dropout+and+academic+success), UCI Machine Learning Repository (CC BY 4.0).
