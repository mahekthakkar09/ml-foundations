# Urban Mobility Demand Analysis

## Project Overview

This project explores bike-sharing rental demand in Washington, D.C., using the Capital Bikeshare dataset covering 2011 and 2012.

The objective is to understand rental patterns, identify demand trends, examine differences between customer groups, and investigate associations between rental activity and environmental conditions through Exploratory Data Analysis (EDA).

## Objectives

- Examine the distribution of hourly bike rentals.
- Analyse demand patterns across hours, weekdays, months, seasons, and years.
- Compare usage patterns between casual and registered users.
- Explore relationships between rental demand and weather conditions.
- Identify evidence-supported insights and document data limitations.

## Dataset

**Source:** [UCI Machine Learning Repository – Bike Sharing Dataset](https://archive.ics.uci.edu/dataset/275/bike+sharing+dataset)

The dataset contains hourly and daily rental records from 2011–2012.

| Dataset | Observations | Features |
|---|---:|---:|
| Hourly | 17,379 | 17 |
| Daily | 731 | 16 |

The analysis primarily uses the hourly dataset, with the daily dataset used for consistency validation.

## Tools and Technologies

- Python
- Pandas
- NumPy
- Matplotlib
- Seaborn
- Google Colab
- Jupyter Notebook

## Methodology

1. **Data Understanding:** Examined dataset structure, features, data types, and distributions.
2. **Data Quality Assessment:** Checked missing values, duplicate records, data integrity, and hourly coverage.
3. **Data Validation:** Compared aggregated hourly rental totals with daily rental totals.
4. **Exploratory Data Analysis:** Investigated distributions, time-based patterns, customer categories, seasonal variations, and weather-related relationships.
5. **Visualisation:** Used histograms, scatterplots, line charts, bar charts, and boxplots.
6. **Interpretation:** Developed five key findings supported by numerical evidence and visual analysis.

## Key Findings

1. **Growth in Rental Demand:** Total rentals increased from 1,243,103 in 2011 to 2,049,576 in 2012, an increase of approximately 64.88%.

2. **Daily Demand Peaks:** Average hourly rentals reached their highest levels at 8 AM and 5 PM, with the lowest demand at 4 AM.

3. **Customer Usage Patterns:** Registered users showed prominent morning and evening peaks, while casual users recorded their highest average demand in the afternoon.

4. **Seasonal Variation:** Fall recorded the highest average hourly demand, while Spring recorded the lowest.

5. **Weather and Demand:** Rental demand showed associations with temperature, humidity, and weather conditions. These relationships are descriptive and do not establish causation.

## Repository Structure

```text
urban-mobility-analysis/
├── README.md
├── notebooks/
│   └── urban_mobility_analysis.ipynb
├── data/
├── images/
└── reports/
```

## Limitations

- The hourly dataset contains 165 missing date-hour combinations across 76 dates.
- The observation period covers only 2011 and 2012.
- Some weather and windspeed categories contain very few observations.
- Observational relationships do not establish causation.
- The findings are specific to the Capital Bikeshare system in Washington, D.C.

## Conclusion

This project demonstrates an end-to-end exploratory analysis of urban bike-sharing demand, combining data validation, statistical summaries, visualisation, and evidence-based interpretation.

The analysis provides insights into temporal demand patterns, customer behaviour, seasonal variation, and weather-related associations.

## Author

**Mahek Thakkar**

[GitHub Profile](https://github.com/mahekthakkar09)