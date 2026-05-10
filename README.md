# Nigerian-Restaurant-Food-Price-Analysis-Using-Linear-Regression

## Overview

This project explores food pricing patterns in Nigerian restaurants using **Python**, **Pandas**, and **Machine Learning (Linear Regression)**. The analysis focuses on understanding how factors such as ingredient cost, portion size, customer ratings, demand level, and delivery time influence meal prices.

The project includes:

* Data cleaning and preprocessing
* Handling categorical variables
* Feature engineering
* Multiple Linear Regression modeling
* Train-test data splitting
* Price prediction analysis

> **Important Notice:**
> The dataset used in this project is **not a real-world dataset**. It was created strictly for educational, learning, and portfolio purposes to demonstrate data analysis and machine learning techniques.

---

## Objectives

The main goals of this project are to:

* Analyze restaurant food pricing trends in Nigeria
* Identify factors that affect meal prices
* Apply machine learning techniques to predict prices
* Practice data preprocessing and regression modeling

---

## Technologies Used

* Python
* Pandas
* NumPy
* Scikit-learn
* Jupyter Notebook

---

## Dataset Description

The dataset contains fictional restaurant food pricing data from Nigerian cities such as:

* Lagos
* Abuja
* Ibadan
* Port Harcourt
* Kaduna
* Benin City

### Features Included

| Column Name     | Description              |
| --------------- | ------------------------ |
| Restaurant      | Restaurant ID            |
| City            | Restaurant location      |
| Food_Type       | Type of meal             |
| Ingredient_Cost | Cost of ingredients      |
| Portion_Level   | Portion size level       |
| Rating          | Customer rating          |
| Demand_Level    | Customer demand category |
| Delivery_Time   | Delivery duration        |
| Price           | Final meal price         |

---

## Data Preprocessing

Several preprocessing steps were performed:

* Checked for missing values
* Converted categorical variables into numerical values
* Applied one-hot encoding for city data
* Mapped demand levels:

  * Low → 1
  * Medium → 2
  * High → 3
* Categorized ratings into grouped numerical ranges

---

## Machine Learning Model

The project uses **Multiple Linear Regression** to predict food prices based on:

* Rating
* Portion Level
* Ingredient Cost
* Delivery Time
* Demand Level

### Model Workflow

1. Import libraries
2. Load dataset
3. Clean and preprocess data
4. Define features and target variable
5. Split dataset into training and testing sets
6. Train Linear Regression model
7. Evaluate predictions

---

## Sample Code

```python
from sklearn.linear_model import LinearRegression
from sklearn.model_selection import train_test_split

X = df[['Rating', 'Portion_Level', 'Ingredient_Cost',
        'Delivery_Time', 'Demand_Level']]

y = df[['Price']]

X_train, X_test, y_train, y_test = train_test_split(
    X, y, test_size=0.2, random_state=42
)

model = LinearRegression()
model.fit(X_train, y_train)
```

---

## Key Learning Outcomes

Through this project, the following concepts were practiced:

* Exploratory Data Analysis (EDA)
* Data Cleaning
* Feature Engineering
* Categorical Encoding
* Regression Modeling
* Model Training and Testing
* Data Interpretation

---

## Future Improvements

Possible future enhancements include:

* Adding visualization dashboards
* Using larger and real-world datasets
* Comparing regression models
* Building deployment-ready prediction systems
* Hyperparameter tuning

---

## Disclaimer

This project was created for:

* Learning purposes
* Practice
* Portfolio demonstration

The dataset is entirely fictional and does not represent actual restaurant pricing data in Nigeria.

---

## Author

[Simiat Ahmed](https://www.linkedin.com/in/simiat-ahmed-bbbb58146/)
---

Data Analysis & Machine Learning Enthusiast
