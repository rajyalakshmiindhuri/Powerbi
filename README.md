# AI-Assisted Retail Sales Analysis Dashboard

A Power BI dashboard for exploring retail sales performance across
product categories and regions.

> **Project status:** This README describes the dashboard visible in the
> supplied screenshot. The underlying Power BI file, dataset, data
> model, measures, and AI features were not provided, so implementation
> details that cannot be verified are marked as assumptions or items to
> configure.

## Overview

The dashboard presents a one-page summary of retail sales performance.
It combines KPI cards, category and regional filters, and charts
intended to help users review sales trends and compare performance.

### Dashboard elements visible in the screenshot

-   **Product Category slicer:** Electronics, Fashion, Groceries, Home &
    Living, and Home Appliances.
-   **Region slicer:** East, North, South, and West.
-   **KPI cards:** Total Sales, Total Orders, Total Quantity, and Total
    Profit.
-   **Monthly sales trend:** A line chart titled "Sum of Sales Amount by
    Month".
-   **Sales by product category:** A horizontal bar chart titled "Total
    Sales by Product Category".
-   **Sales by region:** A doughnut chart titled "Total Sales by
    Region".

The screenshot displays the following example KPI values: Total Sales
**285K**, Total Orders **20**, Total Quantity **41**, and Total Profit
**52K**. These are screenshot values only; they should not be treated as
validated or current business results.

## Technology

-   Microsoft Power BI Desktop (the visible authoring interface)
-   A retail sales dataset connected to the Power BI report

The screenshot shows Power BI data and transformation options, but does
not identify the actual data source or prove that an AI model or
automated AI feature is connected.

## Getting started

1.  Obtain the `.pbix` report file and the source dataset from the
    project owner.
2.  Open the `.pbix` file in Power BI Desktop.
3.  If Power BI prompts for credentials or a data source location,
    configure the connection using the approved project details.
4.  Refresh the dataset.
5.  Check that the KPI cards and charts display expected values.
6.  Use the Product Category and Region slicers to filter the report.

## How to use the dashboard

1.  Select one or more product categories in the Product Category
    slicer.
2.  Select one or more regions in the Region slicer.
3.  Review the KPI cards for the filtered totals.
4.  Inspect the monthly trend to understand changes over time.
5.  Compare category sales using the horizontal bar chart.
6.  Compare regional sales using the doughnut chart.
7.  Clear slicer selections to return to the overall view.

Selections are expected to filter the report visuals when the
slicer-to-visual interactions are configured in Power BI.

## Data requirements

The screenshot does not reveal the dataset schema. A dataset suitable
for this dashboard would normally contain fields equivalent to:

  -----------------------------------------------------------------------
  Business concept        Example field           Purpose
  ----------------------- ----------------------- -----------------------
  Transaction/order       `OrderID`               Count orders
  identifier                                      

  Sales date              `OrderDate`             Group sales by month

  Product category        `ProductCategory`       Category slicer and
                                                  category chart

  Region                  `Region`                Region slicer and
                                                  regional chart

  Sales amount            `SalesAmount`           Total sales

  Quantity                `Quantity`              Total quantity

  Profit                  `Profit`                Total profit
  -----------------------------------------------------------------------

These are suggested field names, not confirmed names from the project.
Map the actual dataset columns to the report fields.

## Suggested measures

If the dataset does not already provide suitable measures, equivalent
DAX measures may be created. Adjust table and column names to match the
actual model.

``` dax
Total Sales = SUM('Sales'[SalesAmount])

Total Orders = DISTINCTCOUNT('Sales'[OrderID])

Total Quantity = SUM('Sales'[Quantity])

Total Profit = SUM('Sales'[Profit])
```

If each row represents exactly one order, a row count may be appropriate
instead of a distinct order count. Confirm the grain of the dataset
before choosing the measure.

## Validation checklist

-   [ ] Confirm the source data and refresh credentials.
-   [ ] Confirm the date column is typed as Date.
-   [ ] Confirm sales, quantity, and profit columns use numeric data
    types.
-   [ ] Confirm order counting matches the dataset grain.
-   [ ] Reconcile KPI totals against the source system.
-   [ ] Check month sorting and date coverage.
-   [ ] Check slicer interactions across all visuals.
-   [ ] Verify regional and category labels.
-   [ ] Confirm report access and publishing permissions.

## Limitations and known unknowns

-   No `.pbix` file or source data was supplied with the screenshot.
-   The exact data source, schema, relationships, DAX, refresh schedule,
    and security model are unknown.
-   The screenshot title includes "AI Assisted", but no AI feature,
    model, prompt, or AI-generated output is visible enough to document
    as implemented.
-   The displayed numbers are illustrative screenshot values and may be
    sample data.

## Suggested project structure

``` text
retail-sales-dashboard/
├── README.md
├── DOCUMENTATION.md
├── report/
│   └── retail-sales-dashboard.pbix
└── data/
    └── source-data-file
```

Add the actual report and data files only where project sharing and data
permissions allow.

## Support

For questions about data definitions, refresh access, or business rules,
contact the report owner or the team responsible for the retail data
source.
