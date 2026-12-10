# 🚲 Cycling Traffic in Paris

## Project Overview

This project analyzes bicycle traffic patterns in Paris using data from permanent bike counters deployed throughout the city.

The objective was to identify temporal and spatial trends, understand external factors affecting cycling activity, and provide actionable insights for urban mobility planning.

## Business Problem

What factors influence bicycle traffic in Paris?

Understanding cycling behavior helps city planners optimize infrastructure investments, improve mobility, reduce congestion, and support sustainable transportation initiatives.

## Dataset

Source: Paris Open Data

Dataset:
- Hourly bicycle counts
- 910,813 records
- 16 variables
- 13 months of data

Additional datasets:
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

Interactive Power BI dashboard focused on:

- Overview
- Temporal patterns
- Weather and holidays
- Cycling flows

## Key Findings

### Seasonality Matters

Cycling activity peaks during spring and summer and decreases significantly during winter.

### Strong Commuting Patterns

Two daily peaks were identified:

- Morning commute (6–8 AM)
- Evening commute (4–6 PM)

The evening peak is considerably stronger.

### Weather Influences Cycling

Heavy rain reduces cycling activity substantially.

Optimal cycling activity occurs between 13°C and 19°C.

### Central Paris Concentrates Traffic

The highest cycling density is concentrated in the central arrondissements and tourist areas.

### Working Days Generate More Traffic

Average bike usage on working days is approximately 33% higher than on weekends and holidays.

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

## Team

- Shraddha Agadi
- Lorena Brockmann
- Rocío Piñero

## Project Report

See the complete report included in this repository.

- dashboard.pbix
- dataset.xlsx
- project documentation


![Overview](screenshots/DA_Cycling%20in%20Paris_1.png)

![Temporal Patterns](screenshots/DA_Cycling%20in%20Paris_2.png)

![Weather Impact](screenshots/DA_Cycling%20in%20Paris_3.png)

![Cycling Flows](screenshots/DA_Cycling%20in%20Paris_4.png)
