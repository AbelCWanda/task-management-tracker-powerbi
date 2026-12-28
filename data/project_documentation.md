# Task Management Tracker

## Project Overview

**Task Management Tracker** is an interactive Power BI dashboard
designed to monitor task execution, project progress, workload
allocation, and employee performance. It brings operational and
management information into one place, helping users identify overdue
work, track delivery performance, and understand how resources are being
used.

The dashboard uses a dark visual theme with lime-green accents to
provide a consistent interface across its pages.

## Business Objectives

-   Monitor the volume and status of tasks across the organisation.
-   Identify overdue tasks and measure on-time completion.
-   Compare estimated working hours with actual hours.
-   Analyse tasks by priority, employee, department, and time period.
-   Track project progress, completion, and budget performance.
-   Evaluate employee performance using collaboration, attendance, and
    performance scores.

## Dashboard Pages

### 1. Home

Provides a high-level overview of task and project activity. It acts as
the main navigation page and gives users quick access to the detailed
sections of the report.

### 2. Tasks

Focuses on task execution and operational efficiency.

Key information includes: - Total, completed, and open tasks. - Tasks by
status and priority. - Overdue open tasks. - Closed tasks completed on
time or late. - Average estimated hours versus average actual hours. -
Task details, including assignee, department, priority, status, due
date, and working hours.

### 3. Projects

Provides an overview of the project portfolio.

Key information includes: - Project status, category, and priority. -
Project completion percentage. - Planned and actual project dates. -
Budget versus actual cost. - Project-level details such as client and
project manager.

### 4. Employee Performance

Supports analysis of employee performance and resource contribution.

Key information includes: - Employee distribution by department. -
Average collaboration score. - Average performance score. - Average
attendance score. - Employee-level performance ratings. - Employee and
assignment information.

## Data Model

The model is organised around the main operational entities and their
relationships.

  -----------------------------------------------------------------------
  Table                               Purpose
  ----------------------------------- -----------------------------------
  `Tasks`                             Task details, status, priority,
                                      dates, and working hours.

  `Projects`                          Project information, timelines,
                                      budgets, costs, and completion.

  `Employees`                         Employee details, department, role,
                                      and employment information.

  `Project_Assignments`               Links employees to projects and
                                      records their assignments.

  `Performance_Reviews`               Employee review scores and
                                      performance-related information.

  `Milestones`                        Project milestones and their dates.

  `Calendar`                          Date dimension used for time-based
                                      analysis.

  `Metrics`                           Dedicated table used to organise
                                      measures.
  -----------------------------------------------------------------------

The `Calendar` table supports date analysis. Active and inactive
relationships are used where appropriate to analyse different date
fields, such as task start dates, due dates, completion dates, and
project dates.

## Key Metrics

The report includes measures such as:

-   Total Tasks
-   Open Tasks
-   Tasks Closed
-   Overdue Open Tasks
-   Tasks Closed On Time
-   Tasks Closed Late
-   Closed Tasks On Time %
-   Open Tasks On Time %
-   Average Estimated Hours
-   Average Actual Hours
-   Total Projects
-   Completed Projects
-   Active Projects
-   Project Completion Rate
-   Total Project Budget
-   Total Actual Cost
-   Budget Variance
-   Average Collaboration Score
-   Average Performance Score
-   Average Attendance Score

Measures are developed in DAX and organised in a dedicated `Metrics`
table.

## Tools and Technologies

-   **Microsoft Power BI** --- dashboard development and data
    visualisation.
-   **DAX** --- calculated measures, KPI logic, and time-based
    calculations.
-   **Power Query** --- data preparation and transformation.
-   **HTML and SVG in DAX** --- custom KPI cards, status badges, and
    styled dashboard elements.

## Design and User Experience

The dashboard follows a consistent dark interface:

-   Black and charcoal backgrounds.
-   Lime-green highlights for primary actions and positive indicators.
-   Distinct colours for task statuses and priorities.
-   KPI cards for quick monitoring.
-   Filters and slicers to support interactive exploration.
-   Detail tables and visual summaries to support both overview and
    investigation.

## How to Use

1.  Open the report and start from the **Home** page.
2.  Navigate to **Tasks**, **Projects**, or **Employee Performance**.
3.  Apply the available slicers and filters to focus on a specific
    period, status, priority, project, employee, or department.
4.  Review the KPI cards and charts to identify trends or exceptions.
5.  Use the detailed tables to investigate individual tasks, projects,
    or employee results.


## Author

**Abel Chimbua Wanda**

-   GitHub: [AbelCWanda](https://github.com/AbelCWanda)
