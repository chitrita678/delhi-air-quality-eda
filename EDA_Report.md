# Exploratory Data Analysis (EDA) Report

## Delhi Air Quality and Weather Analysis (2024–2025)

**Internship:** Data Scientist Intern
**Organization:** SDM Technology
**Prepared by:** Chitrita R
**Tools Used:** Python, Pandas, NumPy, Matplotlib, Jupyter Notebook

---

## 1. Project Overview

This project explores air pollution patterns in Delhi and investigates how pollutant concentrations vary over time and relate to weather conditions.

The analysis uses two years of air-quality observations from 2024 to 2025, integrated with historical weather data for a nearby Delhi location.

The main objective is to identify monthly, hourly and seasonal pollution patterns and investigate relationships between major air pollutants and weather variables.

## 2. Objectives

1. Identify monthly variations in PM2.5 concentration.
2. Analyse hourly pollution patterns throughout the day.
3. Compare PM2.5 levels across different seasons.
4. Compare average PM2.5 and PM10 concentrations.
5. Investigate the relationship between temperature and PM2.5.
6. Examine the relationship between relative humidity and PM2.5.
7. Analyse the relationship between wind speed and PM2.5.
8. Identify correlations among air pollutants and weather variables.

## 3. Dataset Overview

The analysis uses the cleaned and integrated dataset prepared during the Week 2 Data Cleaning task.

**Final dataset details:**

- Total records: 17,544
- Total columns: 22
- Observation period: January 2024 – December 2025
- Time frequency: Hourly
- Location: Lodhi Road, Delhi (air-quality monitoring station)

### Air Quality Variables

- PM2.5
- PM10
- Nitric Oxide (NO)
- Nitrogen Dioxide (NO2)
- Nitrogen Oxides (NOx)
- Carbon Monoxide (CO)
- Ozone

### Weather Variables

- Temperature
- Relative Humidity
- Wind Speed
- Wind Direction
- Precipitation

## 4. Tools and Libraries

The following Python libraries were used:

- Pandas – Data manipulation and analysis.
- NumPy – Numerical operations.
- Matplotlib – Data visualization.
- Jupyter Notebook – Performing and documenting the analysis.

## 5. Exploratory Data Analysis and Visualizations

### Chart 1: Monthly Average PM2.5 Levels

**Objective:** Identify how PM2.5 concentration changes across different months.

**Results:**

- Highest monthly average: November – 181.46 µg/m³.
- Second highest: January – 147.28 µg/m³.
- Lowest: August – 22.88 µg/m³.

**Observation:**

PM2.5 concentration decreases from January towards August and starts increasing again from September. November records the highest monthly average.

**Business Insight:**

Air-quality monitoring and pollution-control planning should receive particular attention during the late-year and winter months, when PM2.5 concentrations are considerably higher.

### Chart 2: Average Hourly PM2.5 Levels

**Objective:** Identify the hours during which PM2.5 concentration is relatively high or low.

**Results:**

- Highest: 1:00 AM – 97.15 µg/m³.
- Second highest: 10:00 AM – 93.54 µg/m³.
- Lowest: 7:00 PM – 64.36 µg/m³.

**Observation:**

PM2.5 levels are relatively high during late-night and early-morning hours. They generally decrease towards the evening and begin increasing again during the late night.

**Business Insight:**

The hourly pattern can help identify time periods that deserve closer pollution monitoring and support time-based air-quality analysis.

### Chart 3: Seasonal Average PM2.5 Levels

**Objective:** Compare PM2.5 concentrations across four seasons.

**Season Classification:**

- Winter: December, January and February.
- Summer: March, April and May.
- Monsoon: June, July, August and September.
- Post-Monsoon: October and November.

**Results:**

| Season       | Average PM2.5 (µg/m³) |
| ------------ | --------------------: |
| Winter       |                120.25 |
| Summer       |                 57.82 |
| Monsoon      |                 33.32 |
| Post-Monsoon |                134.57 |

**Observation:**

Post-monsoon records the highest seasonal average, followed by winter. Monsoon records the lowest average PM2.5 concentration.

**Business Insight:**

Seasonal pollution patterns indicate that post-monsoon and winter periods deserve greater attention in air-quality monitoring and pollution-control planning.

### Chart 4: Average PM2.5 vs PM10

**Objective:** Compare the average concentrations of two major particulate pollutants.

**Results:**

| Pollutant | Average Concentration |
| --------- | --------------------: |
| PM2.5     |           82.28 µg/m³ |
| PM10      |          166.08 µg/m³ |

**Observation:**

PM10 has a higher average mass concentration than PM2.5 in the analysed dataset.

**Business Insight:**

Monitoring both particulate pollutants is important because they represent different particle-size categories and provide complementary information about particulate pollution.

### Chart 5: Temperature vs PM2.5

**Objective:** Investigate the relationship between temperature and PM2.5 concentration.

**Pearson Correlation:** -0.386

**Observation:**

The correlation indicates a moderate negative linear relationship between temperature and PM2.5. Lower temperatures tend to be associated with higher PM2.5 concentrations in the dataset.

