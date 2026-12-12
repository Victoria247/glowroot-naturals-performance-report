# Field Activation Performance Report for GlowRoot Naturals (April 2026)

![Header image](header_image.png)

## Executive Summary
An operational audit of GlowRoot Naturals' in-store promoter campaign across Lagos retail outlets (April 2026) reveals strong sample distribution momentum alongside notable execution bottlenecks in product demonstrations and specific promoter workflows. While the majority of logged field tasks are completed with solid quality scores, pending and overdue backlogs—particularly in high-traffic hubs like Ikeja, Lekki, and Ajah—indicate opportunities to rebalance workloads and tighten task-level time management. Standardizing demo protocols, coaching slower-performing promoters, and prioritizing overdue backlog clearance will immediately lift field conversion efficiency for the Trade Marketing team.

## Business Context
GlowRoot Naturals, a skincare and haircare brand, operates an in-store promoter campaign across major retail outlets in Lagos. Promoters log daily field activities spanning multiple task types, statuses, and commercial zones. Because raw activity logs make it difficult to track resource allocation in real time, the Trade Marketing team required a consolidated, one-page executive dashboard to evaluate where field effort is concentrated, measure promoter speed and execution quality, and monitor overall task completion health ahead of weekly leadership reviews.

## Objectives
To guide the investigation and dashboard architecture, the analysis focused on four core business questions:
- Overall Performance: What are the baseline totals and averages for completed tasks, completion speed, and execution quality across the campaign?
- Activity Concentration: Which retail outlets generate the highest volume of field activity, and how is that effort distributed across task types?
- Promoter Efficiency: Which field promoters take the longest average time to complete tasks, and where are coaching interventions needed
- ?Work Completion Health: What proportion of logged field tasks are Completed versus Pending or Overdue across Lagos territories

## Data Overview
Source: GlowRoot Naturals Field Activity Log (GlowRoot Field Data.xlsx).   Structure: Tabular flat-file log covering 9 columns (Date, Promoter Name, Area, Outlet Name, Task Type, Tasks Completed, Completion Time (mins), Quality Score (%), and Status).   Scope: Multi-week campaign activity in April 2026 spanning 8 Lagos commercial areas (Ikeja, Lekki, Surulere, Ikorodu, Ajah, Alaba, Yaba, Festac, and Onikan/Marina), 12+ major retail outlets (including Grand Square Ikeja, Shoprite Lekki/Ikeja, Ebeano Supermarket, Justrite, SPAR, Genesis Supermarket, Roban Stores, Addide, Everyday Market, City Mall, and Marina Mall), 15+ field promoters, and 4 core task types (Samples Distributed, Product Demo, Outlet Visit, and Compliance Check / Sales Conversion)

## Key Findings
- Sample Distribution Drives Volume: Samples Distributed accounts for the single largest share of completed task units (frequently ranging from 5 to 29 units per log entry), whereas Product Demos, Outlet Visits, and Compliance Checks represent single-unit engagements.High-Activity Retail Hubs:
- High-footfall stores—specifically Grand Square Ikeja, Ebeano Supermarket (Lekki & Ajah), Justrite (Yaba & Surulere), and SPAR Ikorodu—concentrate the majority of logged field operations.
- Task Duration Variance: Product Demos consistently require the longest execution times (typically 30 to 61 minutes per session), while Compliance Checks and Samples Distributed execute much faster (5 to 20 minutes).
- Promoter Efficiency & Quality Outliers: While many promoters maintain quality scores above 80% with brisk turnaround times, specific promoters (such as Peter Osagie and Segun Ogundipe in select logs) exhibit higher rates of overdue/pending statuses alongside longer average completion times and sub-70% quality scores.
- Backlog Concentration: Although Completed tasks represent the clear majority of logged entries, a recurring share of Pending and Overdue items accumulates around Product Demos and Sales Conversions during peak mid-week shifts

## Dashboard
![Dashboard](dashboard.png)
 
