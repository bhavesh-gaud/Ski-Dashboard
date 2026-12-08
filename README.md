# Ski-Dashboard
SNOWY ANALYTICS: GLOBAL SKI RESORT INSIGHTS DASHBOARD

A Power BI dashboard built to explore and compare ski resorts worldwide based on region, terrain difficulty, elevation, and skier amenities.


SHORT DESCRIPTION / PURPOSE

This Power BI report analyzes data across 500 ski resorts in 30 countries. It breaks down practical details like summer operations, night skiing availability, child-friendly facilities, slope difficulty, and elevation ranges. The goal is to make it easy to compare resorts across different continents without digging through raw spreadsheets.


TECH STACK

- Power BI Desktop: Used for building the main report, custom theme layout, and interactive visuals.
- Power Query: Used for cleaning, formatting, and preparing the raw dataset.
- DAX (Data Analysis Expressions): Used to create custom measures and KPI cards (total resorts, country counts, and feature breakdowns).
- File Format: .pbix for the Power BI project file and .png for dashboard previews.


DATA SOURCE

Source: Custom Ski Resort Dataset (snowy_analytics) compiled for portfolio analysis.

The dataset includes records for 500 ski resorts across 30 countries, covering continent and country location, seasonal availability (summer and night skiing), child-friendly ratings, beginner and difficult slope counts, and highest/lowest elevation points.


FEATURES / HIGHLIGHTS

1. Business Problem
Comparing ski resorts across multiple countries usually means checking scattered travel sites or static tables. Travelers, tour planners, and analysts need a single view to quickly filter resorts by region, slope difficulty, and available facilities.

2. Goal of the Dashboard
To bring all key resort metrics onto a single interactive page where users can filter by continent and immediately spot differences in terrain, elevation, and seasonal operations.

3. Walkthrough of Key Visuals
- KPI Cards: Shows quick totals at a glance — 500 Total Resorts, 49 Summer Resorts, 199 Night Resorts, 401 Child-Friendly Resorts, and 30 Total Countries.
- Continent Slicer: Dropdown filter on the left that updates the entire page based on the selected region.
- Resorts for Beginners (Line Chart): Tracks resort availability suited for beginner-level skiers.
- Difficult Slopes & Difficult Slopes Trend (Bar & Line Charts): Compares resorts with the highest number of difficult slopes and shows the overall difficulty trend.
- Slopes By Resorts (Area Chart): Displays how different slope types are distributed across resorts.
- Highest Point and Lowest Point Resorts (Clustered Column Chart): Compares peak and base elevation levels across resorts.

4. Business Impact & Insights
- Strong Focus on Families & Night Skiing: Out of 500 resorts, 401 (80.2%) are child-friendly and 199 (~40%) offer night skiing, showing where most resorts focus their guest amenities.
- Limited Summer Operations: Only 49 resorts (~10%) stay open during summer, making them stand out as niche off-season travel options.
- Faster Benchmarking: Interactive continent filtering turns manual row-by-row checks into a few clicks when comparing resort terrain and elevation.


KEY DAX MEASURES USED

Total Resorts = DISTINCTCOUNT(snowy_analytics[Resort_ID])
Total Countries = DISTINCTCOUNT(snowy_analytics[Country])
Night Resorts = CALCULATE(COUNTROWS(snowy_analytics), snowy_analytics[Night_Skiing] = "Yes")
Summer Resorts = CALCULATE(COUNTROWS(snowy_analytics), snowy_analytics[Summer_Skiing] = "Yes")
Child Friendly Resorts = CALCULATE(COUNTROWS(snowy_analytics), snowy_analytics[Child_Friendly] = "Yes")


DASHBOARD PREVIEW

Here is a preview of the final dashboard layout and visuals:
Example: ![Snowy Analytics Dashboard](https://github.com/bhavesh-gaud/Ski-Dashboard/blob/main/dashboard-preview.jpeg)
