# Heavy Equipment Selling Price Prediction

Machine Learning project for predicting the selling price of heavy construction equipment using regression models and feature engineering.

---

## Project Overview

This project predicts the selling price of heavy equipment based on machine specifications, operational history, manufacturing details, and transaction information.

The project includes:

- Exploratory Data Analysis (EDA)
- Data Cleaning
- Feature Engineering
- Target Encoding
- Model Training
- Hyperparameter Tuning
- Ensemble Learning
- Kaggle Submission

---

## Dataset

Competition:

Heavy Equipment Selling Price Prediction Challenge

The dataset contains information such as:

- Equipment Category
- Manufacture Year
- Operational Hours
- Transaction Date
- Utilization Tier
- Product Configuration
- Inventory Details

Target:

- **TargetValue** (Selling Price)

---

## Workflow

```
Raw Data
    │
    ▼
EDA
    │
    ▼
Cleaning Missing Values
    │
    ▼
Feature Engineering
    │
    ▼
Target Encoding
    │
    ▼
Train / Validation Split
    │
    ▼
Model Training
    │
    ▼
Hyperparameter Tuning
    │
    ▼
Model Evaluation
    │
    ▼
Submission
```

---

## Feature Engineering

Some important engineered features include:

- Sale Year
- Sale Month
- Machine Age
- Machine Age²
- Log Operational Hours
- Hours Per Year
- Missing Value Indicators
- Frequency Encoding
- Target Encoding
- Date Features

---

## Models Used

- Ridge Regression
- Lasso Regression
- Random Forest
- Extra Trees
- XGBoost
- LightGBM

---

## Hyperparameter Tuning

RandomizedSearchCV was used for tuning:

- XGBoost
- LightGBM

Evaluation metric:

- RMSLE (Root Mean Squared Logarithmic Error)

---

## Ensemble

Weighted ensemble of:

- XGBoost
- LightGBM

to improve leaderboard performance.

---

## Technologies Used

- Python
- Pandas
- NumPy
- Matplotlib
- Scikit-learn
- XGBoost
- LightGBM

---

## Repository Structure

```
notebook/
    Heavy_Equipment_Price_Prediction.ipynb

images/

README.md

requirements.txt
```

---

## Future Improvements

- CatBoost
- Optuna Hyperparameter Optimization
- Advanced Feature Selection
- Stacking Models
- Cross Validation Improvements

---

## Author

Nanda Krishna