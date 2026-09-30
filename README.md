# 🏏 IPL Score Predictor

An end-to-end Machine Learning pipeline for predicting the **final first-innings score of IPL T20 matches** using historical ball-by-ball data, match context, recent scoring patterns, and wickets lost.

The project compares multiple regression models and uses feature engineering, cross-validation, and hyperparameter tuning to estimate the final innings total from the match state after the first 5 overs.

**Best Test R² Score: 94.03% — Random Forest Regressor**

---

## 📌 Problem Statement

Traditional IPL score prediction often relies on **Current Run Rate (CRR)** or simple linear projections. These approaches do not fully capture the non-linear nature of T20 cricket, where scoring depends on:

* Match phase and overs completed
* Recent scoring momentum
* Wickets lost
* Batting and bowling teams
* Current innings state

This project uses historical IPL ball-by-ball data to build regression models that learn these patterns and predict the expected final first-innings score.

---

## 🎯 Project Objective

Given the current state of an IPL first innings after **5 or more overs**, predict the final innings total using historical match data.

### Input

* Runs scored
* Wickets lost
* Overs completed
* Runs scored in the last 5 overs
* Wickets lost in the last 5 overs
* Batting team
* Bowling team
* Striker and non-striker statistics

### Output

**Predicted final first-innings score**

---

## 🏗️ ML Pipeline

```mermaid
flowchart TD
    A[Raw IPL Ball-by-Ball Data<br/>76,014 Records] --> B[Data Preprocessing]
    B --> C[Feature Selection & Cleaning]
    C --> D[Filter Matches<br/>Overs >= 5]
    D --> E[Feature Engineering]
    E --> F[Categorical Encoding]
    F --> G[Train/Test Split<br/>80% / 20%]
    
    G --> H1[Linear Regression]
    G --> H2[Decision Tree Regressor]
    G --> H3[Random Forest Regressor]
    
    H3 --> I[GridSearchCV<br/>Hyperparameter Tuning]
    I --> J[Final Evaluation]
    J --> K[MAE / RMSE / R²]
```

---

## 📊 Dataset

The project uses historical **IPL ball-by-ball match data**.

| Property          | Details                     |
| ----------------- | --------------------------- |
| Records           | 76,014                      |
| Features          | 15                          |
| Data Type         | Ball-by-ball IPL match data |
| Prediction Target | Final innings score         |
| Prediction Stage  | After 5+ overs              |

### Key Features

| Feature          | Description                           |
| ---------------- | ------------------------------------- |
| `mid`            | Match ID                              |
| `venue`          | Match venue                           |
| `bat_team`       | Batting team                          |
| `bowl_team`      | Bowling team                          |
| `runs`           | Runs scored on the current delivery   |
| `wickets`        | Total wickets lost                    |
| `overs`          | Overs completed                       |
| `runs_last_5`    | Runs scored in the previous 5 overs   |
| `wickets_last_5` | Wickets lost in the previous 5 overs  |
| `striker`        | Current striker's score               |
| `non-striker`    | Current non-striker's score           |
| `total`          | Final innings score / target variable |

---

## 🔎 Data Preprocessing & Feature Engineering

The raw ball-by-ball data was transformed into a model-ready dataset through the following steps:

* Removed irrelevant identifiers and fields where appropriate.
* Filtered the dataset to consistent IPL teams.
* Removed observations from the first 5 overs to focus on meaningful match-state prediction.
* Encoded categorical variables using **Label Encoding and One-Hot Encoding**.
* Generated recent-performance features such as:

  * Runs in the last 5 overs
  * Wickets in the last 5 overs
* Analyzed feature relationships using correlation analysis.
* Created the final cleaned dataset for model training.

---

## 📈 Exploratory Data Analysis

The project includes exploratory analysis to understand scoring patterns and feature relationships.

### Analysis Performed

* Distribution of final innings scores
* Runs distribution
* Wickets distribution
* Feature correlation analysis
* Match-phase scoring trends
* Relationship between current match state and final score

---

## 🤖 Machine Learning Models

Three regression models were evaluated:

### 1. Linear Regression

Used as a baseline model to establish the performance of a simple linear relationship between match-state features and the final score.

### 2. Decision Tree Regressor

Used to capture non-linear relationships between wickets, recent scoring, overs, and the final score.

### 3. Random Forest Regressor

An ensemble of decision trees used to improve generalization and reduce the overfitting observed with a single decision tree.

