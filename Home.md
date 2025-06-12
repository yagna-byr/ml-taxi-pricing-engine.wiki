Welcome to the ml-taxi-pricing-engine wiki!

# 🚕 Intelligent Taxi Fare Estimator

An end-to-end machine learning project that predicts taxi fares based on real-world trip data. This system goes beyond typical regression pipelines by integrating business-aware pricing logic and deploying services through scalable, containerized microservices.

---

## 📚 Project Summary

This repository showcases a full-fledged ML system designed to forecast taxi fares. It processes raw trip data, engineers meaningful features, builds an ensemble regression model, and serves predictions via robust, production-ready APIs.

Two main services are exposed:

- **Prediction API:** Calculates the base fare using a trained machine learning model.
- **Pricing Rule API:** Adjusts fare based on time, weather, and demand—mimicking surge pricing systems used in the industry.

![Taxi Fare Prediction Architecture](https://github.com/yagna-byr/ml-taxi-pricing-engine/blob/main/architectur.png)
---

## 🧱 Key Modules

### 🔍 Data Preparation

- **Source Data:** Publicly available taxi fare dataset (Kaggle).
- **Tasks Performed:**
  - Removed anomalies and missing entries
  - Converted time columns and computed trip duration
  - Scaled numerical features and encoded categories
  - Created derived metrics like average speed

### ⚙️ Feature Engineering

- Introduced speed, trip hour, and categorical encodings
- Engineered flags for rush hours and poor weather
- Optimized features based on correlation and model feedback

### 🧠 Model Ensemble

Implemented a stacked regression model by combining multiple learners:

- LightGBM
- XGBoost
- Random Forest
- Gradient Boosting

Final predictions are averaged across these models to ensure robustness.

### 📊 Evaluation Metrics

- ✅ Mean Absolute Error (MAE)
- ✅ Root Mean Squared Error (RMSE)
- ✅ Coefficient of Determination (R²)

---

## 🚀 Deployment Architecture

The project uses two FastAPI microservices:

### 🧾 1. Fare Prediction Service

- Loads trained models
- Preprocesses input JSON
- Returns fare estimates

### 💼 2. Business Logic Service

- Applies pricing rules like:
  - Time-based surge
  - Weather impact adjustments
- Serves final adjusted fare via REST API

### 🐳 Containerized Setup

All services are Dockerized and orchestrated using `docker-compose` for simplicity and cross-platform support.

---

## 🛠️ Getting Started

### Step 1: Clone the Repository

```bash
git clone https://github.com/yourusername/intelligent-taxi-fare.git
cd intelligent-taxi-fare
