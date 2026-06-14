# 15-Used_Car_Price_Prediction_Summer_2026
# Used Car Price Prediction Using Random Forest Regression

## Project Overview

This project focuses on predicting the selling price of used cars using Machine Learning techniques. The dataset was preprocessed through data cleaning, feature engineering, handling missing values, outlier removal, and label encoding. A Random Forest Regression model was then trained to predict vehicle prices based on various car attributes.

## Objectives

* Analyze the used car dataset.
* Clean and preprocess raw data.
* Create useful features for model training.
* Train a Random Forest Regression model.
* Evaluate model performance using standard regression metrics.

## Dataset

Dataset: `used_cars.csv`

The dataset contains information related to used vehicles such as:

* Model Year
* Mileage
* Transmission Type
* Exterior Color
* Vehicle Specifications
* Price

## Data Preprocessing

The following preprocessing steps were performed:

1. Dataset shuffling
2. Missing value handling
3. Standardization of invalid string values
4. Feature engineering (`car_age`)
5. Mileage and price formatting
6. Rare category grouping
7. Outlier removal
8. Label encoding of categorical features

## Machine Learning Model

Model Used:

* Random Forest Regressor

Parameters:

```python
RandomForestRegressor(
    n_estimators=100,
    random_state=42
)
```

## Evaluation Metrics

The model was evaluated using:

* R² Score
* Mean Squared Error (MSE)
* Mean Absolute Error (MAE)

## Technologies Used

* Python
* Pandas
* NumPy
* Scikit-Learn
* Google Colab

## Project Workflow

Dataset → Data Cleaning → Feature Engineering → Encoding → Outlier Removal → Train-Test Split → Random Forest Regression → Prediction → Evaluation

## Repository Contents

* `15-Used_Car_Price_Prediction_Summer_2026.ipynb` – Google Colab Notebook
* `README.md` – Project Documentation

## Author

Upangshu Pratim Sarmah

Summer Internship Project 2026

IDEAS – Institute of Data Engineering, Analytics and Science Foundation (ISI Kolkata)
