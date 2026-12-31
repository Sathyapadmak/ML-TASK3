# ⚡EV Car Price Prediction using Ridge Regression

## 📌 Overview
This project predicts the price of electric cars in India from their driving range, power and battery capacity using **Ridge Regression**.

## 🎯 Objective
- Build a regression model to predict EV car prices.
- Evaluate it using MAE, RMSE and R² score.
- Study the effect of the regularization parameter `alpha`.

## 📂 Dataset
**File:** `ev_car_India_dataset (1).csv`
**Size:** 26 rows × 6 columns, with no missing values

| Column | Description |
|---|---|
| Brand | Car manufacturer |
| Model | Car model name |
| Price | Price in ₹ lakh (target) |
| Range | Driving range in km |
| Power | Motor power |
| Battery | Battery capacity in kWh |

## 🛠️ Technologies Used
- Python
- Pandas
- NumPy
- Scikit-learn
- Jupyter Notebook

## 🔄 Workflow
1. Load the dataset.
2. Explore it with a statistical summary and brand distribution.
3. Select features (`Range`, `Power`, `Battery`) and target (`Price`).
4. Fill missing values with the median.
5. Split into 80% training and 20% testing data (`random_state=42`).
6. Scale the features using `StandardScaler`.
7. Train a Ridge Regression model (`alpha=1.0`).
8. Evaluate the model and compare actual with predicted prices.
9. Compare different `alpha` values.

## 📊 Results

| Metric | Training | Testing |
|---|---|---|
| MAE | 6.73 | 12.93 |
| RMSE | 8.00 | 13.84 |
| R² Score | 0.85 | 0.64 |

### 🔍 Actual vs Predicted Price (Test Data, ₹ lakh)

| Actual | Predicted |
|---|---|
| 21.49 | 38.58 |
| 17.29 | 31.54 |
| 15.99 | 22.06 |
| 72.50 | 51.93 |
| 3.25 | -7.39 |
| 7.99 | -0.98 |

### ⚙️ Effect of Alpha

| Alpha | Test MAE |
|---|---|
| 0.01 | 12.28 |
| 1 | 12.93 |
| 10 | 13.10 |
| 100 | 16.31 |
| 1000 | 20.66 |

## ✅ Conclusion
- The model explains about 64% of the price variation in the test data.
- Among the values tried, `alpha=0.01` gave the lowest test MAE, and the error increased as `alpha` increased.
- The gap between training and testing scores suggests some overfitting, although the test set has only 6 cars.

## ⚠️ Limitations
- The dataset is very small (26 cars).
- The model predicts negative prices for some low-priced cars.
- `alpha` was compared on the test data, so cross-validation would give a fairer choice.

## 🚀 Future Improvements
- Collect more EV data.
- Use `RidgeCV` for cross-validated `alpha` selection.
- Predict the log of price to avoid negative values.
- Add `Brand` as an encoded feature.

## ▶️ How to Run
```bash
pip install pandas numpy scikit-learn notebook
jupyter notebook ML_TASK3.ipynb
```
