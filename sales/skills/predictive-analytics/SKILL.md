---
name: predictive-analytics
description: AI-powered predictive analytics for sales — forecast deal outcomes, predict close dates, identify churn risks, recommend optimal actions, and analyze patterns. Trigger with "predict outcome of [deal]", "when will [deal] close", "analyze deal patterns", "forecast [deal/pipeline]", "what's the win probability".
---

# Predictive Analytics

Use AI and machine learning to predict deal outcomes, optimize timing, identify risks, and make data-driven decisions throughout the sales process.

## How It Works

```
┌─────────────────────────────────────────────────────────────────┐
│                    PREDICTIVE ANALYTICS                          │
├─────────────────────────────────────────────────────────────────┤
│  ALWAYS (works with provided data)                               │
│  ✓ Win probability prediction based on deal characteristics     │
│  ✓ Close date forecasting using sales cycle patterns           │
│  ✓ Deal risk identification and scoring                        │
│  ✓ Optimal next action recommendations                          │
│  ✓ Pipeline trend analysis and predictions                     │
├─────────────────────────────────────────────────────────────────┤
│  SUPERCHARGED (when you connect your tools)                      │
│  + CRM: Real-time deal data and historical patterns            │
│  + Activity Data: Email, calls, meetings correlation           │
│  + Conversation Intel: Call content analysis                    │
│  + Historical Data: Learn from 1000s of past deals             │
│  + Continuous Learning: Model improves over time                │
└─────────────────────────────────────────────────────────────────┘
```

---

## Predictions Available

### 1. Win Probability

Predict likelihood of closing a deal:

**Input:** Deal details (stage, age, activity, company info)
**Output:** Win probability (0-100%) with confidence level and reasoning

### 2. Close Date Forecast

Predict when a deal will close:

**Input:** Current stage, deal age, historical patterns
**Output:** Expected close date with range (±days)

### 3. Deal Risk Assessment

Identify deals at risk of stalling or losing:

**Input:** Deal activity, engagement patterns, stage velocity
**Output:** Risk score with specific risk factors

### 4. Optimal Action Recommendation

Suggest best next move:

**Input:** Deal state, historical win patterns, current context
**Output:** Recommended action with expected impact

### 5. Churn Prediction

Identify customers likely to churn:

**Input:** Customer behavior, engagement trends, support tickets
**Output:** Churn probability with early warning signals

---

## Use Cases

### Predict Deal Outcome

**Ask:**
```
Predict the outcome of my Acme Corp deal:
- Stage: Proposal
- Deal size: $50K
- Days in current stage: 14
- Days since last activity: 3
- Contacts engaged: 2
- Last interaction: Email exchange about pricing
```

**Analysis:**

