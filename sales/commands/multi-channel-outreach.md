---
description: Orchestrate multi-channel outreach campaigns — email, LinkedIn, phone, SMS, direct mail with AI-powered sequencing and personalization
argument-hint: "<prospect or campaign details>"
---

# /multi-channel-outreach

> If you see unfamiliar placeholders or need to check which tools are connected, see [CONNECTORS.md](../CONNECTORS.md).

Design and execute sophisticated multi-channel outreach campaigns with AI-powered personalization, optimal timing, and automated follow-ups.

## Usage

```
/multi-channel-outreach
```

Then describe your target, campaign goal, and available channels.

---

## How It Works

```
┌─────────────────────────────────────────────────────────────────┐
│               MULTI-CHANNEL OUTREACH ORCHESTRATION               │
├─────────────────────────────────────────────────────────────────┤
│  STANDALONE (always works)                                       │
│  ✓ Design multi-touch sequence (email, LinkedIn, phone)         │
│  ✓ AI-personalized messages per channel                         │
│  ✓ Optimal timing recommendations                               │
│  ✓ Copy-paste ready content for each touchpoint                 │
│  ✓ Track and iterate based on your feedback                     │
├─────────────────────────────────────────────────────────────────┤
│  SUPERCHARGED (when you connect your tools)                      │
│  + Sales Engagement: Auto-schedule entire sequence (Outreach, SalesLoft) │
│  + Email: Send directly with tracking                           │
│  + LinkedIn: Draft posts and messages with one click            │
│  + CRM: Log all activities automatically                        │
│  + Calendar: Book meetings from responses                       │
│  + Analytics: Track engagement across all channels              │
└─────────────────────────────────────────────────────────────────┘
```

---

## What I Need From You

**1. Target Audience**
Who are you reaching out to?
- "VP of Engineering at Series B SaaS companies"
- "CFOs at mid-market healthcare companies"
- "Upload this CSV of 100 prospects"

**2. Campaign Goal**
What's the objective?
- Book demo meetings
- Generate trial signups
- Schedule discovery calls
- Invitation to event
- Product launch announcement

**3. Value Proposition**
What's your hook?
- Problem you solve
- Unique differentiator
- Case study/social proof
- Special offer/timing

**4. Available Channels**
Which channels can you use?
- Email (most common)
- LinkedIn (connection + InMail)
- Phone/SMS (if you have numbers)
- Direct mail (for high-value targets)
- Video (Loom/personalized)

**5. Constraints**
Any limitations?
- Team capacity
- Budget
- Timeline
- Compliance requirements

---

## Campaign Strategy Output

```markdown
# Multi-Channel Outreach Campaign: [Campaign Name]

**Target:** [Audience description]
**Goal:** [Campaign objective]
**Timeline:** [Duration]
**Expected Results:** [Benchmarks]

---

## Campaign Overview

### Sequence Design

**Total Touchpoints:** [N] over [timeframe]
**Channels Used:** [Email, LinkedIn, Phone, etc.]
**Estimated Time to First Response:** [X days]
**Benchmark Response Rate:** [%] based on similar campaigns

### Channel Mix

| Channel | Touchpoints | Days Active | Purpose |
|---------|-------------|-------------|---------|
| Email | [N] | Days 1, 3, 7, 14, 21 | Primary outreach, content delivery |
| LinkedIn | [N] | Days 2, 10 | Social proof, relationship building |
| Phone | [N] | Days 5, 15 | Direct conversation attempt |
| Video | [N] | Day 8 | Personalized demo preview |

---

## Sequence Timeline

### Day 1: Initial Email Outreach
**Channel:** Email
**Time:** 10:00 AM (recipient timezone)
**Subject:** [Personalized subject line]

```
[Email copy — personalized, value-first, clear CTA]
```

**Goal:** Establish relevance and plant seed
**Expected Open Rate:** 45-55%
**Expected Response Rate:** 2-5%

---

### Day 2: LinkedIn Connection Request
**Channel:** LinkedIn
**Time:** 3:00 PM (workday, high engagement time)

**Connection Note (280 chars):**
```
[Personalized connection request — no pitch]
```

**Goal:** Build parallel touchpoint
**Expected Acceptance Rate:** 30-40%

---

### Day 3: Follow-up Email (Non-responders)
**Channel:** Email
**Time:** 2:00 PM
**Subject:** [Different angle]

```
[Email copy — new approach, add value/resource]
```

**Goal:** Provide value, different hook
**Cumulative Response Rate:** 5-8%

---

### Day 5: Phone Call (High-priority only)
**Channel:** Phone
**Time:** 11:00 AM or 4:00 PM (peak answer times)

**Call Script:**
```
Opening: "Hi [Name], this is [You] from [Company]. Did I catch 
you at a bad time?"

[If yes]: "No problem, when's better — today at [time] or tomorrow?"

