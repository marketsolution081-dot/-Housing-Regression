# 🏠 Housing Price Prediction

## 📌 Project Overview

This project is a **Machine Learning Regression** project that predicts house prices using the **California Housing Dataset**.

The main objective is to analyze the housing data, preprocess it, train different regression models, compare their performance, and select the best-performing model for predicting `median_house_value`.

---

## 📊 Dataset

The dataset contains **20,640 records** with housing-related features.

### Target Variable

* `median_house_value`

### Features

* `longitude`
* `latitude`
* `housing_median_age`
* `total_rooms`
* `total_bedrooms`
* `population`
* `households`
* `median_income`
* `ocean_proximity`

---

## 🧹 Data Preprocessing

The following preprocessing steps were performed:

* Dataset inspection and exploratory data analysis
* Missing value detection
* Missing value treatment using median
* Duplicate value checking
* Outlier handling
* Categorical variable encoding using One-Hot Encoding
* Feature and target separation
* Train-test split
* Feature scaling using `StandardScaler`

---

## 🤖 Machine Learning Models

The following regression models were trained and compared:

1. Linear Regression
2. Ridge Regression
3. Lasso Regression
4. Decision Tree Regressor
5. Random Forest Regressor
6. Gradient Boosting Regressor

---

## 📈 Model Evaluation

The models were evaluated using:

* **MAE** — Mean Absolute Error
* **MSE** — Mean Squared Error
* **RMSE** — Root Mean Squared Error
* **R² Score**

### Model Comparison

| Model             |           MAE |          RMSE |   R² Score |
| ----------------- | ------------: | ------------: | ---------: |
| **Random Forest** | **31,085.98** | **47,617.75** | **0.8207** |
| Gradient Boosting |     38,175.65 |     55,157.31 |     0.7594 |
| Decision Tree     |     42,483.22 |     66,789.43 |     0.6472 |
| Ridge             |     50,410.82 |     68,391.95 |     0.6301 |
| Lasso             |     50,415.26 |     68,398.99 |     0.6300 |
| Linear Regression |     50,416.43 |     68,400.35 |     0.6300 |

---

## 🏆 Best Model

**Random Forest Regressor** achieved the best performance among the tested models.

### Final Performance

* **MAE:** 31,085.98
* **MSE:** 2,267,449,671.51
* **RMSE:** 47,617.75
* **R² Score:** **0.8207**

The model achieved an R² score of approximately **82.07%**.

---

## ⚙️ Hyperparameter Tuning

Hyperparameter tuning was performed on the Random Forest Regressor using `GridSearchCV`.

### Parameters Tested

```python
{
    "n_estimators": [100, 200],
    "max_depth": [10, 20, None]
}
```

### Best Parameters

```text
n_estimators = 200
max_depth = None
```

---

## 🛠️ Technologies Used

* Python
* Pandas
* NumPy
* Matplotlib
* Seaborn
* Scikit-learn
* Jupyter Notebook

---

## 📁 Project Files

```text
Housing-Price-Prediction/
│
├── Housing Regression.ipynb
├── housing.csv
└── README.md
```

---

## ✅ Conclusion

After comparing multiple regression algorithms, **Random Forest Regressor** was selected as the best model because it achieved the highest R² score and the lowest error values among the tested models.

The final Random Forest model achieved an **R² score of 0.8207 (82.07%)**, making it the best-performing model for this housing price prediction project.
