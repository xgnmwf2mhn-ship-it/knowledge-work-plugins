---
description: AI-powered predictive lead scoring — analyze leads, score based on conversion signals, prioritize high-value opportunities
argument-hint: "<lead data or CRM segment>"
---

# /lead-scoring

> If you see unfamiliar placeholders or need to check which tools are connected, see [CONNECTORS.md](../CONNECTORS.md).

Use AI to automatically score and prioritize leads based on conversion signals, historical patterns, and real-time behavior data.

## Usage

```
/lead-scoring
```

Then paste lead data, upload CSV, or let me pull from your CRM.

---

## How It Works

```
┌─────────────────────────────────────────────────────────────────┐
│                    PREDICTIVE LEAD SCORING                       │
├─────────────────────────────────────────────────────────────────┤
│  STANDALONE (always works)                                       │
│  ✓ Upload CSV with lead data                                    │
│  ✓ Paste lead information manually                              │
│  ✓ AI analyzes: firmographics, engagement, fit signals          │
│  ✓ Generate score (0-100) with breakdown                        │
│  ✓ Prioritize by likelihood to convert                          │
│  ✓ Recommend next actions per lead                              │
├─────────────────────────────────────────────────────────────────┤
│  SUPERCHARGED (when you connect your tools)                      │
│  + CRM: Pull leads automatically, sync scores back              │
│  + Enrichment: Add firmographic & technographic data            │
│  + Web Analytics: Include website behavior signals              │
│  + Email: Factor in email engagement metrics                    │
│  + Historical Data: Learn from won/lost patterns               │
└─────────────────────────────────────────────────────────────────┘
```

---

## What I Need From You

**Option 1: Upload CSV**
Export leads from your CRM or spreadsheet. Include:
- Company name, domain
- Contact name, title, email
- Company size, industry, location
- Any engagement data (emails opened, website visits, etc.)

**Option 2: Paste Lead Data**
Just paste or describe your leads:
```
Acme Corp - 500 employees - SaaS - opened 3 emails, attended webinar
TechStart - 50 employees - FinTech - no engagement yet
Enterprise Co - 5000 employees - Healthcare - demo requested
```

**Option 3: CRM Segment**
Tell me which segment to score:
- "Score all leads created this month"
- "Score my assigned leads in discovery stage"
- "Score inbound leads from Q1"

---

## Scoring Model

### Firmographic Fit (30 points)
- Company size match to ICP: 0-10 pts
- Industry/vertical fit: 0-10 pts
- Geographic location: 0-5 pts
- Tech stack compatibility: 0-5 pts

### Engagement Signals (40 points)
- Email engagement: 0-10 pts
- Website activity: 0-10 pts
- Content downloads: 0-5 pts
- Event attendance: 0-5 pts
- Social media interaction: 0-5 pts
- Demo/trial requests: 0-5 pts

### Intent & Timing (20 points)
- Job changes/hiring signals: 0-5 pts
- Funding/growth indicators: 0-5 pts
- Tech stack changes: 0-5 pts
- Competitive displacement opportunity: 0-5 pts

### Quality Indicators (10 points)
- Contact seniority: 0-5 pts
- Multiple stakeholders engaged: 0-3 pts
- Direct vs indirect source: 0-2 pts

**Total Score: 0-100 points**

---

## Output Format

