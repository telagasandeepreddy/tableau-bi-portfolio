# Advanced Analytics in Tableau

Beyond standard bar/line charts — forecasting, clustering, statistical analysis, and custom chart types that reveal deeper insights.

---

## 1. Built-in Analytics Features

### Trend Lines
Right-click a chart → Trend Lines → Show Trend Lines

Available models:
- **Linear**: consistent growth/decline
- **Logarithmic**: rapid early growth that levels off
- **Exponential**: accelerating growth
- **Polynomial**: curved, non-monotonic trends
- **Power**: proportional growth

View the R² and p-value: Analysis → Trend Lines → Describe Trend Lines
> R² > 0.8 = strong fit; p < 0.05 = statistically significant

### Forecasting
1. Build a time series (date on columns, measure on rows)
2. Analysis → Forecast → Show Forecast
3. Forecast Options: set seasonality, model type, confidence intervals

**Custom forecast length:**
Analysis → Forecast → Forecast Options → Forecast Forward: set periods

### Reference Lines, Bands & Distributions
Right-click axis → Add Reference Line:
- **Line**: a fixed target, average, or parameter-driven value
- **Band**: upper/lower bounds (e.g., ± 1 standard deviation)
- **Distribution**: IQR boxes, percentile bands

---

## 2. Statistical Chart Types

### Box Plot (Distribution)
1. Dimension on Columns (e.g., Category)
2. Measure on Rows (e.g., Sales)
3. Show Me → Box-and-Whisker Plot
4. Analytics pane → Box Plot

Reveals: median, IQR, outliers — far more informative than a bar chart for distributions.

### Histogram (Frequency Distribution)
1. Measure on Columns
2. Create bins: right-click field → Create → Bins → set bin size (or use parameter)
3. Count or COUNTD on Rows

### Scatter Plot with Statistical Annotations
1. One measure on Columns, one on Rows
2. Analytics → Average with 95% CI reference lines
3. Analytics → Trend Line
4. Color by a dimension to see clustering

### Pareto Chart (80/20 Analysis)
1. Bar chart: Sub-Category on Columns, SUM(Sales) on Rows — sorted descending
2. Dual axis: add SUM(Sales) again
3. Change second axis to Running Total % (Table Calc)
4. Change chart type to Line
5. Add 80% reference line

---

## 3. Cohort Analysis

Track how groups (cohorts) behave over time.

**Step 1: Cohort month (LOD)**
```
{FIXED [Customer ID] : MIN(DATETRUNC('month', [Order Date]))}
```

**Step 2: Period offset**
```
DATEDIFF('month', [Cohort Month], DATETRUNC('month', [Order Date]))
```

**Step 3: Build the view**
- Rows: [Cohort Month]
- Columns: [Period Offset] (0, 1, 2, ... months since first purchase)
- Color: COUNTD([Customer ID]) or retention rate

This shows: how many customers from each acquisition cohort are still buying in month N.

---

## 4. Clustering

Tableau's built-in k-means clustering groups data points automatically.

**Setup:**
1. Create a scatter plot (two measures)
2. Analytics pane → Cluster
3. Set number of clusters (3–5 is typical)
4. Tableau assigns each mark to a cluster group

**Use case:** Segment customers by purchase frequency vs average order value:
- Cluster 1: High frequency, low value → loyalty program candidates
- Cluster 2: Low frequency, high value → VIP outreach
- Cluster 3: Low frequency, low value → win-back campaigns

**Save clusters as a group:** right-click cluster pill → Save As Group → now usable as a filter/dimension.

---

## 5. Custom Chart Types

### Waffle Chart (% completion visual)
1. Create a 10×10 grid using calculated fields:
```
// Column
(INDEX() - 1) % 10

// Row  
INT((INDEX() - 1) / 10)
```
2. Color cells where INDEX() <= [Metric %] * 100

### Bump Chart (Rank over time)
1. Date on Columns, RANK(SUM([Sales])) on Rows
2. Compute Using: date
3. Color by dimension
4. Line chart type
5. Reverse axis (rank 1 at top)

### Slope Chart (Compare two periods)
1. Two date values as columns
2. One measure on rows
3. Line chart connecting the two points per category
4. Useful for before/after comparisons

### Dumbbell Chart (Gap between two values)
1. Create two calculated fields for your two groups
2. Dual measure (Measure Names/Measure Values)
3. Circle mark type
4. Add a line between circles using a calculated field

---

## 6. Table Calculations for Statistical Analysis

### Year-over-Year Growth Rate (CAGR over N years)
```
POWER(
  SUM([Sales]) / LOOKUP(SUM([Sales]), -WINDOW_COUNT(SUM([Sales])) + 1),
  1.0 / (WINDOW_COUNT(SUM([Sales])) - 1)
) - 1
```

### Coefficient of Variation (volatility measure)
```
WINDOW_STDEV(SUM([Sales])) / WINDOW_AVG(SUM([Sales]))
```

### Linear Regression (manual — slope & intercept)
```
// Slope
(WINDOW_COUNT(SUM([Sales])) * WINDOW_SUM(INDEX() * SUM([Sales])) -
 WINDOW_SUM(INDEX()) * WINDOW_SUM(SUM([Sales]))) /
(WINDOW_COUNT(SUM([Sales])) * WINDOW_SUM(INDEX() * INDEX()) -
 WINDOW_SUM(INDEX()) * WINDOW_SUM(INDEX()))

// Intercept
(WINDOW_AVG(SUM([Sales]))) - [Slope] * WINDOW_AVG(INDEX())

// Predicted value
[Intercept] + [Slope] * INDEX()
```
