# PageLeaf Customer Churn Prediction

## Project Overview
This project explores customer subscription data and predicts whether customers will cancel their subscriptions using Machine Learning.

## Dataset
- Total records: 800
- Total columns: 13

## Technologies Used
- Python
- Google Colab
- Pandas
- Matplotlib
- Seaborn
- Scikit-learn

## Project Workflow
1. Loaded the subscription dataset.
2. Checked missing values and duplicates.
3. Calculated customer churn rate.
4. Created three data visualizations.
5. Handled missing values.
6. Encoded categorical columns.
7. Split data into 80% training and 20% testing.
8. Trained a Logistic Regression model.
9. Compared the model with a baseline.

## Model Results

| Metric | Logistic Regression |
|---|---:|
| Accuracy | 75.62% |
| Precision | 62.50% |
| Recall | 51.02% |

## Baseline Comparison
- Baseline Accuracy: 69.38%
- Baseline Precision: 0%
- Baseline Recall: 0%

Logistic Regression performed better than the baseline.

## Conclusion
This project helped me understand data exploration, data cleaning, visualization, train-test splitting, Logistic Regression and model evaluation.

---

## Task 2: Model Comparison and Hyperparameter Tuning

### Models Compared
- Logistic Regression
- Decision Tree
- Tuned Random Forest

### Techniques Used
- 5-Fold Cross-Validation
- Grid Search Hyperparameter Tuning
- Model Evaluation

### Model Comparison Results

| Model | Precision | Recall | F1-Score | ROC-AUC |
|---|---:|---:|---:|---:|
| Logistic Regression | 0.625 | 0.510 | 0.562 | 0.782 |
| Decision Tree | 0.417 | 0.408 | 0.412 | 0.578 |
| Tuned Random Forest | 0.647 | 0.449 | 0.530 | 0.741 |

### Best Model
Logistic Regression was selected because it achieved the highest F1-score, recall and ROC-AUC among the three models.

### Business Recommendation
The retention team can use Logistic Regression to identify customers who may leave their subscriptions and contact them with suitable retention offers.

