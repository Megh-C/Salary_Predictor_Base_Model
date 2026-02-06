# Salary Prediction using Machine Learning

This project builds a machine learning model to predict data science salaries based on job descriptions and company metadata.

## Pipeline
1. Data cleaning and salary parsing
2. Feature engineering
3. TF-IDF vectorization of job text
4. Categorical encoding
5. Model training and comparison

## Models Evaluated
- Linear Regression
- Lasso Regression
- Ridge Regression
- Log-Linear Regression
- Log-Ridge Regression
- Random Forest
- XGBoost

## Results (Key Metrics)

| Model | RMSE | MAE | R² |
|------|------|------|------|
| Random Forest (log) | 27150 | 15419 | 0.55 |
| Log-Ridge | 27346 | 14938 | 0.51 |
| Ridge | 27138 | 14963 | 0.49 |
| Log-Linear | 27990 | 14743 | 0.50 |
| Linear | 31138 | 17118 | 0.32 |

## Conclusion
Regularized linear models and tree-based models produced comparable performance. The project demonstrates a full end-to-end ML pipeline including preprocessing, feature engineering, and model comparison.

## Future Work
- Real-time job data scraping
- NLP-based skill extraction
- Tree models with learned skill features
