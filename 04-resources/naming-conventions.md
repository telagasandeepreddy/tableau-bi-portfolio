# Naming Conventions for Tableau Workbooks

Consistent naming makes workbooks maintainable, searchable, and professional.

## Calculated Fields

| Type | Prefix | Example |
|------|--------|---------|
| Aggregated measure | none | `Profit Ratio` |
| Row-level calc | none | `Days to Ship` |
| LOD expression | `LOD_` | `LOD_Customer Revenue` |
| Table calculation | `TC_` | `TC_Running Total` |
| Parameter-driven | `P_` | `P_Selected Metric` |
| Flag / Boolean | `Is ` | `Is Top Customer` |
| Bin / Bucket | `Band` or `Bucket` | `Discount Band` |

## Parameters
Always include the type of control in the name:
- `[Top N Products]` — not `[N]`
- `[Select Date Range]` — not `[Date]`
- `[Growth Rate %]` — include units

## Sheets (within a workbook)
```
[Chart Type] - [Subject]
Bar - Revenue by Category
Line - Monthly Sales Trend
Map - Regional Performance
KPI - Total Revenue
Table - Customer Detail
```

## Workbooks (on Server)
```
[Department] - [Subject] - [Audience]
Sales - Pipeline Overview - Leadership
Finance - P&L Detail - Analysts
Marketing - Campaign ROI - All
```

## Data Sources (published)
```
[Source] - [Subject] - [Refresh]
Snowflake - Orders - Daily
Salesforce - Accounts - Hourly
Google Sheets - Targets - Manual
```

## Color Palettes (.tps file entries)
```xml
<color-palette name="Company Brand" type="regular">
  <color>#0052CC</color>  <!-- Primary blue -->
  <color>#00B8D9</color>  <!-- Secondary teal -->
  <color>#FF5630</color>  <!-- Alert red -->
  <color>#36B37E</color>  <!-- Success green -->
  <color>#6B778C</color>  <!-- Neutral gray -->
</color-palette>
```
Place this in: `Documents/My Tableau Repository/Preferences.tps`
