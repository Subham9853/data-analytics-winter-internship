# data-analytics-winter-internship
Data cleaning, audit, and exploratory analysis of Indian Monsoon Rainfall (1901–2021) for the YuvaIntern Data Analytics Winter Internship

# Indian Monsoon Rainfall Analysis
### Yuva Intern | Data Analytics Winter Internship | Week 1–4

![Python](https://img.shields.io/badge/Python-3.x-blue?logo=python)
![Pandas](https://img.shields.io/badge/Pandas-Data_Analysis-150458?logo=pandas)
![NumPy](https://img.shields.io/badge/NumPy-Numerical_Computing-013243?logo=numpy)
![Matplotlib](https://img.shields.io/badge/Matplotlib-Visualization-11557c)
![Seaborn](https://img.shields.io/badge/Seaborn-Visualization-4c72b0)
![Jupyter](https://img.shields.io/badge/Jupyter-Notebook-orange?logo=jupyter)
![Status](https://img.shields.io/badge/Internship-4_Weeks-success)

## Project Overview

This repository documents my four-week practical learning journey during the **Yuva Intern Data Analytics Winter Internship**.

The project focuses on analysing historical Indian monsoon rainfall data to identify meaningful patterns, understand geographical and seasonal variations, create insightful visualisations and communicate data-driven findings.

The project uses historical rainfall observations across 36 Indian subdivisions, covering the period from 1901 to 2021.

Throughout the internship, I worked through four major stages:

1. Finding and cleaning real-world data.
2. Analysing data using spreadsheet formulas and pivot tables.
3. Creating visualisations and an analytical dashboard.
4. Preparing an insights report with findings and recommendations.

## Internship Objectives

- Understand the complete data analytics workflow.
- Collect and prepare real-world datasets.
- Perform data cleaning and transformation.
- Apply spreadsheet formulas and pivot tables.
- Conduct exploratory data analysis using Python.
- Create meaningful charts and dashboards.
- Extract insights and communicate analytical findings.
- Develop recommendations based on data.

---

## Weekly Progress and Deliverables

### Week 1: Find and Clean the Data

**Objective:** Download a dataset and prepare it for analysis.

Activities performed:

- Selected a historical Indian monsoon rainfall dataset.
- Identified the dataset's source, structure and important attributes.
- Examined the number of records and columns.
- Inspected missing values and data inconsistencies.
- Cleaned the dataset using spreadsheet/data-cleaning techniques.
- Identified and handled missing-data indicators.
- Documented the data-cleaning operations.
- Developed five analytical questions to investigate using the dataset.

**Five analytical questions:**

1. Which monsoon month receives the highest average rainfall?
2. Which Indian subdivisions receive the highest and lowest average rainfall?
3. How does rainfall vary across different years?
4. What patterns can be identified in decade-wise rainfall averages?
5. What geographical differences exist in Indian monsoon rainfall?

**Deliverables:**
- Original dataset.
- Cleaned dataset.
- Data-cleaning documentation.
- Five analytical questions.
- Before-and-after data screenshots.

### Week 2: Analyse with Formulas

**Objective:** Use spreadsheet formulas and pivot tables to calculate important statistics and answer analytical questions.

Activities performed:

- Applied spreadsheet formulas to calculate key metrics.
- Used SUM and AVERAGE for numerical summaries.
- Used COUNTIF and SUMIF for conditional calculations.
- Used MAX and MIN to identify extreme values.
- Explored VLOOKUP/XLOOKUP and IF for conditional and lookup operations.
- Created two pivot tables to summarise the dataset.
- Analysed rainfall patterns using grouped summaries.
- Documented findings with numerical evidence.

**Key analytical areas:**
- Monthly rainfall averages.
- Subdivision-wise rainfall comparisons.
- Year-wise rainfall summaries.
- Identification of maximum and minimum rainfall values.

**Deliverables:**
- Spreadsheet containing formulas.
- Two pivot tables.
- Numerical answers to analytical questions.
- Formula and pivot-table screenshots.

### Week 3: Visualise the Data

**Objective:** Transform numerical data into meaningful visual insights.

Tools used:
- Python
- Pandas
- NumPy
- Matplotlib
- Seaborn

Activities performed:

- Analysed the cleaned rainfall dataset using Python.
- Calculated monthly, annual and subdivision-wise averages.
- Created five different data visualisations.
- Added appropriate chart titles and axis labels.
- Extracted one-line insights from each chart.
- Combined important metrics and charts into a dashboard.

**Five visualisations:**

1. Annual Rainfall Trend
2. Monthly Rainfall Comparison
3. Top 10 Rainfall Subdivisions
4. Rainfall Distribution
5. Decade-wise Rainfall Trend

**Dashboard:** A consolidated dashboard containing visualisations and key performance indicators.

**Deliverables:**
- Five analytical charts.
- Rainfall dashboard.
- Chart-wise insights.
- Python analysis outputs.

### Week 4: Write the Insights Report

**Objective:** Present analytical findings and provide practical recommendations.

Activities performed:

- Summarised the dataset and analytical methodology.
- Prepared six key findings supported by numerical results and charts.
- Interpreted geographical and seasonal rainfall differences.
- Identified historical rainfall variations.
- Developed three actionable recommendations.
- Documented the limitations of the analysis.
- Prepared a structured insights report.

**Key findings:**

1. July has the highest average monthly rainfall, approximately 345.1 mm.
2. Coastal Karnataka has the highest long-term average rainfall among the subdivisions.
3. West Rajasthan has the lowest long-term average rainfall among the subdivisions.
4. The mean seasonal rainfall is approximately 1,059.8 mm, compared with a median of 878.8 mm.
5. The highest annual average across available subdivisions occurred in 1961.
6. Decade-wise rainfall averages fluctuate rather than following a consistent direction.

**Three recommendations:**

1. Improve regional water-resource planning using subdivision-specific rainfall patterns.
2. Develop region-specific agricultural advisories based on seasonal rainfall differences.
3. Strengthen rainfall monitoring and early-warning communication using historical and current observations.

**Deliverables:**
- Six key findings.
- Three practical recommendations.
- Limitations and conclusion.
- Final insights report.

---

## Dataset Information

| Attribute | Description |
|---|---|
| Dataset | Indian Monsoon Rainfall |
| Number of records | 4,332 |
| Number of subdivisions | 36 |
| Time period | 1901–2021 |
| Number of columns | 7 |
| Measurement unit | Millimetres (mm) |

### Dataset Features

| Column | Description |
|---|---|
| subdivision | Indian geographical subdivision |
| YEAR | Observation year |
| JUN | June rainfall |
| JUL | July rainfall |
| AUG | August rainfall |
| SEP | September rainfall |
| JUN-SEP | Total June–September rainfall |

## Data Cleaning and Preparation

The dataset was inspected and prepared before analysis.

Major preparation activities included:

- Identifying missing-data indicators.
- Replacing `-99.9` with `NaN`.
- Checking duplicate subdivision-year records.
- Preparing numerical columns for analysis.
- Calculating monthly and seasonal rainfall summaries.

The original dataset contained 32 occurrences of the `-99.9` missing-data marker across 10 affected records.

## Key Technologies

| Technology | Application |
|---|---|
| Microsoft Excel / Google Sheets | Data cleaning, formulas and pivot tables |
| Python | Data analysis |
| Pandas | Data manipulation |
| NumPy | Numerical operations |
| Matplotlib | Data visualisation |
| Seaborn | Statistical visualisation |
| Jupyter Notebook | Interactive analysis |
| Git and GitHub | Version control and project hosting |

## Project Structure

```text
Indian-Monsoon-Rainfall-Analysis/
│
├── data/
│   ├── raw/
│   │   └── original_dataset.csv
│   └── cleaned/
│       └── cleaned_dataset.csv
│
├── notebooks/
│   ├── data_cleaning.ipynb
│   ├── exploratory_data_analysis.ipynb
│   └── rainfall_visualization.ipynb
│
├── visualizations/
│   ├── 01_yearly_trend.png
│   ├── 02_monthly_average.png
│   ├── 03_top_subdivisions.png
│   ├── 04_rainfall_distribution.png
│   ├── 05_decade_trend.png
│   └── rainfall_dashboard.png
│
├── reports/
│   ├── Week1_Data_Cleaning_Report.docx
│   ├── Week2_Formula_Analysis_Report.docx
│   ├── Week3_Visualization_Report.docx
│   └── Week4_Insights_Report.docx
│
├── README.md
└── requirements.txt
```

*The structure above is recommended; include only files that actually exist in your repository.*

## Overall Learning Outcomes

Through this four-week internship, I gained practical experience in:

- Understanding and preparing real-world datasets.
- Data cleaning and handling missing values.
- Using spreadsheet formulas and pivot tables.
- Performing Exploratory Data Analysis (EDA).
- Analysing numerical data using Python.
- Creating meaningful visualisations.
- Developing analytical dashboards.
- Extracting data-driven insights.
- Communicating findings through structured reports.
- Making practical recommendations based on analytical evidence.

## Limitations

- The dataset contains monthly and seasonal observations rather than daily rainfall.
- The reported averages are not area-weighted estimates of all-India rainfall.
- Descriptive analysis cannot independently establish the causes of rainfall changes.
- The 2020s group contains only 2020 and 2021.
- Historical averages alone cannot accurately predict future rainfall.

## Conclusion

This internship project demonstrates the complete data analytics workflow, starting from dataset collection and cleaning to numerical analysis, visualisation and insight reporting.

By analysing historical Indian monsoon rainfall, the project identifies important seasonal and geographical variations and demonstrates how raw data can be transformed into meaningful information.

It also strengthened my practical understanding of spreadsheet analysis, Python programming, exploratory data analysis, data visualisation and analytical communication.

## Author

**Subham Behera**

Data Analytics Intern | Python | Data Analysis | Data Visualisation

**Internship:** Yuva Intern – Data Analytics Winter Internship

---

*This repository represents my four-week practical learning journey and project deliverables during the Yuva Intern Data Analytics Winter Internship.*



