# 🚲 Cycling Traffic in Paris

![Python](https://img.shields.io/badge/Python-3776AB?style=for-the-badge&logo=python&logoColor=white)
![Pandas](https://img.shields.io/badge/Pandas-150458?style=for-the-badge&logo=pandas&logoColor=white)
![Power BI](https://img.shields.io/badge/Power%20BI-F2C811?style=for-the-badge&logo=powerbi&logoColor=black)
![DAX](https://img.shields.io/badge/DAX-Data%20Modeling-0078D4?style=for-the-badge)

> An end-to-end Paris cycling traffic analysis using Python, Pandas, Power BI, DAX, weather data, holidays, and geospatial datasets.

## Project Overview

This project analyzes bicycle traffic patterns in Paris using data from permanent bike counters deployed throughout the city.

The objective was to identify temporal and spatial trends, understand external factors affecting cycling activity and provide actionable insights for urban mobility planning.

## Academic Context

This project was developed as the final Capstone Project of the Data Analysis Bootcamp delivered by **Liora Germany** in partnership with **Paris Panthéon-Sorbonne University**.

The project involved the complete data analytics lifecycle, including ETL pipeline development, data cleaning, feature engineering, exploratory data analysis, relational data modeling, dashboard development and business recommendations.

## Business Problem

### What factors influence bicycle traffic in Paris?

Understanding cycling behavior helps city planners optimize infrastructure investments, improve mobility, reduce congestion and support sustainable transportation initiatives.

## Dataset

**Source:** Paris Open Data

### Main Dataset

- Hourly bicycle counts
- 910,813 records (core 13-month analysis, supplemented by multi-year historical logs from 2022 to 2025 for rolling year-over-year comparisons)
- 16 variables

### Additional Datasets

- Weather conditions
- Public and school holidays
- Paris arrondissement boundaries (GeoJSON / TopoJSON)
- Vélib' bike-sharing stations
- Bike parking infrastructure
- Population data by arrondissement

## Tools Used

- Python
- Pandas
- Matplotlib
- Seaborn
- Power BI
- Power Query
- DAX
- GeoJSON / TopoJSON
- Google Colab

## Methodology

### End-to-End ETL Pipeline

- **Extract:** Ingested raw multi-year bicycle counter logs, historical meteorological records, French holiday calendars and spatial GeoJSON files from Paris Open Data.
- **Transform:** Standardized schemas, treated missing values, detected and filtered anomalies, extracted time-based and weather features and performed spatial joins using Python (Pandas) and Power Query.
- **Load:** Structured and loaded the cleaned datasets into Power BI as normalized fact and dimension tables ready for analytical querying.

### Analysis

- Temporal analysis
- Seasonal analysis
- Weather impact analysis
- Geospatial analysis
- Outlier detection
- KPI design

### Data Modeling & DAX Architecture

- Designed a multi-table relational data model integrating 15+ fact and dimension tables (`2022 COUNT`, `2023 COUNT`, `2024 COUNT`, `Combined count`) connected via spatial (`c_arinsee` arrondissement codes), temporal (`DateTimeTable`, `HOLIDAYS`) and environmental (`WEATHER`) keys.
- Implemented dedicated sorting tables (`RainScaleOrder`, `DirectionSortTable`, `PeriodTable`) for custom visual ordering across charts.
- Built a centralized `Measure` table containing custom DAX metrics for peak-hour traffic (`Afternoon Peak Count`) and rolling year-over-year comparisons (`Aug 2022–Jul 2023`, `Aug 2023–Jul 2024`, `Aug 2024–Jul 2025`).

### Dashboard Development

An interactive multi-page Power BI dashboard was developed to explore:

- Overview
- Temporal patterns
- Weather and holidays
- Cycling flows

## Key Findings

### 🚴 Seasonality Matters

Cycling activity peaks during spring and summer and decreases significantly during winter.

### ⏰ Strong Commuting Patterns

Two daily peaks were identified:

- Morning commute (6–8 AM)
- Evening commute (4–6 PM)

The evening peak is considerably stronger.

### 🌧️ Weather Influences Cycling

Heavy rain reduces cycling activity substantially.

Optimal cycling activity occurs between **13°C and 19°C**.

### 🏙️ Central Paris Concentrates Traffic

The highest cycling density is concentrated in central arrondissements and tourist areas.

### 📅 Working Days Generate More Traffic

Average bike usage on working days is approximately **33% higher** than on weekends and holidays.

## Key KPIs

- **Total Annual Bike Count:** 67M
- **Peak Month:** June 2025
- **Lowest Month:** December 2024
- **Average Working Day Usage:** 90 bikes/hour
- **Average Non-Working Day Usage:** 60 bikes/hour

## Project Outcomes

The analysis provides insights for:

- Urban planning and central corridor expansion
- Bicycle infrastructure investments and seasonal maintenance scheduling
- Public mobility policies
- Bike-sharing (Vélib') peak-hour redistribution optimization
- Sustainable transportation initiatives

## Repository Contents

| Resource | Description |
| :--- | :--- |
| 📄 [Project Report](Final%20Report%20DA_Cycling%20Traffic%20in%20Paris.pdf) | Complete analysis, methodology, findings and recommendations |
| 📓 [Google Colab Notebook with Python](DA_Project_Cycling_Traffic_in_Paris_July25.ipynb) | ETL, data cleaning, feature engineering, exploratory analysis and KPI development |
| 🗄️ Data Model Architecture | Relational schema and table structure shown below |
| 📊 Dashboard Screenshots | Interactive Power BI dashboard preview shown below |

## Team

- Shraddha Agadi
- Lorena Brockmann
- Rocío Piñero

## Data Model Preview

| Relational Schema | Fact, Dimension & Measure Tables |
| :---: | :---: |
| ![Data Model Architecture](screenshots/model_architecture.png) | ![Data Tables Overview](screenshots/data_tables.png) |

## Dashboard Preview

| Overview | Temporal Patterns |
| :---: | :---: |
| ![Overview](screenshots/DA_Cycling%20in%20Paris_1.png) | ![Temporal Patterns](screenshots/DA_Cycling%20in%20Paris_2.png) |

| Weather Impact | Cycling Flows |
| :---: | :---: |
| ![Weather Impact](screenshots/DA_Cycling%20in%20Paris_3.png) | ![Cycling Flows](screenshots/DA_Cycling%20in%20Paris_4.png) |

📫 Connect with me on [LinkedIn](https://www.linkedin.com/in/tu-usuario) | Explore more projects on my [GitHub Profile](https://github.com/rbpinero)
