# Customer-Churn-Analysis
# Customer Churn Analysis and Prediction

## Project Overview
This project analyzes customer churn behavior using the IBM Telco Customer Churn dataset. The objective is to identify patterns behind customer cancellations and build a machine learning model to predict churn.

---

## Dataset
IBM Telco Customer Churn Dataset

Dataset includes:
- Customer demographics
- Subscription details
- Billing information
- Service usage
- Churn status

---

## Technologies Used
- Python
- Pandas
- NumPy
- Matplotlib
- Seaborn
- Scikit-learn
- Jupyter Notebook

---

## Data Preprocessing
The following preprocessing steps were performed:
- Handled missing values
- Converted TotalCharges to numeric format
- Encoded categorical variables
- Removed unnecessary columns

---

## Exploratory Data Analysis
Several visualizations were created to identify churn patterns:
- Customer Churn Distribution
- Contract Type vs Churn
- Tenure vs Churn
- Monthly Charges vs Churn
- Correlation Heatmap
- Feature Importance Analysis

---

## Key Insights
- Customers with month-to-month contracts had the highest churn rate.
- Customers with shorter tenure were more likely to leave.
- Higher monthly charges increased churn probability.
- Long-term contract customers showed stronger retention.

---

## Machine Learning Model
A Random Forest Classifier was trained to predict customer churn.

### Model Accuracy
Approximately 80% accuracy was achieved.

---

## Top Features Affecting Churn
- TotalCharges
- MonthlyCharges
- tenure
- Contract
- PaymentMethod
- OnlineSecurity
- TechSupport

---

## Business Recommendations
- Encourage long-term subscriptions
- Improve onboarding for new users
- Monitor high-risk customers
- Offer personalized retention strategies

---

## Conclusion
The project successfully identified major factors contributing to customer churn and demonstrated how machine learning can help businesses improve customer retention.
