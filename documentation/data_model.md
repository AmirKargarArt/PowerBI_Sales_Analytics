# Data model documentation

Based on the supplied Power BI Model View screenshot. Relationships shown below are visible one-to-many paths; exact join columns and active status should be confirmed in Power BI.

| One side | Many side |
|---|---|
| dimProductCategory | dimProductSubCategory |
| dimProductSubCategory | Products |
| Products | Sales |
| Customers | Sales |
| Calendar | Sales |
| Territory | Sales |
| dimProductCategory | Budget |
| BudgetPeriod | Budget |
| BudgetPeriod | Calendar |

The visible arrows indicate single-direction filtering. The product hierarchy is snowflake-like, not a pure star schema. Sales appears transactional; Budget appears to be at category-period grain. These grains are inferred from the model and must be confirmed by checking unique keys and source rows. BudgetPeriod can filter Calendar and Budget, but a Calendar date filter does not automatically flow back to BudgetPeriod under the visible single-direction relationship. Validate budget calculations at compatible grain and inspect any DAX used to transfer filters. Avoid summing repeated budget values across daily rows.
