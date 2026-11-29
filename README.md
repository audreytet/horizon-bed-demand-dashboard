# Bed Demand & Staffing Alignment — Power BI

Two linked Power BI dashboards that show whether a hospital network's beds and staff keep pace with patient demand.

**Tools:** Power BI · Power Query · DAX (40 measures) · Excel source data
**Scope:** 37 hospitals · 222 wards · 199,989 admissions · January 2024 to December 2025

---

## Business problem

Horizon Health Network needed a data-driven view of bed demand: how full its wards run, where admissions come from, and whether staffing is enough for the beds in use. The goal was to spot capacity pressure early and plan beds and staff together instead of separately.

## The data

| Table | Grain | Key fields |
|---|---|---|
| Admissions | One admission | admission and discharge time, admission type and source, specialty, ward, bed type, length of stay, discharge destination |
| Bed inventory | One ward and bed type per snapshot | total, staffed, occupied and closed beds |
| Staffing | One ward, role and day | planned vs actual staff, safe staffing ratio |

In Power BI these load through Power Query into a model of six tables: the three above, plus a Hospital Ward dimension, a Date table, and a KPI Measures table holding 40 DAX measures (occupancy, turnover, staffing coverage, safe-ratio compliance and more).

## The dashboards

**Dashboard 1: Bed Occupancy & Patient Flow.** Occupancy by ward over time, hospital ranking, beds by ward (total, staffed, occupied, closed), occupancy by bed type, admission patterns, demand by specialty and source, and seasonal bed turnover. Filters for date range, hospital, ward, specialty and bed type.

![Bed Occupancy & Patient Flow dashboard](./images/bed-occupancy-patient-flow.png)

**Dashboard 2: Staffing Alignment.** Planned vs actual staff, staffing coverage, safe-ratio compliance by ward, staffing at different occupancy levels, monthly trend, gaps by role, a hospital-by-ward coverage heatmap, and coverage by day of week.

![Staffing Alignment dashboard](./images/staffing-alignment.png)

## Key findings

- **Pressure is concentrated, not uniform.** Staffed-bed occupancy averages 86.3% (83.8% of all physical beds), but general wards run at 88–89%, and 25% of general-bed ward-days hit 92% or more. A handful of wards, such as Hospital 09 General Medicine, pass 92% on more than a third of days.
- **Demand is steady.** About 274 admissions a day in every month, weekday and season, 75% of them emergencies. The problem is structural capacity, not winter surges.
- **Staffing gaps are chronic.** Actual staff average 2,596 a day against 3,010 planned (86.2% coverage), a shortfall of 454,521 staff-days. The safe staffing ratio is met on only 46.7% of ward-role-days, at every level of occupancy.
- **Senior medical cover is thinnest.** Consultants run at 71.8% of plan and registrars at 77.7%. Small HDUs sit at 70–74% coverage.
- **Weekends are weakest.** Coverage drops from 87.3% on weekdays to 81.3% at weekends.

## Recommendations

| # | Recommendation | What to do | Evidence |
|---|---|---|---|
| 1 | Close the weekend staffing gap | Rebalance rosters so weekend coverage matches weekdays, starting with HDU and Maternity | Weekend coverage 81.3% vs 87.3% |
| 2 | Strengthen senior medical cover | Pool consultant and registrar on-call rotas across neighbouring sites; review job plans and rota templates | Consultants 71.8%, registrars 77.7% of plan |
| 3 | Re-baseline safe-staffing establishment | Reset planned establishment to the safe-ratio rules and track compliance weekly by ward on Dashboard 2 | Ratio missed on 53% of ward-role-days at every occupancy level |
| 4 | Trigger action at 92% occupancy | Alert when a general ward crosses 92% and start discharge and bed-reallocation actions, beginning with Hospitals 09, 21, 27, 32 and 06 | 25% of general-bed ward-days at 92%+ |
| 5 | Pool staff for small sites and HDUs | Create a shared network pool for critical-care and small-HDU staffing; review whether very small HDUs should merge | Small-HDU coverage 70–74% |
| 6 | Close the data gaps | Add maternity admissions and elective-scheduling feeds, reconcile admissions with bed occupancy, and automate daily refresh | Admissions explain about 30% of occupied bed-days |

## Limitations

- The admissions extract accounts for only about 30% of occupied bed-days in the bed inventory, so admissions and occupancy are analysed side by side rather than reconciled.
- No maternity admissions or elective-scheduling data were supplied.
- Staffing is recorded as daily headcount, not by shift.

---

## What's in this repository

```
horizon-bed-demand-dashboard/
├── dashboard/      # Power BI report (.pbix) and both pages exported to PDF
├── presentation/   # 14-slide findings presentation (PDF, PPTX)
├── docs/           # insights and recommendations report (Word)
├── data/           # admissions, bed inventory and staffing workbooks (Excel)
└── images/         # dashboard screenshots
```

- 📊 **[Presentation (PDF)](./presentation/Horizon_Bed_Demand_Analytics_Presentation.pdf)**, also as [PPTX](./presentation/Horizon_Bed_Demand_Analytics_Presentation.pptx)
- 📘 **[Insights and recommendations report (Word)](./docs/Horizon_Bed_Demand_Analytics_Insights_Report.docx)**: data validation and cleaning, star schema, KPI definitions, findings, recommendations, limitations and key DAX measures
- 🎛️ **[Power BI report (.pbix)](./dashboard/Horizon_Bed_Demand_Analytics.pbix)**: data model, Power Query steps, DAX measures and both dashboard pages
- 🖼️ **[Dashboards (PDF)](./dashboard/Horizon_Bed_Demand_Dashboards.pdf)**

## Open the report

1. Download or clone this repository.
2. Open `dashboard/Horizon_Bed_Demand_Analytics.pbix` in Power BI Desktop. The data is already loaded, so both pages work straight away.
3. To refresh from the Excel files, go to **Transform data → Edit parameters** and set **DataFolder** to the full path of this repository's `data` folder, ending with a backslash (for example `C:\projects\horizon-bed-demand-dashboard\data\`). Then select **Refresh**.

---

<sub>Case study completed through Amdari project work. Horizon Health Network is the case study's fictional client, and the data is synthetic. Dashboards and analysis are my own work. More projects: [audreytet.github.io](https://audreytet.github.io)</sub>
