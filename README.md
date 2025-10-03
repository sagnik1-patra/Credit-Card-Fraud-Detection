💳 CreditShield — AI Credit Card Fraud & Risk Predictor
📌 Overview

CreditShield is an AI-powered fraud detection system designed to identify fraudulent credit card transactions in real-time and assign risk scores to users. It combines anomaly detection with supervised learning to catch unusual spending behavior and prevent financial losses.

This project uses the Fraud Detection Dataset (GoyalAdi / Kaggle) and outputs trained models, reports, and visualizations.

⚙️ Features

Data Ingestion from multiple CSV sources (customer profiles, merchant info, transactions, fraud patterns).

Feature Engineering: merges customer, merchant, and transaction-level data into one dataset.

Fraud Labeling: constructs is_fraud flag from FraudIndicator and SuspiciousFlag.

Model Training:

RandomForest Classifier (fraud_model.pkl) → fraud probability.

IsolationForest (anomaly_model.pkl) → anomaly detection.

Evaluation & Visuals:

Confusion matrix heatmap.

Accuracy/F1/ROC-AUC graph.

Artifact Exports:

processed_transactions.h5 → preprocessed datasets.

fraud_model.pkl, anomaly_model.pkl → trained models.

creditshield_report.json → fraud predictions.

build_metadata.yaml → metadata (features, metrics).

visuals/ → PNG visualizations.

Prediction Pipeline: Generates fraud predictions and saves them in predictions.csv.

📂 Directory Structure
CreditShield/
│
├── fraud_model.pkl
├── anomaly_model.pkl
├── processed_transactions.h5
├── creditshield_report.json
├── build_metadata.yaml
├── predictions.csv
├── visuals/
│   ├── confusion_heatmap.png
│   ├── accuracy_graph.png
└── archive/
    └── Data/
        ├── Customer Profiles/
        │   ├── account_activity.csv
        │   ├── customer_data.csv
        ├── Fraudulent Patterns/
        │   ├── fraud_indicators.csv
        │   ├── suspicious_activity.csv
        ├── Merchant Information/
        │   ├── merchant_data.csv
        │   ├── transaction_category_labels.csv
        ├── Transaction Amounts/
        │   ├── amount_data.csv
        │   ├── anomaly_scores.csv
        └── Transaction Data/
            ├── transaction_metadata.csv
            ├── transaction_records.csv

🛠️ Tech Stack

Data Handling: Pandas, NumPy, HDF5

ML Models: Scikit-learn (RandomForest, IsolationForest)

Evaluation: Scikit-learn metrics, ROC-AUC, F1

Visualization: Matplotlib, Seaborn

Artifacts: YAML, JSON, PKL, HDF5

📊 Workflow

Data Ingestion & Merge

Merges customer, merchant, transaction, and fraud indicator data.

Target Construction

df["is_fraud"] = ((df["FraudIndicator"] > 0) | (df["SuspiciousFlag"] > 0)).astype(int)


Model Training

RandomForest → supervised fraud classifier.

IsolationForest → anomaly detector.

Evaluation

Metrics: Accuracy, F1, ROC-AUC.

Confusion matrix heatmap.

Accuracy/F1/ROC-AUC bar chart.

Prediction & Reporting

Saves results in predictions.csv.

JSON report (creditshield_report.json) with fraud probabilities.

🚀 How to Run
1. Clone & Setup
cd "C:\Users\NXTWAVE\Downloads\Credit Card Fraud Detection"
pip install -r requirements.txt


requirements.txt should include:

pandas
numpy
scikit-learn
matplotlib
seaborn
pyyaml
joblib
h5py

2. Train Models & Generate Visuals

Run training script:

python train_pipeline.py


This will produce:

Models: fraud_model.pkl, anomaly_model.pkl

Metadata: build_metadata.yaml

Dataset: processed_transactions.h5

Reports: creditshield_report.json

Visuals in visuals/

3. Show Results & Predictions

Run prediction script:

python predict_pipeline.py


This will:

Load fraud_model.pkl.

Predict fraud labels on test data.

Print metrics + classification report.

Save results in predictions.csv.

📈 Example Output

Classification Report

              precision    recall  f1-score   support
0            0.99        0.98       0.99     180
1            0.95        0.97       0.96      20

Accuracy=0.9875, F1=0.9625, ROC-AUC=0.9912


Sample Predictions (predictions.csv):

True_Label	Predicted_Label	Fraud_Probability
0	0	0.034
1	1	0.981
0	0	0.072
0	0	0.020

Visuals:

📊 confusion_heatmap.png → Fraud vs Non-Fraud matrix.

📊 accuracy_graph.png → Accuracy, F1, ROC-AUC scores.
![Confusion Matrix Heatmap](accuracy_graph.png)
🏦 Business Value

Banks & Fintechs: Reduce fraud losses, protect customers.

Risk Assessment: Generate risk scores for customers.

Trust in Digital Payments: Safer ecosystem for users.

🔮 Future Improvements

Integrate LSTM Autoencoder for sequential spending patterns.

Real-time inference with FastAPI + Streamlit dashboard.

Graph-based fraud detection (customer–merchant networks).

Explainability with SHAP / LIME.

📚 References

Dataset: Fraud Detection Dataset (GoyalAdi / Kaggle)

Scikit-learn Documentation

Kaggle Fraud Detection Benchmarks
Author:SAGNIK PATRA
