# Logistic Regression Using Scikit-learn

## Project Overview
This project demonstrates the implementation of Logistic Regression using Python and the Scikit-learn library. Logistic Regression is a supervised machine learning algorithm used primarily for classification problems.

## Objectives
- Understand Logistic Regression.
- Implement the Sigmoid Function.
- Train a Logistic Regression model using Scikit-learn.
- Generate predictions using the trained model.
- Evaluate model performance using accuracy.
- Extract model coefficients and intercept.

## Technologies Used
- Python
- NumPy
- Matplotlib
- Scikit-learn
- Jupyter Notebook

## Implementation Steps

### 1. Import Libraries
Import the required Python libraries, including LogisticRegression from Scikit-learn.

### 2. Sigmoid Function
Implement the sigmoid function to convert model outputs into probabilities between 0 and 1.

Formula:

\[
g(z)=\frac{1}{1+e^{-z}}
\]

### 3. Create Logistic Regression Model
Create a Logistic Regression object using:

`model = LogisticRegression()`

### 4. Train the Model
Train the model using the `fit()` method:

`model.fit(X_train, y_train)`

### 5. Generate Predictions
Use the `predict()` method to obtain predicted class labels.

`y_pred = model.predict(X_test)`

### 6. Evaluate Model Performance
Use the `score()` method to calculate classification accuracy.

`model.score(X_test, y_test)`

### 7. Extract Coefficients and Intercept
Retrieve the learned model parameters:

- `model.coef_` – Model coefficients (weights).
- `model.intercept_` – Model intercept (bias).

For a binary classification model with two features:

\[
z=w_0x_0+w_1x_1+b
\]

## Key Concepts Learned
- Logistic Regression
- Sigmoid Activation Function
- Binary Classification
- Model Training and Prediction
- Classification Accuracy
- Coefficients and Intercept

## Conclusion
Successfully explored Logistic Regression and its implementation using Scikit-learn. Practiced model training, prediction, performance evaluation, and extraction of learned parameters.

## Author
Aiymun Gull
