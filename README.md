# Weather Data Analysis

Analysis of six years of daily weather data (2018 to 2023) using **Pandas, NumPy and Matplotlib**.

> **Note:** The dataset is AI-generated for practice, so the results apply only to this dataset. The code was written with the help of AI.

**Colab notebook:** _paste your Colab link here_

---

## Aim
To analyze daily weather data and find trends, seasonal patterns and extreme weather days.

## Problem
Raw weather data cannot be understood by just looking at it. It has missing values, the date is stored as text, and there are 2,191 rows to go through. The data needs to be cleaned, summarized and plotted to see how temperature, humidity and rainfall change across months and seasons, and which days are extreme.

## Dataset
| Item | Details |
|---|---|
| File | `weather.csv` |
| Period | 1 Jan 2018 to 31 Dec 2023 |
| Rows | 2,191 (one per day) |
| Columns | `date`, `temperature` (°C), `humidity` (%), `precipitation` (mm) |
| Missing values | 43 in each of temperature, humidity and precipitation |

## Steps
1. **Load and inspect:** read the CSV, check the first rows, data types and missing values.
2. **Data cleaning:**
   - Converted `date` to datetime.
   - Filled missing temperature and humidity with interpolation (they change gradually day to day).
   - Filled missing precipitation with 0 (no rain recorded).
3. **Descriptive statistics (NumPy):** mean, median and standard deviation of temperature, humidity and precipitation.
4. **Monthly and seasonal analysis (Pandas groupby):** average values by month and by season (Winter, Summer, Monsoon, Post-Monsoon).
5. **Visualizations (Matplotlib):** line plots, bar plot and histogram.
6. **Extreme weather (NumPy):** used percentiles to find extreme hot, cold and heavy rain days.

## Key results
| Measure | Result |
|---|---|
| Average temperature | 28.31 °C (median 28.2 °C) |
| Hottest month | July (34.26 °C) |
| Coolest month | January (22.50 °C) |
| Hottest season | Monsoon (33.08 °C) |
| Monsoon humidity | about 80% (about 55% in other seasons) |
| Wettest month | August (19.13 mm per day) |
| Median daily precipitation | 0 mm (most days are dry) |
| Yearly average temperature | 28.08 °C (2018) to 28.57 °C (2023) |

**Extreme days** (relative to this dataset, top and bottom 5%):

| Type | Limit | Number of days |
|---|---|---|
| Extreme hot | 35.4 °C or above | 111 |
| Extreme cold | 21.3 °C or below | 112 |
| Heavy rain | 61.8 mm or above | 27 |

## Outcome
- The data was cleaned: all missing values were filled and the date was converted to datetime.
- Temperature, humidity and rainfall follow a clear seasonal pattern.
- The Monsoon (June to September) is the hottest, most humid and wettest season.
- Most rain falls in the Monsoon, and August is the wettest month.
- Extreme hot days increased from 13 in 2019 to 25 in 2023, while heavy rain days dropped from 11 in 2018 to 1 in 2023.

## Charts

**Average temperature per year**

![Yearly temperature](images/1_yearly_temperature.png)

**Average temperature per month**

![Monthly temperature](images/2_monthly_temperature.png)

**Average daily precipitation by month**

![Precipitation by month](images/3_precipitation_by_month.png)

**Distribution of daily temperature** (two peaks, one for cooler months and one for warmer months)

![Temperature histogram](images/4_temperature_histogram.png)

**Extreme temperature days**

![Extreme days](images/5_extreme_days.png)

## Limitations
- The dataset is synthetic, not real weather data.
- The rise in yearly average temperature (about 0.5 °C) is too small to call a real trend.
- "Extreme" days are defined by percentiles, so they are relative to this dataset and not a fixed standard.

## Project files
```
weather-data-analysis/
├── Weather_Analysis_Simple.ipynb   # main notebook
├── weather.csv                     # dataset
├── requirements.txt                # libraries needed
├── images/                         # charts used in this README
└── README.md
```

## How to run
**On Google Colab**
1. Upload `Weather_Analysis_Simple.ipynb` to Colab.
2. Upload `weather.csv` using the Files icon on the left.
3. Click **Runtime → Run all**.

**On your computer**
```
pip install -r requirements.txt
jupyter notebook
```
Open the notebook and run all cells. Keep `weather.csv` in the same folder.

## Tools used
Python, Pandas, NumPy, Matplotlib, Google Colab
