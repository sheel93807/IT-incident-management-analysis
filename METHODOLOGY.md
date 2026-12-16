# Technical methodology and reference notes

[Return to the business case study](README.md)

These notes preserve the original project documentation. Recommendations are prospective; see the main README for the concise interpretation and verification boundaries.

This project analyzes 24,918 incidents and 141,712 ServiceNow event records using Python, SQL Server, and Power BI.

The goal was to identify trends in SLA performance, reassignment activity, incident categories, assignment group performance, priority management, reopen behavior, and monthly operational performance.

---

## Tools Used

- Python
- SQL Server
- Power BI

---

## Dataset

- Source: UCI Machine Learning Repository
- Platform: ServiceNow
- Event Records: 141,712
- Unique Incidents: 24,918
- Reporting Period: February 2016 – February 2017

---

## Key Findings

- Incidents with 3+ reassignments averaged **429.20 resolution hours** compared with **94.98 hours** for incidents without reassignment.
- SLA compliance decreased from **77.07%** to **25.00%** as reassignment activity increased.
- Group 70 handled **7,905 incidents** while maintaining **82.88% SLA compliance**.
- Reopened incidents averaged **457.37 resolution hours** compared with **174.86 hours** for incidents that were not reopened.

---

## Dashboard Pages

### Executive Overview

[Executive Overview](01_Executive_Overview.png)

### Reassignment Analysis

[Reassignment Analysis](02_Reassignment_Analysis.png)

### Category Performance

[Category Performance](03_Category_Performance.png)

### Assignment Group Performance

[Assignment Group Performance](04_Assignment_Group_Performance.png)

### Priority & Reopen Analysis

[Priority and Reopen Analysis](05_Priority_and_Reopen_Analysis.png)

### Monthly Performance Trends

[Monthly Performance Trends](06_Monthly_Performance_Trends.png)

### Data & Methodology

[Data and Methodology](07_Data_and_Methodology.png)


---

## Files Included

- [Power BI template (.pbit)](IT_Incident_Managment_Analysis.pbit)
- [Dashboard PDF](IT_Incident_Managment_Analysis_PowerBI_TO_PDF.pdf)
- [SQL analysis script](IncidentProject_SQL_Analysis.sql)
- [SQL reporting views](IncidentProject_SQL_Views.sql)
- [Python notebook](IncidentProject_Analysis.ipynb)

## Limitations

The dataset covers February 2016–February 2017. Reassignment and reopen comparisons are descriptive associations; they do not establish that those events caused longer resolution times. The findings describe this dataset rather than current ServiceNow performance.

---

## About Me

Jake Sheeler

M.S. Applied Data Analytics

Project completed October 7, 2026.

## Validation details from the saved notebook

- Latest-event records and aggregated incident history are joined by incident number after grouping history by incident number. The saved output contains 24,918 rows and 24,918 unique IDs. This verifies output grain but not all match semantics.
- The notebook reports 1,556 missing resolution timestamps and zero invalid resolution or closure sequences. Resolution analysis requires a valid incident ID and nonnegative elapsed time with both timestamps present.
- All 24,918 incident SLA statuses are known in the saved summary. SQL conditional aggregation treats any value other than 1 as zero; if future datasets contain unknown SLA values, explicitly align denominator rules with the notebook before reporting.
- The analysis scripts use group aggregation and window functions, not SQL joins between raw event tables. The incident history join is in Python.
