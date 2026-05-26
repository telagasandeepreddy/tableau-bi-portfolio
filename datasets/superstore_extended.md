# Dataset Reference: Extended Superstore

All portfolio examples use Tableau's built-in **Sample - Superstore** dataset.
Open it in Tableau Desktop: `Connect → Saved Data Sources → Sample - Superstore`

## Tables & Key Fields

### Orders (primary table)
| Field | Type | Notes |
|-------|------|-------|
| Order ID | String | Unique order identifier |
| Order Date | Date | Transaction date |
| Ship Date | Date | Fulfillment date |
| Ship Mode | String | First Class, Second Class, Standard, Same Day |
| Customer ID | String | Links to customer |
| Customer Name | String | |
| Segment | String | Consumer, Corporate, Home Office |
| Country / Region | String | |
| City | String | |
| State / Province | String | |
| Postal Code | String | |
| Region | String | East, West, Central, South |
| Product ID | String | Links to product |
| Category | String | Furniture, Office Supplies, Technology |
| Sub-Category | String | 17 sub-categories |
| Product Name | String | |
| Sales | Number (decimal) | Revenue |
| Quantity | Integer | Units sold |
| Discount | Number (decimal) | 0.0 – 0.8 |
| Profit | Number (decimal) | Can be negative |

### People (secondary table — for blending examples)
| Field | Type | Notes |
|-------|------|-------|
| Person | String | Regional manager name |
| Region | String | Links to Orders.Region |

### Returns (secondary table)
| Field | Type | Notes |
|-------|------|-------|
| Returned | String | "Yes" |
| Order ID | String | Links to Orders.Order ID |

## Useful Derived Metrics
- **Profit Ratio** = Profit / Sales
- **Days to Ship** = DATEDIFF('day', [Order Date], [Ship Date])
- **Discount Band** = Bucketed discount ranges
- **Revenue per Customer** = SUM(Sales) per Customer ID
