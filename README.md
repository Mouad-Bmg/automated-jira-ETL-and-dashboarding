# Jira Automation & Looker Studio Dashboarding – Case Study
## Project Context

A SaaS company with development and support teams needed a more structured and automated way to monitor its operational activity. Its technical teams relied on Jira to manage Epics, User Stories, and subtasks, and used Clockwork to log time spent on each task. Despite the richness of this data, there was no consolidated view: managers lacked reliable indicators to track progress, measure workload, analyze bottlenecks, and understand where effort was actually being invested.

The goal was clear: turn raw, fragmented Jira data into a fully automated, reliable, and daily‑updated analytics system, feeding a comprehensive Looker Studio dashboard.

## Project goals

- Centralize all Jira data into a unified, coherent model.
- Automate daily extraction of tickets, worklogs, and updates.
- Clean and standardize the data (hierarchy, linked and cloned tickets, goals).
- Consolidate time spent at every level (Epic, Story, Subtasks, Goals).
- Implement monthly monitoring of Clockwork reporting quality.
- Deliver a clear, structured, and actionable Looker Studio dashboard.

The main challenge: providing a trustworthy, continuous view of activity, despite API limitations and complex internal structures.

## System Architecture

The solution is built on three pillars:

**1. Google Sheets as the operational data store**

Several structured sheets act as the backbone of the system:

- Main sheet: enriched Jira tickets (statuses, hierarchy, goals, timespents etc.).
- Clockwork sheet: all time‑tracking entries from the Clockwork Jira plugin, cleaned and historized.
- Schedule Sheet: developers’ work schedules and availability.
- Additional reference sheets: various lookup and support tables used across the pipeline.

Each sheet plays a specific role in the data pipeline.

**2. Google Apps Script for automation**

A set of scripts orchestrates the entire workflow:

- Append(): daily import of newly created tickets and worklogs.
- Update(): daily synchronization of modified/deleted tickets and worklogs.
- Additional automation modules: handling incremental updates, cleanup routines, and data consistency checks.

All scripts are designed to be resilient: timeout handling, automatic resume, batching, caching, and controlled trigger cleanup.

**3. Looker Studio for visualization**

The final dashboard includes many thematic pages:

- Epics, Stories, and many other customized ticket categories.
- Time Tracking Overview
- Additional analytical views tailored to operational needs

Each page uses consistent filters and standardized metrics (calendar days, man‑days, Jira hierarchy). The dashboard provides a precise, daily operational view for both managers and developers.

## Technical Challenges

- Jira API limitations (pagination, nested fields, lack of rollups).
- Google Apps Script limitations (6‑minute execution cap, automated retries on timeout or failed runs).
- Custom roll‑ups aggregating timespent to parent or linked tickets.
- Reconstructing full hierarchy (Epic → Story → Subtask).
- Detecting goals, tickets and worklogs modified or deleted days after creation.
- Preserving formulas and file integrity during large updates.

Each challenge was addressed through structured engineering: batching, indexing, caching, automatic resume, and separation of responsibilities across scripts.

## Results

- Fully automated system requiring no manual intervention.
- Clean, consolidated, and reliable data.
- A complete, decision‑oriented Looker Studio dashboard.
- Accurate visibility into time spent by goal, Epic, or Story.
- Reliable monitoring of Clockwork reporting quality.
- Comprehensive documentation enabling long‑term maintenance.

The client now benefits from a robust tool supporting both operational and strategic decision‑making.

## Skills Demonstrated
- Advanced Google Sheets
- Google Apps Script
- Jira REST API & GraphQL
- Looker Studio
- Data Engineering
- Data Cleaning
- Data Analytics
- Script Architecture
- Performance Optimization
- Trigger Management
- Complex Data Structuring

## Conclusion

This project demonstrates the ability to design and deploy a complete Jira‑based data pipeline, from raw extraction to decision‑grade visualization. It highlights strong expertise in Google environments, Atlassian APIs, and data reliability challenges in a production context.

If you would like to discuss similar automation or analytics projects, feel free to reach out.
