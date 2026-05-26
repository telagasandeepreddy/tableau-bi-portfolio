# Performance Optimization — Advanced Guide

A slow dashboard kills adoption. This guide covers systematic approaches to diagnosing and fixing Tableau performance issues at every layer.

---

## 1. Performance Recording (Diagnose First)

Always measure before optimizing. Never guess.

**How to run:**
1. Help → Settings and Performance → Start Performance Recording
2. Use the dashboard normally (apply filters, navigate sheets)
3. Help → Settings and Performance → Stop Performance Recording
4. A new workbook opens showing a Gantt chart of every operation

**Key events to look for:**
| Event | What it means |
|-------|---------------|
| Executing Query | Time in the database |
| Computing Layout | Time rendering the viz |
| Generating Extract | Extract query time |
| Geocoding | Map lookup time |
| Compiling Calculations | Tableau processing calcs |

**Rule:** If "Executing Query" dominates → database/extract problem. If "Computing Layout" dominates → viz complexity problem.

---

## 2. Extract vs Live Connection

| | Live Connection | Extract |
|-|----------------|---------|
| Data freshness | Real-time | Scheduled refresh |
| Query speed | Depends on DB | Very fast (columnar) |
| Best for | Operational dashboards, small data | Analytical dashboards, large data |
| Filters | Pushed to DB | Processed in extract engine |

**Extract best practices:**
- Add extract filters to exclude unused data (old dates, inactive records)
- Use aggregated extracts for summary dashboards (Data → Extract → Aggregate data)
- Schedule refreshes during off-peak hours
- Use incremental refresh for large fact tables (requires a date field)

---

## 3. Data Source Optimization

### Reduce Data Volume
```
// Only load last 2 years via Custom SQL
SELECT * FROM orders
WHERE order_date >= DATEADD('year', -2, CURRENT_DATE)
```

### Use Data Source Filters
Add filters at the data source level (not just the sheet):
Data Source tab → Add → Filters → restrict to relevant subsets

### Pre-aggregate in the Database
Instead of having Tableau aggregate millions of rows, push the aggregation upstream:
```sql
-- Create a view in your DB
CREATE VIEW vw_sales_monthly AS
SELECT
  DATE_TRUNC('month', order_date) AS month,
  region, category,
  SUM(sales) AS total_sales,
  SUM(profit) AS total_profit,
  COUNT(DISTINCT order_id) AS orders
FROM orders
GROUP BY 1, 2, 3;
```

### Avoid SELECT *
Use Custom SQL and specify only the columns you need:
```sql
SELECT order_id, order_date, region, category, sales, profit
FROM orders
```

---

## 4. Calculation Optimization

### Row-level vs Aggregate Calculations

**Slow (row-level, runs for every row):**
```
[Sales] * 1.1
```

**Fast (aggregate, runs once after grouping):**
```
SUM([Sales]) * 1.1
```

### LOD vs Table Calc Performance
- **LODs with FIXED**: pushed to database — fast for large data
- **Table calculations**: run in Tableau memory — slower, depend on data already returned
- Prefer LOD when you don't need the calculation to react to view layout

### Avoid String Operations on Large Tables
String functions (CONTAINS, REGEXP_MATCH, SPLIT) are expensive at row level.
Pre-process string columns in the database or extract.

### Simplify Complex IFs
```
// Slow: multiple nested IFs
IF [Region] = "East" THEN 1
ELSEIF [Region] = "West" THEN 2
ELSEIF [Region] = "Central" THEN 3
ELSE 4
END

// Fast: CASE statement (optimized internally)
CASE [Region]
  WHEN "East"    THEN 1
  WHEN "West"    THEN 2
  WHEN "Central" THEN 3
  ELSE 4
END
```

---

## 5. Dashboard & Viz Optimization

### Reduce Marks Count
More marks = slower rendering. Target:
- Under 5,000 marks for interactive dashboards
- Under 50,000 for static/published views
- Check: bottom-left of the sheet shows mark count

**Tactics to reduce marks:**
- Aggregate to a higher level (month instead of day, category instead of product)
- Use filters to limit visible data
- Replace scatter plots with hexbin or density charts for large datasets

### Limit Sheets per Dashboard
- Ideal: 4–6 sheets
- Each sheet runs a separate query — 10 sheets = 10 simultaneous queries

### Use Context Filters Wisely
Context filters run first and create a temporary table. Useful when:
- You have a heavily-filtered dataset that feeds multiple calculations
- Your FIXED LODs need to respect a dimension filter

But: each context filter adds a query step. Don't add them unnecessarily.

### Disable Auto-Update During Design
Analysis → uncheck "Auto Update" while building. Re-enable before testing.

---

## 6. Tableau Server / Cloud Performance

### Caching Strategy
Tableau caches query results. To maximize cache hits:
- Use consistent filter defaults (same values = same cache key)
- Schedule subscriptions and extracts to pre-warm the cache
- Use "Refreshed at a scheduled time" viz caching setting for dashboards with non-real-time data

### Subscriptions & Snapshot Publishing
For dashboards consumed asynchronously, render and send as image snapshots instead of live links — avoids query load at consumption time.

### VizQL Process Allocation
On Tableau Server: allocate more VizQL processes for dashboards under heavy concurrent load.
Admin Console → Status → monitor active sessions and query queue.

### Query Banding
Group similar queries together at scheduled times to avoid random spikes:
- Finance dashboards: refresh at 7am
- Sales dashboards: refresh at 8am
- Executive dashboards: refresh at 9am

---

## 7. Performance Checklist

Run through this before publishing any dashboard:

- [ ] Performance Recording run and reviewed
- [ ] Mark count < 5,000 for interactive views
- [ ] Extracts used where data > 1M rows
- [ ] Data source filters reduce volume at source
- [ ] No SELECT * in Custom SQL
- [ ] Calculations use aggregate scope where possible
- [ ] LODs preferred over table calcs for large data
- [ ] Dashboard has ≤ 6 sheets
- [ ] Filters tested for query impact
- [ ] Published and tested on Tableau Server (not just Desktop)
