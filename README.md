 🏡 Housing Price Prediction Project

This project aims to build, compare, and evaluate multiple regression models to predict house prices based on various features such as area, number of bedrooms, presence of amenities, and furnishing status.

---
 📊 Project Overview

Accurate house price prediction helps buyers, sellers, and real estate businesses make better decisions. In this project, we analyze a housing dataset using exploratory data analysis (EDA), data preprocessing, feature engineering, and multiple machine learning models to find the best-performing regressor.

---
 📁 Dataset Description

The dataset contains various attributes related to housing properties, including:

-  price : Target variable — house price
-  area : Area of the house in sq. ft.
-  bedrooms : Number of bedrooms
-  bathrooms : Number of bathrooms
-  stories : Number of floors
-  mainroad ,  guestroom ,  basement ,  hotwaterheating ,  airconditioning ,  prefarea : Categorical binary features indicating presence of amenities
-  furnishingstatus : Furnishing level of the house ( unfurnished ,  semi-furnished ,  furnished )

---

## 🔧 Key Steps

### 1. 📂 Data Preprocessing
- Handled missing data
- Encoded categorical variables
- Created new features:
  - area_per_room = area / (bedrooms + bathrooms)
  - price_per_area = price / area
- Normalized continuous features using StandardScaler

### 2. 📈 Exploratory Data Analysis (EDA)
- Histograms, pie charts, scatterplots, and boxplots for visual insights
- Correlation heatmaps to detect multicollinearity and feature importance

### 3. 🧠 Modeling Approaches

#### 🔹 Linear Models:
- Linear Regression
- Lasso Regression
- Ridge Regression
- SGD Regressor

#### 🔹 Support Vector Models:
- SVR (RBF kernel)
- LinearSVR

#### 🔹 Distance-Based:
- K-Nearest Neighbors Regressor

#### 🔹 Tree-Based Models:
- Decision Tree Regressor
- Extra Trees Regressor

#### 🔹 Ensemble Models:
- Bagging Regressor
- Random Forest Regressor
- Voting Regressor
- Stacking Regressor

 🔹 Boosting Techniques:
- XGBoost Regressor
- LightGBM Regressor
- CatBoost Regressor

---

 📏 Evaluation Metrics

Each model was evaluated using the following metrics:

- MAE (Mean Absolute Error)
- RMSE (Root Mean Squared Error)
- R² Score (Coefficient of Determination)

---

 🏆 Best Performing Model

- The best model was selected based on **highest R² score** and **lowest RMSE**.
- Final comparison bar chart shows the performance of all models.

---

 📦 Libraries Used

- 'pandas', 'numpy', 'matplotlib', 'seaborn'
- 'scikit-learn'
- 'xgboost', 'catboost', 'lightgbm'

---


 📌 Conclusion

This project demonstrates the full pipeline of a regression task — from data wrangling to evaluation of advanced models. Ensemble boosting models like **XGBoost** or **CatBoost** generally performed best, indicating the value of non-linear modeling for structured data.

---

