# Template: Executive KPI Dashboard

A reusable blueprint for a single-page executive dashboard. Replicate this structure in Tableau Desktop.

---

## Layout (1200 × 800px, Tiled)

```
┌──────────────────────────────────────────────────────────────────┐
│  HEADER: Logo | Dashboard Title | Data as of [date] | Filters    │
├────────┬────────┬────────┬────────┬──────────────────────────────┤
│  KPI 1 │  KPI 2 │  KPI 3 │  KPI 4 │   [Contextual note / alert]  │
│        │        │        │        │                              │
├────────┴────────┴────────┴────────┼──────────────────────────────┤
│                                   │                              │
│    PRIMARY CHART                  │   SECONDARY CHART            │
│    (Revenue trend — 13 months)    │   (Category breakdown)       │
│                                   │                              │
├───────────────────────────────────┴──────────────────────────────┤
│    DETAIL CHART / TABLE                                          │
│    (Regional performance table with sparklines)                  │
└──────────────────────────────────────────────────────────────────┘
```

---

## Required Calculated Fields

### KPI Tile: Current Period
```
SUM([Sales])
```

### KPI Tile: vs Prior Period
```
(SUM([Sales]) - LOOKUP(SUM([Sales]), -1)) / ABS(LOOKUP(SUM([Sales]), -1))
```
Format as percentage. Color: green if > 0, red if < 0.

### KPI Tile: vs Target
```
SUM([Sales]) - [Target Parameter]
```

### KPI Status Icon
```
IF SUM([Sales]) >= [Target Parameter] THEN "● On Track"
ELSE "● Off Track"
END
```
Color the icon field: green for "On Track", red for "Off Track".

### Date Range Label (for header)
```
STR(DATEPART('month', MIN([Order Date]))) + "/" +
STR(YEAR(MIN([Order Date]))) + " – " +
STR(DATEPART('month', MAX([Order Date]))) + "/" +
STR(YEAR(MAX([Order Date])))
```

---

## Sheet Inventory

| Sheet Name | Chart Type | Dimensions | Measures |
|------------|-----------|------------|---------|
| KPI - Revenue | Text/Shape | None | SUM(Sales), ▲% vs LY |
| KPI - Profit | Text/Shape | None | SUM(Profit), Profit Ratio |
| KPI - Orders | Text/Shape | None | COUNTD(Order ID), ▲% vs LY |
| KPI - Customers | Text/Shape | None | COUNTD(Customer ID) |
| Trend - Revenue | Line | Month, Year | SUM(Sales) |
| Breakdown - Category | Bar (horizontal) | Category | SUM(Sales), SUM(Profit) |
| Table - Regional | Crosstab | Region | Sales, Profit, Orders, ▲% LY |

---

## Dashboard Actions

| Action | Trigger | Source | Target | Effect |
|--------|---------|--------|--------|--------|
| Filter to Region | Select | Table - Regional | All sheets | Filter to clicked region |
| Clear Selection | Select (deselect) | Any | All | Remove all filters |
| Drilldown | Button click | Header button | Regional Detail dashboard | Navigate |

---

## Parameters

| Parameter | Type | Default | Used In |
|-----------|------|---------|---------|
| [Target Revenue] | Float | 1000000 | KPI vs Target |
| [Date Granularity] | String | "Month" | Trend chart |
| [Compare To] | String | "Prior Year" | ▲% calculations |
