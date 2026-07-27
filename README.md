# 🏡 Predicting Airbnb Property Availability Using Linear Regression and Random Forest Regression

A machine learning project that predicts Airbnb property availability using **Linear Regression** and **Random Forest Regression**. The project explores how different property features influence availability and compares the performance of two regression models.

---

## 📖 Overview

This project applies machine learning techniques to predict the availability of Airbnb listings based on property characteristics such as location, price, room type, minimum nights, number of reviews, and other listing features.

The objective was to compare the performance of a simple statistical model (Linear Regression) with a more advanced ensemble learning model (Random Forest Regression) to determine which provides more accurate predictions.

---

## 🎯 Objectives

- Predict Airbnb property availability.
- Explore relationships between property features and availability.
- Compare Linear Regression and Random Forest Regression.
- Evaluate model performance using common regression metrics.
- Gain insights into the most important features affecting availability.

---

## 📊 Dataset

The project uses an Airbnb listings dataset containing property information such as:

- Property ID
- Neighbourhood
- Room Type
- Price
- Minimum Nights
- Number of Reviews
- Reviews Per Month
- Host Listing Count
- Availability (Target Variable)

---

## 🛠 Technologies Used

### Programming Language

- Python

### Libraries

- Pandas
- NumPy
- Scikit-learn
- Matplotlib
- Seaborn

### Development Environment

- Jupyter Notebook
- Visual Studio Code

---

## ⚙️ Machine Learning Models

### Linear Regression

A baseline regression model used to identify linear relationships between the input features and Airbnb availability.

### Random Forest Regression

An ensemble learning algorithm that builds multiple decision trees and combines their predictions to improve accuracy and reduce overfitting.

---

## 📈 Model Evaluation

The models were evaluated using regression performance metrics, including:

- Mean Absolute Error (MAE)
- Mean Squared Error (MSE)
- Root Mean Squared Error (RMSE)
- R² Score

The results were compared to determine which model produced the most accurate predictions.

---

## 📂 Project Structure

```
Predicting-Airbnb-Availability/
│
├── data/
│   └── airbnb_dataset.csv
│
├── notebooks/
│   └── airbnb_prediction.ipynb
│
├── images/
│
├── README.md
└── requirements.txt
```

---

## 🚀 Installation

Clone the repository:

```bash
git clone https://github.com/yourusername/airbnb-availability-prediction.git
```

Navigate into the project:

```bash
cd airbnb-availability-prediction
```

Install the required libraries:

```bash
pip install -r requirements.txt
```

Run the notebook:

```bash
jupyter notebook
```

---

## 📊 Results

The project compares the prediction accuracy of Linear Regression and Random Forest Regression.

Random Forest Regression generally produced better predictive performance by capturing complex, non-linear relationships within the data, while Linear Regression served as a useful baseline model.

---

## 📸 Visualisations

The project includes visualisations such as:

- Correlation Heatmap
- Feature Importance
- Predicted vs Actual Values
- Residual Plots
- Model Performance Comparison

---

## 💡 Skills Demonstrated

- Data Cleaning
- Exploratory Data Analysis (EDA)
- Feature Engineering
- Regression Analysis
- Model Evaluation
- Machine Learning
- Data Visualisation
- Python Programming

---

## 🔮 Future Improvements

- Hyperparameter tuning using GridSearchCV
- Cross-validation
- XGBoost Regression
- LightGBM
- Feature selection techniques
- Model deployment using Flask or Streamlit

---

## 👨‍💻 Author

**Shukran Awan**

Computer Science Graduate

Interested in Machine Learning, Artificial Intelligence, Data Science, and Software Development.

GitHub: https://github.com/Shukranawan1a

---

## 📄 License

This project is for educational and portfolio purposes.