**Business Insight:**

Temperature is a useful variable to investigate when analysing seasonal air-quality patterns. However, temperature alone cannot explain changes in PM2.5 concentration.

### Chart 6: Relative Humidity vs PM2.5

**Objective:** Examine the relationship between relative humidity and PM2.5 concentration.

**Pearson Correlation:** +0.064

**Observation:**

The correlation indicates a very weak positive linear relationship. Relative humidity has almost no linear association with PM2.5 in the analysed dataset.

**Business Insight:**

Relative humidity alone is not a strong linear indicator of PM2.5 variation. Other environmental variables should also be considered.

### Chart 7: Wind Speed vs PM2.5

**Objective:** Investigate the relationship between wind speed and PM2.5 concentration.

**Pearson Correlation:** -0.209

**Observation:**

The correlation indicates a weak negative linear relationship. Higher wind speeds tend to be associated with slightly lower PM2.5 concentrations.

**Business Insight:**

Wind speed may be a useful variable when investigating pollutant dispersion patterns. However, the observed relationship is weak and does not establish a direct causal effect.

### Chart 8: Correlation Heatmap

**Objective:** Examine relationships among major air pollutants and weather variables.

**Important Positive Correlations:**

| Variable Pair  | Correlation |
| -------------- | ----------: |
| NO and NOx     |       +0.94 |
| PM2.5 and PM10 |       +0.89 |
| NO2 and NOx    |       +0.76 |
| NO and NO2     |       +0.60 |

**Important Negative Correlations:**

| Variable Pair                     | Correlation |
| --------------------------------- | ----------: |
| Temperature and Relative Humidity |       -0.53 |
| Temperature and PM2.5             |       -0.39 |
| Temperature and NO                |       -0.37 |
| Temperature and NOx               |       -0.36 |
| Temperature and PM10              |       -0.33 |

**Other Observations:**

- PM2.5 and relative humidity: +0.06.
- PM2.5 and precipitation: -0.08.
- PM2.5 and ozone: -0.04.
- PM2.5 and wind speed: -0.21.

**Business Insight:**

The correlation analysis reveals strong positive relationships among certain pollutants, particularly PM2.5 with PM10 and NO with NOx. Temperature shows negative relationships with several pollutant measurements. These findings demonstrate the importance of examining multiple variables together when studying air-quality patterns.

## 6. Overall Key Findings

The analysis produced the following major findings:

1. November recorded the highest monthly average PM2.5 concentration at 181.46 µg/m³.
2. The highest hourly average occurred at 1:00 AM, reaching 97.15 µg/m³.
3. Post-monsoon recorded the highest seasonal average PM2.5 concentration at 134.57 µg/m³.
4. Average PM10 concentration was 166.08 µg/m³, compared with 82.28 µg/m³ for PM2.5.
5. Temperature showed a moderate negative correlation with PM2.5 (-0.386).
6. Relative humidity showed a very weak positive correlation with PM2.5 (+0.064).
7. Wind speed showed a weak negative correlation with PM2.5 (-0.209).
8. PM2.5 and PM10 showed a strong positive correlation (+0.89), while NO and NOx showed a very strong positive correlation (+0.94).

## 7. Conclusion

The exploratory data analysis identified meaningful temporal and statistical patterns in Delhi's air-quality data.

Monthly and seasonal analysis showed that PM2.5 concentrations were considerably higher during the post-monsoon and winter periods. Hourly analysis identified late-night and early-morning periods with relatively higher PM2.5 averages.

Correlation analysis revealed strong relationships among selected air pollutants and negative associations between temperature and several pollutants. Relative humidity and precipitation showed very weak linear relationships with PM2.5.

Overall, the analysis demonstrates how data exploration and visualization can help identify pollution patterns, investigate environmental relationships and generate useful insights for air-quality monitoring.

## 8. Limitations

1. The analysis covers one air-quality monitoring station at Lodhi Road, Delhi, and may not represent the entire city.
2. Weather data was obtained from Open-Meteo historical weather records for a nearby Delhi grid location. It represents modelled historical data, not direct measurements from the air-quality monitoring station.
3. Air-quality observations were aggregated from 15-minute intervals into hourly averages before integration with weather data.
4. Missing pollutant observations were preserved and were not artificially replaced.
5. Correlation identifies statistical relationships and does not establish causation.
6. Monthly and seasonal averages combine observations from both 2024 and 2025.

## 9. Learning Outcomes

Through this project, I gained practical experience in:

- Performing exploratory data analysis using Python and Pandas.
- Analysing time-series environmental data.
- Creating meaningful visualizations using Matplotlib.
- Identifying monthly, hourly and seasonal trends.
- Calculating and interpreting Pearson correlation.
- Analysing relationships between pollutants and weather variables.
- Converting numerical findings into business insights.
- Communicating analytical findings with appropriate limitations.

---

**Project completed by:** Chitrita R
**Role:** Data Scientist Intern
**Organization:** SDM Technology
