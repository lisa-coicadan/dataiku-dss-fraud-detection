# 📊 AI-Driven Fraud Detection — Dataiku DSS (Elo)

> 📅 Project completed in January 2026 as part of my HEC Paris curriculum

## 🎓 Certification

**Dataiku Core Designer** — [verify certificate](https://verify.skilljar.com/c/sjut9bsk8di4)

## 🎯 Business context & problem

Academic project for **Elo**, a Brazilian card issuer. Goal: build a machine learning solution to protect **80 million issued cards** from fraud, by predicting high-risk transactions while preserving a seamless customer experience.

- **Type of project**: academic, completed in a team of 5
- **My contribution**: I initiated the project in Dataiku, built the first version of the flow (data preparation through ML prediction), and coordinated the rest of the build with the team.

## 📈 Key results

- **Dataset**: 327,005 transactions, combining 2021 and 2022 data via a Left Join (`transactions_stacked`) to preserve every transaction
- **Strategic temporal split**: trained on 2021 historical data, validated on 2022 future data — avoids data leakage and simulates a real-world forward-looking scoring use case
- **Model**: Random Forest Classifier, chosen over Logistic Regression because the relationship between credit score and fraud risk is not linear (fraud rates peak at both very low and very high FICO scores)
- **Performance** (threshold optimized at 0.325 on F1-score): Accuracy 90%, Precision 90%, Recall 100%, F1-score 95%

### Feature importance
![Feature Importance](assets/feature_importance.png)

`merchant_subsector_description` (29%) and `signature_provided` (23%) are by far the most influential variables for fraud detection.

### Geographic risk
![Geographic Risk Map](assets/geographic_risk_map.png)

Rhode Island, Connecticut, and Vermont show the highest fraud risk probability.

### Confusion matrix
![Confusion Matrix Detail](assets/confusion_matrix_detail.png)

The main methodological challenge was class imbalance — fraud represents only 1.1% of labeled transactions, so the model had to avoid simply ignoring the minority class.

## 🛠️ Tech stack

- **Platform**: Dataiku DSS (data preparation, flow, modeling, evaluation)
- **Model**: Random Forest Classifier
- **Visualization**: administrative risk map, FICO score vs. purchase amount scatter plot

## 📁 Repository contents

```
dataiku-dss-fraud-detection/
├── README.md
├── presentation/
│   └── ELO_Fraud_Detection_-_Group_3.pdf   ← full presentation deck
└── assets/
    ├── feature_importance.png
    ├── geographic_risk_map.png
    └── confusion_matrix_detail.png
```

The Dataiku flow itself is not included as the platform doesn't export as a standard code repository — the presentation deck serves as the primary documentation, with key visuals extracted above for readability.

## 💡 What this project demonstrates

- Practical command of Dataiku DSS across a full use case (data prep → ML → evaluation → business recommendations)
- Ability to select and justify a model based on the actual structure of the data (non-linearity)
- Methodological rigor (temporal split to avoid data leakage)
- Translating a technical result into actionable business recommendations (geographic risk, automated blocking)
