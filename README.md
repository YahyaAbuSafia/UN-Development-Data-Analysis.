# African Development Data Analysis

### A Python-Based Data Collection, Cleaning, Analysis, and Visualization Project

## Project Overview

This project presents an end-to-end data analysis workflow using African development indicators obtained from the World Bank Open Data platform, covering the period from 2015 to 2024.

The project focuses on data collection, cleaning, transformation, quality assessment, and visualization to generate meaningful insights into economic, demographic, employment, and digital development trends across African countries.

## Project Objectives

- Collect and organize development indicators from a reliable international data source.
- Clean and preprocess raw datasets.
- Transform data into structured long and wide formats.
- Assess data quality and identify missing values.
- Analyze development trends and country-level differences.
- Communicate analytical findings through data visualizations.

## Development Indicators

| Indicator | World Bank Code | Unit |
|---|---|---|
| Internet Usage | IT.NET.USER.ZS | % of population |
| Gross Domestic Product (GDP) | NY.GDP.MKTP.CD | Current US$ |
| Unemployment Rate | SL.UEM.TOTL.ZS | % of total labor force |
| Total Population | SP.POP.TOTL | People |

**Analysis Period:** 2015–2024

## Tools & Technologies

- Python
- Pandas
- Matplotlib
- Jupyter Notebook / Google Colab
- CSV Data Management
- Git & GitHub
- World Bank Open Data

## Project Structure

```text
UN-Development-Data-Analysis./
│
├── UN_Development_Data_Analysis.ipynb
├── world_bank_africa_raw.csv
├── africa_development_indicators_long.csv
├── africa_development_indicators_wide.csv
├── data_quality_summary.csv
│
├── outputs/
│   └── charts/
│       ├── README.md
│       ├── it.net.user.zs_trend.png
│       ├── ny.gdp.mktp.cd_top10.png
│       ├── sl.uem.totl.zs_trend.png
│       └── sp.pop.totl_top10.png
│
└── README.md
```


## Data Processing Workflow

1. **Data Collection:** Obtaining African development indicators from the World Bank Open Data platform.

2. **Data Cleaning:** Organizing raw data and identifying missing values and data quality issues.

3. **Data Transformation:** Converting datasets into structured long and wide formats for analytical use.

4. **Data Quality Assessment:** Preparing a summary of data completeness and quality checks.

5. **Exploratory Data Analysis:** Examining development trends and comparing country-level indicators.

6. **Data Visualization:** Creating charts using Matplotlib to communicate analytical findings.

7. **Documentation:** Organizing datasets, visualizations, and findings within a GitHub repository.

## Project Deliverables

| File | Description |
|---|---|
| [Analysis Notebook](UN_Development_Data_Analysis.ipynb) | Python notebook containing data collection, cleaning, transformation, analysis, and visualization |
| [Raw Dataset](world_bank_africa_raw.csv) | Original World Bank development dataset |
| [Long-Format Dataset](africa_development_indicators_long.csv) | Processed data in long format |
| [Wide-Format Dataset](africa_development_indicators_wide.csv) | Processed data in wide format |
| [Data Quality Summary](data_quality_summary.csv) | Summary of data quality assessments |
| [Data Visualizations](outputs/charts/) | Charts presenting development trends and country comparisons |


## Data Visualizations

### 1. Internet Usage Trend (2015–2024)

![Internet Usage Trend](outputs/charts/it.net.user.zs_trend.png)

The chart illustrates changes in average internet usage across African countries over the analysis period.

### 2. GDP – Top 10 African Countries (2024)

![GDP Comparison](outputs/charts/ny.gdp.mktp.cd_top10.png)

The chart compares the ten African countries with the highest reported GDP values in 2024.

### 3. Unemployment Rate Trend (2015–2024)

![Unemployment Rate Trend](outputs/charts/sl.uem.totl.zs_trend.png)

The chart presents changes in average unemployment rates across African countries over time.

### 4. Population – Top 10 African Countries (2024)

![Population Comparison](outputs/charts/sp.pop.totl_top10.png)

The chart compares the ten most populous African countries in 2024.

## Key Findings

- **Digital Development:** Average internet usage across African countries increased substantially between 2015 and 2024, indicating progress in digital connectivity.

- **Employment Trends:** The average unemployment rate increased during 2020–2021 before gradually declining toward pre-2020 levels.

- **Economic Performance:** South Africa and Egypt recorded the highest GDP values among the countries analyzed in 2024.

- **Population Distribution:** Nigeria had the largest population, followed by Ethiopia and Egypt in 2024.

## Data Limitations

- Data availability may vary across countries, indicators, and years.
- Missing observations may affect the comparability of results.
- Country-level averages are not population-weighted regional estimates.
- GDP figures are expressed in current US dollars and do not account for inflation or purchasing power differences.
- The analysis is descriptive and does not establish causal relationships.

## Skills Demonstrated

- Data Collection and Management
- Data Cleaning and Preprocessing
- Data Transformation
- Data Quality Assessment
- Exploratory Data Analysis (EDA)
- Data Visualization
- Analytical Reporting
- Information Management
- Python Programming
- Version Control and Project Documentation

## Data Source

**World Bank Open Data**

Official website: https://data.worldbank.org/

All development indicators used in this project were obtained from the World Bank Open Data platform.

---

## Author

**Yahya Abu Safia**

Computer Systems Engineering Student

Interests: Data Analysis, Information Management, and Technology for Development.

- **GitHub:** [YahyaAbuSafia](https://github.com/YahyaAbuSafia)
- **LinkedIn:** [Yahya Abu Safia](https://www.linkedin.com/in/yahyaabusafia)

*This independent portfolio project is part of my continuous professional development in data analysis and information management.*