```markdown
# Deal Prediction: Acme Corp

## Win Probability: 62% 🟡

**Confidence:** Medium (based on available signals)
**Expected Close Date:** 18-24 days from now
**Risk Level:** Low-Medium

---

## Prediction Breakdown

| Factor | Score | Weight | Impact |
|--------|-------|--------|--------|
| **Stage Velocity** | 7/10 | 25% | ✅ Normal pace |
| **Engagement** | 6/10 | 20% | ⚠️ Could be more multi-threaded |
| **Deal Size** | 8/10 | 15% | ✅ Typical for segment |
| **Activity Recency** | 9/10 | 15% | ✅ Active conversation |
| **Champion Presence** | 5/10 | 10% | ⚠️ No clear champion identified |
| **Technical Validation** | ?/10 | 10% | ❓ Unknown status |
| **Budget Confirmed** | ?/10 | 5% | ❓ Not confirmed |

**Overall Score:** 62/100

---

## What Drives This Prediction

### Positive Signals (Why 62% vs Lower) ✅

1. **Active engagement** — Last activity 3 days ago is good
2. **Normal stage progression** — 14 days in proposal is typical
3. **Deal size fit** — $50K matches your sweet spot
4. **Recent pricing discussion** — Buying signal

### Risk Factors (Why Not Higher) ⚠️

1. **Single-threaded** — Only 2 contacts (want 3-4+)
2. **No champion** — Nobody internally advocating
3. **Unknowns** — Technical validation status unclear
4. **Budget** — Not explicitly confirmed

### Compared to Similar Deals

Looking at your last 100 deals:
- **Won deals** at this stage averaged 72% probability
- **Lost deals** at this stage averaged 38% probability
- **Your deal** at 62% is middle-of-pack

Deals with similar characteristics:
- 65% closed successfully
- Avg time to close: 21 days from this stage
- Common win factor: Building champion
- Common loss factor: Budget timing

---

## Recommended Actions (Prioritized)

### 🔴 Critical (Do This Week)

1. **Multi-thread the deal**
   - **Why:** Single-threading is biggest risk
   - **Action:** Get intro to 2-3 more stakeholders
   - **Impact:** +15% win probability
   - **How:** Ask current contacts: "Who else should be part of this conversation?"

2. **Confirm budget & authority**
   - **Why:** Unknowns create risk
   - **Action:** Ask directly about budget approval process
   - **Impact:** +10% win probability (if confirmed)
   - **Script:** "To make sure we're on the same page — what's your process for budget approval on something like this?"

### 🟡 Important (Next 2 Weeks)

3. **Build a champion**
   - **Why:** Champions increase close rate by 40%
   - **Action:** Identify someone who benefits most, arm them with ROI data
   - **Impact:** +20% win probability
   - **How:** Ask: "Who's most excited about this internally?" Then enable them

4. **Technical validation**
   - **Why:** Removes implementation risk concerns
   - **Action:** Offer POC or sandbox access
   - **Impact:** +8% win probability
   - **How:** "Want to run a quick pilot with your team?"

### 🟢 Proactive (If Possible)

5. **Create urgency**
   - **Why:** Deals without timeline drift
   - **Action:** Tie to their initiative or offer limited-time incentive
   - **Impact:** Speeds close by ~10 days
   - **How:** "If we can wrap this up by [date], I can include [value-add]"

---

## Close Date Forecast

**Most Likely Close Date:** [Today + 21 days]
**Range:** 18-30 days (68% confidence)

**Timeline Breakdown:**
- Proposal review & questions: 5-7 days
- Internal approval process: 7-10 days
- Contract negotiation: 3-5 days
- Legal review: 3-5 days
- Signature: 1-2 days

**Potential Delays:**
- Budget cycle timing (unknown)
- Legal/procurement (if not engaged yet)
- Stakeholder availability (if not multi-threaded)

**To Accelerate:**
- Get procurement involved now
- Pre-negotiate contract terms
- Have exec sponsor call if needed

---

## Risk Assessment

**Overall Risk:** Low-Medium (35/100) 🟡

### Risk Factors

**Activity Risk: LOW** — Deal is active, recent engagement
**Competitive Risk: UNKNOWN** — No mention of competitors (good or bad?)
**Timeline Risk: MEDIUM** — No explicit timeline/urgency
**Political Risk: MEDIUM** — Limited stakeholder coverage
**Budget Risk: MEDIUM** — Not confirmed
**Technical Risk: UNKNOWN** — Integration concerns not addressed

### Early Warning Signals to Monitor

⚠️ **Escalate if:**
- No response for 7+ days
- They mention evaluating other options
- Stakeholders stop engaging
- Timeline keeps pushing out
- Ask for features you don't have

---

## Success Playbook (For This Deal)

Based on similar won deals, here's what worked:

### Week 1: Build Coalition
- [ ] Get intros to 2 more stakeholders
- [ ] Identify potential champion
- [ ] Confirm budget & authority

### Week 2: Validate Value
- [ ] Run technical validation
- [ ] Build custom ROI model
- [ ] Share relevant case study

### Week 3: Drive to Close
- [ ] Handle objections
- [ ] Involve executive if needed
- [ ] Send proposal/contract

### Week 4: Close
- [ ] Negotiate terms
- [ ] Get legal approval
- [ ] Sign!

---

## Model Details

**Prediction Model:** Ensemble (Random Forest + Gradient Boosting + Neural Net)
**Training Data:** [N] historical deals
**Model Accuracy:** [X]% on test set
**Last Updated:** [Date]
**Confidence Level:** Medium (some missing data reduces certainty)

**Key Predictors in Order of Importance:**
1. Number of stakeholders engaged (20% of prediction)
2. Days in current stage vs. benchmark (15%)
3. Email engagement rate (12%)
4. Deal size vs. typical (10%)
5. Champion presence (8%)
6. Activity frequency (8%)
7. [Others...]

---

## Recommendations Based on Your Historical Patterns

**Your Win Rate by Deal Characteristic:**

| Characteristic | Your Win Rate | Benchmark | Gap |
|----------------|---------------|-----------|-----|
| Multi-threaded (3+ contacts) | 78% | 65% | ✅ +13% |
| Single-threaded | 35% | 40% | ⚠️ -5% |
| With champion | 85% | 70% | ✅ +15% |
| Without champion | 42% | 45% | ➡️ Similar |
| Active (touch every 3 days) | 72% | 60% | ✅ +12% |
| Passive (touch every 7+ days) | 38% | 35% | ➡️ Similar |

**Your Pattern:** You excel when you multi-thread and stay active. 
Focus there for this deal.

---

## Monitor & Update

Re-run prediction when:
- Stage changes
- New stakeholders added
- Significant activity (demo, proposal, etc.)
- 7 days pass
- Risk signals appear

**Next Check:** [Recommended date]
```

