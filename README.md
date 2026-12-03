# POWER-BI-ASSIGNMENT-
#-Power BI Assignment 1
This Assignment covers data import, cleaning, transformation, merging, grouping, aggregation, and data modeling using Power BI.
- Imported three CSV files.
- Cleaned and transformed data using Power Query.
- Created Location, Profit Margin, and Profit Status columns.
- Merged tables using Order ID.
- Checked missing values and duplicates.
- Applied sorting and filtering.
- Performed grouping and aggregation.
- Created relationships between tables.
- Built an interactive Sales Dashboard with KPI cards and slicers.
  
# DAX-AND-DATA-VIISUALIZATION-ASSIGNMENT 2
This project focuses on data analysis and visualization using Microsoft Power BI. It includes data importing, data cleaning, data transformation, calculated columns, DAX measures, and interactive dashboard creation.

## Data Import
- Imported Amazingcart.xlsx, Customer_Data.xlsx, and Employee_Layoffs.csv into Power BI.
- Loaded the required tables for analysis.

## Data Cleaning
- Removed unnecessary rows and blank headers.
- Promoted the first row as column headers.
- Checked and corrected column data types.
- Handled missing and null values.

## Data Transformation
- Modified columns and prepared datasets for analysis.
- Converted date and numerical columns into appropriate data types.
- Cleaned currency values where required.

## Data Visualization
Created the following charts:
- **Clustered Column Chart:** Country-wise order count using Amazingcart data.
- **Line Chart:** Count of orders by date using Customer Data.
- **Pie Chart:** Location-wise total layoffs using Employee Layoffs data.

## Calculated Column
Created a calculated column using DAX to calculate total price:

```DAX
Calculated Total Price =
'Customer Data'[Quantity] *
'Customer Data'[Price Per Unit]
```

## DAX Measures
Created DAX measures to perform calculations:
- Sum of a numerical column
- Total number of rows
- Count of valid records
- Total missing values
- Minimum value
- Maximum value

## Dashboard Design
- Combined all visualizations into a single report page.
- Added KPI cards and slicers.
- Organized charts and visuals for better readability.
- Designed an interactive dashboard for easy data exploration.

