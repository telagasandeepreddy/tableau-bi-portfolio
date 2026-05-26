# Data Storytelling in Tableau

Technically correct dashboards fail when they don't guide the viewer to a conclusion. This guide covers narrative structure, annotation, and Story Points for communicating insights that drive action.

---

## 1. The Narrative Structure

Every great data story has three parts:

### Setup → Conflict → Resolution
- **Setup**: Context — what is the normal state? ("Sales have grown 15% YoY for 3 years")
- **Conflict**: The insight — what changed or needs attention? ("Q3 2024 broke the trend — down 8%")
- **Resolution**: The recommendation — what should happen? ("West region drives the drop; reassign territory coverage")

Apply this structure to:
- Tableau Stories (the built-in story feature)
- Executive presentations exported from Tableau
- Annotations on dashboards

---

## 2. Annotation Patterns

### Callout Annotation
Highlight a specific data point with context:
1. Right-click a data point → Annotate → Mark
2. Write: "Q3 dip: supply chain disruption impacted West fulfillment by 23 days"
3. Format: match font to dashboard, use a subtle background

### Reference Line Annotation
Add context to a threshold:
- Add a reference line at the target value
- Label it: "2024 Target: $12M"
- Color in muted tone so it doesn't compete with data

### Title as Insight
Don't waste the title on a label. Use it to state the conclusion:

❌ "Sales by Region and Quarter"
✅ "West Region Underperforming by $2.1M in Q3 — Driving Overall Miss"

---

## 3. Tableau Stories (Story Points)

Stories let you walk viewers through a sequence of dashboards/sheets with narrative captions.

**When to use Stories:**
- Executive briefings where sequence matters
- Onboarding new users to a complex dataset
- Monthly/quarterly business reviews
- Audit trails showing how you arrived at a conclusion

**Story setup:**
1. New Story (top menu)
2. Drag sheets or dashboards into story points
3. Add caption at top of each point (1–2 sentences max)
4. Use "Add a caption" → write the key insight, not a description

**Story flow example — Monthly Sales Review:**
```
Point 1: "Revenue hit $11.2M in October — 3% above target ✓"
         [KPI dashboard]

Point 2: "Growth driven by Technology — up 22% MoM"
         [Category breakdown chart]

Point 3: "But Furniture margins compressed — discount rate hit 38%"
         [Margin analysis with discount scatter]

Point 4: "West region rebounded after August's supply delay"
         [Regional trend with annotation]

Point 5: "Recommendation: Reduce Furniture discounting to restore 15% margin target"
         [What-if analysis with parameter]
```

---

## 4. Progressive Disclosure Design

Show summary first, detail on demand — don't overwhelm.

**Layers of disclosure:**
1. **KPI tiles**: answer "are we on track?" in 5 seconds
2. **Main chart**: answer "what's the trend?" in 30 seconds
3. **Filter interaction**: answer "why / where?" in 2 minutes
4. **Drilldown sheet**: answer detailed "what exactly happened?" questions

**Implementation:**
- Use Dashboard Actions to navigate from summary → detail
- Use Show/Hide containers to reveal detail only on demand
- Use Tooltips with Viz in Tooltip for quick in-place detail

---

## 5. Designing for Your Audience

### Executive Audience
- 3–5 KPIs maximum on the first view
- Clear traffic light indicators (red/yellow/green)
- Trend direction prominent
- No raw data tables
- Mobile-friendly layout

### Analyst Audience
- Full drill-down capability
- Raw data access (via View Data or export)
- Multiple filter options
- Statistical context (trend lines, confidence intervals)
- Ability to download underlying data

### Operational Audience (daily users)
- Fast load time is paramount
- Clear action triggers ("what do I do with this?")
- Alerts and thresholds prominent
- Date defaults to today/this week automatically

---

## 6. Dashboard Navigation Patterns

### Hub-and-Spoke
One summary dashboard → multiple detail dashboards
- Hub: executive summary
- Spokes: regional detail, product detail, customer detail
- Navigation: buttons or dashboard actions

### Guided Analysis Flow
Linear progression: Question → Context → Insight → Action
- Each dashboard answers one question
- "Next" button advances to the next analytical step
- Good for story-driven presentations

### Tabbed Interface
Multiple views of the same subject
- Implement with Show/Hide containers + button shapes
- Or use Sheet Navigator (Tableau 2021.1+): Dashboard → Objects → Navigation

---

## 7. The "So What?" Test

Before publishing, ask of every element:
1. **What does this show?** (can a stranger answer in 5 seconds?)
2. **So what?** (does it lead to a decision or action?)
3. **Now what?** (is the next step clear?)

If an element fails the "so what?" test, remove it or add an annotation that makes the implication explicit.

---

## 8. Color & Typography for Storytelling

### Use Color to Direct Attention
- The most important element gets the strongest color
- Everything else is gray or muted
- Red/orange for problems; blue/green for positive signals

### Font Hierarchy (3 levels max)
| Level | Use | Style |
|-------|-----|-------|
| H1 | Dashboard title / key insight | Bold, 18–22px |
| H2 | Section labels, chart titles | Medium, 13–15px |
| Body | Annotations, axis labels | Regular, 10–12px |

### Whitespace is a Feature
Empty space around key numbers draws the eye. Don't fill every pixel.
