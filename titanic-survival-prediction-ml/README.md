# 🚢 Titanic Survival Prediction – Kaggle Competition

## 📌 Repository Overview
This repository contains my solution to the Kaggle competition:
**Titanic – Machine Learning from Disaster**.

The goal of this project was to build a machine learning model that predicts whether a passenger survived the Titanic shipwreck using structured passenger data.

Final Model Accuracy: **80.4%**

---

## 🧠 Problem Statement

Using passenger information such as age, gender, ticket class, and fare, the objective was to predict survival:
- 1 → Survived
- 0 → Did Not Survive

Evaluation Metric: **Accuracy**

---

## 📊 Dataset Information

The dataset consists of 891 passenger records with the following key features:

- Pclass (Ticket class)
- Sex
- Age
- SibSp (Siblings/Spouses onboard)
- Parch (Parents/Children onboard)
- Fare
- Embarked
- Survived (Target Variable)

Source: Kaggle Titanic Competition

---

## 🔧 Data Preprocessing

- Handled missing values (Age, Embarked, Cabin)
- Feature engineering (Created FamilySize)
- Converted categorical variables to numerical format
- Removed irrelevant columns
- Split dataset for training and evaluation

---

## 🤖 Model Used

**Random Forest Classifier**

Reason for choosing Random Forest:
- Handles non-linear relationships
- Works well with mixed feature types
- Provides feature importance ranking
- Reduces overfitting compared to single decision trees

---

## 🔍 Key Insights

Top influential features identified by the model:

1. Sex
2. Fare
3. Age
4. Passenger Class
5. Family Size

The analysis revealed how demographic and socio-economic factors influenced survival probability.

---

## 📈 Model Performance

Accuracy Achieved: **80.4%**





## 📚 What I Learned

- Importance of feature engineering
- Interpreting feature importance
- Understanding bias in historical datasets
- Translating structured data into meaningful insights

---

## 🔗 Kaggle Competition Link

https://www.kaggle.com/competitions/titanic
