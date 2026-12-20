# Employee Performance Analytics Platform

An end-to-end data engineering and analytics project focused on workforce planning, scheduling, and operational performance. Built using **Azure Databricks, PySpark, Delta Lake, and Power BI**.

## Overview

This project transforms workforce and operational data into reliable, analytics-ready datasets to support performance reporting and business decision-making.

The platform integrates employee, shift, work, and shrinkage data through an ETL pipeline, enabling analysis of workforce utilisation, sickness, scheduling effectiveness, and job completion across individuals and counties.

## Architecture

The project follows the **Medallion Architecture**:

- **Bronze:** Ingests and stores raw source data.
- **Silver:** Cleans, validates, and transforms datasets.
- **Gold:** Produces structured analytical datasets for Power BI reporting.

## Key Features

- End-to-end ETL pipelines using PySpark
- Full and incremental data ingestion
- Delta Lake integration and data quality validation
- Historical data tracking using SCD Type 2
- Workforce planning and scheduling analysis
- Operational performance and sickness reporting
- Power BI data modelling and KPI reporting

## Key Business Metrics

- **Utilisation Rate:** Measures how effectively employee shift time is allocated to planned work and other activities.
- **Sickness Rate:** Measures sickness hours as a proportion of total shift hours.
- **Scheduling Adherence:** Compares planned work against actual operational outcomes.
- **Job Performance:** Analyses completed, scheduled, and cancelled jobs across employees and counties.

## Tech Stack

Azure Databricks | PySpark | Python | Delta Lake | SQL | Power BI | Git & GitHub

## Author

**Muhammad Adil Ali**

BSc (Hons) Computer Science with Artificial Intelligence | First Class Honours

