
# Customer Churn Prediction

## Project Overview
A Machine Learning classification project that predicts whether a telecom customer is likely to leave the company (churn) or stay.

## Dataset
IBM Telco Customer Churn Dataset
- Total records: 7,043
- Input features: 19# Customer Churn Prediction Using Machine Learning

## Project Overview

A Machine Learning classification project that predicts whether a telecom customer is likely to leave the company (churn) or stay.

The objective is to identify customers at risk of leaving so that businesses can develop targeted customer-retention strategies.

## Dataset

**IBM Telco Customer Churn Dataset**

- Total records: 7,043
- Input features: 19
- Target variable: `Churn` (Yes/No)
- Problem type: Binary Classification

## Technologies Used

- Python
- Pandas
- NumPy
- Matplotlib
- Seaborn
- Scikit-learn
- Joblib

## Project Workflow

1. Data loading and cleaning
2. Exploratory Data Analysis (EDA)
3. Feature preprocessing
4. Train-test splitting (80:20)
5. Model training
6. Model comparison
7. Hyperparameter tuning using GridSearchCV
8. Model evaluation
9. ROC curve and AUC analysis
10. Logistic Regression coefficient analysis
11. Model saving and loading

## Machine Learning Models

The following algorithms were implemented and evaluated:

- Logistic Regression
- Decision Tree
- Random Forest
- Tuned Logistic Regression

## Model Performance Comparison

| Model | Accuracy | Precision | Recall | F1-score |
|---|---:|---:|---:|---:|
| Logistic Regression | 80.55% | 65.72% | 55.88% | 60.40% |
| Decision Tree | 72.11% | 47.55% | 49.20% | 48.36% |
| Random Forest | 78.64% | 62.54% | 48.66% | 54.74% |
| Tuned Logistic Regression | 74.17% | 50.87% | 78.61% | 61.76% |

## Best Model: Tuned Logistic Regression

Hyperparameter tuning was performed using GridSearchCV with 5-fold cross-validation.

**Best parameters:**
- `C = 0.1`
- `class_weight = balanced`

### Test Dataset Performance

| Metric | Score |
|---|---:|
| Accuracy | 74.17% |
| Precision | 50.87% |
| Recall | 78.61% |
| F1-score | 61.76% |
| ROC-AUC | 84.10% |

The tuned model was selected as the primary candidate because it achieved the highest recall and F1-score among the evaluated models.

It identifies a larger proportion of actual churn customers, although this comes with more false-positive predictions.

## Key Findings

- Month-to-month contracts are associated with higher churn.
- Longer customer tenure is associated with lower churn.
- Customers without online security and technical support show higher churn rates.
- Electronic check users show higher churn rates.
- Two-year contracts are associated with lower churn.

These findings represent model-learned associations, not proof of causation.

## Model Limitations

- The model may generate false-positive churn predictions.
- Performance depends on the dataset and its underlying customer distribution.
- Further threshold tuning and validation on newer customer data are required before real-world deployment.

## Project Files

- `customer_churn_prediction1.ipynb` — Complete data analysis, model training and evaluation notebook.

## Future Improvements

- Experiment with classification thresholds.
- Improve precision while maintaining good recall.
- Validate performance on newer customer data.
- Build a Streamlit web application for predictions.
- Deploy the model as an API.

## How to Run the Project

1. Clone this repository.
2. Install the required Python libraries.
3. Open the notebook in Jupyter Notebook or Google Colab.
4. Run the notebook cells sequentially.

## Author

B.Tech Computer Science Student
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
- customer_churn_prediction1.ipynb

## Future Improvements
- Experiment with classification thresholds.
- Improve precision while maintaining good recall.
- Build a Streamlit web application for predictions.

## Author
B.Tech Computer Science Student
