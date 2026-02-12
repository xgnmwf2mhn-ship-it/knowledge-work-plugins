---
description: Real-time sales analytics dashboard — pipeline health, activity metrics, forecast accuracy, team performance, and AI-powered insights
argument-hint: "<optional: time period or focus area>"
---

# /sales-dashboard

> If you see unfamiliar placeholders or need to check which tools are connected, see [CONNECTORS.md](../CONNECTORS.md).

Get a comprehensive real-time view of your sales performance with AI-powered insights, trend analysis, and actionable recommendations.

## Usage

```
/sales-dashboard
```

Optionally specify focus:
- `/sales-dashboard this-quarter`
- `/sales-dashboard team-performance`
- `/sales-dashboard pipeline-health`

---

## How It Works

```
┌─────────────────────────────────────────────────────────────────┐
│                     SALES ANALYTICS DASHBOARD                    │
├─────────────────────────────────────────────────────────────────┤
│  STANDALONE (always works)                                       │
│  ✓ Upload your data (CSV, Excel)                                │
│  ✓ Analyze pipeline health & trends                             │
│  ✓ Activity metrics and benchmarking                            │
│  ✓ Forecast analysis                                            │
│  ✓ AI-powered insights and recommendations                      │
├─────────────────────────────────────────────────────────────────┤
│  SUPERCHARGED (when you connect your tools)                      │
│  + CRM: Real-time pipeline data                                 │
│  + Sales Engagement: Activity tracking across channels          │
│  + Calendar: Meeting metrics                                    │
│  + Email: Communication patterns                                │
│  + Conversation Intelligence: Call analytics                    │
│  + Auto-refresh: Live dashboard updates                         │
└─────────────────────────────────────────────────────────────────┘
```

---

## Dashboard Output

```markdown
# Sales Dashboard — [Time Period]

**Generated:** [Date & Time]
**Data Source:** [CRM / Manual / Last Sync: X min ago]
**Coverage:** [Team/Individual] | [Date Range]

---

## 🎯 Executive Summary

**Pipeline Status:** [Healthy/At Risk/Critical]
**Forecast Confidence:** [High/Medium/Low] — [%] to quota
**Key Alert:** [Most important insight requiring action]

### This Period At-a-Glance

| Metric | Current | Target | Last Period | Trend |
|--------|---------|--------|-------------|-------|
| **Pipeline Value** | $[X]M | $[X]M | $[X]M | 📈/📉/➡️ |
| **Deals in Play** | [N] | [N] | [N] | 📈/📉/➡️ |
| **Win Rate** | [%] | [%] | [%] | 📈/📉/➡️ |
| **Avg Deal Size** | $[X] | $[X] | $[X] | 📈/📉/➡️ |
| **Sales Cycle** | [N] days | [N] days | [N] days | 📈/📉/➡️ |
| **New Leads** | [N] | [N] | [N] | 📈/📉/➡️ |
| **Meetings Booked** | [N] | [N] | [N] | 📈/📉/➡️ |
| **Quota Attainment** | [%] | 100% | [%] | 📈/📉/➡️ |

---

## 💰 Pipeline Analysis

### Pipeline by Stage

| Stage | Count | Value | Avg Age | Conversion Rate | Trend |
|-------|-------|-------|---------|-----------------|-------|
| Lead | [N] | $[X] | [N] days | [%] | ➡️ |
| Qualified | [N] | $[X] | [N] days | [%] | 📈 |
| Discovery | [N] | $[X] | [N] days | [%] | ➡️ |
| Proposal | [N] | $[X] | [N] days | [%] | 📉 |
| Negotiation | [N] | $[X] | [N] days | [%] | 📈 |
| **Total** | **[N]** | **$[X]** | **[N] days** | **[%]** | |

### Pipeline Velocity

```
[ASCII visualization of pipeline flow]

Lead ──[N/month]──> Qualified ──[N/month]──> Discovery ──[N/month]──> 
Proposal ──[N/month]──> Closed Won

