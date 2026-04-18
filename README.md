# Ops_Data – Budget & Operations Analytics System

## Overview
Built an end-to-end operations and budget analytics workflow designed to support executive reporting, cost visibility, and strategic decision-making.

This project demonstrates how raw financial and operational data can be transformed into structured, analysis-ready datasets and executive insights.

---

## Key Capabilities

- SQL-based data modeling (PostgreSQL)
- Raw → Clean → Analytics layer architecture
- Budget modeling across departments (Ops, Sales, Marketing, CS, Media)
- Payroll, vendor, commission, and T&E cost integration
- Scenario modeling (e.g., maternity leave cost projections)
- Executive-ready views for dashboards (Tableau-ready)

---

## Data Architecture

- **Database:** Postgres (`budgetdb`)
- **Schemas:**
  - `raw` – CSV ingestion (all TEXT)
  - `analytics` – cleaned & typed tables

---

## Example Insights

- Total company payroll calculation
- Department-level cost breakdowns
- Vendor spend optimization
- Cost-per-employee metrics
- Scenario modeling for workforce events

---

## Sample Queries

See: `/sql/project_snapshot.sql`

Includes:
- Payroll totals
- Team breakdowns
- Maternity scenario modeling

---

## Tech Stack

- PostgreSQL
- SQL
- Excel / Google Sheets (budget models)
- Tableau (dashboard layer)
- Python (planned automation layer)

---

## Next Steps

- Vendor ingestion automation
- Unified cost fact table
- Scenario engine expansion
- AI-driven analytics layer

---

## Author

Mohammed Beheiry  
Product & Business Operations Analyst
