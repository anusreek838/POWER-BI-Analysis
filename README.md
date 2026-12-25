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



# POWER BI SUMMATIVE ASSESSMENT 
## Sales Performance Analysis Dashboard – Power BI

## 1. Project Overview
This project focuses on analyzing sales data using Microsoft Power BI. The main objective is to clean the dataset, perform calculations, analyze sales and profit, and create an interactive dashboard.
## 2. Objectives
- Clean and transform sales data.
- Handle missing values and duplicate records.
- Calculate Sales, Cost, and Profit.
- Identify the top 5 trending products.
- Analyze region-wise profit.
- Create an interactive Power BI dashboard.
## 3. Tools and Technologies
- Microsoft Power BI
- Power Query Editor
- DAX
## 4. Dataset Information
The dataset contains the following columns:
- OrderID, OrderDate, CustomerName, Region, Product, Category, Quantity, UnitPrice, Sales, Cost, Profit

## 5. Data Cleaning Steps
1. Imported the CSV dataset into Power BI.
2. Opened Power Query Editor using Transform Data.
3. Checked and handled missing values.
4. Replaced missing text values with appropriate values.
5. Calculated missing numeric values wherever possible.
6. Removed duplicate records.
7. Changed the data types of all columns.

### Data Types
- OrderID – Whole Number
- OrderDate – Date
- CustomerName – Text
- Region – Text
- Product – Text
- Category – Text
- Quantity – Whole Number
- UnitPrice – Decimal Number
- Sales – Decimal Number
- Cost – Decimal Number
- Profit – Decimal Number
## 6. Calculation Steps

### 6.1 Unit Price Calculation
Calculated missing UnitPrice using Sales divided by Quantity.
Formula:
```excel
=Sales/Quantity
```
### 6.2 Sales Calculation
Calculated missing Sales using Quantity multiplied by UnitPrice.
Formula:
```excel
=Quantity*UnitPrice
```
### 6.3 Cost Calculation
Calculated missing Cost using Sales minus Profit.
Formula:
```excel
=Sales-Profit
```
### 6.4 Profit Calculation
Calculated missing Profit using Sales minus Cost.
Formula:
```excel
=Sales-Cost
```
## 7. DAX Calculations

### 7.1 Calculated Table – EastRegionOrders
Created a separate table containing only East Region orders.
```dax
EastRegionOrders =
FILTER(
    'SalesData_1000Rows_WithIssues_copy',
    'SalesData_1000Rows_WithIssues_copy'[Region] = "East"
)
```
### 7.2 Calculated Column – ProfitCostDifference
Calculated the difference between Profit and Cost.
```dax
ProfitCostDifference =
'SalesData_1000Rows_WithIssues_copy'[Profit] -
'SalesData_1000Rows_WithIssues_copy'[Cost]
```
### 7.3 Measure – TotalProfit
Calculated the total profit using the SUM function.
```dax
TotalProfit =
SUM('SalesData_1000Rows_WithIssues_copy'[Profit])
```

## 8. Dashboard Visualizations

### 1. Pie Chart – Order Distribution Across Regions
- Legend: Region
- Values: Count of OrderID
### 2. Clustered Column Chart – Top 5 Trending Products
- X-axis: Product
- Y-axis: Count of OrderID
- ### 3. Line Chart – Monthly Profit Trend
- X-axis: OrderDate (Month)
- Y-axis: Sum of Profit
### 4. Clustered Column Chart – Region-wise Profit Analysis
- X-axis: Region
- Y-axis: Sum of Profit
- Filter: Top 4 (if applied)
## 9. KPI Cards
- Total Sales – Sum of Sales
- Total Profit – TotalProfit Measure
## 10. Slicers
- Region
- Category
