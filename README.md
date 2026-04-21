# Titanic Survival Prediction - Machine Learning Model Comparison

##  Project Overview

This project predicts passenger survival on the Titanic dataset using multiple machine learning classification algorithms and compares their performance.

The goal is to evaluate how different models perform on the same dataset and identify the most effective approach.

##  Objective

To build and compare various classification models for predicting survival and analyze their strengths and weaknesses.

##  Dataset

* Dataset: Titanic Dataset (Kaggle)
* Target Variable: Survival (0 = No, 1 = Yes)

### Features Used:

* Pclass (Passenger Class)
* Sex
* Age
* SibSp
* Parch
* Fare
* Embarked

### Data Preprocessing:

* Handled missing values (Age, Embarked)
* Dropped irrelevant columns (Cabin, Name, Ticket)
* Encoded categorical variables
* Applied feature scaling (for KNN & SVM)

##  Models Implemented

1. Logistic Regression
2. K-Nearest Neighbors (KNN)
3. Naive Bayes
4. Decision Tree
5. Support Vector Machine (SVM)

##  Evaluation Metrics

* Accuracy
* Precision
* Recall
* F1 Score
* Confusion Matrix

##  Results

| Model               | Accuracy |
| ------------------- | -------- |
| Logistic Regression | 80%      |
| KNN                 | 79%      |
| Naive Bayes         | 77%      |
| Decision Tree       | 75%      |
| SVM                 | 82%      |



##  Key Insights

* Logistic Regression provided a strong baseline
* KNN performance depended on scaling and value of K
* Naive Bayes worked well with simpler assumptions
* Decision Tree showed signs of overfitting
* SVM achieved good generalization after scaling



## 🛠️ Technologies Used

* Python
* Pandas
* NumPy
* Scikit-learn

##  How to Run

1. Clone the repository:

```bash
git clone https://github.com/Shriya-Gupta19/titanic-ml-model-comparison.git
```

2. Install dependencies:

```bash
pip install -r requirements.txt
```

3. Run:

```bash
jupyter notebook
```

##  Future Improvements

* Hyperparameter tuning (GridSearchCV)
* Cross-validation
* Ensemble models (Random Forest, XGBoost)
* Feature engineering (FamilySize, Title extraction)


---

⭐ If you found this useful, consider giving it a star!
