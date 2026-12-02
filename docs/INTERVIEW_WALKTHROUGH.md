# Interview walkthrough: Ride Demand Prediction

## 30-second pitch
"I built a model that predicts how many taxi pickups will happen in each NYC zone every hour. I used about 3 million trips from January 2023, found the peak hours and busiest zones, and trained Gradient Boosting. It had a 9.3 pickups-per-hour error on a held-out week, better than the 'same hour last week' baseline at 10.8. A ride-sharing company can use it to place drivers before the rush."

## Step by step (say it in this order)
1. **Problem:** taxis waste time in the wrong place, customers wait. Forecast demand per zone and hour.
2. **Data:** NYC TLC yellow taxi trips, Jan 2023, public data. Each row is a trip with pickup time and pickup zone.
3. **Cleaning:** kept January only, removed trips with zero distance or fare.
4. **Target:** I counted pickups per zone per hour for the 60 busiest zones. Hours with no trips became 0.
5. **EDA:** weekday peak at 5-7 PM, weekend demand stays high after midnight, JFK and Upper East Side are the top zones.
6. **Features:** zone, hour, day of week, weekend flag, and demand 1 hour, 1 day and 1 week ago.
7. **Split:** by time, train on first 24 days, test on last 7. Random split would leak the future.
8. **Models:** baseline, Ridge, Gradient Boosting. Gradient Boosting was best (MAE 9.32, R2 0.964).
9. **Insight:** last-hour demand matters most, then same hour last week.
10. **Limits:** one month, no weather or events. Next step is adding them.

## Likely questions and short answers
- **Why time-based split?** Because in real life we predict the future from the past. A random split lets the model see future hours.
- **What is MAE?** Average absolute difference between predicted and real pickups per hour. Lower is better.
- **Why Gradient Boosting?** It handles non-linear patterns (rush hours) and zone differences better than a straight line.
- **What is data leakage?** Using information from the future. My lag features only use earlier hours.
- **Why a baseline?** To prove the model adds value. Mine beat 'same hour last week'.
- **Why top 60 zones only?** Small zones have mostly zero pickups, which adds noise. Next step would be handling them separately.
- **How would you improve it?** Weather, holidays, events, more months, multi-hour forecasts, and tune the model.
- **Where would it be used?** Driver dispatch, surge pricing, and shift planning.
- **Tools used:** Python, pandas, scikit-learn, matplotlib, seaborn, Jupyter.

## Be honest about
It uses public NYC data for one month, built as a learning and portfolio project. Do not claim it is deployed or used by a real company.

## Practice
Open the notebook, run all cells, and be ready to explain each chart in one sentence.
