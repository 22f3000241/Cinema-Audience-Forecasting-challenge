# Cinema Audience Forecasting 

## Overview
This project focuses on predicting cinema audience counts using machine learning regression models. It was developed as part of the Cinema Audience Forecasting Challenge on Kaggle.

The objective is to forecast the number of people visiting different cinemas on specific dates using historical audience data and time-based features.

## Project Workflow

1. **Exploratory Data Analysis (EDA)**
   - Examined dataset structure, features, and missing values.
   - Analyzed historical audience patterns.

2. **Data Preprocessing**
   - Merged theater, date, and audience datasets.
   - Handled missing values.
   - Converted date columns into datetime format.

3. **Feature Engineering**
   - Extracted day-of-week information.
   - Created weekend indicators.
   - Generated historical lag features (1, 7, 14, and 30 days).
   - Created rolling averages (7, 14, and 30 days).

4. **Model Training**
   Implemented and compared the following regression models:
   - Random Forest Regressor
   - XGBoost Regressor
   - LightGBM Regressor

5. **Hyperparameter Tuning**
   - Used `RandomizedSearchCV` to explore model hyperparameters.
   - Compared models using Root Mean Squared Error (RMSE).
   - Selected the model based on validation performance.

6. **Prediction**
   - Generated predictions for the test dataset.
   - Ensured predictions were non-negative integers.
   - Exported predictions to `submission.csv`.

## Technologies Used

- Python
- Pandas
- NumPy
- Matplotlib
- Seaborn
- Scikit-learn
- XGBoost
- LightGBM

## Evaluation Metric

**Root Mean Squared Error (RMSE)** was used to evaluate model performance. Lower RMSE indicates better prediction performance.

## Repository Structure

```text
Cinema-Audience-Forecasting/
│
├── notebook.ipynb
├── README.md
└── submission.csv
