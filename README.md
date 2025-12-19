# 🌧️ Rainfall–Runoff Modeling Using Machine Learning

This project focuses on **rainfall–runoff prediction** using machine learning techniques, with an emphasis on **time-series feature engineering** and model comparison.

The goal is to predict **river discharge** based on rainfall and historical discharge information using:
- Linear Regression
- Random Forest Regressor

---

## 📌 Project Overview

Rainfall–runoff modeling is a key task in **hydrology and water resources engineering**.  
In this project, machine learning models are applied to capture both **linear and nonlinear relationships** between rainfall and runoff.

Key aspects of the project:
- Time-series preprocessing
- Lag and rolling-window feature engineering
- Model training and evaluation
- Comparison of linear vs nonlinear models

---

## 🧠 Features Used

The following input features were created:

- **Rainfall** (current timestep)
- **Lag-1 Discharge** (previous day discharge)
- **Lag-7 Discharge** (discharge from 7 days ago)
- **7-day Rolling Mean of Discharge**

Target variable:
- **Discharge**

---

## 🛠️ Methods & Models

### 1️⃣ Linear Regression
- Baseline model
- Captures linear relationships

### 2️⃣ Random Forest Regressor
- Nonlinear ensemble model
- Captures complex rainfall–runoff dynamics
- More robust to noise and nonlinearity

---

## 📊 Model Evaluation

Model performance is evaluated using **Root Mean Squared Error (RMSE)**:

\[
RMSE = \sqrt{\frac{1}{n}\sum (y_{true} - y_{pred})^2}
\]

Lower RMSE indicates better model performance.

---

## 📈 Visualization

The following plot is used to assess model performance:
- **Observed vs Predicted Discharge**

This visualization helps evaluate:
- Peak flow prediction
- Timing accuracy
- Overall model fit

---

## 🧪 Train–Test Strategy

- Time-based split (no shuffling)
- 80% training data
- 20% testing data

This approach respects the **temporal structure** of hydrological data.

---

## 📦 Libraries Used

- Python
- pandas
- numpy
- matplotlib
- scikit-learn


