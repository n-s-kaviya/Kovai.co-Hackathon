# Fremont Bridge Bicycle Traffic Forecasting

Forecasts bicycle crossings on Seattle's Fremont Bridge for **1–7 December 2026**, using only the `Total` column, and compares the model with a seasonal naive baseline (same weekday last week).

## Data

Hourly counts from the Fremont Bridge bicycle counter, October 2012 to November 2026. The dataset is published on Seattle's open data portal.

## Approach

**Cleaning**
- Days with fewer than 23 valid hourly readings are treated as missing (23 allows for daylight saving time).
- 13–17 November 2026 reads zero every hour (suspected sensor outage). These days are imputed with the median of the same weekday over the previous 8 weeks, using past data only.
- The partial first day is dropped.

**Daily model:** SARIMA(2,0,1)(1,0,1,7)

**Hourly model:** hour-of-week indicators and yearly sine/cosine terms, with SARIMA(2,0,1)(1,0,1,24) on the residuals, fitted on `log1p` counts from the last two years.

## Results

| Forecast | Model MAE | Seasonal naive MAE | Evaluation |
|---|---|---|---|
| Daily | 746.9 | 823.3 | Average of 5 test weeks |
| Hourly | 30.3 | 57.0 | One week (24–30 Nov 2026) |

The daily model beats the baseline in 4 of 5 test weeks. It loses in the Thanksgiving week.

## Key patterns

![Average crossings by day of week](graph1_day_of_week.png)

![Daily crossings with 30-day rolling average](graph2_rolling_average.png)

- Weekdays are much busier than weekends.
- Traffic peaks in summer and is lowest in winter.
- The hourly forecast has two weekday peaks (about 8 am and 5 pm).

## Running it

```bash
pip install pandas numpy matplotlib statsmodels
```

Load the data with a datetime index before running the modelling code:

```python
import pandas as pd

df = pd.read_csv('your_file.csv')  # replace with your CSV path
df['Date'] = pd.to_datetime(df['Date'], format='%m/%d/%Y %I:%M:%S %p')
df = df.set_index('Date').sort_index()
```

Then run the daily section (cleaning, validation, forecast), followed by the hourly section.

## Reports

- `Task1_Insights.pdf`: data insights and missing-value treatment
- `Task2_Model_Choice.pdf`: model selection, including what did not work

## Limitations

- No weather or holiday inputs.
- The daily model has no yearly seasonal term.
- Ljung-Box tests showed leftover residual autocorrelation (checked before the final data fix).
- Daily and hourly models are fitted separately, so their totals do not match.
