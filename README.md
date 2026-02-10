# 🏠 Housing Price Prediction using Machine Learning

## 📌 Project Overview
This project predicts **house prices** based on various features such as area, number of bedrooms, availability of amenities, and furnishing status.  
The goal is to build a **machine learning regression model** that estimates housing prices accurately using real-world data.

---

## 🎯 Problem Statement
To analyze housing data and build a model that can **predict house prices** based on multiple influencing factors using **Linear Regression**.

---

## 🛠️ Tech Stack
- Python
- Pandas
- NumPy
- Matplotlib
- Seaborn
- Scikit-learn
- Jupyter Notebook

---

## 📊 Dataset
- Dataset: `Housing.csv`
- Contains numerical and categorical features such as:
  - Area
  - Bedrooms
  - Bathrooms
  - Main road access
  - Guest room
  - Basement
  - Air conditioning
  - Furnishing status
  - Price (target variable)

---

## 🔍 Data Preprocessing
- Checked for missing values
- Converted categorical variables (`yes/no`) into numerical format
- Encoded furnishing status
- Applied **StandardScaler** for feature scaling
- Performed correlation analysis using a heatmap

---

## 🤖 Machine Learning Model
- **Algorithm Used:** Linear Regression
- **Train-Test Split:** 80% training, 20% testing
- **Evaluation Metric:** R² Score

---

## 📈 Model Performance
- Achieved a good R² score indicating effective prediction capability on test data

---

## 📊 Exploratory Data Analysis (EDA)
- Correlation heatmap
- Histograms for feature distribution
- Statistical summary of dataset
