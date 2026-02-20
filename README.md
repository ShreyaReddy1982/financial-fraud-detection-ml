# Financial Fraud Detection using Machine Learning

## 📌 Project Overview
Financial fraud detection is a critical challenge in fintech systems. This project builds a machine learning model to identify fraudulent transactions from a large-scale dataset of 6.3 million records.

The objective is to minimize financial risk by maximizing recall while maintaining acceptable precision.

---

## 📊 Dataset
- 6.3 Million transaction records
- Highly imbalanced dataset
- Binary classification problem (Fraud / Non-Fraud)

Fraud detection datasets are typically imbalanced, making accuracy alone an unreliable metric.

---

## ⚙️ Workflow

1. Data Cleaning & Preprocessing
2. Exploratory Data Analysis (EDA)
3. Feature Engineering
4. Handling Class Imbalance
5. Model Training
6. Model Evaluation

---

## 🤖 Models Used

- Logistic Regression
- Random Forest
- XGBoost (Best Performing Model)

---

## 📈 Model Performance

| Model | Precision | Recall | F1 Score | ROC-AUC |
|--------|-----------|--------|----------|---------|
| Logistic Regression | XX | XX | XX | XX |
| Random Forest | XX | XX | XX | XX |
| XGBoost | XX | XX | XX | XX |

**Best Model:** XGBoost  
Optimized for high recall due to business risk considerations.

---

## 🧠 Business Insight

In fraud detection systems, false negatives (missing fraudulent transactions) are more costly than false positives. Therefore, recall was prioritized during model evaluation.

The final model demonstrates strong performance on an imbalanced dataset, making it suitable for real-world fraud detection scenarios.

---

## 📊 Visualizations

### ROC Curve
![ROC Curve](images/roc_curve.png)

### Confusion Matrix
![Confusion Matrix](images/confusion_matrix.png)

---

## 🛠 Tech Stack

- Python
- Pandas
- NumPy
- Scikit-learn
- XGBoost
- Matplotlib
- Seaborn

---

## 🚀 Future Improvements

- Deploy as REST API using FastAPI
- Real-time fraud scoring
- Cloud deployment (AWS/GCP)
- Model monitoring and drift detection
