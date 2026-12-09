
# Customer Churn Prediction

## Project Overview
A Machine Learning classification project that predicts whether a telecom customer is likely to leave the company (churn) or stay.

## Dataset
IBM Telco Customer Churn Dataset
- Total records: 7,043
- Input features: 19
- Target variable: Churn (Yes/No)

## Technologies Used
- Python
- Pandas
- NumPy
- Matplotlib
- Scikit-learn

## Project Workflow
1. Data loading and cleaning
2. Exploratory Data Analysis (EDA)
3. Feature preprocessing
4. Train-test splitting
5. Model training
6. Model comparison
7. Hyperparameter tuning
8. Model evaluation
9. Feature coefficient analysis

## Models Trained
- Logistic Regression
- Decision Tree
- Random Forest

## Best Model: Tuned Logistic Regression

### Performance on Test Dataset

| Metric | Score |
|---|---:|
| Accuracy | 74.17% |
| Precision | 50.87% |
| Recall | 78.61% |
| F1 Score | 61.76% |
| ROC-AUC | 84.10% |

## Key Findings
- Month-to-month contracts are associated with higher churn.
- Longer customer tenure is associated with lower churn.
- Customers without online security and tech support show higher churn rates.
- Electronic check users show higher churn rates.

## Project Files
- Customer_Churn_Prediction.ipynb

## Future Improvements
- Experiment with classification thresholds.
- Improve precision while maintaining good recall.
- Build a Streamlit web application for predictions.

## Author
B.Tech Computer Science Student
