# 🚲 Cycling Traffic in Paris

Power BI and Python capstone project analyzing bicycle traffic patterns in Paris through temporal, weather, and geospatial analysis.

## Project Overview

This project analyzes bicycle traffic patterns in Paris using data from permanent bike counters deployed throughout the city.

The objective was to identify temporal and spatial trends, understand external factors affecting cycling activity, and provide actionable insights for urban mobility planning.

## Academic Context

This project was developed as the final Capstone Project of the Data Analysis Bootcamp delivered by Liora Germany in partnership with Paris Panthéon-Sorbonne University.

The project involved the complete data analytics lifecycle, including data collection, cleaning, feature engineering, exploratory data analysis, visualization, dashboard development, and business recommendations.

## Business Problem

### What factors influence bicycle traffic in Paris?

Understanding cycling behavior helps city planners optimize infrastructure investments, improve mobility, reduce congestion, and support sustainable transportation initiatives.

## Dataset

**Source:** Paris Open Data

### Main Dataset

- Hourly bicycle counts
- 910,813 records
- 16 variables
- 13 months of data

### Additional Datasets

- Weather conditions
- Public and school holidays
- Paris arrondissement boundaries
- Vélib bike-sharing stations
- Population data

## Tools Used

- Python
- Pandas
- Matplotlib
- Seaborn
- Power BI
- Power Query
- GeoJSON / TopoJSON
- Google Colab

## Methodology

### Data Preparation

- Missing value treatment
- Data cleaning
- Feature engineering
- Geospatial processing
- Time-based feature extraction

### Analysis

- Temporal analysis
- Seasonal analysis
- Weather impact analysis
- Geospatial analysis
- Outlier detection
- KPI design

### Dashboard Development

An interactive Power BI dashboard was developed to explore:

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

- Total Annual Bike Count: 67M
- Peak Month: June 2025
- Lowest Month: December 2024
- Average Working Day Usage: 90 bikes/hour
- Average Non-Working Day Usage: 60 bikes/hour

## Project Outcomes

The analysis provides insights for:

- Urban planning
- Bicycle infrastructure investments
- Public mobility policies
- Bike-sharing optimization
- Sustainable transportation initiatives

## Repository Contents

| Resource | Description |
|-----------|-------------|
| 📄 [Project Report](Final%20Report%20DA_Cycling%20Traffic%20in%20Paris.pdf) | Complete analysis, methodology, findings, and recommendations |
| 📓 [Google Colab Notebook with Python](DA_Project_Cycling_Traffic_in_Paris_July25.ipynb) | Data cleaning, feature engineering, exploratory analysis, and KPI development |
| 📊 Dashboard Screenshots | Interactive Power BI dashboard preview shown below |

## Team

- Shraddha Agadi
- Lorena Brockmann
- Rocío Piñero

## Dashboard Preview

![Overview](screenshots/DA_Cycling%20in%20Paris_1.png)

![Temporal Patterns](screenshots/DA_Cycling%20in%20Paris_2.png)

![Weather Impact](screenshots/DA_Cycling%20in%20Paris_3.png)

![Cycling Flows](screenshots/DA_Cycling%20in%20Paris_4.png)
