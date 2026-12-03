# Findings and validation notes

## Observations from report captures

- Overview: sales 29,358,677.22; profit 12,080,883.65; orders 27,659; customers 18,484; margin 41.15%.
- US and Australia lead displayed country sales at about 9.4M and 9.1M.
- Product Performance: Bikes contribute 96.46% of displayed sales. Accessories have a higher displayed margin in Advanced Analytics.
- Advanced Analytics shows budget variance of -1.62% in the captured context; Sales & Product shows -10.48% with a different apparent country selection. Do not equate these without matching filters and budget grain.

## Proposed business follow-up

Investigate product concentration, accessory attach rates and regional performance. Check customer and time coverage before recommending resource allocation. These are exploratory follow-ups, not demonstrated business outcomes.

## Validation backlog

1. Reset slicers and reconcile totals across pages.
2. Verify order and customer counts use the intended distinct identifiers.
3. Reconcile top customer name, orders and sales using the same filter context.
4. Check annual growth when there is no recorded sales in the current or prior period; distinguish blank from zero.
5. Reconcile budget at category-period grain; inspect repeated budget totals in daily rows.
6. Confirm whether the chart titled Sales vs Profit by Product actually displays both measures; correct title or series if necessary.
7. Verify the business meaning of Sum of ListPrice and clarify currency and time coverage.

No numerical business impact or completed validation is claimed.
