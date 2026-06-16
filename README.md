#  Netflix Customer Churn Analysis & Machine Learning

## Project Overview

Customer retention is one of the most critical challenges faced by subscription-based streaming platforms. Acquiring new customers is often more expensive than retaining existing ones, making customer churn prediction a key business priority.

This project develops an end-to-end Customer Analytics and Machine Learning solution using Python to identify customer behavior patterns, segment customers into meaningful groups, predict churn risk, and generate actionable business recommendations.

The project combines Exploratory Data Analysis (EDA), Feature Engineering, Customer Segmentation, Machine Learning Modeling, Explainable AI (XAI), and Business Intelligence techniques to transform raw customer data into strategic insights.

---

##  Business Problem

Customer churn directly impacts revenue, customer lifetime value, and business growth. Understanding why customers leave and identifying at-risk customers before they churn enables organizations to:

* Improve customer retention strategies
* Reduce revenue loss
* Increase customer lifetime value (CLV)
* Optimize marketing campaigns
* Enhance customer experience
* Improve subscription plan offerings

This project aims to answer the following business questions:

* Which customers are most likely to churn?
* What factors contribute most to customer churn?
* What customer segments exist within the platform?
* Which customers generate the highest engagement?
* How can the company improve customer retention?

---

##  Dataset Description

The dataset contains customer information, subscription details, engagement metrics, and churn status.

### Features

| Feature                | Description                               |
| ---------------------- | ----------------------------------------- |
| customer_id            | Unique customer identifier                |
| age                    | Customer age                              |
| gender                 | Gender of customer                        |
| subscription_type      | Subscription plan                         |
| watch_hours            | Total watch hours                         |
| last_login_days        | Days since last login                     |
| region                 | Customer region                           |
| device                 | Preferred streaming device                |
| monthly_fee            | Monthly subscription fee                  |
| payment_method         | Payment method                            |
| number_of_profiles     | Number of user profiles                   |
| avg_watch_time_per_day | Average daily watch time                  |
| favorite_genre         | Preferred content genre                   |
| churned                | Target variable (0 = Active, 1 = Churned) |

### Dataset Size

* Records: 5,000
* Features: 14
* Problem Type: Binary Classification

---

##  Project Objectives

### Customer Analytics

* Analyze customer demographics and behaviors
* Identify churn patterns
* Explore customer engagement trends
* Discover key retention indicators

### Customer Segmentation

* Group customers into meaningful segments
* Identify high-value customers
* Detect at-risk customer groups

### Machine Learning

* Predict customer churn probability
* Compare multiple machine learning models
* Evaluate model performance
* Explain model predictions using Explainable AI

---

##  Technology Stack

### Programming Language

* Python 3.x

### Libraries

* Pandas
* NumPy
* Matplotlib
* Seaborn
* Plotly
* Scikit-Learn
* XGBoost
* SHAP
* Joblib

### Development Environment

* Jupyter Notebook
* Git
* GitHub

### Business Intelligence

* Power BI

---

##  Project Structure

```text
Netflix-Customer-Churn-Analysis/

│
├── data/
│   └── netflix_customer_churn.csv
│
├── notebooks/
│   ├── 01_EDA.ipynb
│   ├── 02_Feature_Engineering.ipynb
│   ├── 03_Customer_Segmentation.ipynb
│   ├── 04_ML_Churn_Prediction.ipynb
│   └── 05_Model_Interpretation.ipynb
│
├── outputs/
│   ├── charts/
│   ├── reports/
│   └── final_customer_analysis.csv
│
├── models/
│   ├── random_forest.pkl
│   ├── xgboost_model.pkl
│   └── scaler.pkl
│
├── README.md
├── requirements.txt
└── LICENSE
```

---

##  Methodology

### Phase 1 — Exploratory Data Analysis (EDA)

Performed extensive exploratory analysis to understand:

* Customer demographics
* Subscription behavior
* Engagement patterns
* Churn distribution
* Correlation between variables

### Phase 2 — Feature Engineering

