# Bike-Sharing Demand Analysis & Hourly Forecasting

Exploratory data analysis, hourly demand forecasting, and an interactive Streamlit dashboard built on two years of Capital Bikeshare rental data (2011–2012).

## Data & Citations

- **Dataset:** Bike Sharing Dataset, UCI Machine Learning Repository (`ID 275`) — Capital Bikeshare, Washington, D.C. (`hour.csv`, 17,379 hourly records across 731 days).
- **Citations:**
  1. Fanaee-T, H., & Gama, J. (2014). Event labeling combining ensemble detectors and background knowledge. *Progress in Artificial Intelligence*, 2(2–3), 113–127. UCI Machine Learning Repository (ID 275): https://doi.org/10.24432/C5W894
  2. Capital Bikeshare. (2012). *Capital Bikeshare System Data (2011–2012 Trip History, Washington, D.C.)*. District Department of Transportation (DDOT). https://capitalbikeshare.com/system-data
  3. Gebhart, K., & Noland, R. B. (2014). The impact of weather conditions on bikeshare trips in Washington, DC. *Transportation*, 41(6), 1205–1225. https://doi.org/10.1007/s11116-014-9540-7

## Project Structure

    Bike_Sharing_6hr_Starter/
    ├── data/
    │   ├── hour.csv
    │   ├── day.csv
    │   └── bikes_clean.csv
    ├── notebooks/
    │   └── bike_analysis.ipynb
    ├── app.py
    ├── bike_model.joblib
    ├── requirements.txt
    ├── dashboard.pdf
    ├── Bike-Sharing Demand Analysis & Hourly Forecasting.pptx
    └── README.md

## How to run

    pip install -r requirements.txt
    jupyter notebook notebooks/bike_analysis.ipynb
    streamlit run app.py

## Results

Chronological holdout evaluation (**Sep–Dec 2012**, 2,888 hrs) trained on **Jan 2011–Aug 2012** (14,491 hrs):

| Model | MAE | RMSE | R2 |
| :--- | :---: | :---: | :---: |
| Baseline (`hr` × `workingday`) | 94.78 | 138.53 | 0.59 |
| Linear Regression | 97.25 | 132.31 | 0.63 |
| **Random Forest (160 trees)** | **48.06** | **73.50** | **0.89** |

## Key findings

- **Growth:** **3,292,679** total rides (mean **4,504/day**), surging **64.9%** from 2011 to 2012.
- **Demand regimes:** Working days peak at **8:00 AM** and **5:00 PM** (driven by **registered** riders, 81.2% share); weekends peak **12:00–4:00 PM** (led by **casual** riders, 18.8% share).
- **Weather:** Clear hours average **204.9 rides/hr** vs. **175.2** in mist/cloudy and **111.6** in light rain/snow; warmer temperatures strongly boost demand (r = 0.40).
- **Forecasting:** Random Forest cuts test MAE by **49.3%** vs. baseline (48.06 vs. 94.78; R² = 0.89), led by `hr`, `temp_c`, `yr`, and `workingday`.

## Recommendations

- **Pre-peak rebalancing:** Reposition bikes to commuter hubs before **7:30 AM** and **4:30 PM** on working days, and to leisure/park corridors before **11:30 AM** on weekends.
- **Off-peak maintenance:** Schedule dock and fleet servicing during **1:00–4:00 AM** and rainy windows to avoid peak capacity loss.
- **Targeted conversions:** Promote annual memberships to weekend/summer casual riders and integrate live weather + holiday-bridge flags into dispatch forecasts.

## Limitations

- **Historical & single-city scope:** Reflects 2011–2012 Washington, D.C. data only; patterns may not generalize directly to other cities or e-bike fleets.
- **Missing timestamps:** **165 expected hours** are absent due to severe weather outages (e.g., Hurricane Sandy on Oct 29, 2012).
- **Rare storm & holiday anomalies:** Heavy storm hours (`weathersit = 4`, n = 3) are too rare for reliable inference, and unflagged holiday-adjacent workdays (Black Friday, Dec 24–26) produce the largest forecast errors.
