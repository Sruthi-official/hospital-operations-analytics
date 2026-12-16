# Tableau Capstone Project

## Project Summary

This project is a hospital operations analytics dashboard built in Tableau.

The hospital wants to understand its visits, patients, costs and insurance. The data is synthetic. It has 5 tables: encounters, patients, payers, organizations and procedures. It covers 27,891 visits and 974 patients from 2011 to 2022.

The project answers questions like these:
- How many visits does the hospital get over time?
- Who are the patients?
- Who pays for the care?
- What care does the hospital give?

The workbook has 4 dashboard pages and a Tableau Story:
- Overview
- Patients
- Cost and Insurance
- Care and Procedures

## Tableau Public Link

The dashboard is not published on Tableau Public yet. The "Save to Tableau Public As..." option was not available in my Tableau, so the packaged workbook is provided instead.

File: `tableau_workbook/hospital_operations_analytics_final.twbx`

## Key Insights

- **Visits are stable.** The trend line is flat (R-Squared 0.0003, P-value 0.83). The hospital gets about 100 visits each month. Staff and beds can be planned for steady demand.
- **One month is very high.** February 2014 has about 900 visits. 840 of them have one visit description. This month should be checked in the source data and left out when planning.
- **Older patients are most of the visits.** The 65+ group has 18,883 of 27,891 visits (67.7%). Services should be planned for older adults.
- **Government insurance covers the most.** Medicaid covers 94.0%, Dual Eligible 89.2%, Medicare 78.0% and Blue Cross Blue Shield 69.1%. Other insurers are near 0%. The hospital depends a lot on government plans.
- **Three procedures are a big part of the work.** The top 3 procedures (a health assessment, hospice care and depression screening) are about 41% of the share shown on the chart. Staff and time should be ready for them.

## Tableau Features Used

- **Data:** extract, relationships between 5 tables, data types, date hierarchies, groups, bins
- **Calculations:** calculated fields (string, date, logical and numeric), row-level and aggregate calculations
- **LOD:** FIXED and EXCLUDE LOD expressions
- **Table calculations:** running total and moving average
- **Parameters:** Top N and Select Metric
- **Analytics:** trend line and reference lines
- **Dashboards:** KPI cards, containers, filters with set scope, dynamic titles, tooltips
- **Interactivity:** filter, highlight and URL actions, navigation buttons
- **Story:** Tableau Story with 5 story points
- **Quality:** KPI validation, testing, performance review, peer test

## Data and Limitations

**Source:** Synthetic hospital data in 5 tables. Personal columns, such as names and ID numbers, were hidden before the final workbook was saved.

**Preparation:** Data types were checked. Missing values, duplicates and groups were reviewed. The cleaning steps are in the data-quality log in `docs/`.

**Validation:** All KPIs were checked against a second source (Excel or Power Query). They match.

**Limitations:**
- Forecasting was not used because the data is synthetic.
- The February 2014 spike may pull the trend line.
- No patients aged 0-17 are in the data.
- 89 visits have zero cost. They are kept in the averages.
- The 30-day readmission KPI was not built. It was planned in the requirements, but the readmission flag uses a table calculation and cannot work as a single KPI card. It is future work.
- The dashboard is not published on Tableau Public.

## Repository Contents

- `data/` – data that is safe to share
- `docs/` – requirements document (DAD, BRD and FRD), data dictionary, data-quality log, QA checklist, issue log and daily reports
- `tableau_workbook/` – draft and final `.twbx` files
- `screenshots/` – dashboard pages, Story and key interactions
- `README.md` – this file

## Author

Sruthi