[If no]: "Great! I'm calling because [personal hook from research]. 
I'm curious — [question about their priorities]..."

Hook: [Tie to their situation]

Ask: "Worth continuing the conversation?"
```

**Voicemail:**
```
"Hi [Name], [You] from [Company]. I sent you an email about 
[specific value prop]. [One sentence social proof]. 
If relevant, let's talk — my number is [X]. Thanks!"
```

**Goal:** Direct conversation
**Expected Contact Rate:** 15-25%

---

### Day 7: Value-add Email (All)
**Channel:** Email  
**Time:** 9:00 AM
**Subject:** [Resource/insight focused]

```
[Email — share case study, article, insight — no ask, pure value]
```

**Goal:** Stay top of mind, build trust
**Cumulative Response Rate:** 8-12%

---

### Day 8: Personalized Video (High-priority)
**Channel:** Email (video link)
**Time:** 10:00 AM
**Subject:** Made this for you — [Name]

**Email:**
```
Hi [Name],

Made a quick 60-second video walking through [specific use case 
for their company]: [video link]

[One sentence on what they'll see]

Worth a conversation?

[Signature]
```

**Video Script:**
- 0-10 sec: "Hi [Name], [You] here. Made this for [Company]..."
- 10-40 sec: Show your product solving their specific problem
- 40-60 sec: "If this looks relevant, let's chat. [CTA]"

**Goal:** High-effort personalization, stand out
**Expected Response Rate:** 15-20% (high-effort play)

---

### Day 10: LinkedIn Engagement (Connected)
**Channel:** LinkedIn (if they accepted connection)
**Time:** Varies

**Action:**
- Like and comment on their recent post
- Share relevant insight or article
- **Then** send message:

```
[Reference their content/post]

[Soft transition to your value]

[Question, not pitch]
```

**Goal:** Warm up relationship before ask

---

### Day 14: Pattern Interrupt Email
**Channel:** Email
**Time:** 8:00 AM
**Subject:** [Name] — one more try

```
[Name],

I've reached out a few times about [brief value prop].

I'm guessing one of three things:
1. Not relevant right now
2. Wrong timing
3. I haven't explained it clearly

Which is it? (And if #3, I'll fix that!)

[Signature]
```

**Goal:** Re-engage with honesty
**Cumulative Response Rate:** 12-15%

---

### Day 21: Breakup Email
**Channel:** Email
**Time:** 10:00 AM
**Subject:** Last note

```
[Name],

Last note from me — promise!

It seems like [value prop] isn't a priority right now, which is 
totally fine. I'll stop reaching out.

One ask: if timing changes, or if I can be helpful in any way down 
the road, let me know. Always happy to help.

[Resource or article as final value-add]

Best of luck with [their initiative]!

[Signature]

P.S. [Permission-based ask: "Should I check back in Q3?"]
```

**Goal:** Graceful exit, leave door open
**Expected Response Rate:** 5-10% (surprising reengagement)

---

## Personalization Rules

### Email Personalization

**Dynamic Fields:**
- {{First Name}}
- {{Company Name}}
- {{Title}}
- {{Mutual Connection}}
- {{Recent News}} — funding, hiring, launch
- {{Trigger Event}} — why reaching out now
- {{Pain Point}} — based on role/industry
- {{Case Study}} — similar company story

**Example:**
```
Hi {{First Name}},

Saw {{Company Name}} just {{Recent News: raised Series B / launched X}}. 
Congrats!

I'm guessing as {{Title}}, you're probably thinking about {{Pain Point}}.

We helped {{Case Study Company}} (similar {{Industry}}) achieve {{Result}}.

Worth exploring for {{Company Name}}?
```

### Channel-Specific Tone

**Email:** Professional, concise, scannable
**LinkedIn Message:** Casual, conversational, social
**Phone:** Friendly, direct, flexible
**Video:** Energetic, personal, human

---

## Audience Segmentation

Design different sequences by segment:

### High-Value Targets (Enterprise)
- More touchpoints (12+)
- Higher personalization
- Multiple channels (email, LinkedIn, phone, video, direct mail)
- Senior rep assigned
- Executive sponsorship

**Example Sequence:**
Day 1: Email | Day 2: LinkedIn | Day 5: Phone | Day 7: Video | 
Day 10: Direct mail gift | Day 14: Executive intro | Day 21: Breakup

### Mid-Market (Standard)
- 7-10 touchpoints
- Moderate personalization
- Email + LinkedIn + Phone
- Standard rep

### SMB/High-Volume (Efficient)
- 5-7 touchpoints
- Templated with dynamic personalization
- Primarily email + LinkedIn
- Automated sequence

---

## A/B Testing Framework

Test and optimize:

### Subject Lines
- **Version A:** [Personalized + Value]
- **Version B:** [Question-based]
- **Version C:** [Pattern interrupt]

**Track:** Open rates, reply rates

### Email Length
- **Short:** <75 words
- **Medium:** 75-150 words  
- **Long:** 150+ words

**Track:** Response rates by length

### CTA Type
- **Direct:** "Book 15 minutes?"
- **Soft:** "Worth exploring?"
- **Question:** "How are you thinking about [X]?"

**Track:** Conversion rates

### Timing
- **Morning:** 8-10 AM
- **Midday:** 12-2 PM
- **Afternoon:** 4-5 PM

**Track:** Response rates by send time

---

## Tracking & Analytics

### Metrics to Monitor

**Email:**
- Open rate (target: 40-50%)
- Click rate (target: 10-15%)
- Response rate (target: 5-10%)
- Bounce rate (keep <5%)

**LinkedIn:**
- Connection acceptance (target: 30-40%)
- Message response (target: 10-15%)

**Phone:**
- Contact rate (target: 20-30%)
- Conversation rate (target: 10-15%)

**Overall:**
- Meeting booked rate (target: 3-7%)
- Pipeline generated
- Cost per meeting

### Weekly Review

```markdown
## Week [N] Performance

| Metric | This Week | Last Week | Target | Status |
|--------|-----------|-----------|--------|--------|
| Prospects Contacted | [N] | [N] | [N] | ✅/⚠️ |
| Total Touchpoints | [N] | [N] | [N] | ✅/⚠️ |
| Response Rate | [%] | [%] | [%] | ✅/⚠️ |
| Meetings Booked | [N] | [N] | [N] | ✅/⚠️ |

### Top Performers
1. [Email subject line] — [%] response rate
2. [LinkedIn approach] — [%] acceptance
3. [Touchpoint combo] — [%] conversion

### What to Change
- [Insight from data]
- [Adjustment to make]
```

---

## If Connectors Available

**Sales Engagement Platform (Outreach, SalesLoft):**
- Upload entire sequence automatically
- Set triggers and delays
- A/B test within platform
- Track engagement across channels
- Auto-pause on reply

**CRM (Salesforce, HubSpot):**
- Create leads/contacts automatically
- Log all touchpoints
- Update lead status
- Generate pipeline reports

**Email (Gmail, Outlook):**
- Send with tracking
- Auto-log opens/clicks
- Create drafts for review
- Sync calendar for booking

**LinkedIn Sales Navigator:**
- Find prospects by criteria
- Track profile views
- Send InMails
- Monitor job changes

---

## Compliance & Best Practices

### Legal Requirements

**Email:**
- CAN-SPAM compliance (US)
- GDPR compliance (EU)
- CASL compliance (Canada)
- Include unsubscribe link
- Valid physical address
- Accurate from/subject

**Phone:**
- Check DNC registry
- Respect time zones
- Honor opt-outs
- Record consent if required

**Data:**
- Lawful data collection
- Privacy policy
- Opt-in where required
- Right to deletion

### Deliverability Best Practices

1. **Warm Up Domain** — New domain? Start slow
2. **Clean Lists** — Verify emails before sending
3. **Engagement-Based** — Stop if no engagement
4. **Personalize** — Avoid spam triggers
5. **Authentication** — SPF, DKIM, DMARC configured

---

## Campaign Templates

### Template 1: New Product Launch
- **Goal:** Generate awareness + demos
- **Channels:** Email (primary) + LinkedIn
- **Duration:** 14 days, 6 touches
- **Hook:** "Just launched [product], built specifically for [role]"

### Template 2: Event Invitation
- **Goal:** Drive registrations
- **Channels:** Email + LinkedIn + Retargeting
- **Duration:** 21 days pre-event
- **Hook:** "Exclusive invite: [Event] with [Speaker/Company]"

### Template 3: Re-engagement (Cold)
- **Goal:** Revive old leads
- **Channels:** Email + LinkedIn
- **Duration:** 10 days, 4 touches
- **Hook:** "It's been a while — here's what's new"

### Template 4: Account-Based (Enterprise)
- **Goal:** Land enterprise account
- **Channels:** All (Email, LinkedIn, Phone, Video, Direct Mail)
- **Duration:** 45 days, 15+ touches
- **Hook:** Hyper-personalized, multi-stakeholder

---

## Tips for Success

1. **Research First** — 5 minutes of research = 10x better response
2. **One Clear CTA** — Don't give multiple options
3. **Mobile-Friendly** — 60%+ read on mobile
4. **Test Everything** — Don't assume, measure
5. **Respond Fast** — Reply within 5 minutes when possible
6. **Be Human** — Perfect grammar < authentic connection
7. **Know When to Stop** — Respect silence after 7-10 touches

---

## Related Commands

- `/lead-scoring` — Prioritize who to contact first
- `/sales-dashboard` — Track campaign performance
- `/conversational-ai` — Handle inbound responses
- `/draft-outreach` — Generate single messages