Bottleneck: [Stage with lowest conversion] ⚠️
```

**Current Velocity:** $[X] closed per month
**Required Velocity:** $[X] closed per month (to hit quota)
**Gap:** $[X] per month — [Action needed]

### Pipeline Health Score: [X/100]

| Component | Score | Status | Notes |
|-----------|-------|--------|-------|
| **Coverage** | [X]/30 | ✅/⚠️/🔴 | [3x/2x/1x quota coverage] |
| **Quality** | [X]/25 | ✅/⚠️/🔴 | [Avg deal age vs benchmark] |
| **Balance** | [X]/20 | ✅/⚠️/🔴 | [Distribution across stages] |
| **Activity** | [X]/15 | ✅/⚠️/🔴 | [Touchpoints per deal] |
| **Velocity** | [X]/10 | ✅/⚠️/🔴 | [Days in stage vs target] |

**What This Means:**
[AI interpretation of the health score and what to do about it]

---

## 🎯 Forecast Analysis

### Revenue Forecast — [Current Quarter]

| Category | Value | % of Quota | Confidence | Deals |
|----------|-------|------------|------------|-------|
| **Closed** | $[X] | [%] | 100% | [N] |
| **Commit** | $[X] | [%] | 90%+ | [N] |
| **Best Case** | $[X] | [%] | 70-90% | [N] |
| **Pipeline** | $[X] | [%] | 30-70% | [N] |
| **Upside** | $[X] | [%] | <30% | [N] |
| | | | | |
| **Total Forecast** | **$[X]** | **[%]** | | **[N]** |
| **Quota** | **$[X]** | **100%** | | |
| **Gap** | **$[X]** | **[%]** | | |

### Forecast Accuracy Tracking

| Period | Forecasted | Actual | Variance | Accuracy |
|--------|------------|--------|----------|----------|
| Last Month | $[X] | $[X] | [±%] | [%] |
| 2 Months Ago | $[X] | $[X] | [±%] | [%] |
| 3 Months Ago | $[X] | $[X] | [±%] | [%] |
| **Avg Accuracy** | | | | **[%]** |

**Forecast Confidence:** [High/Medium/Low]
- High (>85% accuracy historically): Trust the numbers
- Medium (70-85%): Add buffer
- Low (<70%): Needs deeper inspection

### Risk Assessment

**Deals at Risk:** [N] deals worth $[X]

| Deal | Value | Stage | Risk Factor | Action Needed |
|------|-------|-------|-------------|---------------|
| [Company A] | $[X] | Proposal | No activity 14 days | Re-engage now |
| [Company B] | $[X] | Negotiation | Past close date | Update timing or close |
| [Company C] | $[X] | Discovery | Single-threaded | Build multi-threading |

**Push Opportunities:** [N] deals worth $[X] could close this period

| Deal | Value | Stage | Catalyst | Action |
|------|-------|-------|----------|--------|
| [Company D] | $[X] | Proposal | Budget approved | Push for signature |
| [Company E] | $[X] | Negotiation | Urgent need | Offer concession for fast close |

---

## 👥 Team Performance

### Individual Performance

| Rep | Pipeline | Closed This Period | Quota Attainment | Win Rate | Avg Deal Size | Activity Score |
|-----|----------|-------------------|------------------|----------|---------------|----------------|
| [Name 1] | $[X] | $[X] | [%] | [%] | $[X] | [X]/100 |
| [Name 2] | $[X] | $[X] | [%] | [%] | $[X] | [X]/100 |
| [Name 3] | $[X] | $[X] | [%] | [%] | $[X] | [X]/100 |
| **Team Avg** | **$[X]** | **$[X]** | **[%]** | **[%]** | **$[X]** | **[X]/100** |

### Top Performers 🏆

**Most Revenue:** [Name] — $[X] closed
**Highest Win Rate:** [Name] — [%]
**Most Deals:** [Name] — [N] deals
**Best Activity:** [Name] — [N] touchpoints

### Needs Support 🆘

**[Name]:** [%] to quota, [Specific issue: low activity / low pipeline / stalled deals]
**Recommended Action:** [Coaching focus / training / territory adjustment]

---

## 📊 Activity Metrics

### Outreach Activity

| Metric | This Period | Last Period | Target | Status |
|--------|-------------|-------------|--------|--------|
| Emails Sent | [N] | [N] | [N] | ✅/⚠️/🔴 |
| Calls Made | [N] | [N] | [N] | ✅/⚠️/🔴 |
| LinkedIn Messages | [N] | [N] | [N] | ✅/⚠️/🔴 |
| Meetings Held | [N] | [N] | [N] | ✅/⚠️/🔴 |
| Demos Delivered | [N] | [N] | [N] | ✅/⚠️/🔴 |

### Activity to Outcome Ratios

```
[N] Outreach Attempts → [N] Responses ([%] rate)
[N] Responses → [N] Meetings ([%] conversion)
[N] Meetings → [N] Opportunities ([%] conversion)
[N] Opportunities → [N] Closed Won ([%] win rate)

