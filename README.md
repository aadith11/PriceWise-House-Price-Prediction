# 🏡 PriceWise – House Price Prediction

A Machine Learning project that predicts median house values using housing-related features from the California Housing Dataset. This project explores different regression algorithms, compares their performance, and selects the best-performing model.

## 📌 Project Overview

PriceWise aims to estimate house prices using features such as median income, house age, average rooms, population, and geographical location.

The project follows a complete machine learning workflow, starting from data exploration and preprocessing to model training, evaluation, feature engineering, and model saving.

## 🎯 Objectives

- Understand and analyze the housing dataset.
- Perform data preprocessing and train-test splitting.
- Build regression models for house price prediction.
- Compare multiple machine learning algorithms.
- Evaluate models using MAE, RMSE, and R².
- Perform feature engineering to investigate performance improvements.
- Save the best-performing model for future predictions.

## 📂 Dataset

**Dataset:** California Housing Dataset

**Source:** Scikit-learn

The dataset contains 20,640 records and 8 input features.

### Features

| Feature | Description |
|---|---|
| MedInc | Median income |
| HouseAge | Median house age |
| AveRooms | Average rooms |
| AveBedrms | Average bedrooms |
| Population | Block population |
| AveOccup | Average household occupancy |
| Latitude | Geographic latitude |
| Longitude | Geographic longitude |

**Target variable:** `MedHouseVal` – Median house value, measured in units of $100,000.

## 🛠️ Technologies Used

- Python
- Google Colab
- Pandas
- NumPy
- Matplotlib
- Scikit-learn
- Joblib

## 📅 Project Development

### Week 1 – Data Preparation and Baseline Modeling

Activities:
- Loaded the California Housing Dataset.
- Explored dataset structure and statistical information.
- Checked for missing values.
- Separated input features and target variable.
- Performed an 80:20 train-test split.
- Built a baseline prediction model.
- Trained a Linear Regression model.
- Evaluated model performance using MAE, RMSE, and R².

**Week 1 Results:**

| Metric | Result |
|---|---:|
| Baseline MAE | 0.9061 |
| Linear Regression MAE | 0.5332 |
| Linear Regression RMSE | 0.7456 |
| Linear Regression R² | 0.5758 |

### Week 2 – Advanced Model Development

Activities:
- Implemented Decision Tree Regression.
- Compared Decision Trees with different maximum depths.
- Developed a Random Forest Regression model.
- Performed 5-fold cross-validation.
- Compared model performance.
- Introduced a new feature called `BedroomRatio`.
- Evaluated whether feature engineering improved prediction accuracy.
- Selected and saved the best-performing model.

**Models Evaluated:**

1. Linear Regression
2. Decision Tree Regression
3. Random Forest Regression
4. Random Forest with BedroomRatio

## 📊 Model Performance Comparison

| Model | Test MAE |
|---|---:|
| Linear Regression | 0.5332 |
| Decision Tree (Depth 10) | 0.4332 |
| Random Forest | **0.3459** |
| Random Forest + BedroomRatio | 0.3459 |

**Best Model:** Random Forest Regressor

The original Random Forest achieved the lowest test MAE of approximately 0.3459, equivalent to approximately $34,589.

### 5-Fold Cross-Validation Results

| Model | Mean CV MAE |
|---|---:|
| Linear Regression | 0.5291 |
| Decision Tree | 0.4233 |
| Random Forest | **0.3479** |

Random Forest achieved the lowest mean cross-validation MAE among the evaluated models.

## 🔍 Feature Engineering

A new feature was created:

`BedroomRatio = AveBedrms / AveRooms`

The objective was to investigate whether the proportion of bedrooms relative to rooms could improve prediction performance.

However, the new feature did not improve the model:

- Original Random Forest MAE: 0.345891
- Random Forest with BedroomRatio MAE: 0.345910

Therefore, the original eight-feature Random Forest model was selected.

## 💾 Final Model

The selected Random Forest model was saved using Joblib.

**Model filename:** `price_model.joblib`

The saved model can be loaded and used to generate predictions on new housing data, provided the same eight input features and their original column order are supplied.

## 🚀 How to Run the Project

1. Clone this repository:

   ```bash
   git clone YOUR_GITHUB_REPOSITORY_URL
   ```

2. Install the required libraries:

   ```bash
   pip install numpy pandas matplotlib scikit-learn joblib
   ```

3. Open the project notebook in Google Colab or Jupyter Notebook.

4. Execute the notebook cells in sequence.

5. Load the saved model:

   ```python
   import joblib

   model = joblib.load("price_model.joblib")
   ```

6. Generate predictions using a DataFrame containing the eight original input features.

## 📈 Evaluation Metrics

- **MAE (Mean Absolute Error):** Measures the average absolute difference between actual and predicted values.
- **RMSE (Root Mean Squared Error):** Measures prediction error while giving greater weight to larger errors.
- **R² Score:** Measures how much variation in the target variable is explained by the model.

## 🔮 Future Improvements

- Perform hyperparameter tuning using GridSearchCV or RandomizedSearchCV.
- Explore additional feature engineering techniques.
- Build an interactive house price prediction web application using Streamlit.
- Improve model generalization through more robust validation.
- Evaluate the model on an independent dataset.

## 📝 Conclusion

PriceWise demonstrates the application of machine learning regression techniques to housing price estimation.

Through systematic model comparison and five-fold cross-validation, Random Forest emerged as the best-performing model among the evaluated algorithms. Feature engineering using BedroomRatio was also investigated, but it did not provide a performance improvement.

The project provided practical experience in data analysis, regression modeling, model evaluation, feature engineering, and model persistence.

## 👨‍💻 Author

**Aadith Ganesh**

Artificial Intelligence and Machine Learning

Manakula Vinayagar Institute of Technology

---

*Developed as part of the SkillMe Internship Project.*
