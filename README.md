<div align="center">

# 🌾 Agriculture Trend Analyzer

### Interactive Agricultural Data Analysis with Microsoft Power BI

<p>
  <img src="https://img.shields.io/badge/Power%20BI-Dashboard-F2C811?logo=powerbi&logoColor=black" alt="Power BI">
  <img src="https://img.shields.io/badge/Domain-Data%20Analytics-2E8B57" alt="Data Analytics">
  <img src="https://img.shields.io/badge/Project-Academic%20Analytics%20Project-blue" alt="Academic Analytics Project">
</p>

**Turning historical crop production data into clear insights on yield, growth, seasons, and regional performance.**

</div>

---

## 📌 Project Overview

Agriculture is central to India's economy, employment, and food security. Yet agricultural performance varies across crops, states, districts, and seasons. Historical production data can reveal important patterns, but those patterns are difficult to interpret when information is spread across raw tables.

**Agriculture Trend Analyzer** is a data analytics and visualization project developed using **Microsoft Power BI**. It transforms historical agricultural data into an interactive dashboard for exploring crop production, average yield, growth trends, seasonal performance, and regional differences.

The project combines data cleaning and transformation, analytical calculations using DAX, and visual storytelling through KPI cards, charts, maps, tables, and interactive filters.

> **Project focus:** Historical data analysis and interactive reporting. The project report includes a five-year yield forecast visualization, but does not document a machine-learning forecasting model or its methodology.

## 🎯 Problem Statement

Agricultural stakeholders need a practical way to understand how crop production and yield change over time and across regions. Seasonal variation and regional differences make planning challenging. The project addresses the difficulty of extracting useful insights from historical agricultural datasets by bringing key measures and comparisons into a centralized, interactive analytical view.

## 🎯 Objectives

- Analyze historical crop production data across regions, crops, and seasons.
- Identify long-term trends, seasonal fluctuations, and cyclical patterns.
- Use rolling moving averages to make underlying trends easier to interpret.
- Measure year-over-year (YoY) and period-over-period growth.
- Compare agricultural performance across states and districts.
- Identify high-performing and low-performing regions and crops.
- Build an interactive Power BI dashboard with filters and drill-down exploration.
- Present data-driven insights that can support agricultural planning and decision-making.

## 🧰 Tools & Technologies

| Tool / Technology | How it was used |
|---|---|
| **Microsoft Power BI** | Data modelling, DAX calculations, dashboard development, and visualization |
| **Power Query Editor** | Data cleaning, preprocessing, and transformation |
| **DAX (Data Analysis Expressions)** | Measures and analytical calculations, including production, growth, and moving averages |
| **Microsoft Excel** | Initial data exploration and validation, as described in the project report |

## 🔄 Project Workflow

```text
Historical Agricultural Data
             │
             ▼
      Data Collection
             │
             ▼
   Data Understanding & Exploration
             │
             ▼
   Data Cleaning & Preprocessing
        (Power Query)
             │
             ▼
 Data Transformation & Feature Creation
             │
             ▼
       Data Modelling
             │
             ▼
      DAX Calculations
             │
             ▼
  Interactive Power BI Dashboards
             │
             ▼
     Analysis & Insight Generation
             │
             ▼
       Reporting & Decision Support
```

### 1. Data Collection and Exploration

Historical agricultural data is imported for analysis. The project report identifies key attributes such as state, district, crop, season, area, and production. The dataset is explored to understand its structure, data types, completeness, and potential inconsistencies.

### 2. Data Cleaning and Preprocessing

Data preparation is performed using **Power Query Editor**. The documented preparation workflow covers:

- Handling missing values.
- Removing duplicate records.
- Correcting data errors and inconsistencies.
- Standardizing crop names, regional attributes, and seasonal values.
- Preparing a structured dataset for modelling and visualization.

### 3. Data Transformation and Modelling

The prepared data is organized for analysis. The project report describes creating time-related fields, including year, date, and time hierarchy, to support time-series analysis. Data relationships and hierarchies support filtering and reporting.

