# Level of Detail (LOD) Expressions

LOD expressions let you control the granularity of a calculation independently of the view's level of detail. They are one of the most powerful — and most misunderstood — features in Tableau.

---

## The Three Types

| Type | Syntax | Granularity vs View |
|------|--------|---------------------|
| FIXED | `{FIXED [dim] : AGG([measure])}` | Ignores view filters* |
| INCLUDE | `{INCLUDE [dim] : AGG([measure])}` | Finer than view |
| EXCLUDE | `{EXCLUDE [dim] : AGG([measure])}` | Coarser than view |

> *FIXED ignores dimension filters but respects context filters and data source filters.

---

## FIXED — The Workhorse

### Customer's First Order Date
```
{FIXED [Customer ID] : MIN([Order Date])}
```
Use this to segment new vs returning customers regardless of what date filter is applied to the view.

### Revenue per Customer (constant in any view)
```
{FIXED [Customer ID] : SUM([Sales])}
```

### Cohort: Customer Acquisition Month
```
{FIXED [Customer ID] : MIN(DATETRUNC('month', [Order Date]))}
```

### Product's Max Discount Ever Given
```
{FIXED [Product ID] : MAX([Discount])}
```

### % of Category Sales (FIXED denominator)
```
SUM([Sales]) / {FIXED [Category] : SUM([Sales])}
```
> This always divides by Category total, no matter how the view is sliced.

---

## INCLUDE — Adding Granularity

### Average Order Value per Customer
The view is at [Region] level, but you want avg revenue per customer within each region:
```
{ INCLUDE [Customer ID] : SUM([Sales]) }
```
Then use `AVG()` of this LOD in the view → gives average per-customer revenue by region.

### Orders per Customer (for distribution analysis)
```
{ INCLUDE [Customer ID], [Order ID] : COUNT([Order ID]) }
```

---

## EXCLUDE — Removing Granularity

### % of Total for Current Dimension
View is at [Sub-Category] level:
```
SUM([Sales]) / {EXCLUDE [Sub-Category] : SUM([Sales])}
```
Always divides by the Category (or overall) total — great for "% of parent" calculations.

### Region Contribution when Drilled to City
```
SUM([Sales]) / {EXCLUDE [City] : SUM([Sales])}
```

---

## Complex Real-World Patterns

### New vs Returning Customer Flag
```
IF [Order Date] = {FIXED [Customer ID] : MIN([Order Date])}
THEN "New"
ELSE "Returning"
END
```

### Customers Who Bought in Both Periods
```
// Step 1: First half flag
{FIXED [Customer ID] :
  MAX(IF [Order Date] < DATE("2024-07-01") THEN 1 ELSE 0 END)}

// Step 2: Second half flag
{FIXED [Customer ID] :
  MAX(IF [Order Date] >= DATE("2024-07-01") THEN 1 ELSE 0 END)}

// Step 3: Both periods
[Bought First Half] = 1 AND [Bought Second Half] = 1
```

### High-Value Customer Segmentation
```
IF {FIXED [Customer ID] : SUM([Sales])} >= 10000 THEN "Platinum"
ELSEIF {FIXED [Customer ID] : SUM([Sales])} >= 5000 THEN "Gold"
ELSEIF {FIXED [Customer ID] : SUM([Sales])} >= 1000 THEN "Silver"
ELSE "Bronze"
END
```

### Top N Products (dynamic with parameter)
```
{FIXED [Product ID] : SUM([Sales])} >=
  WINDOW_MAX(
    RANK({FIXED [Product ID] : SUM([Sales])})
  )
```

---

## Common Mistakes & Fixes

| Mistake | Fix |
|---------|-----|
| FIXED not respecting date filter | Make the date filter a **Context Filter** (right-click → Add to Context) |
| LOD inside a dimension filter | Move the dimension to context first |
| Using INCLUDE when FIXED is needed | INCLUDE adds granularity to the view; use FIXED when you want absolute values |
| Aggregating an LOD incorrectly | LODs are row-level values — wrap in SUM/AVG/COUNT in the view |
| Slow dashboard from many FIXED LODs | Pre-calculate in a Custom SQL or extract; cache where possible |

---

## Filter Order of Operations
Tableau processes filters in this order:
1. Extract filters
2. Data source filters
3. **Context filters** ← FIXED respects these
4. Dimension filters ← FIXED ignores these
5. Measure filters
6. Table calculation filters

> 💡 Promote filters to Context when your FIXED LOD needs to respect them.
