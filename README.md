# Customer Churn Analysis

Power BI report and Tableau dashboard showing which customer groups drive churn at a fictional telecom operator, and how much monthly revenue each takes with it. Data: Telco Customer Churn (IBM sample, 7,043 customers).

**Headline:** 1,869 customers churned (26.5%), taking 139,131 of monthly revenue (30.5% of the total).
**Live Tableau dashboard:** https://public.tableau.com/views/ConnectTel_Churn_Overview8/Overview

## Contents
| Folder | Contents |
|---|---|
| `01_Documentation/` | Project report (findings and recommendations), data dictionary, KPI definitions |
| `02_Data/Raw/` | Original CSV |
| `02_Data/Processed/` | Cleaned customer-level CSV |
| `03_Dashboards/PowerBI/` | Power BI report project |
| `03_Dashboards/Tableau/` | Tableau packaged workbook |
| `04_Exports/` | Dashboard exports (PDF) |

## How to open
**Power BI:** extract the zip first (do not open files from inside it). In Power BI Desktop (free, Windows), enable *Power BI Project (.pbip) save option* and *PBIR* under File > Options > Preview features, restart, then open `03_Dashboards/PowerBI/ConnectTel_Churn.pbip`. The raw data is embedded in the project, so no file path needs to be set. Slicers filter every visual; use drill-through on the contract type for the customer list. Save as `.pbix` with File > Save as.

**Tableau:** open `03_Dashboards/Tableau/Churn_Dashboard.twbx` in Tableau Public (free), or use the live link above. Click a bar or slice to filter the other charts.

## Definitions
- **Churn rate** = customers with Churn = "Yes" / all customers
- **Monthly revenue at risk** = sum of MonthlyCharges for churned customers
- **Tenure bands:** 0-12, 13-24, 25-48, 49-72 months
