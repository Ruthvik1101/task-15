Task 15 – End-to-End Machine Learning Pipeline


Description


This project implements an end-to-end machine learning pipeline using Scikit-learn.
The objective is to combine data preprocessing and model training into a single workflow using Pipeline and ColumnTransformer, and to evaluate and save the trained pipeline for future use.

The Breast Cancer dataset available in Scikit-learn is used for binary classification.

Tools and Libraries Used

Python

Pandas, NumPy

Scikit-learn

Pipeline

ColumnTransformer

StandardScaler

LogisticRegression

Jupyter Notebook / Google Colab

joblib


Daraset:
Breast Cancer Dataset (from sklearn.datasets)


Workflow:

Load the dataset and separate features and target variable.

Identify numerical features.

Apply preprocessing using StandardScaler through ColumnTransformer.

Create a complete machine learning pipeline using Pipeline.

Split the dataset into training and testing sets.

Train the pipeline and generate predictions.

Evaluate the model using accuracy, precision, recall and F1-score.

Save the trained pipeline as a .pkl file.



Evaluation Metrics


The following metrics are used to evaluate the model:

Accuracy

Precision

Recall

F1-Score

