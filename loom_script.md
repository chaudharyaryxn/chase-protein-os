# Loom Script — Chase Protein 30-Day Growth OS
## 5-Minute Walkthrough

**[SCREEN: Portfolio website open. Cursor visible.]**

---

**[0:00–0:20] HOOK**

"Hey — I'm Aryan. I'm a Strategy and Growth operator, and this is a sample of how I think and execute.

What you're looking at is a complete 30-day Founder's Office operating system I built for Chase Protein — a D2C protein brand in India doing around ₹10 crore ARR.

The founder's brief, hypothetically, was simple: 'Build our next 30 days of growth.'

This is what I built."

---

**[0:20–0:50] THE DIAGNOSIS**

**[SCREEN: Scroll to the executive memo section]**

"The first thing I do when I join any company is stop moving and start listening. So Week 1 was all diagnosis.

I pulled the funnel data. I ran 15 customer interviews. And what I found was that Chase Protein had a great product but a broken post-purchase experience.

The D30 retention rate was 35%. Time to second purchase: 47 days. The brand was paying ₹680 to acquire a customer and then doing almost nothing to make them come back.

The customers told me three things in every interview: I forget to reorder. I didn't know there was a subscription option. There's no easy way to refer a friend.

That's not a marketing problem. That's a CX problem."

---

**[0:50–2:00] THE EXPERIMENTS**

**[SCREEN: Scroll to experiments table]**

"In Week 2, I launched 6 experiments based on what the diagnosis told me. I'm going to highlight three.

The first — the WhatsApp Day-20 replenishment. Just one message: 'Hey, your protein might be running low — want another?' That's it. 22% reply rate. 34% of those people ordered within 48 hours. Compare that to 3.4% on email. Platform matters.

The second — moving the subscription CTA from the footer to a full post-purchase screen. Click-through went from 0.4% to 3.1% in 48 hours. 93% of first-time buyers had never seen the subscription offer. It wasn't a conversion problem — it was a discovery problem.

The third — creator briefs. Instead of 'try our product and make a video,' I briefed creators to show their 30-day results. Engagement rate went from 1.4% to 3.8%. People trust transformation, not features."

**[SCREEN: Scroll to the ICE scoring table]**

"Every experiment is ICE-scored — Impact, Confidence, Ease. This forces prioritisation before we build anything. The WhatsApp replenishment scored 8.1, highest of the 20 experiments. That's why it went first."

---

**[2:00–2:45] AI WORKFLOWS**

**[SCREEN: Scroll to AI workflows section]**

"Now, the thing I'm proudest of here is how I used AI — not to do the job, but to compress the feedback loop.

Customer interviews to synthesised themes: used to take me 2 hours. Now it takes 10 minutes with Claude.

Competitor monitoring: every Monday, Perplexity pulls the week's news, Claude summarises it into 5 bullets, I send the founder a 2-minute briefing.

Creator briefs: I paste a creator's top 5 posts into Claude with a specific prompt, and I get a personalised brief in under a minute. That used to take 20 minutes of manual research.

The full prompt library is in the GitHub repo — everything I used, ready to reuse."

---

**[2:45–3:30] THE DASHBOARD**

**[SCREEN: Scroll to dashboard section]**

"The dashboard has one job: to show the team, every Monday, whether the North Star is moving.

The North Star metric I chose was revenue per customer per 90 days. Currently ₹2,240, up from ₹1,840. Target for Month 2: ₹2,600.

I track 5 core metrics and about 20 supporting ones. The 5 I act on daily: CAC, subscription rate, D30 retention, WhatsApp reply rate, and time to second order. Everything else is context.

The dashboard is in Notion and auto-refreshes from Shopify, Klaviyo, and WATI every Monday morning."

---

**[3:30–4:15] THE SYSTEMS**

**[SCREEN: Scroll to SOPs section]**

"Week 4 was all about making everything repeatable.

I wrote 10 SOPs — weekly review, customer interview, experiment process, creator partnership, WhatsApp broadcast. Each one is a template you can hand to anyone.

The three things that now run without me: WhatsApp replenishment sequences triggered by purchase data, creator affiliate tracking on Refersion, and the subscription funnel in Klaviyo.

If it requires me to manually trigger it, it's not a system. That's the test I apply to everything I build."

---

**[4:15–4:45] RESULTS**

**[SCREEN: Scroll to results section]**

