# Performance Checklist

Run before publishing any dashboard to production.

## Data Layer
- [ ] Data source uses an extract (for >500K rows)
- [ ] Extract has date/scope filters to reduce volume
- [ ] Custom SQL selects only needed columns (no SELECT *)
- [ ] Slow queries pre-aggregated in database view or table
- [ ] Data source filters applied at source level

## Calculations
- [ ] Calculations use aggregate scope (SUM/AVG) where possible
- [ ] No row-level string operations on large tables
- [ ] LODs preferred over table calcs for database-pushable logic
- [ ] No deeply nested IFs (use CASE instead)
- [ ] Safe division handles zero denominators

## Viz Layer
- [ ] Mark count < 5,000 per sheet (check bottom-left)
- [ ] No more than 6 sheets on a single dashboard
- [ ] Maps use filled polygon or point (not custom shapes on large data)
- [ ] Tooltips don't trigger heavy queries

## Filters
- [ ] Context filters used only where necessary
- [ ] Global filters limited to 3–4 on one dashboard
- [ ] Date filters default to a bounded range (not "All")

## Server
- [ ] Load tested on Tableau Server (not just Desktop)
- [ ] Load time < 10 seconds for first render
- [ ] Caching setting configured appropriately
- [ ] Refresh schedule set and tested
