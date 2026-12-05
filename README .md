# Car Price Prediction

<!-- ## 🚀 Live Demo

Try the deployed Car Price Prediction application:

🔗 [Car Price Prediction – Live App](PUT-YOUR-STREAMLIT-LINK-HERE)

(Uncomment this section after deploying the app, for example on Streamlit Community Cloud.) -->

## Project Overview

This project predicts the price of a used car from its specifications using a tuned **XGBoost** regression model.

The full workflow is covered: data cleaning, feature engineering, exploratory analysis, model comparison with cross-validation, hyperparameter tuning, error analysis, feature importance, and deployment in an interactive **Streamlit** application.

## Business Problem

Pricing a used car is difficult: the price depends on the brand, age, mileage, engine, and many other factors at the same time.

This project gives buyers, sellers, and dealers a data-driven price estimate that can be used as a starting point for negotiation.

## Dataset

The dataset contains used-car listings with their specifications and prices.

- Source: Kaggle – Car Price Prediction Challenge
- Rows: 19,237 (17,900+ after cleaning)
- Target Variable: `Price`
- Features used: 17

| Type | Features |
|---|---|
| Categorical | Manufacturer, Model, Category, Fuel type, Gear box type, Drive wheels, Doors, Wheel, Leather interior |
| Numerical | Levy, Engine volume, Mileage, Cylinders, Airbags |
| Engineered | Age, Mileage_per_year, Turbo |

## Data Preparation

- Removed 313 duplicate rows.
- Removed price outliers in both directions: 888 rows priced at ≤ 300$ (invalid or placeholder prices) and 58 rows priced at ≥ 120,000$ (946 rows in total, about 5.0%).
- Removed 69 rows with mileage above 1,000,000 km (data-entry errors) and 33 rows with 1 cylinder.
- Removed the rare `Hydrogen` fuel type.
- Replaced the `-` values in `Levy` with the median.
- Grouped rare Manufacturer and Model values (frequency ≤ 5) and rare Categories into `OTHER`.
- Engineered `Age` (2026 − production year), `Mileage_per_year`, and `Turbo` (extracted from the engine volume).
- Dropped `ID` and `Color`.

## Technologies & Libraries

- Python
- Pandas
- NumPy
- Scikit-learn
- XGBoost
- CatBoost
- SHAP
- Matplotlib
- Seaborn
- Plotly
- Streamlit
- Joblib

## Machine Learning Model

All preprocessing lives inside a single scikit-learn `Pipeline`, so the exact same steps are applied during cross-validation, tuning, and deployment (no data leakage from scaling or encoding):

| Step | Columns |
|---|---|
| `StandardScaler` | Numerical features |
| `OrdinalEncoder` | Manufacturer, Model |
| `OneHotEncoder` | Category, Fuel type, Gear box type, Drive wheels, Doors, Leather interior, Wheel |

**Model selection**

1. Five baseline models were compared with 5-fold cross-validation: Linear Regression, Decision Tree, Random Forest, XGBoost, and CatBoost.
2. Random Forest, XGBoost, and CatBoost were tuned with `RandomizedSearchCV` using the same settings for all three (`n_iter=8`, `cv=3`, scoring = R²).
3. The model was selected using the **cross-validation R² only**. The test set was used once, for the final report.

| Model | CV R² (tuned) |
|---|---|
| 🥇 XGBoost | 0.7786 |
| 🥈 CatBoost | 0.7711 |
| 🥉 Random Forest | 0.7609 |

**Final model: XGBoost** (`n_estimators=400`, `max_depth=9`, `learning_rate=0.05`, `subsample=0.8`, `colsample_bytree=0.6`)

| Metric | Test set |
|---|---|
| R² | 0.8165 |
| MAE | ≈ 3,722 $ |
| RMSE | ≈ 6,709 $ |

The error analysis shows that the residual spread grows for higher-priced cars, so the model is less reliable for expensive vehicles.

## Application Features

### Car Price Prediction

- Select the manufacturer, model, category, fuel type, gear box, drive wheels, doors, wheel side, and interior
- Enter the production year, mileage, engine volume, cylinders, airbags, and levy
- Instant price estimate with the model's typical error shown next to it
- Dropdown options are read from the trained pipeline, so only values the model knows can be selected

## Project Structure

```
car-price-prediction/
│
├── app.py
├── car_for_m.ipynb
├── car_price_pipeline.pkl
├── car_price_prediction.csv
├── requirements.txt
├── .gitignore
└── README.md
```

## How to Run Locally

1. Clone the repository.
2. Install the required libraries:

```
pip install -r requirements.txt
```

3. Run the Streamlit application:

```
streamlit run app.py
```

> The saved pipeline depends on the library versions in `requirements.txt` (especially `scikit-learn` and `xgboost`). Install the same versions to avoid loading errors.

## Limitations

- The model was trained on production years **1990–2020** and prices between **300$ and 120,000$**. Predictions outside these ranges are not reliable.
- The typical error is about **±3,700 $**, and it is larger for expensive cars.
- `Age` is calculated relative to the year 2026.
- The dataset is a snapshot of one market, so the estimate may not match other regions or current prices.

## Disclaimer

This project is intended for educational and analytical purposes. Its predictions are estimates and should not be used as the sole basis for buying, selling, or valuing a vehicle.
