---
name: sales-automation
description: Intelligent sales process automation — auto-sequences, smart follow-ups, CRM updates, meeting prep, deal alerts, activity logging. Trigger with "automate [process]", "set up automation for [task]", "create workflow", "auto-follow-up on [deals]".
---

# Sales Automation

Automate repetitive sales tasks while maintaining personalization and knowing when human judgment is needed. Let AI handle the routine so you focus on high-value activities.

## How It Works

```
┌─────────────────────────────────────────────────────────────────┐
│                     SALES AUTOMATION                             │
├─────────────────────────────────────────────────────────────────┤
│  STANDALONE (always works)                                       │
│  ✓ Design automation workflows (what to do when)                │
│  ✓ Generate sequences and templates                            │
│  ✓ Create reminder systems                                      │
│  ✓ Define triggers and actions                                 │
│  ✓ Build decision trees for automation                         │
├─────────────────────────────────────────────────────────────────┤
│  SUPERCHARGED (when you connect your tools)                      │
│  + CRM: Auto-update fields, create tasks, log activities       │
│  + Email: Auto-send sequences with personalization             │
│  + Calendar: Auto-schedule follow-ups and reminders            │
│  + Sales Engagement: Full sequence automation                  │
│  + Alerts: Real-time notifications for important events        │
└─────────────────────────────────────────────────────────────────┘
```

---

## Automation Workflows Available

### 1. Lead Response Automation

**Trigger:** New inbound lead
**Automation:**
1. Qualify lead using AI (BANT + fit scoring)
2. If qualified: Send personalized email + book meeting link
3. If not qualified: Route to nurture sequence or disqualify
4. Log in CRM with qualification notes
5. Assign to appropriate rep based on territory/size
6. Set follow-up task if no response in 24 hours

---

### 2. Follow-Up Sequences

**Trigger:** Meeting completed / Demo delivered / Proposal sent
**Automation:**
1. Send recap email within 1 hour (AI-generated from notes)
2. Day 2: Check-in if no response
3. Day 5: Share relevant case study
4. Day 7: Call attempt + voicemail
5. Day 10: Send alternative approach/offer
6. Day 14: Final follow-up (breakup email)
7. Auto-log all activities to CRM
8. Pause sequence if prospect responds

---

### 3. Deal Alerts & Monitoring

**Triggers & Actions:**

**Trigger:** Deal stage changes
→ **Action:** Send recap + next steps email, update CRM, notify team

**Trigger:** No activity on deal in 7 days
→ **Action:** Alert rep, suggest re-engagement email, create follow-up task

**Trigger:** Deal stuck in stage >30 days
→ **Action:** Alert manager, run risk assessment, suggest intervention

**Trigger:** Contact goes dark (no email open/response in 2 weeks)
→ **Action:** Try alternative channel (LinkedIn, phone), escalate to manager

**Trigger:** Deal past expected close date
→ **Action:** Update forecast, alert team, suggest timeline conversation

**Trigger:** Competitor mentioned in email/call
→ **Action:** Alert rep, send competitive battle card, log competitive intel

**Trigger:** Buying signal detected (budget approved, timeline confirmed, etc.)
→ **Action:** Alert rep immediately, suggest accelerating process, create urgency tasks

---

### 4. Meeting Automation

**Before Meeting (24 hours):**
1. Run account research (company intel, stakeholder backgrounds)
2. Pull recent activities from CRM
3. Generate meeting agenda
4. Send prep questions to prospect
5. Create custom demo based on their use case
6. Reminder to rep with prep materials

**After Meeting (Immediately):**
1. Prompt for meeting notes
2. Generate summary from notes/transcript
3. Extract action items with owners
4. Draft follow-up email
5. Create CRM tasks for action items
6. Update deal stage if appropriate
7. Schedule next meeting if agreed

---

### 5. Pipeline Hygiene Automation

**Daily:**
- Flag deals with missing required fields
- Identify deals past close date → Create update tasks
- Find deals with no activity in 7+ days → Alert rep
- Update deal scores based on activity

**Weekly:**
- Generate pipeline health report
- Forecast accuracy check
- Activity vs. target comparison
- Risk deal identification

**Monthly:**
- Win/loss analysis
- Sales cycle analysis
- Conversion rate trends
- Rep performance review prep