Created advanced features including:

* Engagement Score
* Profile Utilization Rate
* Watch Hours per Dollar
* Customer Activity Metrics

These engineered features improved model performance and business interpretability.

### Phase 3 — Customer Segmentation

Applied K-Means Clustering to identify customer segments based on:

* Watch Hours
* Monthly Fees
* Customer Age
* Daily Engagement
* Number of Profiles

Example segments:

* Premium Power Users
* Casual Viewers
* Family Accounts
* High Churn Risk Customers

### Phase 4 — Machine Learning

Built and evaluated multiple classification models:

* Logistic Regression
* Random Forest Classifier
* XGBoost Classifier

### Phase 5 — Explainable AI

Implemented SHAP (SHapley Additive Explanations) to:

* Understand feature importance
* Explain model predictions
* Improve business trust in AI outputs

---

##  Machine Learning Models

### Logistic Regression

A baseline interpretable classification model used for benchmarking.

### Random Forest

An ensemble learning model capable of capturing complex customer behavior patterns.

### XGBoost

A gradient boosting model designed to maximize predictive performance and reduce classification errors.

### Evaluation Metrics

* Accuracy
* Precision
* Recall
* F1 Score
* ROC-AUC Score
* Confusion Matrix

---

##  Key Findings

The analysis identified several strong indicators of customer churn:

* Customers with longer inactivity periods are more likely to churn.
* Lower engagement levels strongly correlate with churn behavior.
* Subscription plans influence retention rates.
* Customer activity metrics outperform demographic variables in churn prediction.
* Highly engaged customers demonstrate significantly lower churn probabilities.

---

##  Feature Importance

The most influential features included:

* Last Login Days
* Watch Hours
* Average Watch Time Per Day
* Engagement Score
* Subscription Type
* Monthly Fee

These features provide actionable insights for retention strategies and targeted marketing campaigns.

---

##  Business Recommendations

### Customer Retention

* Launch re-engagement campaigns for inactive users.
* Provide personalized recommendations for low-engagement customers.
* Offer loyalty incentives for long-term subscribers.

### Marketing Strategy

* Target high-value customer segments with premium offers.
* Develop retention campaigns for high-risk customers.
* Improve onboarding experiences for new subscribers.

### Product Strategy

* Enhance content recommendations.
* Improve customer engagement features.
* Optimize subscription plan structures.

---

##  Power BI Dashboard

A business intelligence dashboard was developed to visualize:

### Executive Dashboard

* Total Customers
* Active Customers
* Churn Rate
* Revenue Overview

### Customer Analytics

* Customer Segmentation
* Customer Demographics
* Engagement Trends

### Churn Analytics

* Churn Risk Distribution
* Key Churn Drivers
* Retention Opportunities

### Customer Value

* Customer Lifetime Value
* High-Value Customer Segments
* Revenue Contribution Analysis

---

##  Future Enhancements

Potential future developments include:

* Customer Lifetime Value Prediction
* Recommendation Systems
* Deep Learning Models
* Real-Time Churn Monitoring
* MLOps Deployment Pipeline
* Customer Sentiment Analysis
* Automated Model Retraining

---

##  Skills Demonstrated

This project showcases expertise in:

* Data Cleaning & Preparation
* Exploratory Data Analysis
* Feature Engineering
* Customer Analytics
* Customer Segmentation
* Machine Learning
* Explainable AI (SHAP)
* Data Visualization
* Business Intelligence
* Predictive Analytics
* Data Storytelling
* Git & GitHub Project Management

---

##  Author

**Min Set Khant**

Data Analyst | Data Science Master Graduate Student | Business Intelligence Enthusiast

### Areas of Interest

* Data Analytics
* Machine Learning
* Customer Intelligence
* Business Intelligence
* Predictive Modeling
* Data Visualization

---

##  Project Impact

This project demonstrates how data-driven customer intelligence can help organizations proactively identify churn risks, improve retention strategies, optimize marketing investments, and support sustainable business growth through advanced analytics and machine learning.
