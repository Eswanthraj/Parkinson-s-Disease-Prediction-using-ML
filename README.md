## Overview

This project focuses on predicting Parkinson’s Disease using supervised machine learning techniques. The model analyzes biomedical voice measurements to classify individuals as either healthy or affected by Parkinson’s Disease. Early and accurate detection can support better clinical decision-making.

---

## Dataset

* **Type:** Biomedical voice measurements
* **Target Variable:** `status`

  * `1` – Parkinson’s Disease
  * `0` – Healthy
* **Preprocessing Steps:**

  * Removed non-informative features
  * Checked for missing values
  * Applied feature scaling using StandardScaler

---

## Exploratory Data Analysis (EDA)

* Visualized feature distributions
* Analyzed correlations using a heatmap
* Identified important voice-related features influencing predictions

---

## Machine Learning Models

The following classification models were implemented and evaluated:

* **Logistic Regression** – Baseline and interpretable linear model
* **K-Nearest Neighbors (KNN)** – Captures non-linear patterns
* **Decision Tree Classifier** – Models feature interactions and provides feature importance

---

## Ensemble Model

A **majority voting ensemble** was created by combining predictions from all three models to improve robustness and reduce individual model bias.

---

## Model Evaluation

Models were evaluated using:

* Accuracy
* Precision
* Recall
* F1-score

Performance comparison was done using classification reports rather than relying only on accuracy.

---

## Technologies Used

* Python
* Pandas, NumPy
* Matplotlib, Seaborn
* Scikit-learn

---

## Results

* Compared multiple classifiers for Parkinson’s prediction
* Identified influential biomedical voice features
* Ensemble approach produced more stable predictions

---

## Future Improvements

* Handle class imbalance using SMOTE or class weights
* Apply hyperparameter tuning (GridSearchCV)
* Use cross-validation for better generalization
* Deploy the model using Flask or FastAPI

---

## Conclusion

This project demonstrates a complete machine learning workflow including data preprocessing, EDA, model training, evaluation, and ensemble learning for disease prediction.