---

### 6. CRM Enrichment & Maintenance

**Trigger:** New contact/company added
**Automation:**
1. Enrich with firmographic data (size, industry, location)
2. Find verified email/phone if missing
3. Identify decision makers at company
4. Add to appropriate CRM lists/segments
5. Check for duplicate records → Merge if found
6. Assign to territory rep
7. Calculate lead score

**Ongoing:**
- Update job titles from LinkedIn
- Track company news and add as notes
- Monitor for job changes (champions leaving)
- Update tech stack data
- Refresh contact info quarterly

---

### 7. Smart Email Routing

**Trigger:** Inbound email to sales@
**Automation:**
1. AI analyzes email content
2. Determines intent (new lead / existing customer / support issue)
3. Routes to appropriate person/team
4. Creates record in CRM if new lead
5. Suggests response template
6. Sets SLA timer for response

---

### 8. Contract & Close Automation

**Trigger:** Deal moves to "Negotiation" stage
**Automation:**
1. Generate contract from template
2. Pre-fill with deal details
3. Send for internal approval
4. Route to customer via DocuSign
5. Track signature status
6. Alert when fully executed
7. Trigger customer onboarding workflow
8. Update revenue forecast
9. Create renewal opportunity

---

## Automation Workflows by Scenario

### New Lead → Qualified Opportunity

```
[New Lead Arrives]
   ↓
[AI Qualification]
   ├─ Not Qualified → [Nurture Sequence] or [Disqualify]
   ├─ Qualified → [Continue Below]
   ↓
[Enrich Data: company info, contact details]
   ↓
[Calculate Lead Score]
   ↓
[Assign to Rep] (based on territory, size, or round-robin)
   ↓
[Send Personalized Email #1] (within 5 min)
   ├─ Introduce yourself
   ├─ Acknowledge their inquiry
   ├─ Ask qualifying questions
   ├─ Include calendar link
   ↓
[Wait 24 hours]
   ├─ Response → [Book Meeting] → [Meeting Prep Automation]
   ├─ No Response → [Send Follow-up Email #2]
   ↓
[Wait 48 hours]
   ├─ Response → [Book Meeting]
   ├─ No Response → [Phone Call Attempt]
   ↓
[Wait 72 hours]
   ├─ Response → [Book Meeting]
   ├─ No Response → [Add to Long-term Nurture]
```

---

### Meeting → Closed Deal

```
[Meeting Booked]
   ↓
[Pre-Meeting (24hr before)]
   ├─ Run account research
   ├─ Prepare custom agenda
   ├─ Send prep questions to prospect
   ├─ Prep materials for rep
   ↓
[Meeting Occurs]
   ↓
[Post-Meeting (immediate)]
   ├─ Capture notes/transcript
   ├─ AI generates summary
   ├─ Extract action items
   ├─ Draft follow-up email (send within 1 hour)
   ├─ Create CRM tasks
   ├─ Update deal stage
   ├─ Book next meeting if applicable
   ↓
[Deal Progression Monitoring]
   ├─ Daily: Check for activity
   ├─ 7 days no activity → Alert rep
   ├─ Stage too long → Risk assessment
   ├─ Competitor mentioned → Send battle card
   ↓
[Proposal Stage]
   ├─ Generate custom proposal
   ├─ Include ROI calculator
   ├─ Send via email with tracking
   ├─ Follow up if not opened in 3 days
   ├─ Call if not responded in 5 days
   ↓
[Negotiation Stage]
   ├─ Generate contract
   ├─ Handle objections (AI suggested responses)
   ├─ Escalate to manager if needed
   ↓
[Closing Stage]
   ├─ Send contract via DocuSign
   ├─ Track signature status
   ├─ Remind if not signed in 3 days
   ├─ Alert when fully executed
   ↓
[Closed Won]
   ├─ Update CRM
   ├─ Notify team (Slack)
   ├─ Trigger onboarding
   ├─ Create renewal opportunity
   ├─ Request referral
```

---

### Deal at Risk → Recovery

