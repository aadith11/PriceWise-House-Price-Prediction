# PriceWise – House Price Prediction

## Project Overview
PriceWise is a beginner-level Machine Learning project that predicts California house values using Linear Regression.

This project was developed as part of Week 1 of my Machine Learning Internship at SkillMe.

## Objective
To explore the California Housing dataset, understand the relationship between housing features and prices, and build a regression model that performs better than a simple average-price baseline.

## Technologies Used
- Python
- Pandas
- NumPy
- Matplotlib
- Seaborn
- Scikit-learn
- Google Colab

## Dataset
California Housing Dataset provided by Scikit-learn.

The dataset contains eight input features, including median income, house age, average rooms, population, latitude and longitude.

Target variable: MedHouseVal.

## Project Workflow
1. Imported the required Python libraries.
2. Loaded and explored the California Housing dataset.
3. Analyzed the dataset using descriptive statistics.
4. Created histograms and scatter plots.
5. Split the data into 80% training and 20% testing.
6. Created an average-price baseline.
7. Trained a Linear Regression model.
8. Evaluated both models using MAE.
9. Visualized actual versus predicted house prices.
10. Calculated RMSE and R².

## Model Evaluation
The model is evaluated using:
- MAE (Mean Absolute Error)
- RMSE (Root Mean Squared Error)
- R² Score

**Actual results:**
- Baseline MAE: [Enter your result]
- Linear Regression MAE: [Enter your result]
- RMSE: [Enter your result]
- R² Score: [Enter your result]

## Key Observations
- Median income shows a positive relationship with house prices.
- House age has a less direct relationship with house prices.
- The dataset has a house-value cap of $500,000.

## Limitation
The dataset contains capped house values, so the model may not accurately represent properties worth more than $500,000.

## How to Run
1. Open the notebook in Google Colab.
2. Run all cells from top to bottom.
3. Review the visualizations and evaluation results.

## Author
Aadith Ganesh

Machine Learning Internship – SkillMe

## Project Status
Week 1 – Completed
