<div align="center">

<img src="https://capsule-render.vercel.app/api?type=waving&color=0:FF595E,20:FF924C,40:FFCA3A,60:8AC926,80:1982C4,100:6A4C93&height=190&section=header&text=Cycling%20Traffic%20in%20Paris&fontSize=40&fontColor=ffffff&fontAlignY=38&desc=&descAlignY=60&descSize=16" width="100%" alt="Cycling Traffic in Paris"/>

![Python](https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white)
![Pandas](https://img.shields.io/badge/Pandas-150458?style=flat-square&logo=pandas&logoColor=white)
![Power BI](https://img.shields.io/badge/Power_BI-F2C811?style=flat-square&logo=powerbi&logoColor=black)
![DAX](https://img.shields.io/badge/DAX-0078D4?style=flat-square&logo=powerbi&logoColor=white)

</div>

<div align="center">
  <h3><em>An end-to-end Paris cycling traffic analysis using Python, Pandas, Power BI, DAX, weather data, holidays and geospatial datasets.</em></h3>
</div>

---

## Project Overview

This project analyzes bicycle traffic patterns in Paris using data from permanent bike counters deployed throughout the city.

The objective was to identify temporal and spatial trends, understand external factors affecting cycling activity and provide actionable insights for urban mobility planning.

## Academic Context

This project was developed as the final Capstone Project of the Data Analysis Bootcamp delivered by **Liora Germany** in partnership with **Paris Panthéon-Sorbonne University**.

The project involved the complete data analytics lifecycle, including ETL pipeline development, data cleaning, feature engineering, exploratory data analysis, relational data modeling, dashboard development and business recommendations.

---

## Business Problem

### What factors influence bicycle traffic in Paris?

Understanding cycling behavior helps city planners optimize infrastructure investments, improve mobility, reduce congestion and support sustainable transportation initiatives.

---

## Dataset

### Counter Data

* **Main dataset:** [OpenData Paris - Comptage vélo - Données des compteurs](https://opendata.paris.fr/explore/dataset/comptage-velo-donnees-compteurs/information)
* **Premerged dataset:** [OpenData Paris - Bike counting - Counters](https://parisdata.opendatasoft.com/explore/dataset/comptage-velo-compteurs/information/?disjunctive.id_compteur&disjunctive.nom_compteur&disjunctive.id&disjunctive.name&disjunctive.channel_id&disjunctive.channel_name&disjunctive.channel_sens&disjunctive.counter)
* Hourly bicycle counts across permanent counters in Paris
* 910,813 records (core 13-month analysis, supplemented by multi-year historical logs from 2022 to 2025 for rolling year-over-year comparisons)
* 16 variables

### Additional Datasets & Evaluated Sources

* **Vélib' data:** [OpenData Paris - Vélib' - Location and characteristics of stations](https://opendata.paris.fr/explore/dataset/velib-emplacement-des-stations/table/)
* **Weather:** [data.gouv.fr - Basic climatological data - hours](https://www.data.gouv.fr/datasets/donnees-climatologiques-de-base-horaires/?resource_id=e5d64034-f9b3-415c-a7f1-abafb23b89bc)
* **Holidays:**
  * [Office Holidays - Public holidays in France](https://www.officeholidays.com/countries/france)
  * [Expatica - French school holidays in 2024-2025](https://www.expatica.com/fr/education/children-education/school-holidays-in-france-137325/)
* **Population of arrondissements:**
  * [OpenData Paris - Districts](https://opendata.paris.fr/explore/dataset/arrondissements/export/?disjunctive.l_ar&disjunctive.c_arinsee&disjunctive.c_ar)
  * [INSEE - Legal population 2021](https://www.insee.fr/fr/statistiques/7728806?sommaire=7728826)
* **Evaluated traffic and infrastructure sources on Paris Open Data:**
  * [Événements affectant la circulation parisienne (Events Affecting Traffic in Paris)](https://opendata.paris.fr/explore/dataset/circulation_evenement/information/): start and end time of the event, coordinates and "road closed" status.
  * [Chantiers à Paris (Construction Sites in Paris)](https://opendata.paris.fr/explore/dataset/chantiers-a-paris/information/?disjunctive.chantier_categorie&disjunctive.chantier_synthese&disjunctive.moa_principal&disjunctive.cp_arrondissement&disjunctive.localisation_detail&disjunctive.localisation_stationnement): start and end date and coordinates.
  * [Comptage multimodal - Comptages (Multimodal Counting: Bikes, Scooters, Motorbikes, Cars, Trucks, Buses)](https://opendata.paris.fr/explore/dataset/comptage-multimodal-comptages/information/?disjunctive.mode&disjunctive.trajectoire&disjunctive.voie&disjunctive.sens&disjunctive.label): vehicle type, vehicle count, direction of travel and coordinates.
  * [Travaux perturbants la circulation (Roadworks Disrupting Traffic)](https://opendata.paris.fr/explore/dataset/chantiers-perturbants/information/?disjunctive.cp_arrondissement&disjunctive.maitre_ouvrage&disjunctive.objet&disjunctive.impact_circulation&disjunctive.niveau_perturbation&disjunctive.statut): start and end date and coordinates (evaluated against Construction Sites in Paris for potential overlap).
  * [Linéaires d'aménagement cyclable (Cycling Infrastructure Layouts)](https://opendata.paris.fr/explore/dataset/amenagements-cyclables/information/?disjunctive.arrondissement&disjunctive.position_amenagement&disjunctive.vitesse_maximale_autorisee&disjunctive.source&disjunctive.amenagement): coordinates, side of the road, speed limit and bike lane length.
  * [Aires piétonnes et assimilées (Pedestrian Zones and Similar Areas)](https://opendata.paris.fr/explore/dataset/aires-pietonnes/information/): coordinates and publication date in the Official Bulletin of Paris.
  * [Plan de voirie - Pistes cyclables et couloirs de bus (Street Plan: Bike Lanes and Bus Lanes)](https://opendata.paris.fr/explore/dataset/plan-de-voirie-pistes-cyclables-et-couloirs-de-bus/information/?disjunctive.lib_classe&disjunctive.num_pave): coordinates and bike or bus lane classification (checked against Cycling Infrastructure Layouts for overlap).
  * [Zones Touristiques Internationales (International Tourist Areas)](https://opendata.paris.fr/explore/dataset/zones-touristiques-internationales/information/?disjunctive.name): coordinates to examine traffic in tourist zones (evaluated and found limited in utility for this analysis).

---

## Tools & Methodology

* **Stack:** Python, Pandas, Matplotlib, Seaborn, Power BI, Power Query, DAX, GeoJSON / TopoJSON, Google Colab

### End-to-End ETL Pipeline

* **Extract:** Ingested raw multi-year bicycle counter logs, historical meteorological records, French holiday calendars and spatial GeoJSON files from Paris Open Data.
* **Transform:** Standardized schemas, treated missing values, detected and filtered anomalies, extracted time-based and weather features and performed spatial joins using Python (Pandas) and Power Query.
* **Load:** Structured and loaded the cleaned datasets into Power BI as normalized fact and dimension tables ready for analytical querying.

### Analysis

* Temporal analysis
* Seasonal analysis
* Weather impact analysis
* Geospatial analysis
* Outlier detection
* KPI design

### Data Modeling & DAX Architecture

* Designed a multi-table relational data model integrating 15+ fact and dimension tables (`2022 COUNT`, `2023 COUNT`, `2024 COUNT`, `Combined count`) connected via spatial (`c_arinsee` arrondissement codes), temporal (`DateTimeTable`, `HOLIDAYS`) and environmental (`WEATHER`) keys.
* Implemented dedicated sorting tables (`RainScaleOrder`, `DirectionSortTable`, `PeriodTable`) for custom visual ordering across charts.
* Built a centralized `Measure` table containing custom DAX metrics for peak-hour traffic (`Afternoon Peak Count`) and rolling year-over-year comparisons (`Aug 2022–Jul 2023`, `Aug 2023–Jul 2024`, `Aug 2024–Jul 2025`).

### Dashboard Development

An interactive multi-page Power BI dashboard was developed to explore:

* Overview
* Temporal patterns
* Weather and holidays
* Cycling flows

---

## Key Findings & KPIs

### Seasonality & Commuting

* **Peak season:** Cycling activity peaks during spring and summer and drops significantly during winter.
* **Commuting peaks:** Two daily peaks stand out: morning commute (6–8 AM) and evening commute (4–6 PM), with a noticeably stronger evening peak.
* **Working vs. non-working days:** Average bike usage on working days is roughly **33% higher** than on weekends and holidays (90 bikes/hour vs. 60 bikes/hour).

### Weather & Geography

* **Weather impact:** Heavy rain reduces cycling substantially, while optimal activity occurs between **13°C and 19°C**.
* **Spatial concentration:** The highest cycling density is concentrated in central arrondissements and tourist areas.

### Headline Metrics

* **Total Annual Bike Count:** 67M
* **Peak Month:** June 2025
* **Lowest Month:** December 2024
* **Average Working Day Usage:** 90 bikes/hour
* **Average Non-Working Day Usage:** 60 bikes/hour

---

## Project Outcomes

The analysis provides insights for:

* Urban planning and central corridor expansion
* Bicycle infrastructure investments and seasonal maintenance scheduling
* Public mobility policies
* Bike-sharing (Vélib') peak-hour redistribution optimization
* Sustainable transportation initiatives

---

## Repository Contents

| Resource | Description |
| :--- | :--- |
| [Project Report](Final%20Report%20DA_Cycling%20Traffic%20in%20Paris.pdf) | Complete analysis, methodology, findings and recommendations |
| [Google Colab Notebook with Python](DA_Project_Cycling_Traffic_in_Paris_July25.ipynb) | ETL, data cleaning, feature engineering, exploratory analysis and KPI development |
| Data Model Architecture | Relational schema and table structure shown below |
| Dashboard Screenshots | Interactive Power BI dashboard preview shown below |

---

## Data Model Preview

<table>
  <tr>
    <td width="50%" valign="top">
      <h3>Relational Schema</h3>
      <img src="screenshots/model_architecture.png" width="100%" height="260" alt="Data Model Architecture"/>
    </td>
    <td width="50%" valign="top">
      <h3>Fact, Dimension & Measure Tables</h3>
      <img src="screenshots/data_tables.png" width="100%" height="260" alt="Data Tables Overview"/>
    </td>
  </tr>
</table>

## Dashboard Preview

<table>
  <tr>
    <td width="50%" valign="top">
      <h3>Overview</h3>
      <img src="screenshots/DA_Cycling%20in%20Paris_1.png" width="100%" height="230" alt="Overview"/>
    </td>
    <td width="50%" valign="top">
      <h3>Temporal Patterns</h3>
      <img src="screenshots/DA_Cycling%20in%20Paris_2.png" width="100%" height="230" alt="Temporal Patterns"/>
    </td>
  </tr>
  <tr>
    <td width="50%" valign="top">
      <h3>Weather Impact</h3>
      <img src="screenshots/DA_Cycling%20in%20Paris_3.png" width="100%" height="230" alt="Weather Impact"/>
    </td>
    <td width="50%" valign="top">
      <h3>Cycling Flows</h3>
      <img src="screenshots/DA_Cycling%20in%20Paris_4.png" width="100%" height="230" alt="Cycling Flows"/>
    </td>
  </tr>
</table>

---

## Team

* Shraddha Agadi
* Lorena Brockmann
* Rocío Piñero

<div align="center">

[![LinkedIn](https://img.shields.io/badge/LinkedIn-0A66C2?style=flat-square&logo=linkedin&logoColor=white)](https://linkedin.com/in/rociobpinero)
[![GitHub](https://img.shields.io/badge/GitHub-181717?style=flat-square&logo=github&logoColor=white)](https://github.com/rbpinero)
[![Email](https://img.shields.io/badge/Email-EA4335?style=flat-square&logo=gmail&logoColor=white)](mailto:rbpinero@gmail.com)

<img src="https://capsule-render.vercel.app/api?type=waving&color=0:FF595E,20:FF924C,40:FFCA3A,60:8AC926,80:1982C4,100:6A4C93&height=90&section=footer" width="100%" alt="Footer"/>

</div>