```
[Risk Detected]
   ├─ No activity in 7+ days
   ├─ Deal stuck in stage >30 days
   ├─ Passed expected close date
   ├─ Negative sentiment in communication
   ├─ Champion left company
   ↓
[Alert Rep + Manager]
   ↓
[AI Risk Assessment]
   ├─ Identify root cause
   ├─ Suggest recovery tactics
   ├─ Generate re-engagement templates
   ↓
[Recovery Actions]
   ├─ Multi-channel outreach (email + LinkedIn + phone)
   ├─ Offer value-add (new info, resource, executive call)
   ├─ Escalate to senior rep if no response
   ├─ Consider offering concession
   ↓
[Monitor Recovery]
   ├─ Track engagement
   ├─ Update risk score
   ├─ If recovered → Resume normal flow
   ├─ If still at risk → Manager intervention
   ├─ If unrecoverable → Move to closed-lost, capture learnings
```

---

## Automation Configuration

### Set Up Automation Rules

Tell me what to automate:

```json
{
  "automation_name": "Inbound Lead Response",
  "trigger": {
    "event": "new_lead_created",
    "conditions": {
      "source": "website_form",
      "lead_score": ">= 50"
    }
  },
  "actions": [
    {
      "step": 1,
      "action": "enrich_data",
      "provider": "clearbit"
    },
    {
      "step": 2,
      "action": "send_email",
      "template": "inbound_response_v2",
      "personalization": ["first_name", "company", "pain_point"],
      "delay": "5_minutes"
    },
    {
      "step": 3,
      "action": "create_task",
      "assigned_to": "territory_rep",
      "due_date": "tomorrow",
      "task": "Follow up if no response"
    },
    {
      "step": 4,
      "action": "if_condition",
      "condition": "no_email_response",
      "wait": "24_hours",
      "then": {
        "action": "send_followup_email",
        "template": "followup_1"
      }
    }
  ],
  "exit_conditions": [
    "meeting_booked",
    "prospect_opts_out",
    "deal_created"
  ]
}
```

---

### Email Automation Templates

**Auto-generated, personalized per recipient:**

#### Template: Inbound Lead Response
```
Subject: Re: [their inquiry subject]

Hi {{FirstName}},

Thanks for reaching out about {{PainPoint/Topic}}!

[One sentence acknowledging their specific situation based on form submission]

[Brief answer to their question]

I'd love to understand your situation better. A few quick questions:

1. [Qualifying question 1 based on their industry]
2. [Qualifying question 2 about timeline]
3. [Qualifying question 3 about team size]

Or if you prefer, here's my calendar to chat live: {{CalendarLink}}

Best,
{{YourName}}

[Auto-inserted signature]
```

#### Template: No-Response Follow-up
```
Subject: Following up — {{TheirCompany}}

Hi {{FirstName}},

Just wanted to bump this up in your inbox.

[One sentence restating value prop relevant to them]

Still interested in exploring? If timing isn't right, no worries — 
happy to check back in {{SuggestedFutureDate}}.

{{YourName}}
```

#### Template: Meeting Reminder (Auto-sent 24hrs before)
```
Subject: Tomorrow: {{MeetingTopic}}

Hi {{FirstName}},

Looking forward to our call tomorrow at {{MeetingTime}}.

I'll plan to cover:
- [Agenda item 1]
- [Agenda item 2]
- [Time for your questions]

Anything specific you'd like me to prepare?

{{YourName}}
```

#### Template: Post-Meeting Follow-up (Auto-sent within 1 hour)
```
Subject: Great chatting with {{FirstName}} — next steps

Hi {{FirstName}},

Really enjoyed our conversation! Here's a quick recap:

What we discussed:
- [Key point 1]
- [Key point 2]

Next steps:
- [Action item for you] by [Date]
- [Action item for them] by [Date]

[Resource or link we mentioned]

Let's reconnect [agreed next step]. I'll send a calendar invite.

{{YourName}}
```

---

## Smart Triggers & Conditions

### Activity-Based Triggers

**High Intent Signals:**
- Visited pricing page 3+ times → Send pricing info + offer call
- Downloaded multiple resources → Book demo
- Watched full product video → Send use case + call to action
- Started free trial → Send onboarding email sequence
- Replied to email → Pause automation, alert rep

**Low Intent / Risk Signals:**
- Email bounced → Find alternative contact
- Unsubscribed → Remove from email sequences (but keep in CRM)
- No email opens in 3 attempts → Try different channel (LinkedIn)
- Call went to voicemail 3x → Send "hard to reach you" email
- Meeting canceled → Send reschedule link + ask if still interested

