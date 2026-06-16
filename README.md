# Car Price Prediction using Machine Learning 🚗💰

This repository contains the solution for **Task 3** of the CodeAlpha Data Science Internship.

## 📌 Project Overview
The goal of this project is to predict used car selling prices based on key features (such as Year, Present Price, Kms Driven, Fuel Type, Transmission, and Ownership history). 

---

## 📊 1. Data Exploration & Preprocessing
We started by loading the dataset, checking for missing values, and exploring its structure. The data was 100% clean with no missing values.
* **Dataset Shape:** 301 rows and 9 columns.

---

## ⚙️ 2. Feature Engineering & Categorical Encoding
Since machine learning models only understand numbers, we converted categorical text columns into numerical values:
* **Fuel_Type:** Petrol -> 0, Diesel -> 1, CNG -> 2
* **Selling_type:** Dealer -> 0, Individual -> 1
* **Transmission:** Manual -> 0, Automatic -> 1

---

## 🧠 3. Model Training & Evaluation
We split the data into **80% Training** and **20% Testing**. To ensure high accuracy, we trained and compared two different algorithms using the $R^2$ Score:

| Model | Accuracy ($R^2$ Score) |
| :--- | :--- |
| **Linear Regression** | **84.67%** |
| **Random Forest Regressor** | **96.28%** 🏆 |
<img width="860" height="682" alt="Screenshot 2026-06-15 215532" src="https://github.com/user-attachments/assets/dd281093-19fe-4436-beda-940857fe821e" />


### 📈 Actual vs Predicted Prices Visualized:
*(Drop your plot image below)*
