# 🚗 Car Selling Price Prediction Using Machine Learning

## 📌 Overview

The resale value of a vehicle depends on multiple factors such as manufacturing year, fuel type, kilometers driven, ownership history, transmission type, and seller category.

This project develops an end-to-end Machine Learning solution capable of accurately predicting the selling price of used cars using real-world automobile market data.

By leveraging advanced machine learning algorithms and extensive exploratory analysis, the project identifies key factors influencing vehicle depreciation and provides highly accurate price predictions.

---

## 🎯 Project Objective

The primary objective of this project is to build a robust predictive model that estimates the resale value of used cars based on historical market data.

The project aims to:

* Analyze used car market trends
* Understand factors affecting resale value
* Perform data preprocessing and feature engineering
* Train multiple machine learning models
* Compare model performance
* Select the most accurate model
* Predict selling prices of unseen vehicles

---

## 📊 Dataset Information

### Dataset

**CAR DETAILS FROM CAR DEKHO**

The dataset contains real-world used car listings collected from the Indian automobile marketplace.

### Features

| Feature       | Description                             |
| ------------- | --------------------------------------- |
| Name          | Car Model Name                          |
| Year          | Manufacturing Year                      |
| Selling Price | Vehicle Selling Price (Target Variable) |
| KM Driven     | Total Distance Driven                   |
| Fuel          | Fuel Type                               |
| Seller Type   | Individual or Dealer                    |
| Transmission  | Manual or Automatic                     |
| Owner         | Ownership History                       |

### Engineered Feature

A new feature was created:

```python
car_age = 2025 - year
```

Car age significantly improves model performance because depreciation is strongly linked to vehicle age.

---

## 🔍 Exploratory Data Analysis (EDA)

Comprehensive exploratory analysis was conducted to understand data distributions and market behavior.

### Analysis Performed

* Dataset Structure Analysis
* Missing Value Inspection
* Statistical Summary Generation
* Feature Distribution Analysis
* Outlier Detection
* Correlation Analysis
* Price Trend Visualization

### Visualizations Included

* Selling Price Distribution
* Kilometer Driven Distribution
* Car Age Distribution
* Manufacturing Year Distribution
* Fuel Type vs Selling Price
* Seller Type vs Selling Price
* Transmission vs Selling Price
* Owner Count vs Selling Price
* Correlation Heatmap
* Regression Trend Analysis

---

## 🛠 Data Preprocessing

### Missing Values

Dataset quality was verified and cleaned before model training.

### Feature Engineering

Created:

```python
car_age = 2025 - year
```

to capture depreciation effects more effectively.

### Categorical Encoding

The following categorical variables were encoded:

* Fuel Type
* Seller Type
* Transmission Type
* Ownership Category

using:

* Label Encoding
* Manual Category Mapping

### Feature Scaling

Numerical features were standardized using:

```python
StandardScaler()
```

to improve model learning performance.

---

## 🤖 Machine Learning Models Implemented

Four different machine learning models were trained and compared.

### 1️⃣ Linear Regression

A baseline regression model used to establish initial performance.

#### Advantages

* Fast training
* Highly interpretable
* Strong baseline benchmark

---

### 2️⃣ Random Forest Regressor

An ensemble learning method utilizing multiple decision trees.

#### Advantages

* Handles nonlinear relationships
* Reduces overfitting
* Captures feature interactions

---

### 3️⃣ XGBoost Regressor ⭐

Gradient boosting model that delivered the highest predictive performance.

#### Advantages

* Exceptional accuracy
* Handles complex patterns
* Strong generalization capability
* Industry-standard boosting algorithm

---

### 4️⃣ Deep Learning Neural Network

Multi-Layer Perceptron (MLP Regressor)

Architecture:

```text
Input Layer
↓
100 Neurons
↓
50 Neurons
↓
Output Layer
```

#### Advantages

* Learns complex nonlinear relationships
* Captures hidden patterns in the data

---

## 📈 Model Evaluation Metrics

Performance was evaluated using:

### R² Score

Measures how much variance in car prices is explained by the model.

### Mean Absolute Error (MAE)

Measures average prediction error in Indian Rupees.

### Mean Squared Error (MSE)

Measures squared prediction error magnitude.

---

## 🏆 Best Model Performance

### XGBoost Regressor

The XGBoost model achieved the strongest performance among all tested models.

### Final Results

