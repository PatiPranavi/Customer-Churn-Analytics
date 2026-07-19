# 📊 Customer Churn Analytics Dashboard

## Overview

Customer churn prediction helps businesses identify customers who are likely to discontinue their services. This project presents an interactive machine learning dashboard built with Streamlit to analyze customer information, predict churn, and provide explainable AI insights using SHAP.

The application demonstrates a complete machine learning workflow, including data preprocessing, model prediction, visualization, and interpretation of model outputs.

---

## Key Features

- 📈 Interactive Streamlit dashboard
- 🤖 Customer churn prediction using Machine Learning
- 📊 Business KPI and customer insights
- 🔍 SHAP explainability for model interpretation
- 📉 Interactive charts with Plotly
- ⚡ Fast and user-friendly interface
- 🧹 Data preprocessing and feature engineering pipeline

---

## Technology Stack

| Category | Tools |
|----------|-------|
| Language | Python |
| Dashboard | Streamlit |
| Machine Learning | Scikit-learn, XGBoost |
| Data Analysis | Pandas, NumPy |
| Visualization | Plotly |
| Explainability | SHAP |

---

## Dataset

This project uses the **Telco Customer Churn Dataset**, which contains customer demographics, subscription information, account details, and churn labels. The dataset is used to train a classification model capable of predicting customer churn.

---

## Project Structure

```
Customer-Churn-Analytics/
│
├── app/
├── src/
│   ├── models/
│   ├── features/
│   └── utils/
├── scripts/
├── requirements.txt
├── README.md
└── LICENSE
```

---

## Installation

Clone the repository

```bash
git clone https://github.com/PatiPranavi/Customer-Churn-Analytics.git
```

Install the required packages

```bash
pip install -r requirements.txt
```

Run the Streamlit application

```bash
streamlit run app/Home.py
```

---

## Project Workflow

1. Load customer data
2. Perform preprocessing and feature engineering
3. Train the machine learning model
4. Predict customer churn
5. Visualize business insights
6. Explain predictions using SHAP

---

## Future Improvements

- Compare multiple ML models
- Customer segmentation analysis
- Cloud deployment
- Export prediction reports
- Enhanced dashboard UI
- Real-time prediction API

---

## Author

**Pranavi Pati**

B.Tech, National Institute of Technology Silchar

GitHub: https://github.com/PatiPranavi

---

## License

This repository is intended for educational and learning purposes.