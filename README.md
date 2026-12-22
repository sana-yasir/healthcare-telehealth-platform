# Healthcare Telehealth Platform

Hi, I'm Sana. I work with data in healthcare, and I kept running into the same problem: the information care teams need is usually there — it's just scattered across appointment systems, visit notes, billing tools, and a dozen spreadsheets nobody wants to own.

This project is my attempt to bring that together in one clean, reliable place.

## What I'm building

A data platform for telehealth that takes messy, everyday operational data and turns it into something people can actually trust and use:

- Appointments, visits, providers, and patient activity brought into one model
- Pipelines that clean, check, and document data as it moves — not after someone finds a problem in a report
- Clear layers for raw, cleaned, and analytics-ready data, so it's always obvious where a number came from
- Reporting views for things teams ask about every week: visit volume, no-shows, wait times, provider load, and follow-ups that still need attention

## How I think about it

Good healthcare data work is not just about moving tables around. Privacy and trust come first, so this project is designed with access control, data quality checks, and audit-friendly lineage in mind from day one. No real patient data belongs in this repo — sample and synthetic data only.

## Tools I'm using

- **Databricks** for pipeline processing and lakehouse-style storage
- **Snowflake** for warehousing and analytics
- **SQL and Python** for transformations and checks
- **dbt-style modeling** for tested, documented datasets

## Where it's headed

Next on my list: stronger data quality tests, incremental loads for visit data, and a small set of dashboards that answer real operational questions without anyone having to dig through raw tables.

If you work in healthcare data, I'd genuinely love to hear how your team handles this. These problems look different in every organization, and that's what makes them interesting.