Overall: [N] Outreaches → [N] Closed Deals ([%] end-to-end conversion)
```

**Benchmark Comparison:**
- Your conversion: [%]
- Industry average: [%]
- Top quartile: [%]

### Time Allocation

| Activity | Hours/Week | % of Time | Benchmark | Gap |
|----------|------------|-----------|-----------|-----|
| Prospecting | [X] | [%] | [%] | ±[X]hrs |
| Meetings | [X] | [%] | [%] | ±[X]hrs |
| Email/Follow-up | [X] | [%] | [%] | ±[X]hrs |
| Internal/Admin | [X] | [%] | [%] | ±[X]hrs |
| Training | [X] | [%] | [%] | ±[X]hrs |

**Insight:** [AI analysis of time allocation effectiveness]

---

## 📈 Trend Analysis

### Month-over-Month Comparison

| Metric | [Last Month] | [This Month] | Change | Trend |
|--------|--------------|--------------|--------|-------|
| Pipeline Created | $[X] | $[X] | [±%] | 📈/📉 |
| Revenue Closed | $[X] | $[X] | [±%] | 📈/📉 |
| Win Rate | [%] | [%] | [±%] | 📈/📉 |
| Sales Cycle | [N] days | [N] days | [±%] | 📈/📉 |
| Avg Deal Size | $[X] | $[X] | [±%] | 📈/📉 |

### Leading Indicators

**⚠️ Early Warning Signals:**
- [ ] Pipeline creation down [%] (impacts revenue in [X] months)
- [ ] Activity levels below target by [%]
- [ ] Lead quality declining: conversion down [%]
- [ ] Deal velocity slowing: avg age up [%]

**✅ Positive Signals:**
- [X] Meeting booking rate up [%]
- [X] Larger deals entering pipeline
- [X] Win rate improving in [segment]

---

## 🧠 AI-Powered Insights

### What's Working

1. **[Insight 1]**
   - **Data:** [Supporting metrics]
   - **Action:** Do more of this

2. **[Insight 2]**
   - **Data:** [Supporting metrics]
   - **Action:** Scale this approach

3. **[Insight 3]**
   - **Data:** [Supporting metrics]
   - **Action:** Apply to other segments

### What's Not Working

1. **[Issue 1]**
   - **Impact:** [Quantified impact]
   - **Root Cause:** [AI hypothesis]
   - **Fix:** [Specific recommendation]

2. **[Issue 2]**
   - **Impact:** [Quantified impact]
   - **Root Cause:** [AI hypothesis]
   - **Fix:** [Specific recommendation]

### Opportunities

1. **[Opportunity 1]**
   - **Potential:** [Revenue/efficiency impact]
   - **Action:** [How to capture]

2. **[Opportunity 2]**
   - **Potential:** [Revenue/efficiency impact]
   - **Action:** [How to capture]

---

## 🎯 Recommended Actions (Priority Order)

### 🔴 Urgent (Do Today)

1. **[Action 1]** — [Why urgent] — [Expected impact]
   - Owner: [Name]
   - Time: [Est. hours]

2. **[Action 2]** — [Why urgent] — [Expected impact]
   - Owner: [Name]
   - Time: [Est. hours]

### 🟡 Important (This Week)

1. **[Action 1]** — [Why important] — [Expected impact]
2. **[Action 2]** — [Why important] — [Expected impact]
3. **[Action 3]** — [Why important] — [Expected impact]

### 🟢 Strategic (This Month)

1. **[Action 1]** — [Long-term benefit]
2. **[Action 2]** — [Long-term benefit]

---

## 📊 Deal Spotlight

### Largest Deals in Play

| Company | Value | Stage | Close Date | Health | Next Step |
|---------|-------|-------|------------|--------|-----------|
| [Co A] | $[X] | Proposal | [Date] | 🟢 | Present to CFO |
| [Co B] | $[X] | Negotiation | [Date] | 🟡 | Address pricing |
| [Co C] | $[X] | Discovery | [Date] | 🟢 | Schedule demo |

### Recently Closed Wins 🎉

| Company | Value | Days to Close | Why We Won |
|---------|-------|---------------|------------|
| [Company] | $[X] | [N] | [Key factor] |
| [Company] | $[X] | [N] | [Key factor] |

**Lessons to Apply:** [What made these deals successful]

### Recent Losses 😞

| Company | Value | Stage Lost | Why We Lost |
|---------|-------|------------|-------------|
| [Company] | $[X] | [Stage] | [Reason] |
| [Company] | $[X] | [Stage] | [Reason] |

**Lessons Learned:** [What to improve]

---

## 🎁 Pipeline Coverage Analysis

### Current vs Required Coverage

**Quota This Quarter:** $[X]
**Closed + Commit:** $[X] ([%] of quota)
**Gap to Fill:** $[X]

**Pipeline Required:** $[X] (based on [%] win rate)
**Pipeline Actual:** $[X]
**Coverage Ratio:** [X]x

**Status:**
- 3x+ coverage: Healthy 🟢
- 2-3x coverage: Adequate 🟡
- <2x coverage: At Risk 🔴

**Your Status:** [Analysis and recommendation]

### Pipeline by Source

| Source | Deals | Value | Win Rate | ROI |
|--------|-------|-------|----------|-----|
| Inbound | [N] | $[X] | [%] | [X]x |
| Outbound | [N] | $[X] | [%] | [X]x |
| Referrals | [N] | $[X] | [%] | [X]x |
| Partnerships | [N] | $[X] | [%] | [X]x |
| Events | [N] | $[X] | [%] | [X]x |

**Best Performing Source:** [Source] — [Why]
**Underperforming Source:** [Source] — [What to fix]

---

## 📅 Week-over-Week Activity

| Week | Outreach | Meetings | Opps Created | Deals Closed | Revenue |
|------|----------|----------|--------------|--------------|---------|
| This Week | [N] | [N] | [N] | [N] | $[X] |
| Last Week | [N] | [N] | [N] | [N] | $[X] |
| 2 Weeks Ago | [N] | [N] | [N] | [N] | $[X] |
| 3 Weeks Ago | [N] | [N] | [N] | [N] | $[X] |

**Trend:** [Increasing/Steady/Declining] — [Interpretation]

---

## 🏆 Leaderboard

### This Month

1. 🥇 **[Name]** — $[X] closed, [%] to quota
2. 🥈 **[Name]** — $[X] closed, [%] to quota
3. 🥉 **[Name]** — $[X] closed, [%] to quota

### This Quarter

1. 🥇 **[Name]** — $[X] closed, [%] to quota
2. 🥈 **[Name]** — $[X] closed, [%] to quota
3. 🥉 **[Name]** — $[X] closed, [%] to quota

---

## 💡 Coaching Recommendations

### Skills to Develop

Based on data patterns:

1. **Discovery** — [N] deals lost due to poor qualification
   - Training: [Specific course/resource]
   - Practice: [Role play scenario]

2. **Objection Handling** — [N] deals stalled on [objection type]
   - Training: [Specific course/resource]
   - Script: [Battle card to use]

3. **Closing** — Average [X] more touchpoints to close than benchmark
   - Training: [Specific course/resource]
   - Coach: [When to ask for the close]

---

## 📲 Next Dashboard Refresh

[If CRM connected: Auto-refresh in [X] minutes]
[If manual: Upload new data anytime with `/sales-dashboard`]

---

```

