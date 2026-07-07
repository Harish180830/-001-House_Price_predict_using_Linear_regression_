House Price Prediction using Linear Regression

A simple machine learning project that predicts house prices based on features like area, number of bedrooms, and location, using a Linear Regression model built with scikit-learn.

Overview

This project demonstrates a complete, beginner-friendly ML workflow:


Loading and exploring a housing dataset
Visualizing the relationship between area and price
Training a Linear Regression model
Evaluating model performance
Making predictions on new data


Dataset

The dataset (house_price_dataset.csv) contains the following columns:

ColumnDescriptionAreaSize of the house (sq. ft.)BedroomsNumber of bedroomsLocationEncoded location identifierPriceTarget variable — house price

Tech Stack


Python 3
NumPy — numerical operations
Pandas — data loading and manipulation
Matplotlib / Seaborn — data visualization
Scikit-learn — model building and evaluation


Project Workflow


Data Loading — Read the housing dataset using pandas and inspect it with .info() and .head().
Exploratory Data Analysis — Visualize the relationship between Area and Price using a scatter plot.
Feature Selection — Use Area, Bedrooms, and Location as input features (X) and Price as the target (y).
Train-Test Split — Split the data into 80% training and 20% testing sets.
Model Training — Fit a LinearRegression model on the training data.
Prediction — Predict prices for the test set and for new/custom input values.
Evaluation — Assess model performance using:

Mean Squared Error (MSE)
R² Score





Sample Prediction

pythonprice = model.predict([[2000, 2, 1]])
print("Predicted Price:", price)

This predicts the price of a house with:


Area = 2000 sq. ft.
Bedrooms = 2
Location code = 1


How to Run


Clone this repository:


bash   git clone https://github.com/Harish180830/<repo-name>.git
   cd <repo-name>


Install dependencies:


bash   pip install numpy pandas matplotlib seaborn scikit-learn


Make sure house_price_dataset.csv is placed in the working directory (update the file path in the script if needed).
Run the script:


bash   python House_Price_predict_using_Linear_regression.py

Results

The model outputs:


MSE — measures average squared difference between predicted and actual prices (lower is better).
R² Score — indicates how well the model explains variance in house prices (closer to 1 is better).


Future Improvements


Handle categorical Location values with proper encoding (e.g., One-Hot Encoding) instead of raw numeric codes.
Add feature scaling for improved model stability.
Experiment with other regression models (Ridge, Lasso, Random Forest Regressor) for comparison.
Add cross-validation for more robust performance evaluation.
