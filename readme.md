# 🚀 Machine Learning Project: Advanced Curve Fitting & Grid Search

Welcome to my repository for the **Machine Learning Class (Sessions 4 & 5)**. This project demonstrates how to handle noisy data and avoid overfitting using regularized polynomial regression models.

## 📝 Project Overview

The objective of this mini-project is to fit a non-linear sinusoidal dataset. We start with a basic approach and then improve the methodology using Scikit-Learn's hyperparameter tuning tools.

### Part 1: Initial Testing
- **Dataset:** Generated a Sine wave dataset injected with a `0.12` Gaussian noise factor.
- **Validation Strategy:** Split the dataset into 80% training and 20% testing sets (`test_size=0.2`).
- **First Iteration:** Initially tested multiple polynomial degrees through manual iterations to observe the tradeoff between bias and variance (Underfitting vs. Overfitting).

### Part 2: Automated Optimization (Session 5 Update)
- **Pipelines:** Implemented `sklearn.pipeline.Pipeline` combining `PolynomialFeatures`, `StandardScaler`, and the regressors to ensure data scaling is applied correctly without data leakage.
- **Cross-Validation:** Replaced manual loops with `GridSearchCV` (`cv=4`). 
- **Regularization:** The system searches for the best `alpha` penalty across both `Ridge` (L2) and `Lasso` (L1) models, finding the optimal balance of complexity automatically.

## 📊 Key Evaluation Metrics
Models are compared based on their performance on the unseen test set using:
1. **MSE** (Mean Squared Error)
2. **MAPE** (Mean Absolute Percentage Error)
3. **R-Squared** (R2 Score)

---
*Created as part of the University Machine Learning assignments.*
