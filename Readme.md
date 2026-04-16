# 🚀 AI-Powered Multi-Cloud Cost Optimization System

## 📌 Overview

Cloud computing is widely used today, but **cost management across multiple cloud providers** remains a critical challenge.

This project presents an **AI-driven FinOps system** that:

* Detects anomalies in cloud usage
* Classifies anomaly types
* Explains root causes
* Forecasts future cloud costs

It helps organizations **gain visibility, control spending, and make data-driven decisions**.

---

## 🎯 Problem Statement

Managing cloud costs becomes complex when:

* Multiple cloud providers are used
* Unexpected cost spikes occur
* Root causes are unclear
* Future costs are unpredictable

This system solves these issues using **machine learning + statistical analysis**.

---

## 🧠 Models & Approach

### 1️⃣ Anomaly Detection

* Detects abnormal behavior in cloud cost and usage

* Models Used:

  * Random Forest (RF)
  * Balanced Random Forest (BRF)
  * CatBoost

* Approach:

  * Each model optimized using Optuna
  * Combined using **Stacking Classifier**
  * Final model: **Logistic Regression**

#### 📊 Results

* Accuracy: **94%**
* F1 Score: **0.8987**

---

### 2️⃣ Scenario Classification

* Classifies anomaly into types:

  * Drift
  * Egress
  * Normal
  * Prepayment
  * Spike
  * Zombie

#### 📊 Results

* Accuracy: **93%**
* Macro F1 Score: **0.8646**

---

### 3️⃣ Root Cause Analysis

* Uses outputs from:

  * Anomaly Detection
  * Scenario Classification

* Applies statistical techniques:

  * Rolling Mean
  * Deviation from Mean
  * Percentage Change (Spike)
  * Lag Features
  * Trend (Difference)
  * Z-Score & Standard Deviation
  * Moving Average Comparison
  * Rolling Linear Slope

👉 Provides clear explanation of **why anomaly occurred**

---

### 4️⃣ Forecasting Engine

* Predicts future cloud costs

* Models Used:

  * Prophet
  * LightGBM

* Approach:

  * Hyperparameter tuning using Optuna
  * Model selection based on **lowest MAPE**
  * Best model selected per:

    * Cloud Provider
    * Service / Team

#### 📈 Output

* Hour-wise prediction for next **90 days**
* Detailed cost summary per combination

---

## 🔄 Workflow

```
Raw Cloud Data (6 months synthetic)
        ↓
Anomaly Detection (Stacked Model)
        ↓
Scenario Classification
        ↓
Root Cause Analysis
        ↓
Forecasting Engine
        ↓
Final Insights & Predictions
```

---

## 📂 Project Structure

```
├── Data/
│   └── Cloud_data.csv
│
├── Model/
│   ├── Anomaly_Detection.ipynb
│   ├── Scenario_Type.ipynb
│   ├── Root_Cause.ipynb
│   └── Forecasting_Model/
│
├── optimization/
│   ├── Random_Forest_Optimization.ipynb
│   ├── Balanced_Random_Forest_Optimization.ipynb
│   ├── Catboost_Optimization.ipynb
│   ├── Threshold_Optimization.ipynb
│   └── Forecasting.ipynb
```

---

## 🚀 How to Run the Project

### 🔹 Step 1: (Optional) Optimization

> Already completed — only run if you want to retrain

```
Run:
Random_Forest_Optimization.ipynb  
Balanced_Random_Forest_Optimization.ipynb  
Catboost_Optimization.ipynb  
Threshold_Optimization.ipynb  
```

---

### 🔹 Step 2: Run Core Models

```
Run:
Anomaly_Detection.ipynb  
Scenario_Type.ipynb  
```

👉 Output:

* Anomaly predictions
* Scenario classification

---

### 🔹 Step 3: Root Cause Analysis

```
Run:
Root_Cause.ipynb
```

👉 Output:

* Explanation of anomalies

---

### 🔹 Step 4: Forecasting Optimization

```
Run:
Forecasting.ipynb
```

👉 Selects best model (Prophet / LightGBM)

---

### 🔹 Step 5: Final Forecasting

```
Run:
Forecasting_Model
```

👉 Output:

* 90-day cost prediction
* Hour-wise expected cost

---

## 📊 Input & Output

### Input:

* `Cloud_data.csv`
* 6 months synthetic cloud data

---

### Output:

* Anomaly detection results
* Scenario classification
* Root cause explanation
* Forecasted cloud costs

---

## ⚠️ Important Notes

* Run notebooks in the given order
* Optimization step is optional
* Ensure dataset path is correct

---

## 💡 Key Highlights

* Ensemble + Stacking ML approach
* Multi-class anomaly classification
* Explainable root cause analysis
* Hybrid forecasting system
* Multi-cloud support

---

## 👥 Team

**Brainwave.ai**

---

## 🔮 Future Scope

* Integration with AWS / Azure / GCP APIs
* Real-time data streaming
* Automated cost optimization recommendations
* Advanced dashboards

---

## 🔗 Conclusion

This project demonstrates how AI can bring **visibility, intelligence, and control** to complex multi-cloud cost management systems.

