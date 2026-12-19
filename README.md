# CRM Sales Pipeline Performance: Power BI Dashboard

**An interactive dashboard that shows sales managers how their team is performing each quarter**

Built during the Data Analyst programme at **NBI Institute, Abeokuta** (November 2024). The brief: *"Create an interactive dashboard for sales managers to track their team's quarterly performance."*

![Dashboard overview](screenshots/dashboard_overview.png)

## The data
B2B sales opportunities from the CRM of a **fictitious computer-hardware company**. This is Maven Analytics' public *CRM + Sales Opportunities* practice dataset.

| Table | Rows | Contents |
|---|---|---|
| `sales_pipeline` | 8,800 | opportunity, agent, product, account, deal stage, engage and close dates, close value |
| `accounts` | 85 | sector, revenue, employees, office location |
| `sales_teams` | 35 | agent, manager, regional office |
| `products` | 7 | product, series, list price |

Opportunities were engaged between Oct 2016 and Dec 2017 and closed between Mar and Dec 2017.

## What the dashboard shows
- **Closed value by quarter**, **deal count by product**, and **closed value by account** (ranked)
- **Performance ratio per sales agent**, with a gauge for the whole team (won deals ÷ all deals in the selected period)
- **Deal-stage slicers** (Engaging, Won, Lost) and a **date-range slider**; every visual responds to them

![Filtered view](screenshots/dashboard_filtered.png)
*Filtered to 27 May – 31 Dec 2017: 4,806 deals, $7.26M closed, performance ratio 63.5%.*

## Key findings (full period)
- **$10.0M** won across **4,238 deals**. Q2–Q4 each closed about **$2.8–3.1M**; Q1 closed $1.1M because closing only began in March.
- **Performance ratio 58.8%** (4,238 won ÷ 7,212 deals). Looking only at decided deals, the **win rate is 63.2%** (won ÷ won + lost).
- Top agents reach a win rate of about **70%**, against about **55%** at the bottom of the table, so coaching the lower quartile has clear upside.
- **GTX Basic** is the highest-volume product (1,866 opportunities), followed by MG Special and GTX Pro.
- Won deals take an average of **52 days** from engagement to close.

## Files
| Path | What it is |
|---|---|
| `dashboard/CRM_Sales_Pipeline.pbix` | The Power BI report. Open it in Power BI Desktop (free). |
| `data/CRM_Sales.xlsx` | Source tables, data dictionary, supporting pivot tables and an Excel version of the dashboard |
| `screenshots/` | Exported views of the report |

## Skills demonstrated
Power Query data preparation · relational data modelling across four tables · KPI design · interactive slicers and date filtering · dashboard layout for a non-technical audience.

---
Author: **Obarinde Abayomi-Rufai**, data analyst and machine learning engineer · [abayomiobarinde.com](https://www.abayomiobarinde.com) · [LinkedIn](https://www.linkedin.com/in/abayomi-rufai-obarinde/)
