# Household Power Consumption Prediction

A Machine Learning project that predicts the next hour's household electricity consumption using Python and Linear Regression.

## Project Overview

This project uses historical household electricity consumption data to predict future power usage.

The main objective is to understand electricity consumption patterns and explore how Machine Learning can help with energy monitoring and awareness.

This project is related to **UN Sustainable Development Goal 7 (SDG 7): Affordable and Clean Energy.**

## Objectives

- Analyse historical household electricity consumption.
- Clean and preprocess the dataset.
- Convert minute-wise readings into hourly average power.
- Create useful input features using previous consumption and time information.
- Train Linear Regression models.
- Predict next-hour electricity consumption.
- Evaluate and compare model performance.

## Dataset

The project uses the Individual Household Electric Power Consumption dataset.

**Input file required:** `household_power_consumption.txt`

The dataset contains historical household electricity measurements.

The notebook expects the dataset file to be available in the Google Colab working directory.

## Technologies Used

- Python
- Google Colab
- Pandas
- Scikit-learn
- Matplotlib
- Linear Regression

## Project Workflow

1. Dataset collection
2. Data loading
3. Missing value identification
4. Data cleaning
5. Date and time processing
6. Hourly data aggregation
7. Feature engineering
8. Train-test splitting
9. Linear Regression model training
10. Electricity consumption prediction
11. Model evaluation
12. Model comparison and visualization

## Machine Learning Models

### 1. Basic Linear Regression

Uses current-hour electricity consumption as the input feature to predict next-hour consumption.

### 2. Improved Linear Regression

Uses six input features:

- Current-hour power consumption
- Previous 1-hour consumption
- Previous 2-hour consumption
- Previous 3-hour consumption
- Hour of the day
- Day of the week

## Model Performance

Both models were evaluated using the same training and testing records.

| Evaluation Metric | Basic Model | Improved Model |
|---|---:|---:|
| MAE | 0.40306 | 0.40180 |
| RMSE | 0.55280 | 0.55065 |
| R² Score | 0.44756 | 0.45185 |

The Improved Linear Regression model achieved slightly better results than the Basic Linear Regression model.

## Results

The project successfully generates next-hour electricity consumption predictions and compares predicted values with actual values.

Visualizations are used to understand model performance.

## How to Run the Project

1. Open the Jupyter Notebook in Google Colab.
2. Download the required dataset file.
3. Upload `household_power_consumption.txt` to the Colab session.
4. Run the notebook cells in order.
5. Observe the model predictions, evaluation metrics and graphs.

## Future Improvements

- Explore additional electricity consumption features.
- Experiment with other regression algorithms.
- Improve prediction performance.
- Develop an interactive electricity consumption prediction interface.

## Project Type

Academic Machine Learning Project

**Domain:** Artificial Intelligence and Machine Learning

**Algorithm:** Linear Regression

**Goal:** Household Power Consumption Prediction
