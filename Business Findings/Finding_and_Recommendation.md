# Project -- Business Questions, Findings & Recommendations

## Interview Quick Notes

**Project:** Business Performance & Decision Analytics

**Dashboard:** Eight pages -- Business Insights, Finance, Customer
Performance, Product & Region / Market Performance, Supply Chain,
Executive, RCA and Alerts.

**Period note:** The report slicers display 2018 to 2022. The Business
Insights page states that sales data is loaded through December 2021.
The Finance and RCA monthly trend shown in the PDF covers September 2020
to August 2021.

**Currency:** US dollars (\$), displayed in millions unless stated
otherwise.

### 1. Is Net Sales growth translating into Net Profit?

**Finding:**

-   Gross Sales were **\$1,664.64M**.
-   Pre-Invoice Deductions were **\$392.50M**.
-   Net Invoice Sales were **\$1,272.13M**.
-   Total Post-Invoice Deductions were **\$448.29M**.
-   Net Sales were **\$823.85M**, compared with **\$267.98M LY**.
-   Net Sales growth was **+207.43% vs LY**.
-   Total COGS were **\$523.22M**, including Manufacturing Cost of
    **\$497.78M**, Freight Cost of **\$22.05M** and Other Cost of
    **\$3.39M**.
-   Gross Margin was **\$300.63M**, with Gross Margin % of **36.49%**.
    Previous-year Gross Margin % was **37.10%**.
-   Operational Cost was **\$355.28M**.
-   Net Profit was **-\$54.65M**, compared with **-\$2.29M LY**.
-   Net Profit % was **-6.63%**, compared with **-0.85% LY**.
-   Operational Cost was higher than Gross Margin, resulting in the
    **\$54.65M Net Loss**.

**Recommendation:**

Review Operational Cost and the main cost and deduction components.
Track Gross Margin, Operational Cost and Net Profit together. Do not
judge business performance through Net Sales growth alone.

### 2. Where are the losses concentrated?

**Finding:**

**Regional performance:**

-   **APAC:** Net Sales **\$441.98M**, Gross Margin **\$156.21M**, Gross
    Margin % **35.3%**, Net Profit **-\$33.33M** and Net Profit %
    **-7.5%**.
-   **Unclassified:** Net Sales **\$177.94M**, Gross Margin
    **\$66.25M**, Gross Margin % **37.2%**, Net Profit **-\$24.32M** and
    Net Profit % **-13.7%**.
-   **EU:** Net Sales **\$200.77M** and Net Profit **+\$2.81M**.
-   **LATAM:** Net Sales **\$3.16M** and Net Profit **+\$0.20M**.

**Product segment performance:**

-   **Notebook:** Net Sales **\$266.49M** and Net Profit **-\$17.71M**.
-   **Accessories:** Net Sales **\$244.85M** and Net Profit
    **-\$16.28M**.
-   **Peripherals:** Net Sales **\$166.51M** and Net Profit
    **-\$11.02M**.
-   **Storage:** Net Sales **\$54.42M** and Net Profit **-\$3.46M**.
-   **Networking:** Net Sales **\$45.16M** and Net Profit **-\$2.91M**.

**RCA drill-down shown in the dashboard:**

`Net Profit -$54.65M → APAC -$33.33M → India -$51.93M → Amazon -$7.57M → Notebook -$2.43M → AQ Gamer 1`

The Top Negative Profit Contributors table also shows **AQ BZ Allin1**
with approximately **-\$2.39M** Net Profit.

**Recommendation:**

Prioritize APAC and its market-level performance for further
investigation. Review Notebook, Accessories and Peripherals costs,
pricing and deductions. Validate the `Unclassified` region mapping
before making regional decisions. Use the RCA drill-down to identify
where to investigate, then verify the underlying business drivers before
deciding on corrective actions.

### 3. What do Forecast Accuracy and inventory risks show?

**Finding:**

-   Forecast Accuracy was **80.21%**, compared with **72.99% LY**. The
    dashboard shows **+9.88% vs LY**.
-   Net Error was **-751.71K**, compared with **+491.6K LY**.
-   Absolute Error was **9,780.74K**, compared with **5,743.2K LY**. The
    dashboard shows Absolute Error was **70.3% higher vs LY**.
-   Product segment Forecast Accuracy and inventory status:
    -   **Networking:** 90.40%, Excess.
    -   **Desktop:** 84.37%, Excess.
    -   **Storage:** 83.54%, Excess.
    -   **Peripherals:** 83.23%, Out of Stock.
    -   **Notebook:** 79.99%, Out of Stock.
    -   **Accessories:** 77.66%, Out of Stock.
