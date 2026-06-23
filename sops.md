# SOP Repository — Chase Protein

**Format:** Each SOP is a reusable template. Copy, fill in the brackets, and execute.  
**Owner:** Growth  
**Last updated:** Week 4, Day 30

---

## SOP Index

1. Weekly growth review
2. Customer interview
3. Growth experiment
4. Creator partnership
5. Content creation
6. Competitor tracking
7. Reporting to founder
8. Meeting notes
9. Knowledge management
10. WhatsApp broadcast

---

## SOP-01: Weekly Growth Review

**Trigger:** Every Monday, 8am  
**Time required:** 45 minutes  
**Owner:** Growth  
**Output:** #growth Slack update + Notion dashboard refresh

### Steps

1. **Open Notion dashboard** — should auto-refresh from Shopify/Klaviyo integrations. If not, manually pull data from each platform.

2. **Flag anomalies** — any metric more than 15% off target gets a ❗ in the dashboard. List the flagged metrics with a one-line hypothesis for why.

3. **Write the weekly update** — 5-section format:
   - North Star this week
   - Top 3 metrics that moved (and why)
   - Experiments: status update
   - This week's priorities (max 3)
   - Blockers that need founder input

4. **Update experiment tracker** — close out any experiments that have reached statistical significance. Move winners to "scale" column, losers to "archive."

5. **Post in #growth by 10am** — include the 5-section update + link to full Notion page.

### Template

```
📊 Week X Growth Update — [Date]

🎯 North Star: Rev/customer/90d = ₹X (Target: ₹2,600)

📈 What moved:
• [Metric]: X → Y ([%] WoW) — driven by [experiment/change]
• [Metric]: X → Y ([%] WoW)
• [Metric]: X → Y ([%] WoW)

🧪 Experiments:
• EXP-01 WA replenishment: 26% reply rate, converting well. Scaling.
• EXP-06 Post-purchase quiz: 38% completion. Need copy improvement.

⚡ This week:
1. [Priority 1]
2. [Priority 2]
3. [Priority 3]

🚧 Needs founder: [anything needing approval or unblocking]
```

---

## SOP-02: Customer Interview

**Trigger:** 2 per week during diagnosis phase; 1 per week ongoing  
**Time required:** 30 minutes (20-min call + 10-min notes)  
**Owner:** Growth  
**Output:** Notion entry in Customer Insights database

### Steps

1. **Select interview target** — alternate between:
   - 1x buyer: understand why they didn't come back
   - 3x+ buyer: understand what drives loyalty

2. **Send invite** — template:
   ```
   Hey [name],
   
   I'm on the Chase Protein team — would love to hear about your experience.
   
   15 minutes on [date] at [time]? You'll get a ₹200 gift card just for your time.
   
   [Calendly link]
   ```

3. **Run the call** — JTBD framework:
   - "Walk me through what made you buy Chase Protein the first time."
   - "What were you hoping it would do for you?"
   - "When do you think about reordering?" 
   - "What would have made you come back faster?"
   - "Is there anything you wish the brand did differently?"

4. **Paste transcript into Claude** — prompt:
   ```
   This is a customer interview transcript. Extract:
   1. Top 3 jobs to be done
   2. Top 3 friction points
   3. Most notable verbatim quote
   4. Emotional state when they made the purchase decision
   5. What they'd tell a friend about the brand
   ```

5. **Add to Notion database** — fields: customer type, interview date, key insights, top verbatim, tags (friction/loyalty/discovery)

---

## SOP-03: Growth Experiment

**Trigger:** When a new experiment is approved  
**Time required:** Varies (30 min to 1 week depending on experiment)  
**Owner:** Growth  
**Output:** Experiment card in Notion with hypothesis, results, and decision

### Steps

1. **Write the hypothesis**:
   ```
   If we [change X], then [metric Y] will [increase/decrease] by [Z%]
   because [mechanism/reason].
   ```

2. **Define success criteria before starting** — what result will make you confident to scale? What result will make you kill it? Set the threshold, don't move it after.

3. **Calculate minimum sample size** — use a stats calculator:
   - Baseline conversion rate
   - Minimum detectable effect (usually 15–20%)
   - Target statistical significance: 95%
   
4. **Build the variant** — use Cursor for any code, Claude for copy, Canva for creative.

5. **Launch and record start date** — add to experiment tracker.

6. **Do not peek for at least 5 days** — resisting the urge to check early is the most important part.

7. **Analyse at end of minimum runtime**:
   - If statistically significant and positive → scale
   - If statistically significant and negative → document learning and archive
   - If not statistically significant → run longer or kill

8. **Document the result** — format:
   ```
   Experiment: [Name]
   Hypothesis: [Original hypothesis]
   Result: [What happened]
   Significance: [p-value or confidence level]
   Decision: [Scale / Kill / Run longer]
   Learning: [What this tells us about the customer]
   ```

---

## SOP-04: Creator Partnership

**Trigger:** When initiating a new creator relationship  
**Time required:** 2 hours discovery + 30 min brief  
**Owner:** Growth  
**Output:** Brief sent, tracking link set up, content published

### Steps

1. **Find creator**:
   - Search: Instagram #IndianFitness, #GymIndia, #IndianBodybuilding
   - Filter: 50K–500K followers, engagement rate >3.5%, last post <7 days
   - Check: Audience demographics (60%+ Indian, 60%+ male for core product)