```markdown
# Lead Scoring Report
**Generated:** [Date]
**Total Leads Analyzed:** [N]
**Data Sources:** [Manual / CRM / Enrichment]

---

## Score Distribution

| Range | Count | Percentage | Action |
|-------|-------|------------|--------|
| 80-100 (Hot) | [N] | [%] | Immediate outreach |
| 60-79 (Warm) | [N] | [%] | Scheduled follow-up |
| 40-59 (Cool) | [N] | [%] | Nurture campaign |
| 0-39 (Cold) | [N] | [%] | Disqualify or long-term nurture |

---

## Top 10 Leads (Prioritized)

### 1. [Company Name] — Score: [95/100] 🔥

| Factor | Score | Details |
|--------|-------|---------|
| **Fit** | 28/30 | Enterprise SaaS, 500 employees, target vertical |
| **Engagement** | 38/40 | Opened 5 emails, visited pricing 3x, downloaded whitepaper |
| **Intent** | 19/20 | Hiring 3 engineers, recent funding round |
| **Quality** | 10/10 | VP Engineering engaged, 2 other stakeholders |

**Why This Score:**
- Perfect ICP fit: enterprise SaaS in target market
- High engagement: consistent activity over 2 weeks
- Strong intent: active hiring + recent $20M Series B
- Multi-threaded: 3 contacts engaged

**Recommended Actions:**
1. **Immediate:** Schedule demo with VP Engineering this week
2. Book executive briefing for CTO
3. Send case study from similar customer
4. Fast-track to sales director review

**Contact Priority:**
- Primary: [Name], VP Engineering — [email] — Most engaged
- Secondary: [Name], CTO — [email] — Decision maker
- Champion: [Name], Senior Eng — [email] — Internal advocate

**Next Steps:**
- [ ] Send personalized demo invite (today)
- [ ] Share relevant case study (today)
- [ ] Schedule follow-up call (within 3 days)
- [ ] Loop in sales engineer for technical questions

---

[Repeat for leads 2-10]

---

## Segment Analysis

### Hot Leads (80-100) — [N] leads
**Common Traits:**
- [Trait 1]: [% of hot leads have this]
- [Trait 2]: [% of hot leads have this]

**Success Pattern:**
These leads typically convert when [pattern from historical data].

**Team Capacity:**
[N] hot leads / [team size] = [leads per rep] — [within/exceeds] capacity

---

### Warm Leads (60-79) — [N] leads
**Missing for Hot Status:**
Most common gaps to reach 80+:
1. [Gap]: [% of leads]
2. [Gap]: [% of leads]

**Nurture Recommendations:**
- [Action] to improve engagement scores
- [Action] to validate fit signals

---

### Cool Leads (40-59) — [N] leads
**Worth Nurturing?**
- [N] have good fit but low engagement → drip campaign
- [N] have good engagement but weak fit → qualify further
- [N] have potential but need warming → content nurture

---

### Cold Leads (0-39) — [N] leads
**Disqualification Reasons:**
1. [Reason]: [N] leads
2. [Reason]: [N] leads

**Recommended Action:** Move to long-term nurture or archive.

---

## Conversion Predictions

Based on historical patterns:

| Segment | Expected Conversion Rate | Expected Revenue |
|---------|-------------------------|------------------|
| Hot (80-100) | 35-50% | $[amount] |
| Warm (60-79) | 15-25% | $[amount] |
| Cool (40-59) | 5-10% | $[amount] |
| Cold (0-39) | <2% | $[amount] |

**Total Pipeline Value (Weighted):** $[amount]

---

## Model Insights

**Top Predictive Signals:**
1. [Signal]: [correlation to conversion]
2. [Signal]: [correlation to conversion]
3. [Signal]: [correlation to conversion]

**Disqualification Signals:**
1. [Signal]: [correlation to churn/no-decision]
2. [Signal]: [correlation to long sales cycle]

---

## Recommended Actions by Segment

### For Hot Leads (N leads)
1. Assign to senior reps immediately
2. Fast-track through sales process
3. Book demos within 48 hours
4. Provide premium support/resources

### For Warm Leads (N leads)
1. Nurture with targeted content
2. Re-engage with new hook/offer
3. Qualify deeper on timing
4. Build multi-threading

### For Cool Leads (N leads)
1. Add to drip campaign
2. Invite to webinar/event
3. Share valuable content
4. Monitor for intent signals

### For Cold Leads (N leads)
1. Archive or disqualify
2. Quarterly check-in only
3. Low-effort nurture track
```

---

## If Connectors Available

**CRM Connected:**
- Pull leads automatically by segment
- Sync scores back to CRM as custom field
- Update lead status based on score
- Create tasks for hot leads
- Generate reports in CRM

**Enrichment Connected (Clay, ZoomInfo, Clearbit):**
- Auto-enrich missing firmographic data
- Add technographic signals
- Validate contact information
- Add intent data from third-party sources

**Marketing Automation Connected:**
- Factor in email engagement scores
- Include content interaction history
- Add behavioral scoring data

**Analytics Connected:**
- Include website behavior patterns
- Add product usage data (if applicable)
- Track conversion funnel position

---

## Scoring Rules [CUSTOMIZABLE]

You can customize the scoring model by providing:

```json
{
  "ideal_customer_profile": {
    "company_size": "100-5000 employees",
    "industries": ["SaaS", "FinTech", "Healthcare"],
    "locations": ["US", "Canada", "UK"],
    "tech_stack": ["AWS", "React", "Python"]
  },
  "engagement_weights": {
    "email_open": 2,
    "email_click": 5,
    "website_visit": 3,
    "demo_request": 15,
    "trial_signup": 20
  },
  "disqualifiers": [
    "company_size < 50",
    "industry == 'retail'",
    "location == 'unsupported_region'"
  ],
  "auto_actions": {
    "score >= 80": "assign_to_senior_rep",
    "score >= 90": "notify_sales_director",
    "score < 40": "move_to_nurture"
  }
}
```

---

## Machine Learning Enhancement

With historical data, the model learns:

**Pattern Recognition:**
- Which signals best predict conversion
- Deal velocity by lead characteristics
- Win/loss patterns by industry/size
- Optimal timing for engagement

**Continuous Improvement:**
The model gets smarter over time by analyzing:
- Which scored leads actually converted
- Time to conversion by score range
- Which signals were most predictive
- False positives/negatives

**Feedback Loop:**
Mark leads as won/lost and I'll:
- Refine scoring weights
- Identify new predictive signals
- Adjust thresholds
- Improve accuracy

---

## Tips for Better Scoring

1. **Provide Complete Data** — More fields = better scores
2. **Update Engagement** — Refresh data regularly for accuracy
3. **Review and Calibrate** — Tell me when scores seem off
4. **Act on Scores** — Scores only help if you use them to prioritize
5. **Track Outcomes** — Log wins/losses to improve the model

---

## Related Commands

- `/pipeline-review` — Analyze overall pipeline health
- `/forecast` — Predict revenue based on scored pipeline
- `/lead-intelligence` — Deep research on specific leads
- `/multi-channel-outreach` — Execute on high-scoring leads
