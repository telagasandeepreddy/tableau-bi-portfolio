# Dashboard Design — Advanced Best Practices

Great dashboards are built on communication principles, not just technical skill. This guide covers layout, UX, visual hierarchy, and design patterns used in production BI environments.

---

## 1. Dashboard Purpose Framework

Before building anything, define:

| Question | Answer shapes... |
|----------|-----------------|
| Who is the audience? | Vocabulary, detail level, interactivity needs |
| What decision does this drive? | Which metrics to feature |
| How often will they use it? | Whether to optimize for first-time or repeated use |
| Where will they view it? | Screen size, Tableau Server vs Desktop vs Mobile |

**Rule:** One dashboard = one primary question. If you need to answer three questions, build three dashboards connected by navigation.

---

## 2. Layout Principles

### The F-Pattern & Z-Pattern
Users scan dashboards like web pages:
- **Executive dashboards**: Z-pattern — key KPI top-left, trend top-right, detail bottom
- **Analytical dashboards**: F-pattern — filters left, primary chart top-right, supporting charts below

### Grid System
Use a consistent grid. In Tableau:
1. Dashboard → Show Grid (or use tiled layout with consistent padding)
2. Standard sizes: 1200×800 (desktop), 800×1200 (portrait tablet)
3. Padding: 8px inner, 16px between sections

### Visual Hierarchy — 3 Levels
1. **Headline**: KPI tiles at top — the single most important number
2. **Context**: Main chart — trend or comparison
3. **Detail**: Supporting breakdown tables or small multiples

---

## 3. KPI Tile Pattern

A well-structured KPI tile shows: current value · trend · vs target or vs prior period.

**Layout per tile:**
```
┌─────────────────────┐
│  METRIC LABEL       │
│  $1,234,567         │  ← large font, primary color
│  ▲ 12.3% vs LY      │  ← green/red indicator
│  Target: $1.2M ✓    │  ← status indicator
└─────────────────────┘
```

**Calculated fields needed:**
```
// Current value
SUM([Sales])

// vs Last Year
(SUM([Sales]) - LOOKUP(SUM([Sales]), -12)) / ABS(LOOKUP(SUM([Sales]), -12))

// Target gap
SUM([Sales]) - [Sales Target Parameter]

// Status icon
IF SUM([Sales]) >= [Sales Target Parameter] THEN "✓" ELSE "✗" END
```

---

## 4. Color Strategy

**The 3-color rule:**
- 1 primary color (brand color — use for main series)
- 1 accent color (for highlights, alerts)
- 1 neutral (gray for context, axes, secondary data)

**Semantic colors (don't break convention):**
- 🟢 Green = good / above target
- 🔴 Red = bad / below target / alert
- 🔵 Blue = neutral / informational
- ⚪ Gray = filtered out / background / prior period

**In Tableau:**
- Format → Palette → create a custom palette in `Preferences.tps`
- Use color consistently across all sheets in a workbook
- Never use color as the only encoding — add shape or label for accessibility

---

## 5. Tooltip Design

Tooltips are often overlooked — they're prime real estate for detail without clutter.

**Best practices:**
- Remove the default "Sheet: X" header
- Include 3–5 key fields maximum
- Use Viz in Tooltip for sparklines or supporting charts
- Format numbers consistently with the main view

**Viz in Tooltip setup:**
1. Create a small chart (e.g., 12-month trend line) on a separate sheet
2. In your main sheet: Tooltip → Insert → Sheet → select your sparkline sheet
3. Set Max Width/Height to fit cleanly

---

## 6. Filter Design Patterns

### Filter Placement
- Filters that affect the whole dashboard → top or left panel
- Sheet-specific filters → within the sheet frame
- Never show more than 5–6 filter controls at once

### Filter Types for UX
| Filter Type | Best for |
|-------------|----------|
| Single value dropdown | Mutually exclusive options (Region, Segment) |
| Multi-value list | Categories where "All" is common |
| Slider | Continuous ranges (date, sales amount) |
| Checkbox | Boolean toggles (include returns, show forecast) |
| Search | Long lists (Product Name, Customer Name) |

### Global vs Local Filters
Right-click a filter → Apply to Worksheets:
- **All using this data source**: dashboard-wide filter
- **Selected worksheets**: fine-grained control
- Avoid "All worksheets in workbook" — it affects hidden sheets and causes confusion

---

## 7. Dashboard Actions

Actions create interactivity without parameters. Use them for:

| Action Type | Use Case |
|-------------|----------|
| Filter | Click bar → filter all other sheets |
| Highlight | Hover over region → highlight in map |
| URL | Click product → open product page in browser |
| Go to Sheet | Click KPI → navigate to drilldown dashboard |
| Change Parameter | Click data point → update parameter value |

**Best practice — clear actions:**
Always provide a way to clear the selection. Add a "Clear Filters" button (a shape sheet with a navigation action) or instruct users to click away.

---

## 8. Mobile-First Design

If your dashboard will be viewed on phones or tablets:

1. **Use Device Designer**: Dashboard → Device Layouts → add Phone layout
2. **Simplify**: phone layout should show 2–3 KPIs + 1 main chart maximum
3. **Tap targets**: buttons and filters need at least 44×44px
4. **Avoid hover-only interactions**: tooltips don't work on touch
5. **Test on actual device** before publishing

---

## 9. Dashboard UX Anti-Patterns to Avoid

| Anti-Pattern | Problem | Fix |
|--------------|---------|-----|
| More than 8 charts | Cognitive overload | Split into separate dashboards |
| No clear title or context | User doesn't know what they're looking at | Add title + subtitle + last updated date |
| Unlabeled axes | Forces user to guess | Always label with units |
| Inconsistent date granularity | Comparing apples to oranges | Lock all date fields to same truncation |
| Pie charts with >5 slices | Impossible to compare | Use a bar chart |
| Red/green only color coding | Inaccessible to colorblind users | Add shape or label encoding |
| Too many filters | Decision fatigue | Use smart defaults; hide rarely-changed filters |
| No loading indicator | Users don't know if something is wrong | Add a "Data as of [date]" text |