| Metric              | Value    |
| ------------------- | -------- |
| R² Score            | 0.9541   |
| Mean Absolute Error | ₹82,341  |
| Test Samples        | 867 Cars |

### Interpretation

* Explains over **95%** of the variation in vehicle prices.
* Average prediction error is approximately **₹82K**.
* Demonstrates excellent generalization on unseen data.

---

## 🔎 Actual vs Predicted Price Analysis

The model was evaluated using real vehicle names and selling prices.

Example evaluation included:

* Actual Selling Price
* Predicted Selling Price
* Prediction Error

This provides practical insight into model performance in real-world scenarios.

---

## 📊 Key Business Insights

Analysis revealed several important market trends:

### 🚘 Vehicle Age Matters

Newer vehicles consistently command higher resale values.

### 🛣 Lower Kilometers Increase Value

Cars with lower mileage retain significantly higher market prices.

### ⛽ Fuel Type Influences Pricing

Diesel vehicles generally maintain stronger resale value compared to petrol alternatives.

### ⚙ Transmission Type

Automatic transmission vehicles tend to sell at premium prices.

### 👤 Ownership History

First-owner vehicles receive the highest resale valuations.

### 🏢 Dealer Listings

Dealer-listed vehicles generally have higher asking prices than privately sold vehicles.

---

## 🧰 Technologies Used

### Programming Language

* Python

### Data Analysis

* Pandas
* NumPy

### Data Visualization

* Matplotlib
* Seaborn

### Machine Learning

* Scikit-Learn
* XGBoost

### Deep Learning

* MLP Regressor (Neural Network)

### Development Environment

* Google Colab
* Jupyter Notebook

---

## 📂 Project Structure

```text
Car_Selling_Price_Prediction/
│
├── CAR SELLING PRICE PREDICTION USING MACHINE LEARNING.ipynb
├── car_selling_price_prediction.py
├── CAR DETAILS FROM CAR DEKHO.csv
└── README.md
```

### File Description

#### 📓 CAR SELLING PRICE PREDICTION USING MACHINE LEARNING.ipynb
Interactive Jupyter Notebook containing:
- Data Loading
- Exploratory Data Analysis
- Data Preprocessing
- Feature Engineering
- Model Training
- Model Evaluation
- Price Prediction

#### 🐍 car_selling_price_prediction.py
Python script version of the complete machine learning workflow.

#### 📊 CAR DETAILS FROM CAR DEKHO.csv
Dataset containing used car listings and vehicle information used for training and testing the models.

#### 📄 README.md
Project documentation and usage instructions.
---

## 🚀 Installation

Clone the repository:

```bash
git clone https://github.com/codedbydollys10/Car_Selling_Price_Prediction.git
```

Navigate to the project:

```bash
cd Car_Selling_Price_Prediction
```

Install required packages:

```bash
pip install pandas numpy matplotlib seaborn scikit-learn xgboost
```

---

## ▶️ Running the Project

1. Open the notebook in Jupyter or Google Colab.
2. Upload the dataset:

   * `CAR DETAILS FROM CAR DEKHO.csv`
3. Run all notebook cells.
4. View model comparisons and prediction results.

---

## 🌍 Real-World Applications

This project can be used by:

### Automobile Dealerships

Estimate fair resale prices for inventory.

### Online Vehicle Marketplaces

Provide automated pricing recommendations.

### Vehicle Buyers

Evaluate whether a listed vehicle is fairly priced.

### Vehicle Sellers

Determine competitive market prices before listing.

### Financial Institutions

Assess collateral value for used vehicle loans.

---

## 🔮 Future Enhancements

Potential improvements include:

* Hyperparameter Optimization
* Cross Validation
* SHAP Explainability
* Streamlit Web Application
* Real-Time Vehicle Price API
* Model Deployment using Flask/FastAPI
* Integration with Live Marketplace Data

---
## 🎥 YouTube Video Explanation

I also created a detailed YouTube video explaining the complete development process of this project.

📺 Watch here:
https://youtu.be/VobrpVYBNCE?si=lQlxnvnczvpGHlZe

## 👩‍💻 Author

### Dolly Sharma

Machine Learning & Data Science Enthusiast

GitHub: https://github.com/codedbydollys10

---

## ⭐ Support

If you found this project helpful, consider giving the repository a ⭐ and sharing your feedback.

Your support helps encourage future machine learning and data science projects.
