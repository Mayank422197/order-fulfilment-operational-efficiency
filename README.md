# Order Fulfilment & Operational Efficiency

**Portfolio project** | **Excel and Power BI operations project** | **Status: Planned**

## Executive Summary

An operational performance project planned to measure the movement of orders through fulfilment stages, identify bottlenecks, and evaluate processing time and completion outcomes.

> **Project status:** This repository currently documents the project scope and intended approach. The analysis/application, source data, results, and screenshots will be added as the work is completed. No findings or business impact are claimed at this stage.

## Business Context

A business may process many orders while still experiencing backlogs, slow processing, or uneven service levels. Stage-level measurement is needed to understand where time is spent and where exceptions accumulate.

## Analytical / Development Objectives

- Define the order lifecycle and reporting grain.
- Measure order volumes, completion, backlog, and processing time.
- Compare operational performance across stages or teams where data permits.
- Create a practical dashboard for recurring operational monitoring.

## Key Business Questions

- How many orders are received, completed, pending, or cancelled?
- What is the average time from order creation to fulfilment?
- At which stage do orders spend the most time?
- How does completion performance change over time?
- Where are overdue or exception orders concentrated?

## Tools & Technology

`Microsoft Excel`  |  `Power Query`  |  `Power BI`  |  `DAX`  |  `Operations analytics`

## Methodology

- Map available order statuses and timestamps to the operational lifecycle.
- Check event sequence, duplicate IDs, and missing timestamps.
- Prepare stage and duration fields using Power Query or Excel.
- Create measures for completion, backlog, and cycle time.
- Build summary and exception views with clear definitions.

## KPI & Metric Framework

The following measures are proposed for the project. Final definitions will be aligned with the selected dataset, business rules, and available fields.

- Orders Received: distinct orders created in the selected period.
- Fulfilment Rate: completed eligible orders divided by the defined received-order population.
- Backlog: orders open at the reporting cut-off under the documented status rule.
- Cycle Time: completion timestamp minus the agreed start timestamp.
- Overdue Orders: open or completed orders beyond the documented service threshold.

## Planned Deliverables

- Order lifecycle and status mapping.
- Cleaned operational dataset.
- KPI calculations and trend analysis.
- Dashboard with backlog and exception views.

## Quality Assurance & Validation

- Confirm one row per order or document event-level grain.
- Validate timestamp sequence and time-unit conventions.
- Reconcile status counts to source totals.
- Test reporting cut-offs and overdue thresholds.

## How the Work Can Support Decisions

- Identify process stages for deeper workflow review.
- Prioritise exception queues using transparent rules.
- Use cycle-time patterns to guide process improvement discussions.

## Proposed Repository Structure

The structure below is a target organisation, not a claim that these files or folders already exist.

```
order-fulfilment-operational-efficiency/
|-- data/                 # Source/sample data (only where redistribution is permitted)
|-- analysis/             # Queries, notebooks, or analysis files
|-- outputs/              # Final reports, exports, or screenshots
|-- documentation/        # KPI definitions, data dictionary, and notes
|-- README.md
```

## Development Roadmap

- Confirm order lifecycle and source fields.
- Clean data and validate status logic.
- Build KPI views and dashboard.
- Add verified process observations and screenshots.

## Project Notes

- Dataset and source attribution will be documented when selected.
- Any assumptions, exclusions, and data-quality limitations will be stated.
- Results will be added only after they have been produced and validated.
- Sensitive or restricted data will not be committed to this public repository.

## Author

**Mayank**

- GitHub: [@Mayank422197](https://github.com/Mayank422197)
- Portfolio: [mayank422197.github.io](https://mayank422197.github.io/)

---

*This README will be updated as the project moves from planning to implementation and final analysis.*