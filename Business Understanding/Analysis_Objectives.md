# Analysis Objectives

## Primary Investigation

Understand why strong Net Sales growth has not translated into Net
Profit, identify where losses are concentrated, and find forecast and
inventory issues that need management attention.

## Investigation 1 -- Financial Performance & Profitability

-   Review Gross Sales, Pre-Invoice Deductions, Net Invoice Sales and
    Post-Invoice Deductions.
-   Review Net Sales and compare it with the previous year.
-   Review Manufacturing Cost, Freight Cost, Other Cost and Total COGS.
-   Calculate and review Gross Margin and Gross Margin %.
-   Compare Gross Margin with Operational Cost.
-   Review Net Profit and Net Profit %.
-   Understand why Net Sales growth is not translating into positive Net
    Profit.

## Investigation 2 -- Customer, Product & Regional Performance

-   Compare customer Net Sales, Gross Margin and Gross Margin %.
-   Identify major customers by Net Sales.
-   Compare Net Sales and Gross Margin across product segments.
-   Review Net Profit and Net Profit % by product segment.
-   Compare Net Sales, Gross Margin and Net Profit across regions and
    markets.
-   Identify loss-making regions and markets.
-   Identify product segments contributing to negative Net Profit.
-   Use the RCA tree to drill through region, market, customer, segment
    and product.
-   Review the `Unclassified` region separately.

## Investigation 3 -- Supply Chain & Forecast Performance

-   Review overall Forecast Accuracy and compare it with LY.
-   Track Net Error and Absolute Error.
-   Compare Forecast Accuracy across product segments and customers.
-   Identify customers below the project's 70% Forecast Accuracy
    threshold.
-   Review products marked `Out of Stock` and `Excess`.
-   Review Forecast Accuracy and Absolute Error together rather than
    relying on one KPI.

## Investigation 4 -- Alerts & Root Cause Analysis

-   Count markets where Net Profit is below zero.
-   Count customers with Forecast Accuracy below 70%.
-   Count products classified as Out of Stock or Excess.
-   Highlight Critical Issues on the Alerts page.
-   Use the Loss-Making Markets visual to prioritize market-level
    review.
-   Use the Low Forecast Accuracy Customers visual to identify customers
    needing review.
-   Use the Stock Risk Products table to distinguish Out-of-Stock and
    Excess items.
-   Use the Net Profit trend to review when losses were visible.
-   Use the decomposition tree to investigate negative profit from
    region to product.

## Investigation 5 -- Data Intake & Validation Automation

-   Receive CSV files through n8n.
-   Extract CSV rows and validate row-level fields and reference values.
-   Generate a validation summary showing valid and invalid rows.
-   Request human approval before loading data.
-   Insert validated rows into MySQL after approval.

## Tools and Technologies

-   **SQL / MySQL** -- Data storage, querying and business analysis.
-   **Power BI** -- Interactive dashboard and reporting.
-   **Power Query** -- Data preparation and transformation.
-   **DAX** -- KPI calculations, comparisons, Alerts and RCA.
-   **n8n** -- CSV intake, validation, human approval and MySQL loading.

## Expected Deliverables

-   SQL / MySQL business analysis.
-   Financial, customer, product, regional and supply chain KPIs.
-   Eight-page Power BI decision-support dashboard.
-   Customer, Product and Region / Market analysis.
-   Supply Chain forecast and inventory-risk analysis.
-   Alerts dashboard and RCA dashboard.
-   n8n CSV-to-MySQL validation and approval workflow.
-   Business findings and recommendations.
