# AI Workflow Prompts — Chase Protein

**Purpose:** Every AI prompt used during the 30-day growth OS, ready to reuse  
**Models used:** Claude (Anthropic), ChatGPT-4o, Perplexity Pro, Gemini 1.5 Pro

---

## Claude Prompts

### 1. Customer interview synthesis

```
You are a senior user researcher. I'm giving you [X] customer interview transcripts 
from an Indian D2C protein brand called Chase Protein.

For each interview, extract:
1. Primary job to be done (one sentence)
2. Top 3 friction points
3. Most telling verbatim quote (under 25 words)
4. Emotional state at purchase decision
5. What they said they'd tell a friend

Then, across all interviews:
- Identify the top 3 recurring themes
- Identify any surprising or counter-intuitive insight
- Suggest the single highest-leverage intervention based on what you heard

Format as a clean document, not a list of lists. Be specific. Don't say "customers want better experiences" — tell me exactly what they said and what it implies.

[Paste transcripts]
```

---

### 2. Competitor analysis

```
You are a strategy analyst at a fast-growing Indian D2C startup. 
I'm researching Chase Protein's competitive landscape.

Analyse these 5 competitors: [names]

For each:
- Positioning (1 sentence)
- Core customer segment
- Pricing strategy
- What they do well
- Where they're vulnerable
- Recent moves (last 3 months)

Then:
- Which competitor is the biggest threat to Chase Protein in the next 12 months, and why?
- What is the one positioning gap nobody has filled?
- If I were Chase Protein, what would I be worried about most?

Be direct. Don't hedge. If you don't know something, say so — don't make it up.
```

---

### 3. Creator brief generation

```
I'm building a brief for a fitness creator partnership for Chase Protein, 
an Indian D2C protein brand.

Creator: [handle]
Followers: [X]
Audience: [demographics]
Their top content themes: [Y, Z, W]
Their content style: [conversational/educational/entertainment]

Campaign angle: "30-day results" — we want the creator to use the product 
for 30 days and share their honest experience.

Write a brief that:
- Feels like it was written by a person, not a marketing team
- Explains the "why" behind the campaign angle
- Gives creative direction without being prescriptive
- Lists 3 things NOT to do
- Has one clear CTA and one tracking code instruction
- Is under 350 words

Don't use any of these phrases: "we're excited," "partnership opportunity," 
"please find attached," "leverage," "synergies."
```

---

### 4. WhatsApp message writing

```
Write a WhatsApp message for Chase Protein to send to a customer 
who purchased their first 1kg protein pack 20 days ago.

The goal: prompt them to reorder before they run out.

Constraints:
- Under 60 words
- Start with "Hey [first name]" — not "Hi!" or "Hello"
- Sound like a friend, not a brand
- One call to action only
- No emojis
- Don't say "we wanted to reach out," "we noticed," "hope you're doing well"

The message should make the customer feel like someone who knows them 
just remembered they might be running low.

Write 3 versions with slightly different tones: one warm, one direct, one curious.
```

---

### 5. Experiment analysis

```
I ran an A/B test on Chase Protein's website. Here are the results:

Control: [description]
Variant: [description]
Metric tested: [e.g., subscription conversion rate]
Sample size: [X per variant]
Control rate: [X%]
Variant rate: [Y%]
Duration: [X days]

1. Is this result statistically significant at 95% confidence? Show the calculation.
2. What's the practical significance — does this matter for the business?
3. What does this tell us about our customer's psychology?
4. Should we scale, kill, or run longer? State your recommendation clearly.
5. What should we test next based on this result?

Be direct. Give me a recommendation, not a "here are the considerations."
```

---

### 6. Weekly growth summary

```
Write a Friday founder update for Chase Protein based on these data points:

[Paste this week's metrics]

Format:
- 1 headline sentence (what matters most this week)
- 3 things that moved and why
- 1 thing that didn't and our plan
- 1 specific ask from the founder
- Next week's 3 priorities

Rules:
- Under 250 words
- No bullet points within bullet points
- No percentage points without context ("CTR up 2.3%" → useless. "CTR up 2.3% — that's our best week since launch" → useful)
- Sound like someone who owns the outcome, not someone reporting to a manager
```

---

### 7. Email subject line testing

```
I'm writing an email to Chase Protein's customer list (40K subscribers, 
mostly male, 22–35, gym-going, India).

Email topic: [describe the email]
Email goal: [reorder / subscription / product discovery]
Current open rate: 22%

Write 10 subject lines. Mix:
- Curiosity gaps ("You've been doing this wrong")
- Specificity ("Your pack runs out in 6 days")
- Social proof ("4,200 people switched to this")
- Contrarian ("Why we don't sell protein for everyone")
- Direct benefit ("Get 30% more from every scoop")

For each, write one sentence on why it will work.
Then rank them 1–10 and tell me your top 3.
```

---

## Perplexity Prompts

### 8. Market intelligence

```
What are the most significant recent developments in the Indian D2C protein 
and sports nutrition market in the last 30 days?

Include:
- New brand launches
- Funding rounds
- Price changes from major players
- Quick commerce distribution moves (Blinkit, Zepto)
- Regulatory changes
- Consumer trend signals

Source everything. If you're not confident, say so.
```

---

### 9. Creator discovery

```
Find Indian fitness influencers on Instagram and YouTube with:
- 50,000 to 500,000 followers
- Primary content: gym, protein, bodybuilding, fitness transformation
- Based in: Mumbai, Delhi, Bangalore, Hyderabad, Pune
- Average engagement rate above 3%
- Active in the last 30 days

List their handles, approximate follower counts, and what kind of content they produce.
```

---

## ChatGPT Prompts

### 10. SEO content brief

```
I'm creating a long-form article for Chase Protein targeting the keyword 
"best whey protein India 2026."

Write a detailed content brief that includes:
1. Target keyword + 8 secondary keywords
2. Search intent (what is the user actually looking for?)
3. Article outline with H2 and H3 subheadings
4. Key questions this article must answer to rank
5. What the top-ranking articles miss (opportunity to differentiate)
6. Word count recommendation
7. Internal linking opportunities
8. Schema markup recommendation

Make this brief good enough to hand to a writer who knows nothing about our brand.
```

---

## Gemini Prompts

### 11. Data analysis

```
I have a CSV of Chase Protein's customer purchase data.
[Attach file]

Questions to answer:
1. What is the average time between first and second purchase, broken down by first order size?
2. What is the second-order rate at 30, 45, and 60 days?
3. Which product category has the highest repeat purchase rate?
4. What percentage of customers buy the same SKU for their second order vs. a different one?
5. Is there a correlation between first order value and lifetime value?

Show me the data, not just the answer. I want to see the distributions, not just averages.
```

---

*Add new prompts here as you develop them. Index them by use case.*  
*Best practice: always include context, constraints, and what "bad" output looks like.*
