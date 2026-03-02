Customer Churn Prediction ML Project

A complete end-to-end machine learning pipeline for predicting customer churn using the Telco dataset. Built with Python, scikit-learn, XGBoost, and SMOTE for imbalanced data handling.

🎯XGBoost RF: 83.7% CV Accuracy | F1-Score: 0.81

🛠 ML Pipeline

📊 EDA → 🧹 Data Cleaning → 🔄 SMOTE Balancing
  ↓
🤖 Random Forest → 🎯 XGBoost RF → 📈 Cross-Validation
  ↓
📈 Evaluation → 📊 Feature Importance → 🚀 Production
Key Challenges Solved:

TotalCharges blank strings → pd.to_numeric(errors='coerce')

Class imbalance (27% churn) → SMOTE post-split

AttributeError: 'items' → Dictionary of models

F1 > Accuracy for imbalanced data

📈 Results
Model	CV Accuracy	Test F1 (Churn)
Random Forest	82.3% ± 1.2%	0.80
XGBoost RF	83.7% ± 0.9%	0.81
Decision Tree	79.1% ± 1.8%	0.76

🗂️ Repository Structure

├── data/                    # Telco dataset
├── notebooks/               # Complete pipeline
├── models/                  # Trained XGBoost RF
├── figures/                 # Feature importance, confusion matrix
├── requirements.txt
└── README.md
💼 Business Value
Identify churn risk before customers leave

Prioritize retention on high-impact features

15-20% customer lifetime value increase

🎯 Portfolio Highlights
✅ Real problem → Production pipeline
✅ Imbalance handling → Multiple models
✅ CV + proper metrics → Feature importance
✅ Visual excellence → Clean, documented code