"After 30 days:

D30 retention went from 35% to 44%. Time to second order went from 47 days to 31. Subscription rate from 4% to 6.8%. WhatsApp reply rate from 8% to 26%. CAC down 12%.

18 experiments ran. 11 showed positive signal. 5 scaled.

The revenue per customer per 90 days moved from ₹1,840 to ₹2,240. That's the number that matters."

---

**[4:45–5:00] CTA**

"Everything you've seen — the 20 experiments, the dashboards, the SOPs, the AI prompts, the full Notion operating system — is on GitHub.

I built this as a sample of how I think. If you're hiring for Founder's Office, Growth, Chief of Staff, or Strategy roles, I'd love to talk.

Link in the description. DM me on LinkedIn."

**[END SCREEN: Portfolio website with contact CTA visible]**

---

*Tips for recording:*
- *Keep cursor movement deliberate — hover over what you're talking about*
- *30-second run through before recording to warm up voice*
- *Don't record at end of day — energy shows*
- *Export at 1080p, add captions in Descript before publishing*

---

# Notion Workspace Template — Chase Protein Growth OS

*Copy this structure into Notion. Each section below maps to a Notion page or database.*

---

## 🏠 Home

**Cover image idea:** Dark, clean background with "Chase Protein — 30-Day Growth OS" in large sans-serif. Minimal, confident.

**Emoji:** 🏃

### Quick Links
- [[📊 Growth Dashboard]]
- [[🧪 Experiment Tracker]]
- [[📋 Weekly Review]]
- [[👥 Customer Insights]]
- [[📱 Creator CRM]]
- [[📁 SOPs]]
- [[💡 Knowledge Base]]

---

## 📊 Growth Dashboard

**Type:** Linked database from Metrics table

**Properties:**
- Metric name
- Category (Acquisition / Retention / Revenue / Referral)
- Current value
- Target
- Week-over-week delta
- Owner
- Last updated

**Views:**
- By category (default)
- Off-target only (filter: current < 85% of target)
- Weekly trend (chart)

---

## 🧪 Experiment Tracker

**Properties:**
- Experiment name
- Status: Planned / Running / Analysing / Scaled / Killed
- ICE score
- Start date
- End date
- Hypothesis
- Success metric
- Result
- Decision
- Learning

**Views:**
- Kanban by status
- Table by ICE score
- Archive (killed experiments)

---

## 📋 Weekly Review Template

*New page every Monday. Use this template:*

```
# Week [X] Growth Review — [Date]

## 📈 North Star
Rev/customer/90d: ₹[X] | Target: ₹2,600 | [↑/↓ vs. last week]

## What moved
| Metric | Last week | This week | Delta | Why |
|---|---|---|---|---|
| | | | | |

## Experiments: status
| Name | Status | Signal |
|---|---|---|
| | | |

## This week's priorities
1. 
2. 
3. 

## Founder asks
- 

## Notes
```

---

## 👥 Customer Insights

**Properties:**
- Customer ID
- Segment (1x / 2–4x / 5x+)
- Interview date
- Key job to be done
- Top friction
- Best verbatim
- Tags

---

## 📱 Creator CRM

**Properties:**
- Creator handle
- Platform (IG / YT)
- Followers
- Engagement rate
- Status: Outreach / Negotiating / Active / Completed
- Brief sent
- Content published
- Revenue attributed
- ROAS

---

## 📁 SOPs

**Sub-pages (each SOP is its own page):**
- [[SOP-01: Weekly Review]]
- [[SOP-02: Customer Interview]]
- [[SOP-03: Growth Experiment]]
- [[SOP-04: Creator Partnership]]
- [[SOP-05: Content Creation]]
- [[SOP-06: Competitor Tracking]]
- [[SOP-07: Founder Reporting]]

---

## 💡 Knowledge Base

**Properties:**
- Title
- Category (Platform / Vendor / Learning / Research)
- Date added
- Tags

*Everything that takes more than 30 minutes to figure out, documented here.*

---

## 📅 Content Calendar

**Properties:**
- Content title
- Channel (Email / WhatsApp / Instagram / Blog)
- Status: Draft / Review / Scheduled / Published
- Publish date
- Owner
- Performance (filled after publication)

---

*To use: Create a new Notion workspace, paste each section as a page. Connect Shopify and Klaviyo via Notion's API or Zapier for auto-updating metrics.*
