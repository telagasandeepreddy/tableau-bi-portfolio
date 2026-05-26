# Calculated Fields — Intermediate Guide

Calculated fields let you create new data from existing fields using Tableau's formula language. This guide covers patterns beyond basic IF/THEN that show up in real BI work.

---

## 1. String Calculations

### Customer Initials
```
LEFT([Customer Name], 1) + ". " +
MID([Customer Name], FIND([Customer Name], " ") + 1, 1) + "."
```

### Extract Domain from Email
```
MID([Email], FIND([Email], "@") + 1, LEN([Email]))
```

### Classify by Keyword in Product Name
```
IF CONTAINS(LOWER([Product Name]), "chair") THEN "Seating"
ELSEIF CONTAINS(LOWER([Product Name]), "desk") THEN "Desks"
ELSEIF CONTAINS(LOWER([Product Name]), "lamp") THEN "Lighting"
ELSE "Other"
END
```

---

## 2. Date Calculations

### Days to Ship
```
DATEDIFF('day', [Order Date], [Ship Date])
```

### Quarter Label (e.g. "Q1 2024")
```
"Q" + STR(DATEPART('quarter', [Order Date])) + " " + STR(YEAR([Order Date]))
```

### Is Weekend Order?
```
IF DATEPART('weekday', [Order Date]) IN (1, 7) THEN "Weekend" ELSE "Weekday" END
```

### Rolling 12 Months Flag
```
[Order Date] >= DATEADD('month', -12, TODAY()) AND [Order Date] <= TODAY()
```

---

## 3. Numeric & Conditional Calculations

### Profit Ratio
```
SUM([Profit]) / SUM([Sales])
```
> ⚠️ Always wrap in SUM() when used as an aggregated calc. Don't use [Profit] / [Sales] at row level in aggregated views.

### Discount Band
```
IF [Discount] = 0 THEN "No Discount"
ELSEIF [Discount] <= 0.2 THEN "Low (1–20%)"
ELSEIF [Discount] <= 0.4 THEN "Medium (21–40%)"
ELSE "High (41%+)"
END
```

### Contribution to Total (without LOD)
```
SUM([Sales]) / TOTAL(SUM([Sales]))
```
> Use Table Calculation scope to control the denominator.

### Z-Score Normalization
```
(SUM([Sales]) - WINDOW_AVG(SUM([Sales]))) / WINDOW_STDEV(SUM([Sales]))
```

---

## 4. Logical Patterns

### Safe Division (avoid divide-by-zero)
```
IF SUM([Sales]) = 0 THEN NULL
ELSE SUM([Profit]) / SUM([Sales])
END
```

### Multi-condition Segmentation
```
IF [Segment] = "Corporate" AND [Region] = "West" THEN "Priority"
ELSEIF [Profit Ratio] < 0 THEN "At Risk"
ELSEIF [Sales] > 5000 THEN "High Value"
ELSE "Standard"
END
```

### Null Handling
```
IFNULL([Discount], 0)
ZN([Profit])           // ZN() = IFNULL(x, 0) shorthand
```

---

## Best Practices

- **Name calculated fields clearly**: prefix with `[Calc] ` or use a folder convention like `_Profit Ratio` so they sort together
- **Never nest too deep**: if you need 4+ nested IFs, use a CASE statement instead
- **Row-level vs aggregate**: know which context your calc runs in — row-level calcs can't reference SUM/AVG
- **Comment your logic**: add a description in the field's default comment (right-click → Edit → add a comment)
- **Test edge cases**: NULL inputs, zero denominators, empty strings