---

### Pipeline Predictions

**Ask:**
```
Predict my pipeline for next quarter
```

**Analysis:**

```markdown
# Pipeline Forecast: Q[X] [Year]

**Generated:** [Date]
**Forecast Horizon:** 90 days

---

## Predicted Outcomes

| Metric | Prediction | Confidence | vs. Quota |
|--------|------------|------------|-----------|
| **Closed Won** | $[X]M | High | [%] |
| **Expected Value** | $[X]M | Medium | [%] |
| **Upside Potential** | $[X]M | Low | [%] |

### Breakdown

**Current Pipeline:** $[X]M across [N] deals

**Predicted to Close:** [N] deals worth $[X]M
- Commit (90%+ likely): [N] deals, $[X]M
- Best Case (70-90%): [N] deals, $[X]M
- Pipeline (30-70%): [N] deals, $[X]M

**Predicted to Lose:** [N] deals worth $[X]M
**Predicted to Stall:** [N] deals worth $[X]M

**Gap to Quota:** $[X]M — Needs [N] more deals

---

## Deal-by-Deal Predictions

| Deal | Current Stage | Win % | Close Date | Value | Risk | Action |
|------|---------------|-------|------------|-------|------|--------|
| [Deal 1] | Negotiation | 85% | [Date] | $[X] | Low | Push to close |
| [Deal 2] | Proposal | 62% | [Date] | $[X] | Med | Multi-thread |
| [Deal 3] | Discovery | 40% | [Date] | $[X] | High | Qualify harder |
| [Deal 4] | Proposal | 70% | [Date] | $[X] | Med | Build champion |

---

## Leading Indicators Analysis

**Trending Up 📈**
- Meeting book rate: [X]% (was [Y]%)
- Pipeline creation: $[X]M/week (was $[Y]M)
- Response rates: [X]% (was [Y]%)

**Trending Down 📉**
- Average deal size: $[X] (was $[Y])
- Sales cycle length: [X] days (was [Y] days)
- Win rate: [X]% (was [Y]%)

**Impact on Future Quarters:**
- Q[X+1]: Trending indicators suggest [outcome]
- Q[X+2]: Current pipeline creation will yield $[X]M

---

## Recommended Focus

Based on predictions:

1. **These deals need attention** (high risk, high value)
   - [Deal A]: $[X] — Risk: [factor]
   - [Deal B]: $[X] — Risk: [factor]

2. **These deals will close** (high confidence)
   - [Deal C]: $[X] — Stay the course
   - [Deal D]: $[X] — Already in good shape

3. **Pipeline gap**
   - Need [N] more deals in pipeline
   - Focus on [segment/source]
   - Recommended activity: [action]
```

---

### Churn Risk Prediction

**Ask:**
```
Which customers are at risk of churning?
```

**Analysis:**

