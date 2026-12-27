# data-analytics-winter-internship
Data cleaning, audit, and exploratory analysis of Indian Monsoon Rainfall (1901–2021) for the YuvaIntern Data Analytics Winter Internship


Data Analytics Winter Internship — Indian Monsoon Rainfall Analysis (1901–2021)

Data cleaning, audit, and exploratory analysis of Indian Monsoon Rainfall (1901–2021) for the YuvaIntern Data Analytics Winter Internship.
This repository contains datasets, data cleaning logs, scripts, and weekly analytical reports completed during my Data Analytics Winter Internship at YuvaIntern.

📊 Project Overview

The project analyzes historical monsoon rainfall patterns across India from 1901 to 2021, covering 36 meteorological subdivisions and 4,332 records across 7 core attributes (subdivision, YEAR, JUN, JUL, AUG, SEP, and JUN-SEP).
• Dataset Source: Indian Monsoon Rainfall Dataset (Kaggle)
• Tools Used: Microsoft Excel, Google Sheets, Python (Pandas / Matplotlib), Power BI

📁 Repository Structure

Show Code
Download diagram SVG

✅ Weekly Progress


Week 1: Find and Clean the Data

• Data Audit: Verified 4,332 rows and 7 columns with zero exact duplicates and zero blank cells.
• Sentinel Values: Identified -99.9 sentinel values representing missing observations and flagged them for conversion to NA/blank prior to statistical aggregation.
• Standardization & Formatting: Trimmed extra whitespace, standardized subdivision text casing, enforced numeric types (int for years, float in mm for rainfall), and converted the raw sheet into a structured Excel table.
• Consistency & Spelling Checks: Documented historical subdivision labels (CHATHISGARH, UTTARANCHAL) and audited JUN-SEP totals against the sum of monthly columns (flagging 19 rows with discrepancies > 0.2 mm).
• Key Baseline Metrics (JUN–SEP):
	• Mean Seasonal Rainfall: 1057.11 mm
	• Median Seasonal Rainfall: 877.30 mm
	• Wettest Subdivision (Avg): Coastal Karnataka (2977.21 mm)
	• Driest Subdivision (Avg): West Rajasthan (264.38 mm)
	• Wettest / Driest Year (Mean): 1961 (1252.29 mm) / 1972 (817.41 mm)

Week 2: Analyse with Formulas (In Progress)

• Applying spreadsheet formulas and aggregations to answer core analytical questions on seasonal trends, drought/surplus years, and monthly rainfall shares.
