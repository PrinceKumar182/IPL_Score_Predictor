# 🏏 IPL Score Predictor using Machine Learning

> A machine learning project focused on predicting IPL first innings scores using advanced regression models and feature engineering.

## 📌 Overview

Traditional cricket score prediction methods such as Current Run Rate (CRR) fail to capture the complexities of modern T20 cricket.  
This project leverages machine learning models to predict the final IPL score more accurately using:

- Player statistics
- Match context
- Historical ball-by-ball data
- Recent performance indicators (last 5 overs)

The best-performing model achieved **94.03% test accuracy**.

---

## 👥 Team Members

- Nakul Garg (2022309)
- Ashutosh Dwivedi (2022116)
- Ayush Choudhary (2021118)
- Prince Kumar (2021182)

---

## 📊 Dataset Description

- Total Records: **76,014**
- Total Features: **15**
- Data Type: Ball-by-ball IPL match data

### Key Features:

| Feature | Description |
|----------|-------------|
| mid | Match ID |
| venue | Match venue |
| bat_team | Batting team |
| bowl_team | Bowling team |
| runs | Runs scored on that ball |
| wickets | Total wickets fallen |
| overs | Overs completed |
| runs_last_5 | Runs scored in last 5 overs |
| wickets_last_5 | Wickets fallen in last 5 overs |
| striker | Striker score |
| non-striker | Non-striker score |
| total | Final innings score (Target Variable) |

---

## 🔎 Data Preprocessing

- Removed irrelevant columns (mid, date, venue)
- Filtered consistent IPL teams
- Removed early overs data (<5 overs)
- Label Encoding & One-Hot Encoding for categorical variables
- Correlation heatmap for feature analysis
- Created final cleaned training dataset

---

## 📈 Exploratory Data Analysis

- Runs distribution visualization
- Wickets distribution visualization
- Feature correlation heatmap
- Match phase trend analysis

---

## 🤖 Models Used

- Linear Regression
- Decision Tree Regressor
- Random Forest Regressor
- XGBoost (planned)
- Support Vector Regressor (planned)

### Training Strategy:
- Train-Test Split: 80% / 20%
- Cross-validation
- Grid Search for hyperparameter tuning
- Evaluation Metrics:
  - MAE (Mean Absolute Error)
  - RMSE (Root Mean Square Error)
  - R² Score

---

## 📊 Results

| Model | Train Score | Test Score | Observation |
|--------|-------------|------------|-------------|
| Linear Regression | 65.88% | 66.05% | Underfitting |
| Decision Tree | 99.98% | 86.81% | Overfitting |
| Random Forest | 99.01% | **94.03%** | Best Generalization |

### 🏆 Best Model: Random Forest Regressor

Random Forest provided the best balance between bias and variance, making it the most reliable model for IPL score prediction.

---

## 📅 Project Timeline

| Phase | Date |
|--------|--------|
| Data Collection | 1 Sept 2024 |
| Feature Engineering | 15 Sept 2024 |
| Model Training | 1 Oct 2024 |
| Evaluation | 15 Nov 2024 |
| Documentation | 25 Nov 2024 |

---

## 🛠 Tech Stack

- Python
- Pandas
- NumPy
- Matplotlib / Seaborn
- Scikit-learn
- XGBoost

---

## 🚀 How to Run

1. Clone the repository:
   
git clone https://github.com/your-username/IPL-Score-Predictor.git
