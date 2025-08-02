# Ford-Car-Price-Prediction-using-Linear-Regressio

# 🚗 Ford Car Price Prediction using Linear Regression

This project uses machine learning techniques to predict the prices of used Ford cars based on features like year, mileage, fuel type, engine size, and more. It explores two different encoding strategies and evaluates the performance using R² and Adjusted R² scores.

---

## 📊 Project Highlights

- 🔍 Exploratory Data Analysis (EDA)
- 🔄 Data Preprocessing & Feature Engineering
- 🧠 Machine Learning with Linear Regression
- 🧪 Model Evaluation using R² and Adjusted R²
- 🆚 Comparison between One-Hot and Label Encoding

---

## 🛠️ Tech Stack

- **Languages:** Python
- **Libraries:** 
  - `Pandas`, `NumPy` — Data manipulation
  - `Matplotlib`, `Seaborn` — Visualization
  - `scikit-learn` — Machine Learning models and preprocessing

---

## 🧬 Dataset

The dataset `ford.csv` contains various attributes of used Ford cars such as:

- `model`
- `year`
- `price`
- `mileage`
- `transmission`
- `fuelType`
- `tax`
- `mpg`
- `engineSize`

---

## 📈 Model Pipeline

1. **Data Cleaning** – Handling missing values and ensuring data quality.
2. **EDA** – Histograms, heatmaps, scatter plots, and box plots for insights.
3. **Encoding** – One-hot encoding vs Label encoding.
4. **Feature Scaling** – Using `StandardScaler` for normalization.
5. **Model Training** – Applied Linear Regression.
6. **Performance Metrics**:
   - R² Score (One-Hot): `0.8397`
   - Adjusted R²: `0.8387`
   - R² Score (Label Encoding): `0.7310`

---

## 📚 Learnings

- The influence of categorical encoding on model performance
- Importance of feature scaling in regression tasks
- How EDA reveals meaningful patterns in price prediction

---

## 📌 Future Improvements

- Try advanced regression models like Ridge, Lasso, or XGBoost
- Perform cross-validation and hyperparameter tuning
- Deploy the model via a web app using Flask or Streamlit

---

## 📎 References

- [scikit-learn LinearRegression](https://scikit-learn.org/1.7/modules/generated/sklearn.linear_model.LinearRegression.html)

---

## 🙋‍♂️ Author

**Rohit kumar Jain**  
*Final Year Student | Python & Data Science Enthusiast*

---

⭐ *If you found this project helpful, feel free to give it a star!*