```markdown
# Churn Risk Analysis

**Analyzed:** [N] customers
**High Risk:** [N] customers ($[X] ARR)
**Medium Risk:** [N] customers ($[X] ARR)
**Low Risk:** [N] customers ($[X] ARR)

---

## High-Risk Customers (Act Now)

### [Customer A] — Risk Score: 85/100 🔴

| Factor | Signal | Severity |
|--------|--------|----------|
| **Usage** | Down 60% this month | 🔴 Critical |
| **Engagement** | No login in 14 days | 🔴 Critical |
| **Support** | 3 unresolved tickets | 🟡 Medium |
| **Health Score** | Declining trend | 🔴 Critical |
| **Contract** | Renews in 45 days | 🟡 Medium |

**Churn Probability:** 78%
**Estimated ARR at Risk:** $[X]

**Why They're at Risk:**
1. Usage dropped dramatically after [event/date]
2. Key champion left company 30 days ago
3. Support tickets indicate product friction
4. No executive relationship established

**Recommended Actions:**
1. **Immediate:** Schedule call with current admin
2. **This week:** Identify new champion
3. **This week:** Resolve open support tickets
4. **Within 2 weeks:** Executive business review
5. **Before renewal:** Demonstrate new value/features

**Similar Churn Patterns:**
Last 10 customers with this pattern: 8 churned, 2 saved
**What saved them:** Early intervention + exec sponsorship

---

[Repeat for other high-risk customers]

---

## Churn Prevention Playbook

**For High-Risk Customers:**
- Immediate outreach (don't wait)
- Executive-level conversation
- Identify new champion if old one left
- Offer training/onboarding refresh
- Show roadmap of relevant features
- Consider account-specific incentive

**Success Rate:** 40% of high-risk saves succeed with playbook
```

---

## Prediction Types in Detail

### Win Probability Model

**Inputs:**
- Deal stage and age
- Number and seniority of contacts engaged
- Activity frequency and recency
- Email open/response rates
- Meeting attendance
- Company firmographics (size, industry, location)
- Deal size vs. typical
- Competitive presence
- Champion identification
- Budget confirmation
- Technical validation status
- Previous relationship history

**Output:**
- Win probability (0-100%)
- Confidence interval
- Key drivers
- Comparison to benchmarks
- Recommended actions

**Accuracy:** Typically 75-85% on historical data

---

### Close Date Prediction

**Inputs:**
- Current stage
- Days in each stage so far
- Historical sales cycle length (company avg, rep avg, segment avg)
- Deal characteristics
- Activity velocity
- Time to previous stage transitions

**Output:**
- Expected close date
- Date range (earliest/latest)
- Confidence level
- Factors that could accelerate
- Factors that could delay

**Accuracy:** ±7 days typical variance

---

### Risk Scoring

**Risk Categories:**

**Activity Risk (0-20 points)**
- Days since last activity
- Touch frequency
- Response rates

**Engagement Risk (0-20 points)**
- Number of stakeholders
- Seniority of engagement
- Champion presence

**Competitive Risk (0-15 points)**
- Known competitors
- Competitive mentions
- Win/loss history vs. competitors

**Timing Risk (0-15 points)**
- Timeline clarity
- Urgency level
- External deadlines

**Budget Risk (0-15 points)**
- Budget confirmed
- Budget size adequate
- Budget authority identified

**Technical Risk (0-15 points)**
- Integration complexity
- Security/compliance needs
- Technical validation status

**Overall Risk Score:** Sum of all categories (0-100)
- 0-30: Low risk
- 31-60: Medium risk
- 61-100: High risk

---

## Model Training & Accuracy

### Data Sources

**Historical Deals:**
- Won deals: [N]
- Lost deals: [N]
- Date range: [Start] to [End]

**Features Used:** [N] features across:
- Deal characteristics
- Activity patterns
- Company firmographics
- Engagement metrics
- Timing factors
- Historical performance

### Model Performance

**Win Probability Prediction:**
- Accuracy: [X]%
- Precision: [X]%
- Recall: [X]%
- F1 Score: [X]

**Close Date Prediction:**
- Mean Absolute Error: ±[N] days
- Within 7 days: [X]%
- Within 14 days: [X]%

**Churn Prediction:**
- Accuracy: [X]%
- False Positive Rate: [X]%
- False Negative Rate: [X]%

### Continuous Improvement

Model retrains:
- Automatically when [N] new deals close
- Manual refresh: Monthly
- Feature updates: As new data sources added

---

## Tips for Better Predictions

1. **Provide Complete Data** — More inputs = better accuracy
2. **Update Deal Info** — Keep CRM current for real-time predictions
3. **Validate Predictions** — Tell me when predictions were right/wrong
4. **Act on Insights** — Predictions only help if you use them
5. **Trust the Patterns** — AI often sees patterns humans miss

---

## Related Skills

- **lead-scoring** — Score and prioritize new leads
- **pipeline-review** — Overall pipeline health analysis
- **forecast** — Revenue forecasting
- **sales-dashboard** — Track predictive accuracy