-   The Alerts page identified **71 customers** below the project's
    **70% Forecast Accuracy** threshold.
-   Examples shown in the Low Forecast Accuracy Customers visual include
    Billa (**18.29%**), Otto (**18.37%**), Notebillig (**18.87%**),
    Saturn (**19.16%**), Leader (**24.45%**) and Novus (**25.28%**).

**Recommendation:**

Do not rely on Forecast Accuracy alone. Review Absolute Error as well
because it increased by 70.3% vs LY. Investigate Out-of-Stock and Excess
products separately: stock-out items need replenishment and demand
review, while excess items need inventory and forecast review.
Prioritize customers below the 70% project threshold for further
investigation.

### 4. Which issues should management investigate first?

**Finding:**

The Alerts page shows:

-   **Critical Issues:** 40.
-   **Loss-Making Markets:** 10.
-   **Low Forecast Accuracy Customers:** 71.
-   **Stock Risk Products:** The card value is clipped in the supplied
    PDF, so its exact count cannot be confirmed from the document.

The Loss-Making Markets visual highlights India at approximately
**-\$52M**, USA at **-\$22M**, United Kingdom at **-\$5M**, Spain at
**-\$2M**, Canada at **-\$2M**, Germany at **-\$1M** and Australia at
**-\$1M**.

The Stock Risk Products table displays products classified as Out of
Stock or Excess. The Alerts page helps identify where attention is
needed, while the RCA page helps investigate profitability in more
detail.

**Recommendation:**

Start by reviewing loss-making markets and Out-of-Stock products. Then
investigate customers below the Forecast Accuracy threshold and products
with Excess inventory. Use the RCA page to drill into the largest
profitability issues before deciding on corrective actions.

------------------------------------------------------------------------

## Overall Conclusion

The analysis showed that Net Sales reached **\$823.85M**, growing
**207.43% vs LY**, but the business still reported a **\$54.65M Net
Loss**. Gross Margin was **\$300.63M**, while Operational Cost was
**\$355.28M**. APAC and several product segments contributed to negative
profitability.

The Supply Chain page showed Forecast Accuracy of **80.21%**, but
Absolute Error was **70.3% higher vs LY**. The dashboard also
highlighted Out-of-Stock and Excess inventory risks and identified 71
customers below the project's 70% Forecast Accuracy threshold.

The project combines business reporting with Alerts and Root Cause
Analysis so users can move from monitoring performance to identifying
issues and investigating them. The n8n workflow adds a controlled CSV
validation, approval and MySQL loading process.

## Final Business Recommendation

Management should review Operational Cost and deductions, investigate
APAC and the `Unclassified` region, and focus on the product segments
with the largest losses. The Supply Chain team should review forecast
errors and handle Out-of-Stock and Excess inventory separately. The
Alerts page can help prioritize issues, while the RCA page can guide
deeper investigation.

## Short Interview Answer

"I built an eight-page Business Performance & Decision Analytics
solution using Power BI, SQL, MySQL, Power Query, DAX and n8n. I
analyzed Finance, Customer, Product, Region / Market and Supply Chain
performance.

The main finding was that Net Sales reached \$823.85M, growing 207.43%
vs LY, but the business still reported a \$54.65M Net Loss. I used
regional and product analysis, a decomposition tree and
negative-contributor analysis to investigate where losses were
concentrated.

I also reviewed Forecast Accuracy, Net Error, Absolute Error and
Out-of-Stock / Excess inventory risks. I added Alerts and RCA pages to
help identify and investigate business issues. Finally, I built an n8n
workflow for CSV validation, human approval and MySQL loading."

------------------------------------------------------------------------

## Important Interpretation Notes

-   Sales growth of 207.43% does not mean profitability improved.
-   APAC reported a Net Loss of \$33.33M. The `Unclassified` region
    should be checked before treating it as a real region.
-   The RCA tree shows a selected drill path. Values at different drill
    levels should not be added together.
-   Forecast Accuracy and Absolute Error measure different things. Both
    should be reviewed.
-   The 70% Forecast Accuracy threshold is a project setting, not a
    confirmed company policy.
-   Critical Issues is a combined count of loss-making markets and
    Out-of-Stock products, not unique incidents.
-   Stock Risk Products includes both Out-of-Stock and Excess products.
-   The exact Stock Risk Products card count is not readable in the
    supplied PDF.
-   The analysis identifies areas that need investigation; it does not
    prove the cause of every loss.
-   n8n automates CSV validation, approval and MySQL loading. Power BI
    refresh is a separate step and is not real-time.