### 4. DAX-Based Analysis

DAX measures are used to calculate and analyze key agricultural metrics, including:

- Total production.
- Average yield.
- Growth percentage.
- Year-over-year growth.
- Rolling or moving average yield.

These measures support comparisons across time periods and filter selections.

### 5. Dashboard Development

The analysis is presented through interactive Power BI dashboard pages. KPI cards, charts, maps, tables, and slicers allow users to explore the data from different perspectives.

### 6. Validation and Insight Generation

The project report describes validating the dashboard with sample data and reviewing accuracy, performance, and usability. The resulting views support comparisons across crops, states, districts, seasons, and years.

## 📊 Dashboard Preview

The following screenshots are taken from the Power BI dashboard supplied with this project. They show two complementary views of the analysis.

### 1. Agricultural Performance Overview

![Agricultural performance overview dashboard](<img width="1690" height="931" alt="Dashboard" src="https://github.com/user-attachments/assets/fb1db45c-f1bb-451b-8775-abb9b6338618" />)

This view brings together the headline KPIs and historical performance analysis:

- **Total production:** 141.18bn
- **Average yield:** 41.65
- **Growth:** 15.29%
- **Top state by average yield:** Puducherry (763.60)
- Average yield and moving average yield by crop year.
- Year-over-year growth visualization.
- Average yield by season.
- State-wise average-yield table with conditional formatting.
- State, district, crop, and season filters.

### 2. Regional Performance and Growth Analysis

![Regional performance and growth dashboard](<img width="731" height="402" alt="01" src="https://github.com/user-attachments/assets/7b951659-eabc-4be2-9442-c256bf8082e9" />)

This view focuses on geographic comparisons and growth patterns:

- Top five and bottom five states by average yield.
- Five-year yield forecast visualization as displayed in the report.
- State-wise growth percentage matrix with positive and negative variations.
- Geographic and category filters for focused exploration.

### 3. Crop and Soil Analysis

The project report also includes a separate crop and soil dashboard view (shown on page 12 of the original project report), containing:

- Soil type distribution.
- Soil fertility index and state-level soil fertility comparison.
- Highest-production crops.
- Crop contribution by season.
- KPI cards for total production, average yield, soil fertility index, and top crop by production.

### Interactive Exploration

The dashboard includes filters and slicers for dimensions such as state, district, crop, season, and soil type. These controls allow users to narrow the analysis and explore corresponding charts and metrics dynamically. The project report also describes drill-down exploration.

## 📈 Key Results & Findings

The following figures are reported in the project document and dashboard screenshots.

| Metric | Reported value |
|---|---:|
| Total crop production | **141.18bn** |
| Average yield | **41.65** |
| Overall growth percentage | **15.29%** |
| Top state by average yield | **Puducherry — 763.60** |
| Soil fertility index (dashboard KPI) | **49.34** |
| Top crop by production (dashboard KPI) | **Coconut** |

*Note: The dashboard displays total production as 141.18bn. The report does not define the underlying production unit or provide a detailed definition and calculation period for every KPI.*

### Regional Performance

The dashboard's regional comparison ranks states by average yield:

| Top five states | Average yield | Bottom five states | Average yield |
|---|---:|---|---:|
| Puducherry | 763.60 | Mizoram | 2.27 |
| Kerala | 381.27 | Chhattisgarh | 2.18 |
| Punjab | 345.75 | Himachal Pradesh | 1.94 |
| Andaman and Nicobar Islands | 343.55 | Jammu and Kashmir | 1.54 |
| Goa | 199.16 | Sikkim | 1.31 |

These are the rankings shown in the regional dashboard screenshot. They are rankings by **average yield**, not by total production or growth rate.

### Seasonal Trends

- The report identifies variation in productivity across seasons.
- Rabi and Kharif are described in the report as seasons with relatively higher average yield than other seasonal categories.
- Seasonal comparisons allow users to explore differences in crop performance across agricultural cycles.

### Time-Series and Growth Insights

