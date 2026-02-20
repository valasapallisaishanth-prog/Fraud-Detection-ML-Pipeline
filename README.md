**Fraud Detection ML Pipeline (POC)
Overview**

This project demonstrates an end-to-end Machine Learning pipeline for detecting fraudulent credit card transactions using supervised and anomaly detection techniques.

**Dataset**

Publicly available Credit Card Fraud Detection dataset from Kaggle.

Total transactions: ~284,807

Highly imbalanced dataset

Fraud ratio: ~0.17%

**Models Implemented**

Random Forest Classifier (Supervised)

Isolation Forest (Unsupervised anomaly detection)

Evaluation Metrics

Accuracy

Precision

Recall

ROC-AUC

Cross-Validation (3-fold)

**Results**

ROC-AUC: 0.965

Cross-Validation ROC-AUC: 0.978

Precision: 0.94

Recall: 0.82

**Business Impact**

The model demonstrates strong fraud detection capability while maintaining high precision to reduce customer friction. Threshold tuning allows business-level trade-off control between fraud detection rate and false positives.

**Deployment Readiness**

Model serialized using pickle

Designed for REST API integration

Suitable for real-time transaction scoring

**Tech Stack**

Python

Pandas

NumPy

Scikit-learn

Matplotlib / Seaborn
