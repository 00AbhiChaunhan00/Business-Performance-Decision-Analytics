# KPI Definitions -- Business Performance & Decision Analytics

## 1. Finance & Profitability KPIs

### KPI 1: Net Sales

**Purpose:** Measure sales after Pre-Invoice and Post-Invoice
Deductions.

**Formula:**

`Net Sales = Net Invoice Sales - Total Post Invoice Deductions`

**Dashboard value:** **\$823.85M**\
**Previous-year value:** **\$267.98M**\
**YoY growth shown:** **+207.43%**

### KPI 2: Total COGS

**Purpose:** Measure the total cost of goods sold.

**Formula:**

`Total COGS = Manufacturing Cost + Freight Cost + Other Cost`

**Dashboard value:** **\$523.22M**

### KPI 3: Gross Margin

**Purpose:** Measure the amount remaining after Total COGS is deducted
from Net Sales.

**Formula:**

`Gross Margin = Net Sales - Total COGS`

**Dashboard value:** **\$300.63M**

### KPI 4: Gross Margin %

**Purpose:** Measure Gross Margin as a percentage of Net Sales.

**Formula:**

`Gross Margin % = Gross Margin / Net Sales × 100`

**Dashboard value:** **36.49%**\
**Previous-year value:** **37.10%**

### KPI 5: GM / Unit

**Purpose:** Show Gross Margin earned per unit.

**Dashboard value:** **\$5.99**\
**Previous-year value:** **\$4.79**

### KPI 6: Operational Cost

**Purpose:** Show operating cost included in the Profit and Loss
statement.

**Dashboard value:** **\$355.28M**

### KPI 7: Net Profit

**Purpose:** Show the profit or loss after Operational Cost.

**Formula:**

`Net Profit = Gross Margin - Operational Cost`

**Dashboard value:** **-\$54.65M**\
**Previous-year value:** **-\$2.29M**

### KPI 8: Net Profit %

**Purpose:** Measure Net Profit or Loss as a percentage of Net Sales.

**Formula:**

`Net Profit % = Net Profit / Net Sales × 100`

**Dashboard value:** **-6.63%**\
**Previous-year value:** **-0.85%**

### KPI 9: Net Sales Growth vs LY

**Purpose:** Compare current Net Sales with the previous-year value.

**Formula:**

`Net Sales Growth % = (Current Net Sales - Net Sales LY) / Net Sales LY × 100`

**Dashboard value:** **+207.43%**

## 2. Supply Chain KPIs

### KPI 10: Forecast Accuracy %

**Purpose:** Show Forecast Accuracy calculated by the report's existing
measure.

**Power BI measure:** `[forecast_accuracy%]`

**Dashboard value:** **80.21%**\
**Previous-year value:** **72.99%**\
**Dashboard comparison label:** **+9.88% vs LY**

The supplied PDF does not provide the underlying DAX formula. Use the
existing model measure rather than assuming a different calculation.

### KPI 11: Net Error

**Purpose:** Show the signed difference between forecast and actual
demand according to the report's model.

**Power BI measure:** `[Net Error]`

**Dashboard value:** **-751.71K**\
**Previous-year value:** **+491.6K**

### KPI 12: Absolute Error

**Purpose:** Show the size of forecast errors without considering their
positive or negative direction.

**Power BI measure:** `[ABS error]`

**Dashboard value:** **9,780.74K**\
**Previous-year value:** **5,743.2K**\
**Dashboard comparison label:** **+70.3% vs LY**

### KPI 13: Stock Risk

**Purpose:** Identify the inventory-risk status assigned by the report.

**Power BI measure:** `[stocks_risk]`

**Displayed statuses:** - `Out of Stock` - `Excess`

## 3. Alerts KPIs

### KPI 14: Critical Issues

**Purpose:** Combine the count of loss-making markets and Out-of-Stock
products that need attention.

**DAX measure:**

