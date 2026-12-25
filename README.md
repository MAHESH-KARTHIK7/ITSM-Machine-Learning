# ITSM-Machine-Learning
Machine learning-based IT service management for high-priority incident prediction and incident volume forecasting.

# IT Service Management Using Machine Learning

## Project Overview

An end-to-end machine learning project designed to improve IT Service Management (ITSM) through high-priority incident prediction, incident volume forecasting and data-driven business recommendations.

## Business Objectives

- Predict high-priority IT incidents.
- Support proactive incident management.
- Forecast incident ticket volume.
- Identify important factors influencing incident priority.
- Support resource allocation and operational planning.

## Dataset Overview

- Total records: 46,606
- Original features: 25
- Domain: IT Service Management
- Problem type: Imbalanced binary classification and time series forecasting

## Technologies Used

- Python
- MySQL
- Pandas
- NumPy
- Matplotlib
- Scikit-learn
- XGBoost
- Jupyter Notebook

## Project Workflow

1. Data extraction using SQL
2. Data understanding and cleaning
3. Exploratory data analysis
4. Feature engineering
5. Chronological train-validation-test splitting
6. Data preprocessing
7. Baseline model development
8. Time series cross-validation
9. Hyperparameter tuning
10. Model comparison and selection
11. Decision threshold optimization
12. Final test evaluation
13. Feature importance analysis
14. Incident volume forecasting
15. Business recommendations

## Machine Learning Models

- Logistic Regression
- Random Forest
- XGBoost

Tuned XGBoost was selected based on its superior validation average precision.

## Final Model Performance

| Evaluation Metric | Test Result |
|---|---:|
| Accuracy | 98.32% |
| Precision | 38.46% |
| Recall | 50.63% |
| F1-Score | 0.4372 |
| ROC-AUC | 0.9038 |
| Average Precision | 0.2640 |

## Threshold Optimization

| Metric | Default Threshold | Optimized Threshold |
|---|---:|---:|
| Recall | 25.32% | 50.63% |
| F1-Score | 0.3101 | 0.4372 |
| High-Priority Incidents Identified | 20 | 40 |

Threshold optimization doubled the number of correctly identified high-priority incidents on the test dataset.

## Incident Volume Forecasting

A weekday-based historical average forecasting approach was used to estimate future incident volumes and support operational planning.

- Mean Absolute Error (MAE): 35.45
- Weighted Absolute Percentage Error (WAPE): 20.62%

## Key Business Insights

- Early identification of high-priority incidents can support proactive intervention.
- Threshold optimization improves critical incident detection while increasing false alerts.
- Incident volume forecasting supports staffing and resource planning.
- Feature importance provides insights into model predictions.

## Project Limitations

- Significant class imbalance.
- Limited availability of critical-priority incident examples.
- Limited historical data for reliable long-term forecasting.
- Predictor availability at incident creation requires confirmation before production deployment.
- Certain business objectives require additional data.

## Data Availability

The original client dataset is not included due to confidentiality. Access to an authorized dataset is required to reproduce the notebook results.

## Conclusion

This project demonstrates the practical application of machine learning, SQL, statistical evaluation and forecasting to solve real-world IT service management problems.
