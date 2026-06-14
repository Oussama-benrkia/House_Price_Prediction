# House Price Prediction using XGBoost

## Project Overview

This project predicts house prices using Machine Learning. The model is trained on the California Housing Dataset and uses the XGBoost Regression algorithm to estimate housing prices based on several housing-related features.

## Technologies Used

### Programming Language

* Python

### Libraries

* NumPy
* Pandas
* Matplotlib
* Seaborn
* Scikit-learn (sklearn)
* XGBoost

## Dataset

The project uses the California Housing Dataset provided by Scikit-learn.

### Features

* MedInc (Median Income)
* HouseAge
* AveRooms
* AveBedrms
* Population
* AveOccup
* Latitude
* Longitude

### Target

* House Price

## Project Workflow

### 1. Import Libraries

Load all required libraries for data processing, visualization, model training, and evaluation.

### 2. Load Dataset

Fetch the California Housing Dataset from Scikit-learn and convert it into a Pandas DataFrame.

### 3. Data Exploration

* Check dataset dimensions.
* Verify missing values.
* Review dataset structure.

### 4. Correlation Analysis

Generate a correlation matrix and heatmap to understand relationships between features and house prices.

### 5. Feature Selection

Separate:

* Input Features (X)
* Target Variable (Y)

### 6. Train-Test Split

Split data into:

* 80% Training Data
* 20% Testing Data

### 7. Model Training

Train an XGBoost Regressor model using the training dataset.

### 8. Prediction

Generate predictions for:

* Training Data
* Testing Data

### 9. Model Evaluation

Evaluate model performance using:

#### R² Score

Measures how well the model explains the variance in house prices.

#### Mean Absolute Error (MAE)

Measures the average prediction error.

### 10. Visualization

Create a scatter plot comparing:

* Actual Prices
* Predicted Prices

A good model will produce points close to a diagonal line.

## Machine Learning Type

* Supervised Learning
* Regression Problem

## Expected Outcome

The trained model learns patterns from housing data and predicts house prices with high accuracy. The evaluation metrics help determine how well the model generalizes to unseen data.

## Possible Improvements

* Hyperparameter tuning using GridSearchCV or RandomizedSearchCV.
* Feature engineering.
* Cross-validation.
* Model comparison (Linear Regression, Random Forest, XGBoost).
* Model deployment using Flask or FastAPI.
* Save and load trained models using Joblib or Pickle.
* Build a web dashboard for predictions.

