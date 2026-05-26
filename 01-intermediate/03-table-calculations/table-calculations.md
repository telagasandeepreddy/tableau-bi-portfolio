# Table Calculations — Intermediate to Advanced

Table calculations compute values across a result set after aggregation. They run in Tableau's memory, not the database — understanding their scope is critical.

---

## Core Concepts: Addressing & Partitioning

Every table calculation has two settings:
- **Addressing** (Compute Using): the dimension the calc moves *across*
- **Partitioning**: the dimension the calc *restarts* for

Example: Running SUM of Sales by Month, partitioned by Region
→ Addressing = Month (moves across months)
→ Partitioning = Region (resets for each region)

---

## Running Calculations

### Running Total
```
RUNNING_SUM(SUM([Sales]))
```

### Running Average
```
RUNNING_AVG(SUM([Sales]))
```

### Running Max / Min
```
RUNNING_MAX(SUM([Profit]))
RUNNING_MIN(SUM([Profit]))
```

### Cumulative % of Total
```
RUNNING_SUM(SUM([Sales])) / TOTAL(SUM([Sales]))
```

---

## Period-over-Period Comparisons

### Month-over-Month Change
```
SUM([Sales]) - LOOKUP(SUM([Sales]), -1)
```

### Month-over-Month % Change
```
(SUM([Sales]) - LOOKUP(SUM([Sales]), -1)) / ABS(LOOKUP(SUM([Sales]), -1))
```

### Year-over-Year (offset by 12 months in a monthly view)
```
SUM([Sales]) - LOOKUP(SUM([Sales]), -12)
```

### Same Period Last Year
```
LOOKUP(SUM([Sales]), -12)
```

---

## Ranking

### Basic Rank (no ties)
```
RANK(SUM([Sales]))
```

### Dense Rank (no gaps in rank for ties)
```
RANK_DENSE(SUM([Sales]))
```

### Percentile Rank
```
RANK_PERCENTILE(SUM([Sales]))
```

### Top N Flag (use with parameter [Top N])
```
RANK(SUM([Sales])) <= [Top N Parameter]
```

---

## Window Functions

### % of Total
```
SUM([Sales]) / WINDOW_SUM(SUM([Sales]))
```

### Deviation from Average
```
SUM([Sales]) - WINDOW_AVG(SUM([Sales]))
```

### Index (row number within partition)
```
INDEX()
```

### Size of Partition
```
SIZE()
```

### First / Last row flag
```
FIRST() = 0    // TRUE for first row
LAST() = 0     // TRUE for last row
```

---

## Advanced Patterns

### Moving Average (3-period)
```
WINDOW_AVG(SUM([Sales]), -2, 0)
```
> `-2, 0` means: current row and 2 rows before it.

### Moving Average (centered, 5-period)
```
WINDOW_AVG(SUM([Sales]), -2, 2)
```

### Conditional Running Total (only positive profit months)
```
RUNNING_SUM(
  IF SUM([Profit]) > 0 THEN SUM([Sales]) ELSE 0 END
)
```

### Waterfall Chart Values
```
// Bar size
SUM([Profit])

// Running position (start of bar)
RUNNING_SUM(SUM([Profit])) - SUM([Profit])
```

### Show Only Last N Periods
```
LAST() < [N Periods Parameter]
```
Use as a filter (table calc filter respects the calc scope).

---

## Nested Table Calculations

Tableau allows table calcs inside table calcs, but be careful with scope.

### Rank of Running Total
```
RANK(RUNNING_SUM(SUM([Sales])))
```

### % Contribution of Rank
```
RANK(SUM([Sales])) / SIZE()
```

---

## Best Practices

- **Always set Compute Using explicitly** — don't rely on "Automatic"; it changes if you add dimensions
- **Use Table Calculation filters carefully** — they filter after the calc runs, so RUNNING_SUM may still include filtered values in intermediate steps
- **Test with small data first** — table calcs on large extracts with many dimensions can be slow
- **Document addressing/partitioning** in calculated field descriptions or a separate notes sheet
- **Prefer LOD over table calcs** when the calculation doesn't depend on view layout — LODs push to the database, table calcs stay in memory
