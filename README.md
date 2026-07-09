# 🏠 House Price Prediction using Multiple Linear Regression

## 📌 Project Overview

This project demonstrates the implementation of **Multiple Linear Regression** to predict house prices based on multiple features. It covers the complete machine learning workflow, including data preprocessing, feature scaling, model training, evaluation, and prediction.

The objective is to understand how multiple independent variables influence the target variable and how linear regression can be used for predictive modeling.

---

## 📂 Dataset

The dataset contains the following features:

| Feature  | Description                        |
| -------- | ---------------------------------- |
| Size     | Area of the house (in square feet) |
| Bedrooms | Number of bedrooms                 |
| Age      | Age of the house (in years)        |
| Price    | House price (Target Variable)      |

---

## 🛠️ Technologies Used

* Python
* NumPy
* Pandas
* Matplotlib
* Seaborn
* Scikit-learn

---

## 📊 Project Workflow

1. Import required libraries
2. Load the dataset
3. Perform Exploratory Data Analysis (EDA)
4. Visualize relationships between features
5. Split the dataset into training and testing sets
6. Standardize the feature variables using `StandardScaler`
7. Train a Multiple Linear Regression model
8. Evaluate the model using regression metrics
9. Predict house prices for new data

---

## 📈 Model Evaluation

The model is evaluated using the following metrics:

* Mean Absolute Error (MAE)
* Mean Squared Error (MSE)
* Root Mean Squared Error (RMSE)
* R² Score (Coefficient of Determination)

These metrics help measure the accuracy and performance of the regression model.

---

## 🔍 Sample Prediction

**Input**

* Size: 3200 sq ft
* Bedrooms: 6
* Age: 15 years

**Predicted House Price**

```text
≈ 493,124
```

---

## ⚠️ Data Leakage Prevention

To ensure fair model evaluation, feature scaling is performed **after** the train-test split.

```python
X_train = scaler.fit_transform(X_train)
X_test = scaler.transform(X_test)
```

The scaler is fitted only on the training data and then applied to the test data, preventing data leakage.

---

## 📁 Project Structure

```text
House-Price-Prediction/
│
├── data/
│   └── house_data.csv
│
├── notebooks/
│   └── House_Price_Prediction.ipynb
│
├── images/
│   ├── pairplot.png
│   └── correlation_heatmap.png
│
├── requirements.txt
├── README.md
└── LICENSE
```

---

## 🚀 Future Improvements

* Train the model on a larger real-world housing dataset.
* Perform feature engineering.
* Compare Linear Regression with Ridge and Lasso Regression.
* Experiment with Decision Tree and Random Forest Regressors.
* Deploy the model using Streamlit or Flask.
* Add cross-validation and hyperparameter tuning.

---

## 📚 Key Machine Learning Concepts Demonstrated

* Multiple Linear Regression
* Feature Selection
* Train-Test Split
* Standardization
* Data Leakage Prevention
* Model Evaluation
* Prediction on New Data

---

## ▶️ How to Run

1. Clone this repository.

```bash
git clone https://github.com/your-username/House-Price-Prediction.git
```

2. Install the required packages.

```bash
pip install -r requirements.txt
```

3. Open the Jupyter Notebook and run all cells.

---

## 👨‍💻 Author

**Ayan Ghosh**

Third-Year Undergraduate Student
Department of Chemical Engineering
Jadavpur University

---

## ⭐ Acknowledgements

This project was built as part of my Machine Learning learning journey to strengthen my understanding of regression algorithms, preprocessing techniques, and predictive modeling using Python and Scikit-learn.