---

### Time-Based Triggers

**Scheduled Actions:**
- Every Monday 9am: Generate weekly pipeline report
- Every morning: Send daily briefing to reps (meetings, tasks, alerts)
- 24 hours before meeting: Send prep to rep + reminder to prospect
- 1 hour after meeting: Prompt for notes
- End of month: Generate forecast report
- End of quarter: Win/loss analysis

**Delayed Actions:**
- 5 minutes after lead captured: Send first email
- 24 hours after email: Send follow-up if no response
- 3 days after proposal: Check-in call
- 7 days after demo: Ask for decision
- 14 days no activity: Re-engagement sequence

---

### Data Change Triggers

**Deal Stage Changes:**
- → Discovery: Send research report, schedule discovery call
- → Demo: Prepare custom demo, send calendar invite
- → Proposal: Generate proposal, send ROI calculator
- → Negotiation: Alert manager, prepare contract
- → Closed Won: Onboarding kickoff, thank you message, ask for referral
- → Closed Lost: Survey for feedback, add to long-term nurture

**Contact Updates:**
- Job title changed → Update in CRM, re-assess authority
- Left company → Mark as inactive, find replacement contact
- Replied to email → Mark as engaged, update lead score
- Opened email 5+ times → High interest signal, prioritize

---

## Automation Analytics

Track automation effectiveness:

```markdown
## Automation Performance Report

### Email Sequences

| Sequence | Sent | Opened | Replied | Booked | Conversion |
|----------|------|--------|---------|--------|------------|
| Inbound Response | [N] | [%] | [%] | [N] | [%] |
| Post-Demo Follow-up | [N] | [%] | [%] | [N] | [%] |
| Re-engagement | [N] | [%] | [%] | [N] | [%] |

**Top Performing:** [Sequence] — [%] conversion
**Needs Improvement:** [Sequence] — [%] conversion

### Automated Tasks Completion

| Task Type | Created | Completed | On Time | Avg Time |
|-----------|---------|-----------|---------|----------|
| Follow-up calls | [N] | [N] | [%] | [X days] |
| Proposal reviews | [N] | [N] | [%] | [X days] |
| Meeting preps | [N] | [N] | [%] | [X days] |

### Time Saved

| Activity | Manual Time | Automated Time | Saved/Week |
|----------|-------------|----------------|------------|
| Lead qualification | [X hrs] | [Y hrs] | [Z hrs] |
| Email follow-ups | [X hrs] | [Y hrs] | [Z hrs] |
| CRM data entry | [X hrs] | [Y hrs] | [Z hrs] |
| Meeting prep | [X hrs] | [Y hrs] | [Z hrs] |

**Total Time Saved:** [X] hours/week = [Y] hours/year

### ROI Calculation

- Time saved: [X] hours/year
- Cost per rep hour: $[Y]
- Annual savings: $[Z]
- Automation cost: $[A]
- **Net Benefit:** $[Z - A]
- **ROI:** [%]
```

---

## Human-in-the-Loop Safeguards

### When to Stop Automation & Alert Human

**Always require human approval:**
- Sending pricing quotes >$X
- Making discount offers
- Committing to custom features
- Handling angry/upset customers
- Complex negotiations
- Legal/contract issues

**Alert human immediately:**
- High-value deal (>$X threshold)
- Enterprise prospect (Fortune 500, etc.)
- Negative sentiment detected
- Competitor mentioned
- Customer requests to speak to person
- Unusual request or situation

**Escalation Workflow:**
```
[Automation Detects Issue]
   ↓
[Pause Automation]
   ↓
[Alert Rep via Slack/Email/SMS]
   ↓
[Provide Context & Suggested Actions]
   ↓
[Wait for Human Decision]
   ├─ Continue Automation → Resume
   ├─ Take Over → Stop automation, human handles
   ├─ Modify → Adjust automation, then resume
```

---

## Compliance & Best Practices

### Email Automation Compliance

- **CAN-SPAM (US):** Unsubscribe link, valid sender, accurate subject
- **GDPR (EU):** Opt-in consent, right to be forgotten, data processing agreement
- **CASL (Canada):** Express consent, identification, unsubscribe

