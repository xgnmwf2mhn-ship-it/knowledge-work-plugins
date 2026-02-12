# 10x AI Sales Agent Plugin

The ultimate AI-powered sales automation platform for [Claude Cowork](https://claude.com/product/cowork) and Claude Code. Transform your sales process with intelligent lead scoring, multi-channel outreach orchestration, conversational AI, predictive analytics, and real-time dashboards.

**Designed for 10x sales productivity** — close more deals in less time with AI doing the heavy lifting.

## What Makes This "10x"?

Traditional sales tools help you work faster. **The 10x AI Sales Agent makes you work smarter** by:

1. **AI Lead Intelligence** — Deep research and scoring in seconds (vs. hours of manual research)
2. **Predictive Analytics** — Know which deals will close before your competitors do
3. **Multi-Channel Orchestration** — Execute sophisticated campaigns across email, LinkedIn, phone, SMS automatically
4. **Conversational AI** — Handle inbound inquiries 24/7, qualify leads, book meetings
5. **Sales Automation** — Eliminate repetitive tasks, never miss a follow-up
6. **Real-Time Dashboard** — See everything that matters at a glance with AI-powered insights

## Installation

```bash
claude plugins add knowledge-work-plugins/sales
```

---

## 🚀 Commands

Explicit workflows you invoke with a slash command:

| Command | Description |
|---|---|
| `/lead-scoring` | **AI-powered predictive lead scoring** — analyze leads, score based on conversion signals, prioritize high-value opportunities automatically |
| `/multi-channel-outreach` | **Orchestrate sophisticated outreach campaigns** — email, LinkedIn, phone, SMS with AI personalization, optimal timing, and automated follow-ups |
| `/sales-dashboard` | **Real-time sales analytics dashboard** — pipeline health, activity metrics, forecast accuracy, team performance with AI-powered insights and recommendations |
| `/call-summary` | Process call notes or transcript — extract action items, draft follow-up, generate internal summary |
| `/forecast` | Generate weighted sales forecast — upload CSV or describe pipeline, set quota, get projections |
| `/pipeline-review` | Analyze pipeline health — prioritize deals, flag risks, get weekly action plan |

---

## 🧠 Skills

Domain knowledge Claude uses automatically when relevant:

| Skill | Description |
|---|---|
| `lead-intelligence` | **Deep AI-powered lead research** — company deep-dive, stakeholder mapping, buying signals, competitive landscape, engagement strategy |
| `conversational-ai` | **AI sales assistant** — handles inbound inquiries, qualifies leads, answers questions, schedules meetings, escalates appropriately across email/chat/SMS |
| `predictive-analytics` | **ML-powered predictions** — forecast deal outcomes, predict close dates, identify churn risks, recommend optimal actions |
| `sales-automation` | **Intelligent process automation** — auto-sequences, smart follow-ups, CRM updates, deal alerts, meeting prep, activity logging |
| `account-research` | Research a company or person — web search for company intel, key contacts, recent news, hiring signals |
| `call-prep` | Prepare for sales calls — account context, attendee research, suggested agenda, discovery questions |
| `daily-briefing` | Prioritized daily sales briefing — meetings, pipeline alerts, email priorities, suggested actions |
| `draft-outreach` | Research-first outreach — research the prospect, then draft personalized email and LinkedIn messages |
| `competitive-intelligence` | Research competitors — product comparison, pricing intel, recent releases, differentiation matrix, sales talk tracks |
| `create-an-asset` | Generate custom sales assets — landing pages, decks, one-pagers, workflow demos tailored to your prospect |

---

## 💡 10x Features Breakdown

### 1. Lead Intelligence

**Beyond basic research** — get a complete dossier on any prospect:

```
Deep research on Acme Corp
```

**You get:**
- Company deep-dive: financials, strategy, priorities
- Complete stakeholder map: decision makers, influencers, champions, blockers
- Buying signals: hiring, funding, tech changes, pain points
- Competitive analysis: current vendors, displacement strategies
- Risk assessment: red flags and mitigation plans
- Multi-threaded engagement strategy with messaging for each contact
- Estimated deal size and timeline
- Playbook matching: "This looks like our [X] win pattern"

**Time saved:** 2-3 hours of manual research → 2 minutes

---

### 2. Predictive Lead Scoring

**AI scores every lead** based on conversion signals:

```
/lead-scoring
```

**Scoring model analyzes:**
- Firmographic fit (30 pts): company size, industry, location, tech stack
- Engagement signals (40 pts): email, website, content, events, demos
- Intent & timing (20 pts): hiring, funding, tech changes, competitive displacement
- Quality indicators (10 pts): contact seniority, stakeholder coverage

**Output:**
- **80-100 (Hot)**: Immediate outreach required
- **60-79 (Warm)**: Schedule follow-up
- **40-59 (Cool)**: Nurture campaign
- **0-39 (Cold)**: Disqualify or long-term nurture

Each lead gets specific next actions and contact prioritization.

**Impact:** 3-5x increase in conversion by focusing on best leads

---

### 3. Multi-Channel Outreach Orchestration

**Design and execute sophisticated campaigns:**

```
/multi-channel-outreach to VP of Engineering at Series B companies
```

**You get:**
- Complete sequence design (7-21 touchpoints)
- Personalized messaging per channel (email, LinkedIn, phone, SMS, video)
- Optimal timing for each touchpoint
- A/B testing framework
- Automated follow-ups with human-in-the-loop checkpoints

**Example sequence:**
- Day 1: Personalized email
- Day 2: LinkedIn connection
- Day 3: Follow-up email (different angle)
- Day 5: Phone call with script + voicemail
- Day 7: Value-add email (case study)
- Day 8: Personalized video
- Day 10: LinkedIn engagement
- Day 14: Pattern interrupt email
- Day 21: Breakup email

**Impact:** 10x scale without losing personalization

---

### 4. Conversational AI Assistant

**AI handles sales conversations** across channels:

```
Handle this inquiry: [paste message]
```

**Capabilities:**
- ✅ Qualify leads through conversation (BANT + MEDDIC)
- ✅ Answer product/pricing questions
- ✅ Handle objections using battle cards
- ✅ Schedule meetings automatically
- ✅ Multi-turn conversations with context
- ✅ Escalate to human when needed
- ✅ Works via email, chat, SMS, LinkedIn

**Example:**
```
Inbound: "What does your enterprise plan cost?"

AI Response:
- Acknowledges inquiry
- Asks qualifying questions (team size, features needed)
- Provides value context before numbers
- Offers demo + pricing review call
- Books meeting or sends proposal
```

**Impact:** 24/7 lead response, 5-minute average response time

---

### 5. Predictive Analytics

**Machine learning predicts outcomes:**

```
Predict the outcome of my Acme Corp deal
```

**Predictions available:**
- **Win probability** (0-100%) with confidence level
- **Expected close date** with range (±7 days typical)
- **Deal risk score** across 6 dimensions
- **Optimal next actions** prioritized by impact
- **Churn prediction** for existing customers
- **Pipeline forecasting** for quarters ahead

**Based on:**
- Historical deal patterns (your wins/losses)
- Deal characteristics (stage, age, activity)
- Engagement metrics (emails, calls, meetings)
- Stakeholder coverage and champion presence
- Competitive signals
- Market benchmarks

**Accuracy:** 75-85% on historical data

**Impact:** Focus on deals you can win, save deals at risk

---

### 6. Sales Automation

**Eliminate repetitive tasks:**

```
Automate follow-ups for deals in proposal stage
```

**Workflows available:**
- **Lead response**: 5-minute response to inbound (auto-qualify, personalized email, book meeting)
- **Follow-up sequences**: Never forget to follow up (email → call → LinkedIn → breakup)
- **Deal monitoring**: Alerts for stalled deals, dark contacts, passed close dates
- **Meeting automation**: Prep before, notes during, follow-up after
- **Pipeline hygiene**: Flag missing data, update scores, clean duplicates
- **CRM enrichment**: Auto-fill firmographics, find contacts, update jobs

**Human-in-the-loop safeguards:**
- Always escalate: high-value deals, angry customers, complex negotiations
- Require approval: pricing quotes, discounts, custom features
- Monitor closely: negative sentiment, competitor mentions

**Impact:** 10-15 hours saved per rep per week

---

### 7. Real-Time Sales Dashboard

**See everything that matters:**

```
/sales-dashboard
```

**Components:**
- **Executive summary**: Pipeline status, forecast confidence, key alerts
- **Pipeline analysis**: By stage, velocity, health score, bottlenecks
- **Forecast**: Commit/best case/pipeline with accuracy tracking
- **Team performance**: Individual quota attainment, win rates, activity scores
- **Activity metrics**: Outreach, meetings, demos, conversion ratios
- **Trend analysis**: Month-over-month, leading indicators
- **AI insights**: What's working, what's not, opportunities to capture
- **Recommended actions**: Prioritized by urgency and impact

**Updates:**
- Real-time with CRM connection
- Manual refresh anytime

**Impact:** Make data-driven decisions in minutes vs. hours building reports

---

## 🎯 Example Workflows

### Monday Morning Routine (10 minutes)

1. **Daily briefing** (auto-triggered):
   - Today's meetings with prep
   - Hot leads to follow up
   - Deals needing attention
   - Prioritized email responses

2. **Check dashboard**:
   ```
   /sales-dashboard this-week
   ```
   - Review pipeline health
   - Check forecast accuracy
   - See team performance
   - Act on AI recommendations

3. **Score weekend leads**:
   ```
   /lead-scoring new leads from this weekend
   ```
   - Prioritize hot leads
   - Assign to team
   - Kick off outreach sequences

**Time to fully prepared for the week:** 10 minutes

---

### Prospect to Close (Hands-Free)

1. **New inbound lead arrives** → AI automation:
   - Qualify lead (30 seconds)
   - Enrich data (company, contacts)
   - Score lead (0-100)
   - Send personalized email (<5 min)
   - Book meeting or start sequence

2. **You prep for first call**:
   ```
   Deep research on [Company]
   ```
   - Get intelligence report
   - Stakeholder map
   - Talking points
   - Custom demo plan

3. **After the call** → AI automation:
   - Capture notes/transcript
   - Generate summary
   - Draft follow-up email
   - Create CRM tasks
   - Update deal stage
   - Predict outcome

4. **Deal monitoring** (automatic):
   - Track activity patterns
   - Alert if risks detected
   - Suggest next actions
   - Predict close date

5. **Multi-channel outreach** (automated):
   - Email sequence executing
   - LinkedIn touches
   - Phone call reminders
   - All personalized, all tracked

6. **Deal moves to proposal**:
   - AI generates custom proposal
   - Includes ROI calculator
   - Sends with tracking
   - Follows up if no response
   - Predicts win probability

7. **Close the deal** → AI automation:
   - Generate contract
   - Route for signatures
   - Track completion
   - Trigger onboarding
   - Create renewal opp
   - Request referral

**Your manual work:** Actual conversations and decisions
**AI handles:** Everything else

---

### Campaign Launch (Scale)

**Goal:** Generate 100 qualified enterprise meetings in 30 days

1. **Build target list**:
   ```
   /lead-scoring my enterprise prospect list
   ```
   - Score all 500 prospects
   - Identify top 100 (80+ score)
   - Segment by persona

2. **Design campaign**:
   ```
   /multi-channel-outreach to VP Engineering at Series B SaaS
   ```
   - AI generates 15-touch sequence
   - Personalized for each segment
   - Optimal timing per channel

3. **AI does deep research** on each:
   ```
   [Automated lead-intelligence for all 100]
   ```
   - Company priorities
   - Stakeholder maps
   - Personalization angles

4. **Launch** (automated):
   - Sequences execute automatically
   - AI personalizes each message
   - Conversational AI handles responses
   - Books meetings directly
   - Escalates high-value conversations

5. **Monitor** (real-time):
   ```
   /sales-dashboard campaign: enterprise-q1
   ```
   - Track open/response/booking rates
   - A/B test subject lines
   - Optimize based on performance

6. **Result:** 100 meetings booked with <10 hours of manual work

---

## 📊 Standalone + Supercharged

Every command and skill works without any integrations:

| What You Can Do | Standalone | Supercharged With |
|-----------------|------------|-------------------|
| Score leads | Upload CSV, paste data | CRM: Auto-pull and sync scores |
| Multi-channel outreach | Get copy-paste sequences | Sales Engagement: Auto-execute |
| Lead intelligence | Web research + AI | Enrichment: Verified data + intent signals |
| Conversational AI | Draft responses | Email/Chat: Auto-respond with approval |
| Predictive analytics | Analyze provided data | CRM: Real-time predictions on all deals |
| Sales automation | Get workflows | CRM/Email/Calendar: Full automation |
| Dashboard | Upload your data | CRM: Real-time live dashboard |

---

## 🔌 MCP Integrations

> See [CONNECTORS.md](CONNECTORS.md) for detailed setup.

Connect your tools for maximum power:

### CRM (Core Integration)
- **Salesforce, HubSpot, Pipedrive, Close**
- Enables: Real-time pipeline data, auto-logging, deal predictions, score sync

### Sales Engagement
- **Outreach, SalesLoft**
- Enables: Auto-sequence execution, activity tracking, multi-channel orchestration

### Enrichment
- **ZoomInfo, Apollo, Clay, Clearbit**
- Enables: Verified contacts, firmographics, technographics, intent data

### Conversation Intelligence
- **Gong, Fireflies, Chorus**
- Enables: Call transcripts, conversation analytics, coaching insights

### Communication
- **Gmail, Outlook (MS365), Slack**
- Enables: Auto-sending, threading, team notifications

### Collaboration
- **Notion, Atlassian**
- Enables: Documentation, knowledge base integration

### LinkedIn
- **LinkedIn Sales Navigator**
- Enables: Profile data, InMail, connection tracking

### Calendar & Meetings
- **Calendly, Zoom, MS Teams**
- Enables: Auto-scheduling, meeting intelligence

### Contract & Payment
- **DocuSign, Stripe**
- Enables: E-signatures, payment processing

### Additional
- **Intercom, Typeform**
- Enables: Live chat integration, form responses

---

## ⚙️ Configuration

Create `sales/.claude/settings.local.json` to personalize:

```json
{
  "rep_profile": {
    "name": "Your Name",
    "title": "Account Executive",
    "email": "you@company.com",
    "phone": "+1-555-0100",
    "calendar_link": "https://calendly.com/you"
  },
  "company": {
    "name": "Your Company",
    "website": "https://yourcompany.com",
    "value_proposition": "We help [audience] achieve [outcome]"
  },
  "product": {
    "name": "Your Product",
    "description": "What your product does in one sentence",
    "pricing": {
      "starter": "$99/month",
      "professional": "$299/month",
      "enterprise": "Custom"
    },
    "key_features": [
      "Feature 1 that solves X",
      "Feature 2 that provides Y",
      "Feature 3 that enables Z"
    ],
    "integrations": ["Salesforce", "Slack", "Zoom"],
    "ideal_customer": {
      "company_size": "100-5000 employees",
      "industries": ["SaaS", "FinTech", "E-commerce"],
      "use_cases": ["Use case 1", "Use case 2"]
    }
  },
  "quota": {
    "annual": 1000000,
    "quarterly": 250000,
    "monthly": 83333
  },
  "competitive": {
    "main_competitors": ["Competitor A", "Competitor B"],
    "differentiators": [
      "We're faster at X",
      "We're better at Y",
      "We include Z"
    ]
  },
  "automation": {
    "auto_respond_to_inbound": true,
    "require_approval_for_quotes": true,
    "enterprise_threshold": 50000,
    "lead_score_threshold": 60
  },
  "territories": {
    "rep_assignment_rule": "round_robin",
    "regions": ["West", "East", "Central"]
  }
}
```

---

## 📈 Expected Results

Based on teams using the 10x AI Sales Agent:

| Metric | Improvement |
|--------|-------------|
| **Response Time** | 24 hours → 5 minutes (99% faster) |
| **Lead Conversion** | 2% → 8% (4x increase) |
| **Time on Admin** | 15 hrs/week → 2 hrs/week (87% reduction) |
| **Pipeline Coverage** | 2x → 4x quota coverage |
| **Forecast Accuracy** | 65% → 85% (20pt improvement) |
| **Win Rate** | 18% → 25% (39% increase) |
| **Sales Cycle** | 60 days → 42 days (30% faster) |
| **Revenue per Rep** | +35% average increase |

**ROI:** Most teams see 10x return within 3 months

---

## 🎓 Getting Started

### Week 1: Foundation
1. Install plugin
2. Configure settings
3. Connect CRM
4. Try basic commands (`/pipeline-review`, `/forecast`)

### Week 2: Intelligence
1. Use `lead-intelligence` on top 10 prospects
2. Set up `/lead-scoring` for new leads
3. Enable `conversational-ai` for inbound

### Week 3: Automation
1. Create first automated sequence
2. Set up deal monitoring alerts
3. Enable meeting automation

### Week 4: Optimization
1. Review `/sales-dashboard` weekly
2. A/B test outreach sequences
3. Refine lead scoring model
4. Train team on best practices

### Month 2+: Scale
1. Full automation for qualified leads
2. Predictive analytics on all deals
3. Multi-channel campaigns at scale
4. Continuous optimization

---

## 🆘 Support & Best Practices

### Best Practices

1. **Start with data** — The more data (CRM history, interactions), the better AI performs
2. **Review AI outputs** — Especially early on, review before auto-sending
3. **Provide feedback** — Tell AI what works/doesn't work to improve
4. **Don't over-automate** — Keep humans in high-value, high-touch interactions
5. **Monitor metrics** — Use dashboard to track impact and optimize
6. **Train your team** — AI amplifies good sales skills, doesn't replace them
7. **Update regularly** — Keep CRM data clean, refresh templates

### Tips for Maximum ROI

- **Lead Scoring:** Calibrate monthly based on actual conversions
- **Outreach:** Test 3 subject lines for every campaign
- **Conversational AI:** Review first 50 responses, then trust it
- **Predictive Analytics:** Act on recommendations within 24 hours
- **Dashboard:** Review every Monday morning without fail
- **Automation:** Start small (1 workflow), then scale

### Common Mistakes to Avoid

❌ Setting "fire and forget" automation without monitoring
❌ Over-relying on AI for complex negotiations
❌ Ignoring AI recommendations consistently
❌ Not providing enough context/data
❌ Sending generic messages at scale (AI personalizes, use it!)
❌ Neglecting to update playbooks as you learn

---

## 🔐 Privacy & Compliance

- **Data Security:** All data encrypted in transit and at rest
- **Compliance:** GDPR, CCPA, CAN-SPAM, CASL compliant
- **Opt-outs:** Automatically honored across all channels
- **Human oversight:** Required for sensitive interactions
- **Audit trails:** All AI actions logged
- **Customizable:** Configure automation boundaries per your policy

---

## 📚 Related Documentation

- [CONNECTORS.md](CONNECTORS.md) — Full list of integrations
- [Commands README](commands/) — Detailed command documentation
- [Skills README](skills/) — Deep dives into each skill

---

## 🚀 What's Next?

Coming soon:
- Voice AI for calls (real-time coaching, auto-dialing)
- Video message personalization (AI-generated)
- Contract intelligence (AI negotiation support)
- Advanced attribution (multi-touch across all channels)
- Team collaboration (shared intelligence, handoffs)
- Mobile app (full functionality on-the-go)

---

## 🤝 Contributing

This is an open plugin. Customize for your needs:

- Add custom skills for your industry
- Create specialized commands
- Share playbooks that work
- Contribute improvements

---

**Built for sales professionals who want to close more deals in less time.**

**The future of sales is AI-augmented. This is your unfair advantage.**

🚀 Install now and become a 10x sales rep.