- Average yield fluctuates across the analyzed years.
- The moving-average visualization is used to smooth short-term variation and make longer-term patterns easier to observe.
- YoY growth views show positive and negative changes across states and periods.
- The report presents a five-year yield forecast visualization and describes it as indicating gradual improvement. The forecasting method is not specified in the document.

### Business Value

The dashboard turns historical agricultural records into a more accessible analytical view. It can help users:

- Compare agricultural performance across states, districts, crops, and seasons.
- Identify regional differences and areas that may need further investigation.
- Understand longer-term yield movement alongside short-term fluctuations.
- Track growth across time periods.
- Explore crop and soil-related patterns in one reporting environment.
- Support informed discussions around agricultural planning and resource allocation.

The dashboard is an exploratory and decision-support tool. Its findings should be interpreted alongside relevant local context and other agricultural information.

## 🧱 Project Scope & Limitations

### Included in this project

- Historical agricultural data analysis.
- Data cleaning and preprocessing.
- Data transformation and modelling.
- DAX-based measures and calculations.
- Time-series and growth analysis.
- Moving-average analysis.
- Interactive Power BI visualizations and filtering.
- Regional, seasonal, crop, and soil-related dashboard views.

### Outside the documented scope

The project report identifies the following as limitations or possible future enhancements:

- Real-time agricultural data integration.
- Machine-learning-based predictive modelling.
- Direct integration of weather, rainfall, soil-quality, and market-price datasets as external explanatory factors.
- Live monitoring through IoT or satellite data.

The reliability of the findings depends on the quality, completeness, and definitions of the underlying dataset.

## 🚀 Future Enhancements

Potential extensions described in the project report include:

1. **Real-time data integration:** Connect satellite imagery, weather systems, and IoT-enabled farming devices.
2. **Additional agricultural datasets:** Incorporate rainfall, temperature, soil quality, irrigation, and fertilizer information.
3. **Advanced geospatial analytics:** Expand regional exploration with interactive maps and spatial comparisons.
4. **Predictive analytics:** Develop and validate forecasting models using suitable historical and external data.
5. **Cloud and mobile access:** Make dashboards accessible to users across locations and devices.
6. **Role-based reporting:** Create tailored views for farmers, policymakers, agribusinesses, and researchers.
7. **Automated reporting:** Provide scheduled or customized reports for recurring agricultural monitoring.

## 📁 Repository Structure

This repository documents the Power BI analytics project. It contains the project explanation and dashboard screenshots rather than application source code.

```text
agriculture-trend-analyzer/
│
├── README.md
└── images/
    ├── dashboard-overview.png
    └── regional-performance.png
```

If the Power BI `.pbix` file becomes available later, it can be added in a dedicated `dashboard/` folder.

## 🎓 Project Information

| Detail | Information |
|---|---|
| Project title | Agriculture Trend Analyzer |
| Project number | DA-11 |
| Group | DivAGroup11 |
| Course | Data Analytics |
| Institution | Medicaps University – Datagami Skill Based Course |
| Academic year | 2026–2027 |
| Industry mentor | Mr. Rishabh Tripathi |
| University mentor | Dr. Amrita Baid More |

### Project Contributors

| Student | Enrolment number |
|---|---|
| Anushka Sirotiya | MS23MS303009 |
| Bhumi Agrawal | MS23MS303014 |
| Shraddheya Patidar | MS23MS303051 |
| Amit Kumar Sharma | MS23MS303005 |
| Aman Patidar | MS24MS5010047 |

## 📝 Conclusion

Agriculture Trend Analyzer demonstrates how data preparation, analytical calculations, and interactive business intelligence visualizations can be combined to explore agricultural performance.

Using Power Query, data modelling, DAX, and Power BI dashboards, the project organizes historical crop data into views of production, yield, growth, seasonal variation, regional performance, and soil-related indicators.

The result is a practical analytics project that makes historical agricultural information easier to explore and interpret, while providing a foundation for future work in predictive analytics, real-time monitoring, and digital agriculture.

---

<div align="center">

**Built with Microsoft Power BI · Data Analytics Project · Medicaps University – Datagami**

</div>
