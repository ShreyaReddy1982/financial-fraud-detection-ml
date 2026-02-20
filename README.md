# Financial Fraud Detection using Machine Learning

## 📌 Project Overview
Financial fraud detection is a critical challenge in fintech systems.  
This project builds a machine learning model to identify fraudulent transactions from a large-scale dataset of **6.3 million records**.

The objective is to minimize financial risk by maximizing **recall**, since missing fraudulent transactions is more costly than false alarms.

---

## 📊 Dataset
- 6.3 Million transaction records  
- Highly imbalanced dataset  
- Binary classification problem (Fraud / Non-Fraud)  
- Fraud samples in test set: 1,643  

Due to class imbalance, **accuracy alone is not a reliable metric**.

---

## ⚙️ Workflow
1. Data Cleaning & Preprocessing  
2. Exploratory Data Analysis (EDA)  
3. Feature Engineering  
4. Handling Class Imbalance  
5. Model Training  
6. Model Evaluation  

---

## 🤖 Best Performing Model: XGBoost

---

## 📈 Model Performance (Fraud Class Metrics)

| Metric | Value |
|--------|--------|
| Precision | 0.94 |
| Recall | 0.99 |
| F1 Score | 0.96 |
| ROC-AUC | 0.9991 |

---

## 🔍 Confusion Matrix

- False Negatives (Fraud Missed): **21**
- False Positives: **105**

---

## 🧠 Business Insight

In fraud detection systems:

- **False Negatives (FN)** = Fraud missed → Direct financial loss  
- **False Positives (FP)** = Genuine transaction flagged  

This model achieves **99% recall**, meaning nearly all fraudulent transactions are correctly detected.

With only 21 missed fraud cases out of 1,643, the model demonstrates strong real-world applicability for financial risk systems.

---

## 📊 Model Visualizations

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
- Imbalanced-learn  

---

## 🚀 Future Improvements
- Deploy as REST API using FastAPI  
- Real-time fraud scoring  
- Threshold tuning based on business cost  
- Cloud deployment (AWS/GCP)  
- Model monitoring and drift detection  
