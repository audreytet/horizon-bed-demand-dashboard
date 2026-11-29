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

- **The network runs hot.** Staffed-bed occupancy averages 86.3% (83.8% of all physical beds), and 17.5% of ward-days run at 92% or more. General beds run fullest at 88.1% of staffed capacity.
- **Demand is emergency-led.** Average daily admissions are 273.6, with the emergency department the largest source by far. Orthopaedics, Surgery, Neurology, Medicine and Cardiology each carry about 40,000 admissions.
- **Staffing falls short of plan.** Actual staff average 2,596 a day against 3,010 planned (86.2% coverage), a shortfall of 454,521 staff-days. The safe staffing ratio is met on only 46.7% of ward-days.
- **Nurses carry the biggest gap.** 1,403 nurses on shift a day against 1,533 planned; Maternity and Surgery miss safe ratios most often (about 53.5%). HDU has the weakest coverage (78.9%).
- **Weekends are weakest.** Coverage drops from about 87% on weekdays to about 81% on Saturday and Sunday.

---

## What's in this repository

```
horizon-bed-demand-dashboard/
├── dashboard/   # Power BI report (.pbix) and both pages exported to PDF
├── data/        # admissions, bed inventory and staffing workbooks (Excel)
└── images/      # dashboard screenshots
```

- 🎛️ **[Power BI report (.pbix)](./dashboard/Horizon_Bed_Demand_Analytics.pbix)**: data model, Power Query steps, DAX measures and both dashboard pages
- 📊 **[Dashboards (PDF)](./dashboard/Horizon_Bed_Demand_Dashboards.pdf)**

## Open the report

1. Download or clone this repository.
2. Open `dashboard/Horizon_Bed_Demand_Analytics.pbix` in Power BI Desktop. The data is already loaded, so both pages work straight away.
3. To refresh from the Excel files, go to **Transform data → Edit parameters** and set **DataFolder** to the full path of this repository's `data` folder, ending with a backslash (for example `C:\projects\horizon-bed-demand-dashboard\data\`). Then select **Refresh**.

---

<sub>Case study from the 10Alytics Health Tech Analytics program. Horizon Health Network is the case study's fictional client, and the data is synthetic. Dashboards and analysis are my own work. More projects: [audreytet.github.io](https://audreytet.github.io)</sub>
