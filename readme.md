# Traffic Analysis Dashboard & Insights

A comprehensive analysis of road traffic accidents (RTA) dataset with data cleaning, exploratory data analysis, and interactive dashboards.

## Project Overview

This project analyzes road traffic accident data to identify patterns, causes, and risk factors. It includes data cleaning pipelines, interactive dashboards, and actionable insights for traffic safety improvement.

## Project Structure

```
TrafficAnalysis/
├── data/                      # Raw data folder
│   └── RTA Dataset.csv        # Original dataset (32 columns, multiple accident records)
├── cleaned_data/              # Processed & cleaned datasets
│   └── [cleaned files here]
├── dashboard/                 # Interactive dashboards
│   └── [dashboard files here]
├── screenshots/               # Dashboard & analysis screenshots
├── insights.md                # Key findings and recommendations
├── readme.md                  # This file
└── [analysis scripts]
```

## Dataset Description

### Source
**RTA Dataset.csv** - Road Traffic Accident records with comprehensive incident details

### Dataset Columns (32 fields)

#### **Temporal Information**
1. **Time** - Time of accident occurrence
2. **Day of the week** - Day when accident happened

#### **Driver Information**
3. **Age band of the driver** - Driver's age group
4. **Sex of the driver** - Driver's gender
5. **Education level** - Driver's educational qualification
6. **Driver experience** - Years of driving experience
7. **Vehicle driver relation** - Relationship status (owner/hired/etc.)

#### **Vehicle Information**
8. **Type of vehicle** - Vehicle classification (car, truck, motorcycle, etc.)
9. **Owner of vehicle** - Vehicle ownership details (noted as NA in dataset)
10. **Service year of vehicle** - Year vehicle was registered/serviced
11. **Defect of vehicle** - Mechanical or structural defects

#### **Road & Location Information**
12. **Area of accident occurred** - Geographic location/region
13. **Lanes of medians** - Number of road lanes/median configurations
14. **Road alignment** - Straight, curved, etc.
15. **Types of junctions** - T-junction, Y-junction, roundabout, etc.
16. **Road surface types** - Asphalt, concrete, gravel, etc.
17. **Road surface conditions** - Dry, wet, pothole, etc.

#### **Environmental Conditions**
18. **Light conditions** - Daylight, night, dawn, dusk, etc.
19. **Weather conditions** - Clear, rain, fog, snow, etc.

#### **Accident Details**
20. **Type of collision** - Head-on, side-swipe, rear-end, etc.
21. **No. of vehicles involved** - Count of vehicles in accident
22. **No. of casualties** - Total number of people injured/killed
23. **Vehicle movement** - Parked, moving, turning, etc.
24. **Cause of accident** - Primary cause (speeding, distraction, mechanical failure, etc.)
25. **Accident severity** - Fatal, severe, slight, etc.

#### **Casualty Information**
26. **Casualty class** - Injured, fatal, etc.
27. **Sex of casualty** - Gender of affected person
28. **Age band of casualty** - Age group of affected person
29. **Casualty severity** - Severity level of injuries
30. **Work of casualty** - Occupation of affected person
31. **Fitness of casualty** - Physical/health status
32. **Pedestrian movement** - Movement pattern of pedestrians involved

## Data Cleaning Process

The raw dataset undergoes cleaning steps to handle:
- Missing values
- Data type conversions
- Standardization of categorical values
- Removal of duplicates
- Outlier detection and handling
- Feature engineering where applicable

Cleaned datasets are stored in the `cleaned_data/` folder.

## Dashboards

Interactive dashboards are built to visualize:
- Accident frequency trends
- Risk factors by driver demographics
- Geographic accident distribution
- Environmental conditions impact
- Vehicle type involvement
- Casualty statistics
- Time-based patterns (hourly, daily, weekly)

View dashboards in the `dashboard/` folder.

## Key Insights

Major findings and recommendations are documented in [insights.md](insights.md), including:
- Primary causes of accidents
- High-risk driver demographics
- Critical road conditions
- Preventive measures
- Policy recommendations

## Tools & Technologies

- **Data Processing**: Python (pandas, numpy)
- **Visualization**: Plotly, Matplotlib, Seaborn
- **Dashboard**: Plotly Dash / Power BI / Tableau
- **Analysis**: Exploratory Data Analysis (EDA), Statistical Analysis

## Getting Started

1. **Explore the raw data**: Review `data/RTA Dataset.csv`
2. **Check cleaned datasets**: See `cleaned_data/` folder
3. **View dashboards**: Open files in `dashboard/` folder
4. **Read insights**: Check [insights.md](insights.md) for key findings

## Contact & Questions

For questions about this analysis, refer to the documentation files or check the specific dashboard/insight documents.

---
*Last Updated: February 2026*