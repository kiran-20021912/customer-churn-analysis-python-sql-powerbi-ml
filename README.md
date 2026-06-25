# Customer Churn Prediction Analysis

## Project Overview

This project focuses on identifying customers who are likely to leave a company (churn) by analyzing customer data and building a machine learning model. The project combines SQL for data cleaning, Python for analysis and prediction, and Power BI for interactive visualization.

## Objectives

- Clean and prepare customer data for analysis.
- Identify factors contributing to customer churn.
- Build a machine learning model to predict future churn.
- Create an interactive dashboard for business insights.

## Tools & Technologies

- Microsoft SQL Server
- Python
- Pandas
- NumPy
- Scikit-learn
- Matplotlib
- Seaborn
- Power BI
- Visual Studio Code

## Project Workflow

### 1. Data Cleaning (SQL Server)
- Removed duplicate records.
- Handled missing values.
- Standardized data formats.
- Validated data consistency.

### 2. Data Analysis (Python)
- Performed exploratory data analysis (EDA).
- Analyzed customer demographics and behavior.
- Identified key churn indicators.

### 3. Machine Learning
- Split data into training and testing sets.
- Trained a Random Forest Classifier.
- Evaluated model performance using:
  - Accuracy Score
  - Confusion Matrix
  - Precision
  - Recall
  - F1 Score

### 4. Dashboard Development (Power BI)
- Customer churn overview.
- Churn by gender.
- Churn by contract type.
- Monthly charges analysis.
- Customer segmentation insights.

## Project Structure

Customer-Churn-Prediction/

├── data/

│   ├── raw_data.csv

│   └── cleaned_data.csv

├── sql/

│   └── data_cleaning.sql

├── notebooks/

│   └── churn_prediction.ipynb

├── powerbi/

│   └── Customer_Churn_Dashboard.pbix

├── images/

│   └── dashboard.png

├── requirements.txt

└── README.md

## Key Insights

- Customers with month-to-month contracts are more likely to churn.
- Higher monthly charges are associated with increased churn rates.
- Long-term contract customers show higher retention.
- Certain service categories contribute significantly to churn behavior.

## Machine Learning Model

Model Used: Random Forest Classifier

Reasons for Selection:
- Handles large datasets efficiently.
- Captures non-linear relationships.
- Provides strong predictive performance.
- Reduces overfitting through ensemble learning.

## Future Improvements

- Hyperparameter tuning.
- Deployment using Flask/Django.
- Real-time prediction system.
- Additional feature engineering.

## Author

Kiran D

Aspiring Data Analyst | SQL | Python | Power BI | Machine Learning

LinkedIn: https://www.linkedin.com/in/kiran-d-6aba8036a/
GitHub: https://github.com/kiran-20021912