## Data Cleaning and Transformation
Before constructing the analytical model and visual layer, the raw activity log underwent strict preparation to ensure accuracy and reproducibility:
- Structured Table Conversion: Converted the flat data range into an official formatted Excel Table to enable dynamic range expansion and clean PivotTable referencing.
- Integrity & Deduplication Audit: Verified zero blank rows and screened for duplicate log entries across promoter, date, outlet, and task combinations.
- Data Type Standardization: Reformatted the Date column from text strings into true Excel Date serial values (M/D/YYYY) to guarantee accurate chronological sorting and date-based filtering, and validated numeric formatting for Tasks Completed, Completion Time (mins), and Quality Score (%).
- Text Normalization: Standardized capitalization and trimmed trailing/leading whitespace across categorical fields (Promoter Name, Area, Outlet Name, Task Type, and Status) to prevent fragmented PivotTable groupings.
## Detailed Findings & Analysis1.
 1. Baseline Campaign KPIsThree headline KPI cards anchor the executive view—Total Tasks Completed, Average Completion Time (mins), and Average Quality Score (%)—allowing leadership to immediately benchmark overall output volume against speed and service quality.
  2. Activity Concentration by Outlet & Task TypeVisualization: PivotTable (Rows = Outlet Name, Columns = Task Type, Values = Sum of Tasks Completed) paired with a Clustered Column Chart.   Analysis: Retail outlets with high weekend and commuter traffic—such as Grand Square Ikeja, Justrite Yaba, Ebeano Supermarket Lekki, and SPAR Ikorodu—lead total task output. Breaking down activity by task type reveals that high totals in these stores are heavily propelled by bulk sample distribution runs, whereas neighborhood stores rely more evenly on routine outlet visits and compliance checks.
  3. Promoter Efficiency & Turnaround Time. Visualization: PivotTable (Rows = Promoter Name, Values = Average of Completion Time (mins)) paired with a horizontal Bar Chart.   Analysis: Sorting promoters by average completion duration exposes clear operational pacing differences. Promoters assigned a higher mix of complex Product Demos naturally register higher average minutes, but peer-to-peer comparison within identical task categories highlights specific individuals taking 15–20 minutes longer than the team benchmark without a corresponding lift in quality score.
  4. Work Completion Health. Visualization: PivotTable (Rows = Status, Values = Count of Tasks) paired with a Donut Chart. Analysis: Categorizing all logged activities into Completed, Pending, and Overdue provides an instant health check on execution follow-through. Connecting an interactive Area Slicer across all three PivotCharts enables Trade Marketing managers to isolate specific Lagos zones (e.g., filtering strictly to Ikeja, Lekki, or Ikorodu) during Monday review calls to pinpoint localized bottlenecks.

## Recommendations
--Rebalance Peak-Hour Demo Assignments: Cap consecutive Product Demo assignments per shift in high-volume stores (Grand Square Ikeja, Ebeano Lekki) and pair them with faster Compliance Checks to prevent end-of-day Overdue rollovers.   
--Targeted Promoter Coaching: Pair promoters showing slower completion times and lower quality scores (e.g., in Ikorodu and Ajah) with top-performing peers (such as Chuka Obi, Kelvin Eze, or Fatima Sule) to standardize demo scripts and shelf-audit checklists.
--Monday Backlog Triage Protocol: Use the dashboard's Area Slicer at the start of every 
--Monday call to filter for Overdue and Pending tasks by zone, assigning 24-hour resolution targets before launching new sampling waves. 
--Separate Volume vs. Touchpoint Metrics: Track Samples Distributed (unit volume) alongside single-count activities (Demos, Visits, Checks) so high sample counts do not mask low demo completion rates at key outlets.

## Tools Used
Microsoft Excel: Data cleaning, text standardization, structured Excel Tables, PivotTables, KPI summary cards, PivotCharts (Clustered Column, Bar, and Donut), and interactive Slicer configuration.

## Conclusion
By transforming GlowRoot Naturals' raw daily field log into a clean, slicer-driven one-page executive dashboard, the Trade Marketing team gains immediate visibility into outlet productivity, promoter pacing, and task completion health across Lagos. Implementing targeted coaching for slower turnaround outliers and systematically clearing overdue demo backlogs will strengthen retail execution and maximize return on field marketing spend.