---

## Customization Options

Tell me what matters most to your team:

**Focus Areas:**
- Individual performance
- Team metrics
- Pipeline health
- Activity tracking
- Forecast accuracy
- Win/loss analysis

**Time Periods:**
- Daily snapshot
- Weekly summary
- Monthly review
- Quarterly business review
- Year-over-year

**Segments:**
- By rep
- By region
- By product line
- By customer segment
- By deal size

---

## If Connectors Available

**CRM Connected:**
- Live data refresh
- Automated reports
- Trend tracking
- Custom fields included

**Sales Engagement Platform:**
- Activity metrics across all channels
- Email/call/LinkedIn performance
- Sequence effectiveness

**Calendar Connected:**
- Meeting analytics
- Time allocation tracking

**Conversation Intelligence:**
- Call performance metrics
- Talk-listen ratios
- Keyword tracking

---

## Tips for Using the Dashboard

1. **Review Weekly** — Set aside 30 min every Monday
2. **Act on Insights** — Don't just read, implement
3. **Track Progress** — Compare month-over-month
4. **Share with Team** — Transparency drives performance
5. **Customize** — Focus on metrics that matter to your business

---

## Related Commands

- `/forecast` — Deep dive on revenue predictions
- `/pipeline-review` — Detailed pipeline analysis
- `/lead-scoring` — See scoring distribution
- `/multi-channel-outreach` — Track campaign performance
