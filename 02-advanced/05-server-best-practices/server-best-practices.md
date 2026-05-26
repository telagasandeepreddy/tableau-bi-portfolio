# Tableau Server & Cloud Best Practices

Publishing a workbook is not the finish line. Managing content at scale requires governance, security, performance, and maintenance discipline.

---

## 1. Project & Content Organization

### Recommended Project Structure
```
📁 Executive
   └── Leadership KPIs, Board Dashboards
📁 Finance
   ├── 📁 Published      ← certified, tested
   └── 📁 Sandbox        ← development, experiments
📁 Sales
   ├── 📁 Published
   └── 📁 Sandbox
📁 Data Team
   └── 📁 Data Sources   ← certified published data sources only
```

### Naming Conventions for Published Content
```
// Workbooks
[Department] - [Subject] - [Granularity]
Finance - P&L - Monthly
Sales - Pipeline - Weekly

// Data Sources
[Source System] - [Subject Area] - [Refresh Cadence]
Salesforce - Opportunities - Daily
Snowflake - Orders - Hourly
```

---

## 2. Data Source Governance

### Certified Data Sources
Publish shared data sources separately from workbooks:
1. Right-click connection → Publish to Server
2. Set permissions: who can connect, who can edit
3. Certify: Admin marks as "Certified" with a description
4. All workbooks connect to the same source → single source of truth

**Benefits:**
- Change the data source once → all connected workbooks update
- Users see a "Certified" badge → trust the data
- Extract refreshes managed centrally

### Extract vs Published Live Connection
| Scenario | Recommendation |
|----------|----------------|
| Data changes < hourly | Scheduled extract |
| Real-time operational data | Live connection with connection pooling |
| Large dataset (>5M rows) | Extract with filters |
| Multiple workbooks sharing data | Published data source |

---

## 3. Permissions Model

Tableau uses a layered permission system. Think of it as: Site → Project → Workbook → View.

### Recommended Permission Groups (create in Active Directory or Tableau)
| Group | Can View | Can Edit | Can Publish | Can Admin |
|-------|----------|----------|-------------|-----------|
| Viewers | ✓ | ✗ | ✗ | ✗ |
| Explorers | ✓ | ✓ (web edit) | ✓ (to sandbox) | ✗ |
| Creators | ✓ | ✓ | ✓ | ✗ |
| Site Admins | ✓ | ✓ | ✓ | ✓ |

### Row-Level Security (RLS)
Restrict data by user without building separate workbooks:

**Option 1: User Filter (simple)**
1. Create a Group for each region → add users
2. Create a User Filter: Server → Create User Filter → [Region]
3. Apply to data source — users only see their region

**Option 2: Entitlements Table (scalable)**
```sql
-- Entitlements table in your DB
CREATE TABLE user_entitlements (
  tableau_username VARCHAR(100),
  region           VARCHAR(50)
);
```
```
// Calculated field for RLS filter
[Region] = LOOKUP_VALUE([Entitlements].[Region],
                        "tableau_username",
                        USERNAME())
```

---

## 4. Extract Refresh Management

### Refresh Schedule Strategy
- Group refreshes to avoid simultaneous loads
- Prioritize by business impact: executive dashboards before departmental
- Use incremental refresh for large fact tables

### Monitoring Failed Refreshes
Set up alerts:
Admin Console → Tasks → Subscriptions → configure email on failure

### Incremental Refresh Setup
1. Data Source → Extract → Incremental Refresh
2. Choose a date column (must be indexed in the source DB)
3. Set "Refresh rows where [date] is after last extract"

**Limitation:** Incremental refresh only adds new rows. If old data changes, run a full refresh periodically (weekly is common).

---

## 5. Performance on Server

### VizQL Server Processes
Increase VizQL processes if users experience queue times:
Admin Console → Configuration → Processes

Rule of thumb: 1 VizQL process per 4–6 concurrent users.

### Caching Settings (per workbook)
Right-click workbook → Change Caching:
- **Refresh every time**: live data, high DB load
- **Balanced** (default): refresh if data is more than X minutes old
- **Maximum**: only refresh on schedule — best performance for non-real-time data

### Warm the Cache
Schedule a subscription to your most-visited dashboards 30 minutes before business hours. The render pre-loads the cache so the first real user gets fast load times.

---

## 6. Monitoring & Governance

### Content Audit
Run monthly:
- Unused content (no views in 90 days) → archive or delete
- Stale extracts (failed > 3 times) → investigate or deprecate
- Orphaned data sources (no connected workbooks) → remove

Use Tableau's built-in Admin Views:
Admin Console → Status → Background Tasks, Content Activity

### Version Control
Tableau workbooks (.twb/.twbx) are XML — they can be version-controlled:
1. Download .twb files (not .twbx — keep data sources separate)
2. Store in Git repository
3. Use meaningful commit messages: "Add Q3 cohort analysis to Sales dashboard"

### Change Management
Before modifying a published workbook:
1. Duplicate the workbook → work in the duplicate
2. Test with a small user group
3. Replace the original → notify subscribers of changes

---

## 7. Server Deployment Checklist

Before publishing a dashboard to production:

- [ ] Workbook uses a published data source (not embedded)
- [ ] Extract filter limits data to necessary scope
- [ ] Refresh schedule defined and tested
- [ ] Row-level security applied if data is sensitive
- [ ] Permissions set (viewers, explorers — not "all users" by default)
- [ ] Performance tested: load time < 10 seconds on Server
- [ ] Mobile layout tested (if audience uses tablets/phones)
- [ ] Description and tags added to the workbook
- [ ] Owner assigned (not left as the publisher's personal account)
- [ ] Subscriber list configured for automatic distribution
