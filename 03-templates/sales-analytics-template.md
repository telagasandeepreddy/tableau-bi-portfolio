# Template: Sales Analytics Dashboard

Blueprint for a multi-sheet sales analytics workbook with drilldown capability.

---

## Dashboard 1: Sales Overview

**Purpose:** High-level revenue health for sales leadership

### Sheets
1. **Revenue KPIs** — SUM(Sales), COUNTD(Orders), AVG(Order Value), Profit Ratio
2. **Revenue Trend** — Month on columns, SUM(Sales) + forecast on rows, color by year
3. **Sales by Region** — Filled map, color = SUM(Sales), size = Profit Ratio
4. **Top 10 Products** — Horizontal bar, sorted by SUM(Sales), color by Profit band

### Key Calculations
```
// Average Order Value
SUM([Sales]) / COUNTD([Order ID])

// Win Rate (if you have pipeline data)
COUNTD(IF [Stage] = "Closed Won" THEN [Opportunity ID] END) /
COUNTD([Opportunity ID])

// Sales Velocity
SUM([Sales]) / DATEDIFF('day', MIN([Order Date]), MAX([Order Date]))
```

---

## Dashboard 2: Rep Performance

**Purpose:** Individual sales rep analysis

### Sheets
1. **Rep Leaderboard** — Bar chart sorted by SUM(Sales), color by % to quota
2. **Rep Trend** — Line chart filtered by [Selected Rep] parameter
3. **Rep Product Mix** — Treemap of product categories per rep
4. **Activity Metrics** — Table: Deals, Avg Deal Size, Avg Discount, Profit Ratio

### Key Calculations
```
// % to Quota (requires quota table joined/blended)
SUM([Sales]) / SUM([Quota])

// Deals above average (flag)
SUM([Sales]) > {EXCLUDE [Customer Name] : AVG(SUM([Sales]))}

// Rep Rank
RANK(SUM([Sales]))
```

---

## Dashboard 3: Customer Segmentation

**Purpose:** Understand customer value distribution

### Sheets
1. **RFM Scatter** — Recency vs Frequency scatter, size = Monetary value
2. **Customer Segments** — Bar/treemap of customer count by RFM segment
3. **Cohort Retention** — Heat map: cohort month vs months since first purchase
4. **Customer Table** — Top 20 customers: Revenue, Orders, Last Order Date, Segment

### Key Calculations
```
// Recency (days since last order)
DATEDIFF('day', {FIXED [Customer ID] : MAX([Order Date])}, TODAY())

// Frequency (order count)
{FIXED [Customer ID] : COUNTD([Order ID])}

// Monetary (total revenue)
{FIXED [Customer ID] : SUM([Sales])}

// RFM Segment
IF [Recency] <= 90 AND [Frequency] >= 5 AND [Monetary] >= 5000
  THEN "Champions"
ELSEIF [Recency] <= 180 AND [Monetary] >= 2000
  THEN "Loyal"
ELSEIF [Recency] > 365
  THEN "Lost"
ELSE "Developing"
END
```
