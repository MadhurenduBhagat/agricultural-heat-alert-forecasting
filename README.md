# Weather-Based Temperature Forecasting for Agricultural Heat Alerts

Predicts tomorrow's maximum temperature for **Ludhiana, Punjab** with machine learning, then turns the forecast into a simple heat-alert level for farmers.

Class project for B.Tech CSE (AI & ML) at University of Petroleum and Energy Studies (UPES), built by a team of two.

![Actual vs predicted maximum temperature on the test period](images/actual_vs_predicted.png)

## What it does

1. Loads 26 years of daily weather data (1 Jan 2000 to 31 Dec 2025, 9,497 days).
2. Cleans the data and explores it with charts and correlation analysis.
3. Builds forecasting features from past weather.
4. Trains and compares three regression models.
5. Converts the best model's forecast into a heat-alert level.

## Data

Daily weather from [Open-Meteo](https://open-meteo.com/) for Ludhiana, Punjab, saved as `weather_data_daily.csv`:

| Column | Meaning |
| --- | --- |
| `temperature_2m_max` | Maximum temperature (°C) |
| `temperature_2m_min` | Minimum temperature (°C) |
| `apparent_temperature_mean` | Mean "feels like" temperature (°C) |
| `precipitation_sum` | Rainfall (mm) |
| `wind_speed_10m_max` | Maximum wind speed (km/h) |
| `shortwave_radiation_sum` | Solar radiation (MJ/m²) |
| `et0_fao_evapotranspiration` | Reference evapotranspiration (mm) |

Weather data by Open-Meteo.com, licensed under CC BY 4.0.

## Method

- **Cleaning:** removed duplicates, filled short gaps (up to 5 days), checked outliers with the IQR method. Extreme heat days were kept because they matter for heat alerts.
- **Features (23):** today's 7 weather readings, plus previous-day temperature and rain (lags of 1, 2, 3 and 7 days), 7- and 14-day rolling averages, 7-day rainfall total, day-of-year as sine/cosine, and season.
- **Split:** first 80% of dates for training (7,586 days), last 20% for testing (1,897 days), kept in time order so the model never sees the future.
- **Diagnostics:** residual plots, Q-Q plot, Durbin-Watson test (2.14) and VIF for multicollinearity.

## Results (test set)

| Model | MAE (°C) | RMSE (°C) | R² |
| --- | --- | --- | --- |
| Linear Regression | 1.15 | 1.63 | 0.950 |
| **Polynomial Regression (degree 2, Ridge)** | 1.19 | **1.60** | **0.952** |
| Support Vector Regression (RBF) | 1.16 | 1.63 | 0.950 |

Polynomial Regression with Ridge was picked as the best model because it has the lowest RMSE.

## Heat-alert levels

| Predicted max temperature | Alert |
| --- | --- |
| Below 35 °C | Normal |
| 35 °C to below 40 °C | Heat caution |
| 40 °C and above | High heat alert |

These thresholds are for this academic project only. They are not official or crop-specific warnings.

## How to run

```bash
pip install -r requirements.txt
jupyter notebook Weather_Forecasting_Agricultural_Heat_Alerts.ipynb
```

Keep `weather_data_daily.csv` in the same folder as the notebook.

## Limitations

The model uses weather data only. It does not consider crop type, growth stage or soil moisture, so the alert is a general monitoring aid, not a farming recommendation.

## Tech stack

Python, Pandas, NumPy, Matplotlib, scikit-learn, statsmodels, SciPy, Jupyter Notebook