``` dax
Critical Alert Count =
[Loss-Making Markets] +
COUNTROWS(
    FILTER(
        VALUES(dim_product[product]),
        [stocks_risk] = "Out of Stock"
    )
)
```

**Dashboard value:** **40**

**Interpretation:** This is a combined alert-instance count across
markets and products. It is not a count of unique incidents.

### KPI 15: Loss-Making Markets

**Purpose:** Count markets where Net Profit is below zero.

**DAX measure:**

``` dax
Loss-Making Markets =
COUNTROWS(
    FILTER(
        VALUES(dim_customer[market]),
        [Net Profit] < 0
    )
)
```

**Dashboard value:** **10**

### KPI 16: Low Forecast Accuracy Customers

**Purpose:** Count customers whose Forecast Accuracy is below the
project's 70% threshold.

**DAX measure:**

``` dax
Low Forecast Accuracy Customers =
COUNTROWS(
    FILTER(
        VALUES(dim_customer[customer]),
        NOT ISBLANK([forecast_accuracy%]) &&
        [forecast_accuracy%] < 0.70
    )
)
```

**Dashboard value:** **71**\
**Threshold:** **70%**

The 70% threshold is a project setting, not a confirmed company policy.

### KPI 17: Stock Risk Products

**Purpose:** Count products classified as either Out of Stock or Excess.

**DAX measure:**

``` dax
Stock Risk Products =
COUNTROWS(
    FILTER(
        VALUES(dim_product[product]),
        [stocks_risk] = "Out of Stock" ||
        [stocks_risk] = "Excess"
    )
)
```

**Dashboard value:** The value is clipped in the supplied PDF, so the
exact count is not reported here.

## 4. KPI Calculation Rules

1.  Financial values are in US dollars (\$), displayed in millions
    unless stated otherwise.
2.  Supply Chain error values are displayed in thousands (K).
3.  Gross Margin % and Net Profit % use Net Sales as the denominator.
4.  Use the same date and filter context when comparing current and
    previous-year values.
5.  Use the existing `[forecast_accuracy%]`, `[Net Error]`,
    `[ABS error]` and `[stocks_risk]` measures.
6.  Treat 70% as the project's Low Forecast Accuracy threshold.
7.  Review Forecast Accuracy and Absolute Error together.
8.  Keep Out-of-Stock and Excess as separate inventory statuses.
9.  Critical Alert Count adds loss-making market counts and Out-of-Stock
    product counts.
10. Stock Risk Products counts both Out-of-Stock and Excess products.

## 5. KPI Limitations

-   Forecast Accuracy of 80.21% does not mean forecast errors are small;
    Absolute Error is 70.3% higher than LY in the dashboard.
-   The 70% Forecast Accuracy threshold is configurable and should be
    reviewed with business users.
-   Critical Issues combines counts from two different entity types:
    markets and products.
-   Stock Risk Products includes both Out-of-Stock and Excess products,
    while Critical Alert Count includes Out-of-Stock products only.
-   The Stock Risk Products card value is clipped in the supplied PDF.
-   The `Unclassified` region should be checked before using regional
    results for decisions.
-   A KPI highlights a business condition; it does not explain the cause
    by itself.

## 6. Final KPI List

  KPI                               Measurement
  --------------------------------- ----------------------
  Net Sales                         Currency
  Total COGS                        Currency
  Gross Margin                      Currency
  Gross Margin %                    Percentage
  GM / Unit                         Currency per unit
  Operational Cost                  Currency
  Net Profit                        Currency
  Net Profit %                      Percentage
  Net Sales Growth vs LY            Percentage
  Forecast Accuracy                 Percentage
  Net Error                         Signed error value
  Absolute Error                    Absolute error value
  Stock Risk                        Status
  Critical Issues                   Count
  Loss-Making Markets               Count
  Low Forecast Accuracy Customers   Count
  Stock Risk Products               Count
