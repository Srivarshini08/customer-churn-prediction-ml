# Customer Churn Prediction Using Machine Learning

## Project Overview

Customer churn is a major challenge for businesses, especially in subscription-based and service-oriented industries. Predicting customer churn helps companies identify customers who are likely to leave and take proactive steps to improve customer retention.

This project uses Machine Learning techniques to analyze customer behavior, engagement patterns, financial activity, and support interactions to predict whether a customer will churn.

The system provides predictive insights that help businesses:

* Reduce customer loss
* Improve customer satisfaction
* Increase revenue retention
* Identify high-risk customers
* Enhance customer engagement strategies
## Objectives

* Build a machine learning model to predict customer churn
* Perform data preprocessing and cleaning
* Analyze customer behavioral patterns
* Train and evaluate predictive models
* Visualize model performance
* Generate actionable business insights
## Technologies Used

Programming Language:

* Python

Development Environment:

* Jupyter Notebook

Libraries:

* Pandas
* NumPy
* Matplotlib
* Seaborn
* Scikit-learn
* Pickle

Machine Learning Algorithm:

* Random Forest Classifier
## Project Structure

customer-churn-ml/

data/

* raw_dataset.csv
* cleaned_data.csv

models/

* churn_model.pkl

outputs/

* predictions.csv
* confusion_matrix.png
* roc_curve.png
* top_features.png
* feature_importance.csv

Files:

* Customer_Churn.ipynb
* README.md
## Dataset Description

The dataset contains customer-related information such as:

* Customer demographics
* Subscription details
* Login activity
* Revenue contribution
* Customer support interaction
* Payment activity
* Customer satisfaction scores
* Marketing engagement

Important Features:

* tenure_months
* monthly_logins
* avg_session_time
* monthly_fee
* total_revenue
* support_tickets
* csat_score
* payment_failures
* churn
## Machine Learning Workflow

### 1. Data Collection

* Imported customer churn dataset
* Saved raw dataset

### 2. Data Cleaning

* Removed duplicate records
* Handled missing values
* Standardized column names

### 3. Data Preprocessing

* Converted categorical variables using one-hot encoding
* Split dataset into features and target
* Applied feature scaling

### 4. Train-Test Split

* 80% Training Data
* 20% Testing Data

### 5. Model Training

Algorithm Used:

* Random Forest Classifier

Reasons for choosing Random Forest:

* High prediction accuracy
* Handles large datasets effectively
* Reduces overfitting
* Provides feature importance analysis
## Model Evaluation Metrics

The model performance was evaluated using:

* Accuracy Score
* Precision
* Recall
* F1-Score
* Confusion Matrix
* ROC Curve
* AUC Score
## Visualizations Included

### Confusion Matrix

Displays actual vs predicted classifications.

### ROC Curve

Measures classification performance using AUC score.

### Feature Importance Graph

Displays the most influential churn prediction factors.
## Business Insights Generated

The model helps identify:

* High-risk customers
* Key churn-driving factors
* Customer engagement patterns
* Revenue-risk groups
## Key Features

* End-to-End Machine Learning Pipeline
* Automated Data Cleaning
* Predictive Customer Analytics
* Business-Oriented Insights
* Feature Importance Analysis
* Performance Visualization
* Lightweight Project Structure
* GitHub Ready
## Expected Output

Expected Model Accuracy:

* 85% to 90%

Example Prediction:

* Actual: 1
* Predicted: 1
* Churn Probability: 0.92
## How to Run the Project

Step 1:
Install required libraries.

Step 2:
Open Jupyter Notebook.

Step 3:
Run the Customer_Churn.ipynb notebook sequentially.

Step 4:
Check generated outputs in:

* data/
* models/
* outputs/
## Required Libraries

* pandas
* numpy
* matplotlib
* seaborn
* scikit-learn
* pickle
* jupyter
## Future Enhancements

* Deep Learning Models
* Real-Time Prediction System
* Interactive Dashboard
* Automated Retention Recommendation System
* Deployment using Streamlit or Flask
## Project Outcomes

After completing this project:

* Built a real-world machine learning application
* Learned supervised learning techniques
* Implemented preprocessing pipelines
* Performed model evaluation and visualization
* Generated business insights
## Author
Sannidhanam Sri Varshini
