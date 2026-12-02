# Ride Demand Prediction for Taxis and Ride-Sharing

Predicting how many taxi rides will be requested in each city zone every hour, to find **peak hours** and **high-demand locations**. Drivers can then be in the right place before the rush, which reduces customer wait time.

![Dashboard](images/dashboard.png)

## Problem
Ride-sharing and taxi companies lose rides when drivers are in the wrong place. If we can forecast demand per zone and hour, we can guide drivers and cut waiting time.

## Data
- NYC TLC Yellow Taxi trip records, **January 2023** (about 3 million trips): <https://www.nyc.gov/site/tlc/about/tlc-trip-record-data.page>
- Official taxi zone lookup table (zone and borough names).
- The notebook downloads both files automatically. A ready hourly demand table for the 60 busiest zones is in `data/hourly_demand_top60_zones.csv`.

## Approach
1. **Clean** the trips (valid dates, positive distance and fare).
2. **Aggregate** to demand = pickups per zone per hour (60 busiest zones, zero-filled).
3. **EDA:** hour-of-day curves, day x hour heatmap, top zones, daily trend by borough.
4. **Features:** zone, hour (sin/cos), day of week, weekend flag, and demand 1 hour, 24 hours and 168 hours earlier (past only, no leakage).
5. **Models:** baseline (same hour last week), Ridge Regression, Gradient Boosting.
6. **Evaluation:** time-based split. Train on Jan 1-24, test on the last 7 days (Jan 25-31).

## Results (test week)
| Model | MAE (pickups/hour) | RMSE | R2 |
|---|---|---|---|
| Baseline (same hour last week) | 10.80 | 19.00 | 0.949 |
| Ridge Regression | 11.07 | 18.30 | 0.953 |
| **Gradient Boosting** | **9.32** | **16.07** | **0.964** |

Gradient Boosting beats the baseline by about 14% on MAE.

**Insights**
- Weekday demand peaks around 5-7 PM and is lowest around 3-5 AM. Weekends peak later and stay busy after midnight.
- Busiest pickup zones: JFK Airport, Upper East Side South and North, Midtown Center, Penn Station.
- The most useful signals are demand in the last hour and the same hour last week.

## Run it
```bash
pip install -r requirements.txt
jupyter notebook ride_demand_prediction.ipynb
```

## Project structure
```
ride_demand_prediction.ipynb   main notebook (code, charts, results)
images/                        all charts and dashboard.png
results/                       model comparison and top zones by time of day
data/                          hourly demand table (raw trips download automatically)
docs/INTERVIEW_WALKTHROUGH.md  how to explain this project
```

## Limitations and next steps
One month of data, one city, no weather, holidays or events. Next: add weather and holiday features, use several months, forecast several hours ahead, and try a dashboard in Power BI using `data/hourly_demand_top60_zones.csv`.
