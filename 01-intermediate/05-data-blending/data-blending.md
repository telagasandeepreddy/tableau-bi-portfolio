# Data Blending & Relationships

Tableau offers three ways to combine data: Relationships (default), Joins, and Blending. Understanding when to use each is critical for accurate analysis.

---

## Relationships vs Joins vs Blending

| Method | When to Use | Aggregation Level | Null Handling |
|--------|-------------|-------------------|---------------|
| **Relationships** | Default — tables from same or different sources; Tableau handles join type dynamically | Flexible per sheet | Preserves unmatched rows |
| **Joins** | Need row-level combination; full control over join type; same data source | Fixed at row level | Depends on join type |
| **Blending** | Combining different data sources (e.g. Google Analytics + Salesforce) | Aggregate-to-aggregate | Secondary shows * for unmatched |

---

## Relationships (Recommended Default)

Relationships are the modern Tableau approach. They're defined at the data model level and are context-sensitive — the join type adapts based on what you put in the view.

**How to set up:**
1. Data Source tab → drag a second table next to the first
2. Tableau auto-detects the relationship field (or you define it)
3. Set relationship cardinality: One-to-One, Many-to-One, Many-to-Many
4. Set referential integrity: Some Records Match / All Records Match

**Performance options (in relationship dialog):**
- Many-to-many: Tableau builds a safer query but slower
- One-to-many + "All records match": enables faster query paths

---

## Joins (Row-Level Combination)

Use joins when you need row-level access to columns from multiple tables.

**Join types:**
- **INNER**: only matching rows from both tables
- **LEFT**: all rows from left, matched from right (NULL if no match)
- **RIGHT**: all rows from right, matched from left
- **FULL OUTER**: all rows from both, NULLs where no match

**Common join patterns:**

Orders + Returns (LEFT JOIN to include non-returned orders):
```
Orders.Order ID = Returns.Order ID
// Unmatched Returns.Returned = NULL → use IFNULL([Returned], "No") = "No"
```

Orders + People (regional managers):
```
Orders.Region = People.Region
```

**Watch out for:** fanout (many-to-many joins inflate row counts and double-count measures). Use LOD expressions or blending to avoid this.

---

## Data Blending

Blending is appropriate when your data lives in different sources and you can't join them at the row level.

**How it works:**
1. Primary source: queried first; all fields available
2. Secondary source: queried separately and left-joined at aggregate level on the linking field(s)

**Setup:**
1. Connect to both data sources
2. Go to the sheet using the primary source
3. Drag a field from the secondary source — Tableau auto-creates a blend link
4. To change the link field: Data → Edit Blend Relationships

**Common scenario:** Combining Salesforce revenue data with a Google Sheet quota target by Region and Quarter.

**Blending formula for attainment:**
```
// Primary: Salesforce
SUM([Revenue])

// Secondary (shows orange chain icon): Google Sheet
SUM([Quota Target])

// Attainment calculated field (in primary source):
SUM([Revenue]) / SUM([Quota Target (Google Sheet)])
```

**Limitations of blending:**
- Secondary source can only be aggregated (no row-level access)
- Cannot use table calculations across both sources easily
- The linking field must exist in both sources with matching values

---

## Cross-Database Joins (same as joins but across sources)

Tableau can join tables from different databases in a single data source connection.

**Setup:** Data Source tab → Add a connection → drag tables from each connection

**Use case:** Joining a PostgreSQL fact table with a MySQL dimension table.

**Performance note:** Cross-database joins move data through Tableau's engine — use extracts and consider pre-joining in a warehouse instead for large datasets.

---

## Best Practices

- **Default to Relationships** for new workbooks — they're more flexible and safer
- **Use Joins only** when you understand the grain and have verified no fanout
- **Verify row counts** after any join: `COUNTD([Order ID])` should match the source
- **Blend as a last resort** — prefer a unified data model in your warehouse
- **Document your data model** in the workbook description or a README sheet
- **Test with NULL values** — joins and blends behave differently when keys don't match
