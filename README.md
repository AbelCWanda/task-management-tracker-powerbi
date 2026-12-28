# Task Management Tracker | Power BI

> An interactive business intelligence solution for tracking tasks, monitoring project delivery, and exploring workforce and resource performance.

![Task Management Tracker landing page](images/home_taskManaTracker.png)

## Overview

**Task Management Tracker** is a multi-page Power BI report designed to bring task execution, project progress, time tracking, and workforce-related indicators into a single analytical experience. Its interactive views help users examine work priorities, identify bottlenecks, and understand how project and task outcomes relate to people and resources.

The report combines an executive-style landing page with detailed **Tasks** and **Projects** views, supported by a connected data model and organized DAX measures.

## Business Questions

- How many tasks are open, completed, blocked, or in review?
- Which priorities account for the most work?
- How do estimated hours compare with actual hours?
- Which projects are progressing, on hold, or cancelled?
- How does project completion vary by category, client, and priority?
- How can task, project, and employee data be analyzed together?

## Dashboard Walkthrough

### 1. Home | Navigation

A branded landing page with navigation to the main analytical views.

![Home page](images/home_taskManaTracker.png)

### 2. Tasks | Execution and Time Analytics

The task view includes:

- Task-status KPI cards, including total tasks, completed tasks, critical tasks, and on-time rate.
- Breakdown of tasks by priority (Critical, High, Medium, Low).
- Status monitoring for Blocked, To Do, In Progress, In Review, and Completed tasks.
- Estimated versus actual hours comparison and overdue-hours indicator.
- A detailed task table with assignee, department, priority, status, due date, and time metrics.
- Interactive filters and task-name search.

![Task analytics page](images/task_taskManaTracker.png)

### 3. Projects | Portfolio Monitoring

The project view supports:

- Filtering by project status, category, priority, client, and dates.
- Project cards with status, category, priority, completion percentage, and timelines.
- Visual progress bars for quickly comparing project delivery.
- Project-level budget and actual-cost information where available.
- Search and navigation across the portfolio.

![Project analytics page](images/project_taskManaTracker.png)

> **Note:** Screenshots illustrate the report design and example values; they are not claims about live organizational performance.

## Data Architecture

The analytical solution follows this conceptual flow:

**Source tables → Power Query preparation → Power BI semantic model → DAX measures → Interactive report pages**

### Semantic Model

The model shown in Power BI contains these tables:

| Table | Analytical purpose |
| --- | --- |
| `Calendar` | Date attributes for time-based filtering and analysis |
| `Employees` | Employee and organizational attributes |
| `Projects` | Project metadata, budget, cost, schedule, and progress |
| `Tasks` | Task details, priority, status, hours, and dates |
| `Project_Assignments` | Links project participation and employee assignments |
| `Milestones` | Project milestones and their planned/actual dates |
| `Performance_Reviews` | Employee performance-related attributes |
| `Metrics` | Dedicated measures table, organized by analytical area |

The model connects task and milestone information to projects, and employee-related information to assignments and performance reviews. The calendar supports date-driven analysis. For exact relationship cardinalities, active/inactive relationships, and filter directions, consult the Power BI model rather than assuming a universal star schema.

![Power BI model view](images/model_view_taskManaTracker.png)

### DAX Organization

The dedicated `Metrics` table groups measures into business-oriented folders:

1. Project Portfolio
2. Financial Analytics
3. Task Analytics
4. Workforce Analytics
5. Resource Allocation
6. Performance Analytics
7. Milestone Analytics
8. Time Intelligence
9. Task Time Intelligence
10. KPI Status
11. Extra

This organization improves maintainability and helps report authors locate reusable measures.

![Organized measures in Power BI](images/table_view_taskManaTracker.png)

## Core Features

- **Interactive filtering:** Explore tasks and projects through slicers, status selections, and search controls.
- **KPI monitoring:** Surface task counts, completion metrics, and time-related performance indicators.
- **Priority analysis:** Compare work volumes across urgency levels.
- **Time tracking:** Contrast estimated and actual task hours.
- **Project portfolio view:** Monitor completion progress, status, schedules, and financial fields.
- **Connected analysis:** Relate projects, tasks, assignments, employees, milestones, and reviews through the semantic model.
- **Structured DAX:** Keep analytical measures grouped by business domain.
- **Consistent UI:** Dark-themed pages with bright green accents and clear navigation.

## Technology Stack

| Technology | Role |
| --- | --- |
| Power BI Desktop | Data modeling, calculations, and interactive report development |
| Power Query | Data preparation and transformation within Power BI |
| DAX | KPI definitions and analytical measures |
| Power BI semantic model | Relationships and reusable analytical logic |
| GitHub | Versioned project documentation and portfolio presentation |

## Repository Structure

```text
task-management-tracker-powerbi/
├── README.md
├── LICENSE
├── dashboard/
│   └── Task_Management_Tracker.pbix
├── data/
│   └── README.md
├── docs/
│   └── project_documentation.md
└── images/
    ├── home_taskManaTracker.png
    ├── task_taskManaTracker.png
    ├── project_taskManaTracker.png
    ├── model_view_taskManaTracker.png
    └── table_view_taskManaTracker.png
```

> **Repository setup:** The structure above is the recommended target layout. Add the `.pbix` file, documentation, and screenshots to the corresponding folders. The image links in this README will render on GitHub after the five screenshots are uploaded to `images/` with the exact filenames shown. Only publish data that is approved for sharing.

## How to Explore the Report

1. Clone or download this repository.
2. Open `dashboard/Task_Management_Tracker.pbix` in **Power BI Desktop** after the report file has been added.
3. If prompted, update data-source paths or credentials to match your environment.
4. Navigate between **Home**, **Tasks**, and **Projects**.
5. Use the filters and search controls to investigate priorities, statuses, hours, and project progress.
6. Open **Model view** to inspect relationships and the **Metrics** table to explore DAX measures.

> Data refresh depends on the data sources configured in the published `.pbix` file. No automatic refresh schedule or public live-report URL is claimed here.

## Potential Use Cases

- Team productivity reviews and task backlog monitoring.
- Project delivery and portfolio health reporting.
- Workload prioritization and deadline-risk investigation.
- Resource allocation and employee performance analysis.
- Executive and operational reporting.

## Future Improvements

- Add a data dictionary and relationship documentation.
- Publish selected DAX measure definitions and business rules.
- Document source-system lineage and refresh requirements.
- Add report usage instructions and accessibility improvements.

## Author

**Abel Chimbua Wanda**  
Data Analytics | Business Intelligence | Microsoft Fabric  
[GitHub Profile](https://github.com/AbelCWanda)

## License

This repository includes an MIT license. Refer to [LICENSE](LICENSE) for the full terms.
