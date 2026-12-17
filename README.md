# Delhi Air Quality and Weather – Exploratory Data Analysis (2024–2025)

## Project Overview

This project performs Exploratory Data Analysis (EDA) on two years of air-quality data from Delhi (2024–2025), integrated with historical weather data.

The main objective is to identify pollution patterns across different months, hours and seasons and investigate relationships between air pollutants and weather conditions.

Using Python, Pandas and Matplotlib, I performed eight different analyses to discover meaningful patterns and generate data-driven business insights.

## Project Objectives

- Analyse monthly and hourly PM2.5 variations.
- Identify seasonal pollution patterns.
- Compare PM2.5 and PM10 concentrations.
- Investigate the relationship between temperature and PM2.5.
- Analyse humidity and wind speed relationships with PM2.5.
- Explore correlations among air pollutants and weather variables.
- Generate meaningful business insights from the analysis.

## Dataset Information

| Property | Details |
|---|---|
| Location | Lodhi Road, Delhi |
| Observation Period | January 2024 – December 2025 |
| Total Records | 17,544 |
| Total Columns | 22 |
| Frequency | Hourly |
| Data Type | Air Quality + Historical Weather |

### Air Quality Variables
- PM2.5
- PM10
- NO
- NO2
- NOx
- CO
- Ozone

### Weather Variables
- Temperature
- Relative Humidity
- Wind Speed
- Wind Direction
- Precipitation

## Tools and Technologies

- Python
- Pandas
- NumPy
- Matplotlib
- Jupyter Notebook

## Exploratory Data Analysis – 8 Visualizations

| No. | Analysis | Key Finding |
|---|---|---|
| 1 | Monthly PM2.5 Trend | November recorded the highest average: 181.46 µg/m³ |
| 2 | Hourly PM2.5 Trend | 1 AM recorded the highest average: 97.15 µg/m³ |
| 3 | Seasonal PM2.5 Analysis | Post-monsoon recorded the highest average: 134.57 µg/m³ |
| 4 | PM2.5 vs PM10 | PM10 average: 166.08 µg/m³; PM2.5 average: 82.28 µg/m³ |
| 5 | Temperature vs PM2.5 | Moderate negative correlation: -0.386 |
| 6 | Humidity vs PM2.5 | Very weak positive correlation: +0.064 |
| 7 | Wind Speed vs PM2.5 | Weak negative correlation: -0.209 |
| 8 | Correlation Heatmap | PM2.5 and PM10 correlation: +0.89; NO and NOx: +0.94 |

## Major Business Insights

1. **Seasonal Pollution:** Post-monsoon and winter recorded considerably higher PM2.5 averages than the other seasons.

2. **Monthly Variation:** November showed the highest monthly PM2.5 average, highlighting the importance of monitoring late-year pollution.

3. **Hourly Variation:** Late-night and early-morning hours showed relatively higher PM2.5 concentrations.

4. **Particulate Pollution:** PM10 recorded a higher average mass concentration than PM2.5.

5. **Temperature Relationship:** Temperature showed a moderate negative relationship with PM2.5.

6. **Weather Relationships:** Relative humidity and wind speed showed very weak and weak negative/positive relationships with PM2.5, respectively.

7. **Pollutant Relationships:** PM2.5 and PM10 showed a strong positive correlation, while NO and NOx showed a very strong positive correlation.

## Key Findings

- Highest monthly PM2.5 average: 181.46 µg/m³ (November).
- Highest hourly PM2.5 average: 97.15 µg/m³ (1 AM).
- Highest seasonal PM2.5 average: 134.57 µg/m³ (Post-Monsoon).
- Strongest positive correlation identified: NO and NOx (+0.94).
- Strong correlation between PM2.5 and PM10 (+0.89).

## Repository Structure

```text
delhi-air-quality-eda/
│
├── 02_EDA_Analysis.ipynb
├── EDA_Report.md
├── delhi_air_quality_weather_cleaned.csv
└── README.md
```

*The report filename may be changed if you upload it as a PDF.*

## Data Sources

- Air-quality data: CPCB/DPCC monitoring data hosted through OpenCity, Lodhi Road, Delhi.
- Weather data: Open-Meteo Historical Weather API.

## Limitations

- Air-quality data represents one monitoring station at Lodhi Road, Delhi, and may not represent the entire city.
- Weather data represents modelled historical observations from a nearby Delhi grid location, not direct measurements from the monitoring station.
- Air-quality readings were aggregated from 15-minute intervals into hourly averages.
- Missing pollutant values were preserved rather than artificially replaced.
- Correlation indicates statistical association, not causation.
- Monthly and seasonal averages combine observations from 2024 and 2025.

## Learning Outcomes

Through this project, I gained practical experience in:

- Exploratory Data Analysis using Python and Pandas.
- Time-series analysis.
- Data visualization and interpretation.
- Seasonal and hourly trend analysis.
- Pearson correlation analysis.
- Environmental data analysis.
- Translating analytical results into business insights.

*This project was completed as part of the Week 2 Exploratory Data Analysis task during my Data Scientist Internship at SDM Technology.*