---

## ⚙️ Model Training

### Training Strategy

* Train/Test Split: **80% / 20%**
* Cross-validation for model evaluation
* GridSearchCV for Random Forest hyperparameter tuning
* Regression-based evaluation metrics

### Evaluation Metrics

**MAE — Mean Absolute Error**

Measures the average absolute difference between predicted and actual scores.

**RMSE — Root Mean Square Error**

Penalizes larger prediction errors more heavily.

**R² Score**

Measures how much of the variation in final innings scores is explained by the model.

---

## 📊 Results

| Model             |   Train R² |    Test R² | Observation                          |
| ----------------- | ---------: | ---------: | ------------------------------------ |
| Linear Regression |     65.88% |     66.05% | Baseline performance                 |
| Decision Tree     |     99.98% |     86.81% | Strong training fit with overfitting |
| **Random Forest** | **99.01%** | **94.03%** | **Best test performance**            |

### 🏆 Best Performing Model

**Random Forest Regressor — Test R²: 94.03%**

The Random Forest model achieved the strongest test-set performance among the evaluated models and showed better generalization than the individual Decision Tree model.

> **Note:** The 94.03% figure represents the reported **test R² score**, not classification accuracy.

---

## 🧠 Key Insights

The project demonstrates that final IPL scores can be estimated more effectively by combining multiple aspects of the current match state rather than relying only on current run rate.

Important predictive signals include:

* Current score progression
* Overs completed
* Recent scoring rate
* Wickets lost
* Recent wickets lost
* Batting and bowling teams

The comparison also highlights the importance of controlling model complexity: the Decision Tree achieved **99.98% training R²** but dropped to **86.81% on the test set**, while Random Forest achieved **94.03% test R²**.

---

## 🛠️ Tech Stack

**Python · Pandas · NumPy · Matplotlib · Seaborn · Scikit-learn · XGBoost**

---

## 📂 Project Structure

```text
IPL-Score-Predictor/
│
├── data/
│   └── IPL_Ball_by_Ball.csv
│
├── notebooks/
│   └── IPL_Score_Prediction.ipynb
│
├── models/
│   └── random_forest_model.pkl
│
├── visualizations/
│   ├── runs_distribution.png
│   ├── wickets_distribution.png
│   └── correlation_heatmap.png
│
├── requirements.txt
└── README.md
```

> Update the structure above to match the actual repository files.

---

## 🚀 How to Run

### 1. Clone the Repository

```bash
git clone https://github.com/your-username/IPL-Score-Predictor.git
cd IPL-Score-Predictor
```

### 2. Install Dependencies

```bash
pip install -r requirements.txt
```

Or install the primary libraries manually:

```bash
pip install pandas numpy matplotlib seaborn scikit-learn xgboost
```

### 3. Run the Notebook

Open the Jupyter Notebook:

```bash
jupyter notebook
```

Then run the project notebook to perform:

```text
Data Loading
    ↓
Data Cleaning
    ↓
Feature Engineering
    ↓
Exploratory Data Analysis
    ↓
Encoding
    ↓
Train/Test Split
    ↓
Model Training
    ↓
Hyperparameter Tuning
    ↓
Model Evaluation
```

---

## 📅 Project Timeline

| Phase               | Date           |
| ------------------- | -------------- |
| Data Collection     | September 2024 |
| Feature Engineering | September 2024 |
| Model Training      | October 2024   |
| Evaluation          | November 2024  |
| Documentation       | November 2024  |

---

## 👥 Team

* **Nakul Garg** — 2022309
* **Ashutosh Dwivedi** — 2022116
* **Ayush Choudhary** — 2021118
* **Prince Kumar** — 2021182

---

## 🔮 Future Improvements

Potential extensions include:

* Testing XGBoost and Support Vector Regression models
* Adding player-level recent form
* Incorporating venue-specific scoring patterns
* Adding toss and innings context
* Building a live prediction interface
* Deploying the trained model as a REST API
* Comparing predictions against real-time CRR-based projections

---

## 📌 Project Highlights

* **76,014** ball-by-ball records analyzed
* Regression-based IPL first-innings score prediction
* Feature engineering based on recent 5-over performance
* Compared **3 regression models**
* Used **GridSearchCV** for hyperparameter tuning
* Achieved **94.03% test R²** with Random Forest
* Identified and analyzed overfitting in Decision Tree regression
