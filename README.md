# NovaMart – Automated Sales Data Cleaning & Reporting System

## Project Overview

NovaMart is an Excel-based data analytics project developed to clean, transform, analyze, and visualize sales data using Microsoft Excel and Power Query.

The project demonstrates an automated reporting workflow using multiple CSV datasets, Power Query transformations, PivotTables, charts, and interactive slicers.

## Objectives

- Import multiple CSV datasets.
- Clean and transform raw sales data using Power Query.
- Merge customer and product information.
- Append monthly sales records.
- Calculate total sales revenue.
- Analyze sales using PivotTables.
- Build an interactive Excel dashboard.
- Refresh reports using Excel's Refresh All feature.

## Tools & Technologies

- Microsoft Excel
- Power Query
- PivotTables
- PivotCharts
- Excel Slicers
- CSV datasets

## Project Structure

```text
Automated_Sales_Reporting_Project/
│
├── 01_Raw_Data/
│   ├── Orders.csv
│   ├── Customers.csv
│   ├── Products.csv
│   ├── Sales_January.csv
│   └── Sales_February.csv
│
├── 02_Excel_Workbook/
│   └── NovaMart_Automated_Sales_Analysis.xlsx
│
└── 04_Documentation/
    ├── NovaMart_Project_Report.docx
    └── README.md
```

## Data Processing

1. Imported five CSV datasets.
2. Filtered the Orders dataset to retain Delivered orders.
3. Corrected column data types.
4. Merged customer and product information.
5. Appended January and February sales records.
6. Created a Total Amount calculated column.

**Formula:**

`Total Amount = Quantity × Unit Price`

## Dashboard Features

- Total Revenue KPI
- Sales by Region and Category
- Revenue by Product Category
- Top Products by Revenue
- Revenue by Customer
- Interactive Region and Category slicers

## Key Results

| Metric | Result |
|---|---:|
| Total Orders | 20 |
| Delivered Orders | 17 |
| Total Revenue | ₹9,023 |
| South Region Revenue | ₹4,050 |
| West Region Revenue | ₹3,904 |
| North Region Revenue | ₹1,069 |

## Automation

The workbook uses Power Query to maintain data preparation steps. The Refresh All feature was tested successfully to refresh the imported data and analysis.

## Conclusion

This project demonstrates practical skills in Excel data analysis, Power Query ETL operations, data cleaning, PivotTables, interactive dashboards, and automated reporting.

**Project Type:** Data Analytics  
**Tools:** Microsoft Excel, Power Query
