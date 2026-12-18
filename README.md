**Sales Forecasting and Inventory Analysis**
<br>
This mini project explores retail sales patterns using the Rossmann Store Sales Dataset. Machine learning models were used to predict daily sales and explores how forecasting can support basic inventory planning. 

**Dataset:**
<br>
The project used the Rossmann Store Sales Dataset, consisting of train.csv, test.csv, store.csv.
Data available at: https://www.kaggle.com/c/rossmann-store-sales

**Models:**
<br>
Regression models explored were - Linear Regression, Random Forest Regressor and XGBoost Regressor. Model performance was compared using:
<br>
Root Mean Squared Error (RMSE)
Mean Absolute Error (MAE)
Mean Absolute Percentage Error (MAPE)

| Model | RMSE | MAE | MAPE |
|---|---|---|---|
| Linear Regression | 2532.94 | 1622.38 | 30.41 |
| Random Forest | 2137.53 | 1377.39 | 25.74 |
| XGBoost | 1335.87 | 832.35 | 15.05 |

XGBoost was selected as the final model based on these metrics. 

**Inventory Planning:**
The analysis explores:
<br>
Holding costs and stockout costs
Safety stock calculations
Various service-level scenarios (90%, 95%, 99%) and respective inventory requirements along with cost comparisons.

**Prerequisites:**
<br>
This was built using Python 3.13.5, with the following versions of the libraries:
NumPy (2.2.6)<br>
Matplotlib (3.10.0)<br>
Seaborn (1.16.1)<br>
Pandas (1.10.1)<br>
Scikit-learn (0.2.12)<br>

