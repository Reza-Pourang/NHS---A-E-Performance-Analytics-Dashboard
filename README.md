# NHS-A&E Performance-Analytics-Dashboard
This project analyzes multi-year NHS Accident & Emergency (A&E) operational data to understand demand growth, operational pressure, and service-level performance. The objective was to transform raw monthly CSV datasets into a structured analytical model and an interactive dashboard suitable for operational monitoring and executive reporting.

# The project follows an end-to-end analytics workflow:
- Data ingestion and cleansing
- SQL transformation and modeling
- KPI engineering
- Dashboard design and storytelling

# Business Questions
The dashboard answers four core analytical questions:
- How is A&E demand evolving over time?
- When and where is operational pressure increasing?
- Which A&E service types contribute most to system strain?
- Is overall system performance improving or deteriorating year-over-year?

# Data Sources
Public NHS monthly datasets (CSV format):
* Activity – Attendances, admissions, breach counts
* Performance – Performance compliance metrics
* Booking – Booking and non-booked activity
* Data was ingested into PostgreSQL after resolving formatting and encoding inconsistencies.

# Data Model & SQL Architecture
Instead of writing isolated queries for each visual, the project uses a reusable SQL semantic layer built with views.

# Analytical Views

1. view_monthly_master
Provides monthly KPIs and calculated rates:
- Total attendances
- Total emergency admissions
- Breach counts
- Admission rate
- Breach rate

2. view_annual_summary
Aggregates monthly data into annual performance metrics:
- Annual attendances
- Annual admissions
- Annual admission rate
- Annual breach rate

3. view_type_breakdown
Service-level breakdown by A&E type:
- Type 1 / Type 2 / Type 3 attendances
- Admissions by type
- Admission rates by type

4. view_kpi_cards
Year-over-year growth metrics using SQL window functions:
- Attendance growth
- Admission growth

This structure ensures consistency, scalability, and clean integration with Power BI.

# Dashboard Pages
Page 1 — Executive Overview
KPI cards showing total attendances, admissions, admission rate, and breach rate / High-level system health snapshot

Page 2 — Monthly Operational View
Monthly attendance and admission trends / Breach volume trends / Admission rate movement / Seasonal pressure analysis

Page 3 — A&E Type Breakdown
Contribution of each A&E type / Service-level trends / Admission rate comparison by type

Page 4 — Annual Summary
Year-by-year demand trends / Annual performance rates / Long-term system trajectory

# Key Insights
- Sustained growth in attendances indicates structural demand pressure.
- Breach volumes exhibit clear seasonal spikes, especially during winter periods.
- Type 1 services contribute the majority of admissions and operational strain.
- Admission rates remain relatively stable despite increasing demand.
- Annual trends suggest persistent system pressure rather than short-term volatility.

# Tools & Technologies
- PostgreSQL (SQL modeling, transformations)
- Power BI (data modeling, visualization, dashboarding)
- Excel / CSV preprocessing
