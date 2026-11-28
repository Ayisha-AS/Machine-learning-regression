# Machine-learning-regression
A machine learning regression project to predict final examination scores of online learners using learner profiles, assignment performance, and platform activity data.
# Predicting Final Exam Scores for Online Learners Using Machine Learning

## Project Overview

This project focuses on predicting the final examination scores of online learners using Machine Learning regression techniques.

The project is based on an EdTech organization, **Pathwise Learning**, which aims to identify learners who may need academic support before their final examinations.

The prediction model uses learner profile information, assignment submission performance, and platform activity data to estimate each learner's final examination score.

## Problem Statement

The objective is to develop a supervised machine learning regression model that predicts the final examination score (`final_score`) of online learners.

Unlike classification, which predicts categories, regression predicts continuous numerical values.

## Dataset Description

The project uses five datasets:

| Dataset | Description |
|---|---|
| learner_profile.csv | Learner profile and academic information |
| assignment_submissions.csv | Assignment submission records and scores |
| platform_activity.csv | Learner platform activity information |
| final_score_labeled.csv | Historical learner records with final examination scores |
| final_score_to_predict.csv | Learner records requiring final score predictions |

The datasets are connected using the common identifier `learner_id`.

## Technologies and Libraries

- Python
- Google Colab
- Pandas
- NumPy
- Matplotlib
- Seaborn
- Scikit-learn

## Project Workflow

1. Data loading and initial exploration
2. Data cleaning and preprocessing
3. Handling missing values and duplicate records
4. Exploratory Data Analysis (EDA)
5. Data visualization and correlation analysis
6. Feature engineering and dataset aggregation
7. Merging multiple datasets using learner_id
8. Preparing numerical and categorical features
9. Building preprocessing pipelines
10. Training and comparing multiple regression algorithms
11. Model performance evaluation
12. Residual analysis and outlier investigation
13. Hyperparameter tuning using RandomizedSearchCV
14. Final model evaluation and feature importance analysis
15. Generating predictions for unlabeled learners

## Machine Learning Algorithms

The following regression algorithms were explored and compared:

- Linear Regression
- Decision Tree Regressor
- Random Forest Regressor
- Gradient Boosting Regressor
- Extra Trees Regressor

The best-performing model was selected based on validation performance.

## Model Evaluation

The models were evaluated using the following regression metrics:

- **Mean Absolute Error (MAE):** Measures the average absolute difference between actual and predicted scores.
- **Root Mean Squared Error (RMSE):** Measures prediction error while giving greater weight to larger errors.
- **R-squared (R²):** Measures how much variation in the target variable is explained by the model.

Hyperparameter tuning was performed to improve the selected model's performance.

## Final Prediction

The final trained model was used to predict examination scores for 340 unlabeled learners.

The predictions were saved in `final_score_predictions.csv`.

## Project Files

- `regression_project.ipynb` – Complete implementation of the project.
- `README.md` – Project documentation.
- `dataset/` – Input datasets, if sharing is permitted.
- `requirements.txt` – Required Python libraries.
- `final_score_predictions.csv` – Generated prediction results, if included.

## Conclusion

This project demonstrates how machine learning regression algorithms can be used to predict the academic performance of online learners.

The predicted examination scores can help educational institutions identify learners who may require additional academic support and take appropriate actions to improve learning outcomes.

---

**Project Category:** Machine Learning | Regression | EdTech
