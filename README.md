# 🏠 House Price Prediction — Linear Regression

A machine learning project that predicts residential house sale prices using Linear Regression, built as part of the **SkillCraft Technology ML Internship (Task 1)**.

---

## 📌 Project Overview

The goal is to build a regression model that accurately predicts the sale price of a house based on its physical and structural features. The project covers the full ML pipeline — from data loading and EDA to model training, evaluation, and saving.

---

## 📂 Dataset

- **Source:** [Kaggle — House Prices: Advanced Regression Techniques](https://www.kaggle.com/competitions/house-prices-advanced-regression-techniques)
- **Training samples:** 1,460 rows × 81 columns
- **Target variable:** `SalePrice`

---

## 🔢 Features Used

| Feature | Description |
|---|---|
| `GrLivArea` | Above ground living area (sq ft) |
| `TotalBsmtSF` | Total basement area (sq ft) |
| `GarageArea` | Garage size (sq ft) |
| `OverallQual` | Overall material and finish quality (1–10) |
| `YearBuilt` | Original construction year |
| `FullBath` | Number of full bathrooms |
| `BedroomAbvGr` | Number of bedrooms above ground |

---

## 🔄 Workflow

1. **Import Libraries** — pandas, numpy, matplotlib, seaborn, scikit-learn
2. **Load Dataset** — read `train.csv` into a DataFrame
3. **Dataset Shape & Info** — inspect dimensions and data types
4. **Statistical Summary** — descriptive statistics
5. **Check for Missing Values** — identify and handle nulls
6. **Exploratory Data Analysis (EDA)**
   - Distribution of House Prices
   - Correlation Heatmap
   - Living Area vs Sale Price
   - Bedrooms vs Sale Price
   - Full Bathrooms vs Sale Price
7. **Feature Selection** — select 7 key numeric features
8. **Train/Test Split** — 80% train, 20% test
9. **Train Model** — `LinearRegression` from scikit-learn
10. **Evaluate Model** — MAE, RMSE, R²
11. **Visualize Results** — Actual vs Predicted, Residual Plot
12. **Save Model** — export with `joblib`

---

## 🛠️ Technologies

![Python](https://img.shields.io/badge/Python-3.11-blue?logo=python)
![Pandas](https://img.shields.io/badge/Pandas-2.x-150458?logo=pandas)
![Scikit-Learn](https://img.shields.io/badge/Scikit--Learn-1.x-F7931E?logo=scikit-learn)
![Matplotlib](https://img.shields.io/badge/Matplotlib-3.x-11557c)
![Seaborn](https://img.shields.io/badge/Seaborn-0.13-4c72b0)

---

## 📊 Results

| Metric | Value |
|---|---|
| MAE | ~$22,000 |
| MSE | ~$1.2B |
| RMSE | ~$34,000 |
| R² | ~0.77 |

> Results are approximate. Run the notebook to get exact values on your machine.

---

## 🗂️ Repository Structure

```
SCT_ML_1/
│
├── data/
│   ├── train.csv               # Training data
│   ├── test.csv                # Test data
│   └── data_description.txt    # Column descriptions
│
├── notebooks/
│   └── House_Price_Prediction.ipynb   # Main notebook
│
├── models/
│   └── linear_regression.pkl   # Saved trained model
│
├── images/
│   ├── price_distribution.png
│   ├── correlation_heatmap.png
│   ├── scatter_area_price.png
│   ├── actual_vs_predicted.png
│   └── residual_plot.png
│
├── app.py                      # (Optional) Streamlit app
├── requirements.txt            # Dependencies
└── README.md
```

---

## 🚀 Getting Started

```bash
# Clone the repository
git clone https://github.com/your-username/SCT_ML_1.git
cd SCT_ML_1

# Install dependencies
pip install -r requirements.txt

# Open the notebook
jupyter notebook notebooks/House_Price_Prediction.ipynb
```

---

## 🔮 Future Improvements

- Handle missing values more carefully (imputation strategies per column)
- Apply log transformation to `SalePrice` to reduce skewness
- Try advanced models: Ridge, Lasso, Random Forest, XGBoost
- Add feature engineering (e.g., `TotalSF = GrLivArea + TotalBsmtSF`)
- Hyperparameter tuning with `GridSearchCV`
- Deploy as a web app using Streamlit

---

## 👤 Author

**Manish** — SkillCraft Technology ML Internship, Task 1

---

## 📄 License

This project is open source and available under the [MIT License](LICENSE).
