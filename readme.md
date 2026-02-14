# 🚗 Automobile Price Prediction

This project predicts automobile prices using structured tabular data.

The dataset includes features such as make, body style, engine size, horsepower, and mileage. The target variable is the car price.

---

## 🔧 Preprocessing

- Removed missing target values
- Filled missing categorical values (mode)
- Filled missing numerical values (mean)
- One-hot encoded categorical features
- Standardized numerical features
- Train/test split (80/20)

Final feature size: 32 features

---

## 🤖 Models Compared

- **Linear Regression (Scikit-learn)**
- **Deep Neural Network (PyTorch)**
- **Deep Neural Network (TensorFlow / Keras)**

Evaluation metric: Mean Squared Error (MSE)

Linear Regression and the PyTorch model achieved similar performance, while the Keras configuration underperformed in this setup.

---

## 🛠 Tools

Python, Pandas, NumPy, Scikit-learn, PyTorch, TensorFlow/Keras
