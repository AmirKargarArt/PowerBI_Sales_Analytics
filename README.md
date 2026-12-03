# Sales & Business Performance Analytics | Power BI

**Individual coursework · Daneshkar Data Analysis Bootcamp**

`Power BI Desktop` · `DAX` · `Data Modeling` · `Business Intelligence` · `Data Visualization`

An analytical reporting project exploring sales, profitability, product performance, customer segments and budget variance. The report brings together sales and budget facts with product, customer, territory and time dimensions. This is an educational case study, not a commercial engagement.

## Executive overview

![Executive overview](screenshots/01_overview.png)

| KPI | Displayed result |
|---|---:|
| Total sales | 29,358,677.22 |
| Total profit | 12,080,883.65 |
| Total orders | 27,659 |
| Total customers | 18,484 |
| Profit margin | 41.15% |
| Average order value | 1.06K |

Values are transcribed from the report screenshots; currency, metric definitions and DAX calculations have not been independently validated for this publication. Results reflect the captured filter context.

## Business questions

- Which markets and product categories account for the largest share of sales?
- How do sales and profitability vary across product categories and time?
- How does reported sales performance compare with budget?
- How do customer segments differ in their recorded sales contributions?

## Report walkthrough

### Sales & product analysis

![Sales and product analysis](screenshots/02_sales_product.png)

Product category, subcategory and price-segment analysis with country and year slicers. France appears excluded in this captured view; its KPIs should not be compared directly with the unfiltered overview.

### Advanced analytics

![Advanced analytics](screenshots/03_advanced_analytics.png)

Running sales, country-level sales and profit, category margins, annual growth and budget variance. Growth periods outside recorded sales coverage require further validation.

### Customer analysis

![Customer analysis with individual details withheld](screenshots/04_customer_analysis.png)

Aggregate analysis by occupation, marital status, gender and month. Individual-level cards and tables have been redacted for privacy; aggregate visuals are unchanged.

### Product performance

![Product performance](screenshots/05_product_performance.png)

Product rankings, conditional formatting, category breakdowns and country-level product detail.

### Product tooltip

![Product tooltip design](screenshots/06_product_tooltip.png)

An additional report-page tooltip layout. The screenshot documents its design, not verified interactive behavior.

## Data model

![Power BI model view](screenshots/07_data_model.png)

The nine-table model contains two fact tables (Sales and Budget), product hierarchy dimensions, Customers, Territory, Calendar and BudgetPeriod. It combines normalized product dimensions with shared category and period paths. See [model documentation](documentation/data_model.md) for relationships and grain considerations.

## Selected findings

- The United States and Australia are the largest sales markets in the overview capture (approximately 9.4M and 9.1M).
- Bikes account for 96.46% of displayed sales in the Product Performance capture, indicating product-category concentration.
- Accessories show a higher displayed profit margin than Bikes or Clothing in Advanced Analytics. This suggests investigating complementary product sales, rather than assuming a proven revenue opportunity.

Read [findings and validation notes](documentation/key_findings.md) and [KPI documentation](documentation/kpi_notes.md) for caveats and follow-up checks.

## Repository contents and reproducibility

This repository is a **documentation and screenshot portfolio**. The original PBIX and underlying records are not included because redistribution permission and embedded customer data have not been verified. No executable DAX source is supplied; the KPI notes describe intended checks, not the original formulas. The screenshots are static and cannot reproduce the interactive report.

## Author

Amir Kargar — individual bootcamp coursework, with AI-assisted DAX development and documentation.