**Automation respects:**
- Unsubscribe requests (immediate)
- DND lists
- Opt-out preferences
- Privacy settings

### Rate Limiting & Throttling

**Prevent spam flags:**
- Max emails per recipient: 1 per day
- Max new outreach per day: [N] (based on domain reputation)
- Gradual ramp-up for new domains
- Monitor bounce rates (pause if >5%)
- Track spam complaints (pause if any)

---

## Automation Recipes

### Recipe 1: "Speed to Lead" (5-Minute Response)

**Goal:** Respond to inbound leads within 5 minutes (research shows 10x conversion vs. 1-hour response)

**Setup:**
1. Trigger: New lead from website/form
2. Enrich: Pull company info (Clearbit/ZoomInfo)
3. Qualify: AI scores lead (0-100)
4. If score >50:
   - Personalized email within 5 min
   - SMS if phone provided
   - Assign to territory rep
   - Create task: "Call within 1 hour"
5. If score <50:
   - Add to nurture sequence
   - Email with self-service resources

**Expected Results:** 3-5x increase in conversion rate

---

### Recipe 2: "No Deal Left Behind" (Pipeline Hygiene)

**Goal:** Ensure no deals go stale or fall through cracks

**Setup:**
1. Daily scan for deals with:
   - No activity in 7+ days
   - Stuck in stage >30 days
   - Past expected close date
2. For each:
   - Alert rep with suggested actions
   - Auto-create follow-up task
   - If no action in 48 hours → Alert manager
3. Weekly digest of all at-risk deals

**Expected Results:** 15-20% reduction in stalled deals

---

### Recipe 3: "Always Be Following Up" (Automatic Follow-ups)

**Goal:** Never forget to follow up

**Setup:**
1. After any interaction (email, call, meeting):
   - Log activity in CRM
   - Set reminder based on next step
   - If no next step defined → Default 3-day follow-up
2. When reminder triggers:
   - AI drafts context-aware follow-up email
   - Sends to rep for approval (or auto-sends if configured)
3. If no response:
   - Try different channel after 48 hours
   - Escalate after 7 days

**Expected Results:** 30-40% increase in response rates

---

### Recipe 4: "Meeting Machine" (Maximize Meeting Show Rate)

**Goal:** Reduce no-shows, maximize meeting productivity

**Setup:**
1. **When meeting booked:**
   - Send immediate confirmation
   - Add to rep calendar with prep time blocked before
   - Run account research
2. **24 hours before:**
   - Send reminder to prospect with agenda
   - Send prep materials to rep
   - Generate custom demo plan
3. **1 hour before:**
   - Final reminder to both parties
   - Check for conflicts
4. **If prospect cancels:**
   - Auto-offer reschedule link
   - Alert rep
5. **After meeting:**
   - Prompt for notes immediately
   - Generate and send follow-up within 1 hour

**Expected Results:** 25-30% reduction in no-shows, better meeting outcomes

---

## Getting Started with Automation

### Step 1: Start Small

Pick one repetitive task:
- Lead response
- Meeting follow-ups
- Weekly pipeline review

### Step 2: Define the Workflow

Map out:
- Trigger: What starts the automation?
- Actions: What should happen?
- Conditions: When should it branch?
- Exit: When does it stop?

### Step 3: Test & Refine

- Run on small segment first
- Monitor results
- Adjust based on performance
- Gradually roll out

### Step 4: Measure Impact

Track:
- Time saved
- Conversion rate changes
- Response times
- Rep satisfaction

### Step 5: Scale & Optimize

- Apply to more processes
- A/B test variations
- Continuously improve

---

## Tips for Effective Automation

1. **Personalize at Scale** — Use AI to customize each message
2. **Keep Human Touch** — Don't over-automate high-value interactions
3. **Monitor Closely** — Especially early on
4. **Respect Preferences** — Honor unsubscribes and opt-outs
5. **Test Everything** — A/B test automated sequences
6. **Update Regularly** — Refresh templates, adjust triggers
7. **Get Feedback** — Ask reps and prospects what works

---

## Related Skills & Commands

- **conversational-ai** — Handle conversations automatically
- **multi-channel-outreach** — Execute across channels
- **lead-scoring** — Automate prioritization
- **predictive-analytics** — Trigger actions based on predictions
- **sales-dashboard** — Monitor automation performance
