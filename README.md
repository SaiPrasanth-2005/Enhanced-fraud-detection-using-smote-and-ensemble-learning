📌Overview

This project presents an advanced Credit Card Fraud Detection System that uses machine learning and ensemble learning techniques to accurately classify transactions as fraudulent or legitimate. Since credit card fraud datasets are highly imbalanced, the proposed system uses SMOTE (Synthetic Minority Over-sampling Technique) to generate synthetic fraud samples and improve the learning process.

The project combines three powerful gradient boosting algorithms—XGBoost, LightGBM, and CatBoost—using Stacked Generalization to achieve better prediction performance than individual models. The proposed system demonstrates high fraud detection capability with improved Recall, ROC-AUC, and F1-score.
This is our paper link: https://drive.google.com/file/d/1UmNslutmpFHGed1doB2BOLkjoBzn2IV0/view?usp=sharing

🚀 Features
Detects fraudulent credit card transactions with high accuracy.
Handles class imbalance using SMOTE.
Implements three advanced boosting algorithms:
XGBoost
LightGBM
CatBoost
Uses Stacked Generalization for improved predictions.
Evaluates performance using multiple metrics.
Suitable for real-world financial fraud detection applications.

📂 Dataset

Dataset: Kaggle Credit Card Fraud Detection Dataset

Dataset Characteristics:

Total Transactions: 284,807
Legitimate Transactions: 284,315
Fraudulent Transactions: 492
Features: 30
V1–V28 (PCA-transformed features)
Time
Amount
Target Variable:
0 → Legitimate
1 → Fraud

⚙️ Technologies Used
Python
Pandas
NumPy
Scikit-learn
Imbalanced-learn (SMOTE)
XGBoost
LightGBM
CatBoost
Matplotlib
Seaborn


🏗️ Project Workflow

                Credit Card Dataset
                        │
                        ▼
          Data Preprocessing & Scaling
                        │
                        ▼
          Class Imbalance Handling (SMOTE)
                        │
                        ▼
        ┌───────────┬───────────┬───────────┐
        ▼           ▼           ▼
    XGBoost     LightGBM     CatBoost
        │           │           │
        └───────────┼───────────┘
                    ▼
      Prediction Probability Generation
                    ▼
     Logistic Regression (Meta Learner)
                    ▼
          Final Fraud Classification
                    ▼
          Performance Evaluation



🎯 Applications
Banking Systems
Online Payment Gateways
Credit Card Transaction Monitoring
Financial Fraud Detection
FinTech Applications
Real-Time Transaction Security


🔮 Future Enhancements
Real-time fraud detection
Deep learning models (LSTM, Autoencoders)
Explainable AI using SHAP or LIME
Cloud deployment
Web dashboard for transaction monitoring
Real-time alert system

📌 Project Outcome

The proposed ensemble learning framework effectively improves fraud detection by combining SMOTE with XGBoost, LightGBM, CatBoost, and Stacked Generalization. The model achieves superior performance compared to individual classifiers, making it a reliable solution for real-world financial fraud detection.

📚 References
Kaggle Credit Card Fraud Detection Dataset (Machine Learning Group – ULB)
XGBoost Research Paper (Chen & Guestrin, 2016)
LightGBM Research Paper (Ke et al., 2017)
CatBoost Research Paper (Prokhorenkova et al., 2018)
SMOTE Research Paper (Chawla et al., 2002)
Stacked Generalization (Wolpert, 1992)

