# Bike-Sharing Demand Analysis & Hourly Forecasting

Exploratory data analysis, hourly demand forecasting, and an interactive Streamlit dashboard built on two years of Capital Bikeshare rental data (2011–2012).

## Data & Citations
* **Dataset:** Bike Sharing Dataset, UCI Machine Learning Repository (`ID 275`) — Capital Bikeshare, Washington, D.C. (`hour.csv`, 17,379 hourly records across 731 days).
* **Citations:**
  1. Fanaee-T, H., & Gama, J. (2014). Event labeling combining ensemble detectors and background knowledge. *Progress in Artificial Intelligence*, 2(2–3), 113–127. UCI Machine Learning Repository (ID 275): https://doi.org/10.24432/C5W894
  2. Capital Bikeshare. (2012). *Capital Bikeshare System Data (2011–2012 Trip History, Washington, D.C.)*. District Department of Transportation (DDOT). https://capitalbikeshare.com/system-data
  3. Gebhart, K., & Noland, R. B. (2014). The impact of weather conditions on bikeshare trips in Washington, DC. *Transportation*, 41(6), 1205–1225. https://doi.org/10.1007/s11116-014-9540-7

## Project Structure
```text
bike-demand/
├── data/
│   ├── hour.csv
│   ├── day.csv
│   └── bikes_clean.csv
├── notebooks/
│   └── bike_analysis.ipynb
├── app.py
├── bike_model.joblib
├── requirements.txt
├── report.pdf
└── README.md