# **Flight Accident Analysis**

## Business Overview
This project analyzes aircraft accident data to identify safety risks, accident patterns, and severity outcomes across different aircraft types. The analysis is based on data cleaning and EDA with interactive Tableau dashboards to support data-driven safety and operational decisions.

The main objective is to identify low-risk and high-risk aircraft, understand damage severity, and analyze accident trends over time.

## Data Source
The dataset is from the National Transportation Safety Board that includes aviation accident data from 1962 to 2023 about civil aviation accidents and selected incidents in the United States and international waters.

### Key Columns Used
- type: Aircraft type  
- fat: Number of fatalities per accident  
- dmg: Damage severity level  
- operator: Aircraft operator  
- acc_date: Date of the accident  

## Tools & Technologies
- Python
- pandas (data cleaning and analysis)  
- matplotlib (data visualization)  
- VS Code (development environment)  
- Tableau Web (interactive dashboards)  

## Data Preparation
The data preparation process included:
- Cleaning and standardizing column names
- Converting accident dates to datetime format
- Handling missing values
- Ensuring each record represents one accident

A cleaned dataset was exported as `flight_clean_csv` for analysis and visualization.

## Analysis & Visualizations
The following analyses were conducted:

- Aircraft Risk Analysis: Calculated average fatalities per accident by aircraft type
- Accident Frequency Analysis: Identified the lowest aircraft types involved in accidents
- Fatality Analysis: Determined aircraft types associated with the lowest total fatalities
- Damage Severity Analysis: Examined the distribution of damage levels across accidents
- Visual outputs seaborn.
## Insights
- Aircraft risk varies significantly across different aircraft types.
- Some aircraft types appear frequently in accident records but have relatively low fatality severity.
- A small number of aircraft types account for a disproportionately high number of fatalities.
- Higher damage severity levels are strongly associated with fatal outcomes.

## Recommendations
- Prioritize aircraft types with lower average fatalities per accident when making acquisition or leasing decisions.
- Conduct detailed safety audits for aircraft types associated with high fatality rates.
- Strengthen maintenance schedules and pilot training for aircraft types frequently involved in accidents.
- Use damage severity patterns to inform insurance coverage and financial planning.
- Maintain interactive dashboards to continuously monitor aircraft risk and accident trends.

## Tableau
- An interactive Tableau dashboard was created to visually explore aircraft accident risk and safety patterns.
 ### Dashboard Features
- Aircraft type frequency analysis
- Fatality rate
- Damage severity distribution
click the link https://public.tableau.com/authoring/Tableau_Project1InteractiveDashboard/AverageFatilities/Dashboard%201#2