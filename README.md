# Urban Heat & Public Health

### Exploring the Relationship Between Urban Heat, Green Spaces, Air Pollution, and Public Health

## Project Overview

Urban environments are experiencing increasing environmental challenges, including rising temperatures, declining green spaces, and air pollution. These factors may be associated with serious public health consequences, particularly cardiovascular and respiratory diseases.

This project investigates how urban heat intensity, green space availability, and air pollution indicators are associated with cardiovascular and respiratory mortality rates.

By integrating data from multiple public sources, the project aims to identify environmental patterns, explore potential relationships, and understand how urban environmental conditions relate to public health outcomes.

## Research Question

**How are increasing urban temperatures and decreasing urban green spaces per capita, together with air pollution, associated with cardiovascular and respiratory mortality rates?**

## Project Objectives

- Analyze historical temperature patterns and identify potential heatwave periods.
- Investigate the relationship between urban green space availability and environmental conditions.
- Explore the association between air pollution levels and public health outcomes.
- Analyze cardiovascular and respiratory age-standardized mortality rates.
- Integrate multiple datasets from different sources and handle inconsistencies in geographic and temporal coverage.
- Apply data cleaning, missing-value imputation, exploratory data analysis, and statistical analysis.
- Identify meaningful patterns and communicate findings through data visualizations.

## Data Sources

The project will integrate data from multiple public sources:

| Data Source | Data Provider | Purpose |
|---|---|---|
| Historical Weather Data | Open-Meteo Historical Weather API | Temperature trends, temperature anomalies, and heatwave indicators |
| Mortality Data | IHME Global Burden of Disease (GBD) / WHO | Cardiovascular and respiratory mortality rates |
| Urban Green Space Indicators | UN-Habitat | Urban green area availability and related indicators |
| Urban Indicators | OECD / UN-Habitat | Urban density and other urban environmental indicators |
| Air Pollution Data | Public environmental datasets / World Bank | PM2.5 exposure indicators |

*Note: The final datasets, geographic coverage, reporting periods, and licenses will be verified during the data feasibility and collection stages.*

## Methodology

The project will follow a structured Data Science workflow:

1. **Data Collection**
   - Retrieve historical weather data through the Open-Meteo API.
   - Collect mortality and urban environmental indicators from public datasets.
   - Store API responses locally using SQLite to support reproducibility and avoid repeated requests.

2. **Data Cleaning and Preprocessing**
   - Handle missing values and duplicate records.
   - Standardize country names and ISO country codes.
   - Convert data types and standardize date formats.
   - Detect and investigate extreme values and outliers.
   - Handle differences in geographic coverage and reporting years.

3. **Data Integration**
   - Combine the selected datasets using appropriate geographic and temporal identifiers.
   - Evaluate compatibility between city-level environmental data and country-level health indicators.
   - Document data limitations and aggregation decisions.

4. **Exploratory Data Analysis (EDA)**
   - Examine temperature trends and heatwave patterns.
   - Explore green space and air pollution distributions.
   - Analyze mortality trends across locations and years.

5. **Statistical Analysis**
   - Investigate correlations between environmental indicators and mortality rates.
   - Compare patterns across different locations and periods.
   - Evaluate relationships using appropriate statistical methods.

6. **Data Visualization**
   - Create visualizations to communicate environmental trends and health-related patterns.
   - Present findings with clear labels, units, and interpretations.

## Technologies & Tools

- **Programming Language:** Python
- **Data Manipulation:** Pandas, NumPy
- **Data Collection:** Requests, JSON, REST APIs
- **Database:** SQLite
- **Data Visualization:** Matplotlib, Seaborn
- **Statistical Analysis:** SciPy, Scikit-learn
- **Development Environment:** Jupyter Notebook / Google Colab
- **Version Control:** Git & GitHub

## Repository Structure

```text
Urban-Heat-Public-Health/
│
├── data/
│   ├── raw/
│   └── processed/
│
├── notebooks/
│   ├── 01_data_collection.ipynb
│   ├── 02_data_cleaning.ipynb
│   ├── 03_exploratory_data_analysis.ipynb
│   └── 04_statistical_analysis.ipynb
│
├── src/
│   ├── data_collection.py
│   ├── data_cleaning.py
│   └── data_processing.py
│
├── database/
│   └── weather_data.db
│
├── visualizations/
│
├── report/
│
├── requirements.txt
├── README.md
└── .gitignore
```

## Expected Outcomes

- A multi-source integrated dataset combining environmental and health indicators.
- An analysis of historical urban temperature patterns.
- Insights into the relationship between green space availability, air pollution, and mortality rates.
- Statistical findings supported by visualizations.
- A reproducible data science workflow with documented preprocessing and analysis decisions.

## Limitations

- Data availability and reporting periods may differ across sources.
- Environmental indicators may be available at the city level, while health indicators may be available at the national level.
- Differences in geographic coverage and reporting methods may affect comparisons.
- Observational analysis can identify associations but cannot establish causation.
- Results will depend on data quality, completeness, and the selected geographic scope.

## Academic Context

This project is developed as a semester project for **CS414 – Introduction to Data Science**, Faculty of Computers and Information, Tanta University, Academic Year 2026–2027.

---

**Disclaimer:** This project is intended for academic and research purposes. Findings represent statistical associations and should not be interpreted as evidence of direct causation.
