# IT Service Performance | Incident Handoffs & SLA Analysis

**Tech stack:** Python (Pandas, NumPy) · SQL Server · Power BI

Service desk leaders need to identify incident patterns associated with missed service-level agreements (SLAs) and slow resolution. This project transforms 141,712 ServiceNow event records into 24,918 unique incidents and compares handoffs, resolution times and SLA outcomes. **Incidents with three or more reassignments averaged 429.20 resolution hours versus 94.98 without reassignments, approximately 4.5 times as long.**

**Audience:** IT support managers, service delivery leaders and business systems analysts.

## Dashboard

![Reassignment Analysis](02_Reassignment_Analysis.png)

[Executive overview](01_Executive_Overview.png) · [Categories](03_Category_Performance.png) · [Assignment groups](04_Assignment_Group_Performance.png) · [Priority & reopens](05_Priority_and_Reopen_Analysis.png) · [Monthly trends](06_Monthly_Performance_Trends.png) · [Methodology page](07_Data_and_Methodology.png)

## Findings and business implications

| Evidence | Why it matters |
|---|---|
| Incidents with 3+ reassignments averaged 429.20 resolution hours versus 94.98 without reassignment (about 4.5 times longer). | Frequent handoffs identify a group of incidents worth investigating for routing and ownership issues. |
| SLA compliance was 77.07% without reassignment versus 25.00% with 3+ reassignments. | Prioritize high-handoff cases for review; investigate severity and complexity before attributing the gap to routing. |
| Reopened incidents averaged 457.37 resolution hours versus 174.86 for non-reopened incidents. | Review resolution quality and closure criteria. |
| Group 70 handled 7,905 incidents with 82.88% SLA compliance. | Investigate whether its practices are transferable, accounting for differences in case mix. |

**Recommended action:** Pilot improved routing and escalation guidance, then monitor SLA compliance, median resolution time, reassignment and reopen rates by comparable case categories. First examine whether the patterns persist within priority and category groups.

## Technical approach and validation

- **ChatGPT-assisted Python:** Converted 141,712 ServiceNow event records into an incident-level dataset. Ordered event histories, selected the latest event per incident and joined aggregated history on incident number.
- **Join verification (Python, not SQL):** The saved notebook reports 24,918 joined rows and 24,918 unique incident IDs, confirming no duplicate incident IDs in that output. The design aggregates history before joining to avoid multiplying event rows. This alone does not prove every match is correct.
- **Data quality:** Profiled missing values, flagged repeated event keys and invalid timestamp sequences. The notebook reports 1,556 incidents without resolution timestamps; valid resolution-time analysis excludes these cases.
- **SQL Server:** Used seven reporting views, conditional aggregation, GROUP BY, window functions and median calculations. The notebook reports all 24,918 SLA statuses known; resolution-time comparisons use the 23,362 eligible incidents.
- **Power BI:** Built seven pages to help leadership explore operational performance.

## Project files

[UCI source dataset](https://archive.ics.uci.edu/dataset/498/incident+management+process+enriched+event+log) · [Detailed methodology](METHODOLOGY.md) · [Python notebook](IncidentProject_Analysis.ipynb) · [SQL analysis](IncidentProject_SQL_Analysis.sql) · [SQL views](IncidentProject_SQL_Views.sql) · [Power BI template](IT_Incident_Managment_Analysis.pbit) · [Full dashboard PDF](IT_Incident_Managment_Analysis_PowerBI_TO_PDF.pdf)

## Limitations

UCI ServiceNow event data covers February 2016–February 2017. Associations do not establish that reassignments or reopens cause delays. Recommendations are proposed, not measured operational improvements.
