# House Price Prediction Model

An end-to-end Machine Learning project to predict residential house prices using the Ames Housing dataset. This project evaluates multiple regression algorithms to identify the best performing model.

---

## 📊 Project Overview
The goal of this project is to build a regression model that accurately estimates house sales prices based on property features like living area, configuration, and age.

### Project Steps Implemented:
1. **Data Cleaning:** Imputed missing values with column medians and handled statistical outliers using the Interquartile Range (IQR) method.
2. **Feature Engineering:** Calculated the structural age of houses (`HouseAge = 2026 - YearBuilt`) to optimize trend analysis.
3. **Model Exploration:** Trained and compared **Linear Regression**, **Ridge Regression**, and **Random Forest Regressor** models.
4. **Performance Evaluation:** Measured performance metrics across Mean Absolute Error (MAE), Root Mean Squared Error (RMSE), and $R^2$ Score.
5. **Feature Importance:** Isolated and plotted structural impact features using Random Forest weights.

---

## 🛠️ Tools & Libraries Used
*   **Language:** Python 3.x
*   **Data Manipulation:** Pandas, NumPy
*   **Machine Learning:** Scikit-learn
*   **Visualization:** Matplotlib, Seaborn

---

## 🚀 How to Run the Project

1. **Clone the Repository:**
   ```bash
   git clone <your-github-repo-link>
   cd house-price-prediction
   ```

2. **Install Required Dependencies:**
   ```bash
   pip install -r requirements.txt
   ```

3. **Execute the Notebook:**
   Open Jupyter Notebook or VS Code and run all cells in `notebooks/exploration_model.ipynb`.

---

## 📈 Results Summary
The implementation evaluates and outputs a performance comparison table directly within the notebook interface, comparing predictive baseline regressions against non-linear ensemble random forests.

---

## 👤 Author
*   **Name:** MYLA DIVYA SAI SRI
*   **Role:** AI & ML Student
