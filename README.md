# Excel-Works
Excel Portfolio

# Advanced Filtering in Microsoft Excel

## Project Overview

This project demonstrates the use of **Advanced Filter in Microsoft Excel** to extract specific records from a dataset based on multiple criteria.

The workbook contains sample transaction records with information about dates, staff members, item names, and companies. Advanced Filtering is used to retrieve records that match specified conditions.

## Dataset Description

The dataset includes the following columns:

- **Date:** Transaction date.
- **Staff Name:** Employee identifier.
- **Item Name:** Product purchased or recorded.
- **Company:** Product brand or company.

## Key Features

- **Multi-Criteria Filtering:** Extracts records based on multiple conditions simultaneously.
- **Criteria-Based Extraction:** Filters records using item names, company names, and other specified fields.
- **Unique Value Identification:** Displays unique item names and company names.
- **Filtered Results:** Extracts matching records into a separate output range without modifying the original dataset.

## Excel Techniques Used

- Advanced Filter
- Criteria Range Setup
- AND/OR Filtering Conditions
- Extracting Filtered Records
- Identifying Unique Records
- Data Management and Organization

## Tools

- Microsoft Excel
- Advanced Filter
- Excel Data Tools

## Project Objective

To develop practical Excel data-management skills by applying advanced filtering techniques to organize, search, and extract relevant information from structured datasets.


# Coffee Orders – Sales Analysis Dashboard

## Project Overview

This project focuses on analyzing coffee sales data using Microsoft Excel to identify sales trends, understand customer purchasing behavior, and evaluate product performance.

An interactive dashboard was developed to present key sales insights through charts, Pivot Tables, and data analysis.

## Dashboard Features

The dashboard includes three main visualizations:

- **Total Sales Over Time:** Analyzes monthly sales trends over different years and compares sales across coffee types.
- **Sales by Country:** Compares total sales across different countries to identify key markets.
- **Top 5 Customers:** Identifies the five highest-value customers based on total sales.

## Workbook Structure

| Worksheet | Description |
|---|---|
| Dashboard | Interactive sales dashboard |
| TotalSales | Sales analysis by year, month, and coffee type |
| CountryBarChart | Sales distribution by country |
| Top5Customers | Top five customers by sales |
| orders | Order-level transaction data |
| customers | Customer information |
| products | Coffee product details and pricing |

## Tools & Techniques

- Microsoft Excel
- Pivot Tables
- Pivot Charts
- Excel Formulas
- Data Cleaning and Data Transformation
- Interactive Dashboard Development
- Data Visualization

## Key Analytical Areas

- Sales performance over time
- Sales contribution by coffee type
- Geographic sales distribution
- Identification of top-performing customers
- Customer purchasing patterns

## Project Objective

To transform raw coffee sales data into meaningful business insights through data analysis and interactive visualization, supporting better understanding of sales performance and customer behavior.

Bike Purchase Analysis Dashboard
Project Overview
This project is an interactive Microsoft Excel dashboard designed to explore customer bike purchasing behavior. It uses PivotTables, PivotCharts, and slicers to analyze how income, gender, commute distance, and age group relate to bike purchase decisions.

The dashboard converts customer demographic and lifestyle data into visual summaries that support exploratory analysis and customer segmentation.
Dataset
The workbook contains 1,000 customer records and 14 variables, including the following:
Feature	Description
ID	Unique customer identifier
Marital Status	Customer's marital status
Gender	Customer's gender
Income	Reported customer income
Children	Number of children
Education	Education level
Occupation	Occupational category
Home Owner	Homeownership status
Cars	Number of cars owned
Commute Distance	Customer's commute distance
Region	Geographical region
Age	Customer's age
Age Group	Age category recorded in the dataset
Purchased Bike	Whether the customer purchased a bike (Yes/No)
Project Objectives
- Compare average income between bike buyers and non-buyers by gender.
- Examine bike purchase patterns across commute distances.
- Analyze purchase counts across age groups.
- Explore customer segments interactively using demographic filters.
Dashboard Features
The dashboard includes three visualizations:
Visualization	Purpose
Average Income by Gender and Purchase Status	Compares average income for customers who purchased a bike and those who did not.
Bike Purchases by Commute Distance	Compares customer counts by purchase status across commute distance categories.
Bike Purchases by Age Group	Compares customer counts by purchase status across recorded age categories.
Three connected slicers allow users to filter all three analyses by:
- Marital Status
- Region
- Education
Key Findings
The following observations are based on the full dataset, before applying dashboard filters:
- 481 customers purchased a bike, representing 48.1% of the dataset.
- Bike buyers had an average reported income of approximately 57,963, compared with 54,875 for non-buyers.
- Customers commuting 0–1 miles accounted for 200 purchases, the highest purchase count among commute distance categories.
- Customers labeled as middle-aged accounted for 329 purchases, the largest purchase count among the recorded age groups.
These are descriptive observations and do not establish causation. Age-group labels should be validated against the numeric age field before using them for further segmentation.
Tools and Techniques
- Microsoft Excel
- Excel Tables
- PivotTables
- PivotCharts (column and line charts)
- Slicers and interactive filtering
- Descriptive analysis and data visualization
Workbook Structure
Worksheet	Description
bike_buyers	Customer dataset stored as an Excel Table.
pivot table	Three PivotTables and their supporting charts.
Dashboard	Interactive visual dashboard with three charts and connected slicers.
