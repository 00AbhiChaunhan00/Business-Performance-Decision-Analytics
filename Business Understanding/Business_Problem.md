# Business Performance & Decision Analytics

## 1. Business Scenario

The business has data across Finance, Customers, Products, Sales and
Supply Chain. Management needs one consolidated view to understand
revenue, profitability, customer and product performance, forecast
accuracy and inventory risks.

This project uses the AtliQ business case dataset to build a Power BI
decision-support dashboard. It is an analytical case study, not a live
production system.

## 2. Business Problem

**Why is strong Net Sales growth not translating into Net Profit, where
are losses concentrated, and which forecast or inventory issues need
management attention?**

The project investigates: - The gap between Net Sales, Gross Margin and
Net Profit. - Loss-making regions, markets, customers and products. -
Forecast errors and Out-of-Stock / Excess inventory risks. - The
business issues that management should investigate first.

## 3. Business Objectives

1.  Review Net Sales, COGS, Gross Margin, Operational Cost and Net
    Profit.
2.  Compare customer performance using Net Sales and Gross Margin.
3.  Identify loss-making product segments, regions and markets.
4.  Review Forecast Accuracy, Net Error and Absolute Error.
5.  Identify products marked Out of Stock or Excess.
6.  Highlight important exceptions through an Alerts dashboard.
7.  Investigate profitability issues through Root Cause Analysis (RCA).
8.  Automate CSV intake, validation, approval and MySQL loading using
    n8n.

## 4. Key Business Questions

-   Is Net Sales growth translating into Net Profit?
-   What is the gap between Gross Margin and Net Profit?
-   Which regions, markets and product segments are loss-making?
-   Which customers have low Forecast Accuracy?
-   How large are Net Error and Absolute Error?
-   Which products are Out of Stock or Excess?
-   Which issues should management investigate first?
-   Can CSV data intake and validation be made more controlled?

## 5. Expected Business Outcomes

-   Clear visibility into the Profit and Loss position.
-   Better understanding of revenue growth versus profitability.
-   Identification of loss-making regions, markets and products.
-   Visibility into forecast errors and inventory risks.
-   Faster prioritization through Alerts.
-   A drill-down path for profitability investigation through RCA.
-   A controlled CSV-to-MySQL process with validation and human
    approval.

## 6. Scope and Limitations

-   The project summary describes the dataset as containing **1M+
    records**.
-   The Power BI report has **eight pages**:
    1.  Business Insights -- Home page and navigation.
    2.  Finance -- Profit and Loss statement and Net Sales trend.
    3.  Customer Performance -- Customer Net Sales and Gross Margin.
    4.  Product & Region / Market Performance -- Product and regional
        profitability.
    5.  Supply Chain -- Forecast Accuracy, Net Error, Absolute Error and
        inventory status.
    6.  Executive -- Consolidated KPIs, sub-zone, channel, division and
        trend insights.
    7.  RCA -- Net Profit trend, negative contributors and decomposition
        tree.
    8.  Alerts -- Critical issues, loss-making markets, low-accuracy
        customers and stock-risk products.
-   The report slicers display **2018 to 2022**, while the Business
    Insights page states that sales data is loaded through **December
    2021**. Do not treat 2022 as a complete sales year.
-   Financial values are in **US dollars (\$)** and displayed in
    millions unless stated otherwise. Supply Chain error values are
    shown in thousands (K).
-   The dashboard contains historical data; it is not a live or
    real-time reporting system.
-   The **70% Forecast Accuracy threshold** is a project setting, not a
    confirmed company policy.
-   The `Unclassified` region appears in the report and should be
    validated before regional decisions are made.
-   Critical Issues combines loss-making market counts and Out-of-Stock
    product counts. It is an alert-instance count across two entity
    types, not a count of unique incidents.
-   The Stock Risk Products card value is clipped in the supplied PDF,
    so its exact count is not stated.
-   RCA shows where negative profit is concentrated; it does not prove
    the underlying business cause by itself.
-   n8n automates CSV intake, row/reference validation, human approval
    and MySQL insertion. Power BI refresh is a separate step.

## 7. Analytical Approach

1.  Prepare and review data using SQL / MySQL and Power Query.
2.  Calculate business KPIs using DAX.
3.  Compare customers, products, regions, markets and supply chain
    performance.
4.  Build the eight-page Power BI dashboard.
5.  Build the n8n CSV intake, validation, approval and MySQL loading
    workflow.
6.  Review findings and prepare business recommendations.

## Tools and Technologies

-   **SQL / MySQL** -- Data storage, querying and business analysis.
-   **Power BI** -- Interactive dashboard and reporting.
-   **Power Query** -- Data preparation and transformation.
-   **DAX** -- KPI calculations, comparisons, Alerts and RCA.
-   **n8n** -- CSV intake, validation, human approval and MySQL loading.
