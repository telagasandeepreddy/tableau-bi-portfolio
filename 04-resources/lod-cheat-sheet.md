# LOD Expression Cheat Sheet

## Quick Reference

| Goal | Expression |
|------|-----------|
| Customer's first order date | `{FIXED [Customer ID] : MIN([Order Date])}` |
| Revenue per customer | `{FIXED [Customer ID] : SUM([Sales])}` |
| % of category total | `SUM([Sales]) / {FIXED [Category] : SUM([Sales])}` |
| % of grand total | `SUM([Sales]) / {FIXED : SUM([Sales])}` |
| Max discount per product | `{FIXED [Product ID] : MAX([Discount])}` |
| New vs Returning customer | `IF [Order Date] = {FIXED [Customer ID] : MIN([Order Date])} THEN "New" ELSE "Returning" END` |
| Avg order value per customer | `{FIXED [Customer ID] : AVG({FIXED [Customer ID],[Order ID] : SUM([Sales])})}` |
| Orders per customer | `{FIXED [Customer ID] : COUNTD([Order ID])}` |
| Regional avg (exclude city) | `{EXCLUDE [City] : AVG(SUM([Sales]))}` |
| Add customer detail to region view | `{INCLUDE [Customer ID] : SUM([Sales])}` |

## When to Use Each

```
FIXED  → when you want a constant value regardless of the view
INCLUDE → when you need finer granularity than the current view
EXCLUDE → when you want a coarser aggregation than the current view
```

## Filter Order Reminder
Data Source Filters → Context Filters → [FIXED respects here] → Dimension Filters → [FIXED ignores here] → Measure Filters