2. **Calculate engagement rate**: (avg. likes + comments) / followers × 100

3. **Generate brief with Claude** — prompt:
   ```
   I'm briefing a fitness creator for Chase Protein. The creator's handle is [X].
   Their top content themes are [Y]. Their audience is [Z].
   
   Create a personalised creator brief for the "Show your 30-day results" angle.
   Include: hook, content format, posting guidelines, CTA, what NOT to do.
   Keep it under 300 words. Conversational, not corporate.
   ```

4. **Send DM**:
   ```
   Hey [name] — I'm from Chase Protein. Your [specific recent content] was great — 
   genuinely useful.
   
   We're running a "30-day results" campaign with a few creators we respect.
   No scripted content — we want your honest experience.
   
   Would you be open to trying the product and sharing if you like it?
   We'll pay for the product + your standard rate for a reel.
   
   Brief attached if you want to see what we're thinking.
   ```

5. **Set up tracking** — Refersion or custom UTM link. Each creator gets a unique code.

6. **Track performance** — add to Creator CRM in Notion:
   - Posts published
   - Views, engagement rate
   - Link clicks
   - Revenue attributed (via affiliate code)

7. **30-day review** — pay based on performance, renew if ROAS >2.5x.

---

## SOP-05: Content Creation

**Trigger:** Weekly  
**Output:** 3 WhatsApp messages + 2 emails + 1 blog post per week

### WhatsApp message template
```
Hey [first name],

[One line that's specific to where they are in the journey]

[The message — product, offer, or educational content]

[One clear CTA]

— [Team Chase]
```

**Rules:** Max 3 lines. Never start with "Hi, we're Chase Protein." No exclamation marks. One CTA only.

---

## SOP-06: Competitor Tracking

**Trigger:** Every Monday, before the weekly growth review  
**Time required:** 30 minutes  
**Output:** Competitor update in Notion + any flags for the team

### Steps

1. **Run Perplexity search** — queries:
   - "[competitor] new launch 2026"
   - "[competitor] discount offer this week"
   - "India D2C protein brand news"

2. **Paste results into Claude** — prompt:
   ```
   Summarise the key competitor updates from the past 7 days.
   Flag: new products, pricing changes, marketing campaigns, funding news.
   Compare to Chase Protein's current positioning. Identify any threats or opportunities.
   Keep it to 5 bullet points.
   ```

3. **Update competitor tracker in Notion** — one row per competitor, one column per week.

4. **If urgent** — flag in #growth immediately, don't wait for Monday review.

---

## SOP-07: Founder Reporting

**Trigger:** Every Friday  
**Time required:** 20 minutes  
**Output:** 1-page update to founder

### Format
```
Chase Protein — Week X Founder Update

This week's headline: [One sentence — what's the most important thing]

Revenue: ₹X (vs. ₹Y last week | ₹Z target)
North Star: ₹X (vs. ₹Y target)

What's working:
• [1 thing] — because [reason]
• [1 thing] — because [reason]

What's not:
• [1 thing] — our hypothesis: [X]. Plan: [Y]

This week I need from you:
• [Specific ask — approval, introduction, decision]

Next week's focus:
1. [Priority 1]
2. [Priority 2]
3. [Priority 3]
```

**Rule:** Never send a problem without a proposed solution.

---

## SOP-08: Meeting Notes

**Template:**
```
## Meeting: [Title]
Date: [Date] | Attendees: [Names] | Duration: [X] minutes

### Context
[One sentence — why did we have this meeting]

### Key decisions
1. [Decision] — Owner: [X] — Deadline: [Date]
2. [Decision] — Owner: [X] — Deadline: [Date]

### Open questions
- [Question] — Owner to answer: [X]

### Action items
| Action | Owner | Deadline |
|---|---|---|
| [Action] | [Name] | [Date] |

### Next meeting
[Date, purpose]
```

---

## SOP-09: Knowledge Management

**Rule:** Everything that takes more than 30 minutes to figure out gets documented.  
**Where:** Notion → Knowledge Base → [Category]

**Categories:**
- Platform guides (Shopify, Klaviyo, WATI, Refersion, Meta Ads)
- Vendor contacts (agencies, creators, tools)
- Experiment learnings (indexed by hypothesis + result)
- Customer insights (indexed by segment + theme)

**Filing rule:** Before closing a task, spend 5 minutes documenting what you learned. If future-you (or a new team member) would benefit from this, it goes in the Knowledge Base.

---

## SOP-10: WhatsApp Broadcast

**Trigger:** Maximum 2 per week  
**Owner:** Growth  
**Time required:** 30 minutes (15 to write, 15 to send)

### Steps

1. **Write message** — use the template in SOP-05.

2. **Segment audience** — never send the same message to all 40K contacts. Segment by:
   - Subscription status
   - Days since last purchase
   - Purchase value tier

3. **Test on 100 recipients first** — check reply rate and opt-out rate before full send.

4. **Send via WATI** — schedule for Tuesday or Thursday, 7–8am or 6–7pm.

5. **Monitor for first 2 hours** — reply to anyone who responds within 1 hour to maintain conversation quality.

6. **Log performance** — reply rate, conversion, opt-outs. If opt-out >1%, pause and review.

---

*All SOPs are living documents. If you find a better way, update the SOP and note what changed and why.*
