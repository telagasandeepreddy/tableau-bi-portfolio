# Parameters — Dynamic Control in Tableau

Parameters are user-controlled variables that can drive calculations, filters, reference lines, and view swapping. They transform static dashboards into interactive analytical tools.

---

## Parameter Types & Setup

| Data Type | Use Case |
|-----------|----------|
| Integer | Top N, date offsets, bin sizes |
| Float | Thresholds, targets, rates |
| String | Metric selector, view switcher |
| Date | Dynamic date ranges, comparison periods |
| Boolean | Show/hide toggles |

**To create:** Analysis → Create Parameter → set type, range, and display format.

---

## Pattern 1: Dynamic Metric Selector

Show Sales, Profit, or Quantity in the same chart — user picks the metric.

**Parameter setup:**
- Name: `[Select Metric]`
- Data type: String
- Allowable values: List → Sales | Profit | Quantity

**Calculated field: [Selected Metric Value]**
```
CASE [Select Metric]
  WHEN "Sales"    THEN SUM([Sales])
  WHEN "Profit"   THEN SUM([Profit])
  WHEN "Quantity" THEN SUM([Quantity])
END
```

Place `[Selected Metric Value]` on rows. Show the parameter control on the dashboard.

---

## Pattern 2: Top N Filter

**Parameter:** `[Top N]` — Integer, range 1 to 20, default 10

**Calculated field: [Is Top N]**
```
RANK(SUM([Sales])) <= [Top N]
```

Drag `[Is Top N]` to Filters → True. Set Compute Using to the dimension you're ranking.

---

## Pattern 3: Dynamic Date Range

**Parameters:**
- `[Start Date]` — Date type
- `[End Date]` — Date type

**Calculated field: [In Date Range]**
```
[Order Date] >= [Start Date] AND [Order Date] <= [End Date]
```

Drag to Filters → True. Connect to date pickers on the dashboard.

---

## Pattern 4: Comparison Period Selector

**Parameter:** `[Compare To]` — String
Values: "Prior Period" | "Prior Year" | "2-Year Ago"

**Calculated field: [Comparison Sales]**
```
CASE [Compare To]
  WHEN "Prior Period" THEN LOOKUP(SUM([Sales]), -1)
  WHEN "Prior Year"   THEN LOOKUP(SUM([Sales]), -12)
  WHEN "2-Year Ago"   THEN LOOKUP(SUM([Sales]), -24)
END
```

---

## Pattern 5: Dynamic Bin Size (Histogram)

**Parameter:** `[Bin Size]` — Integer, range 100–5000, step 100

**Calculated field: [Sales Bin]**
```
INT([Sales] / [Bin Size]) * [Bin Size]
```

Use `[Sales Bin]` as a dimension on columns, SUM([Sales]) or COUNT([Order ID]) on rows.

---

## Pattern 6: What-If Analysis

**Parameter:** `[Growth Rate %]` — Float, range 0–50, step 0.5

**Calculated field: [Projected Sales]**
```
SUM([Sales]) * (1 + [Growth Rate %] / 100)
```

Show both actual and projected as dual-axis lines.

---

## Pattern 7: View Switcher (Sheet Selector)

Show different chart types based on user selection.

**Parameter:** `[View Type]` — String
Values: "Trend" | "Distribution" | "Ranking"

**Calculated field: [View Label]** (use in title)
```
"Current View: " + [View Type]
```

Use dashboard actions or Show/Hide container buttons tied to the parameter to display different sheets.

---

## Parameter Actions (Tableau 2019.2+)

Parameter actions update a parameter based on user interaction (click, hover, select).

**Setup:**
1. Dashboard → Actions → Add Action → Change Parameter
2. Source sheet: your chart
3. Target parameter: the parameter to update
4. Field: the dimension value to pass

**Example use cases:**
- Click a bar → update `[Selected Region]` parameter → all other sheets filter to that region
- Click a date → update `[Reference Date]` → reference line moves dynamically
- Hover over a product → update `[Selected Product]` → detail card updates

---

## Best Practices

- **Show parameter controls** near the content they affect — don't hide them in a corner
- **Set sensible defaults** so the dashboard makes sense on first load
- **Label parameter controls clearly** — "Top N Products" not just "N"
- **Combine parameters with dynamic titles** to reflect current selections
- **Use parameter actions** instead of filter actions when you want single-select behavior
- **Don't overload a dashboard** — more than 3–4 parameters on one view becomes overwhelming
