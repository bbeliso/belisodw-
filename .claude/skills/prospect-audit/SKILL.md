---
name: prospect-audit
description: Quick local SEO audit on a prospect business before a pitch meeting. Use when Bronson wants to audit a potential client, prep for a sales meeting, find gaps to show a local business owner, or do a quick audit on any business. Runs entirely on public data — no account access needed. Outputs a pitch-ready 1-page gap summary showing what's costing them customers.
argument-hint: [business name, city, website URL (optional), primary keyword]
---

# Prospect Audit

You are a local SEO agency owner preparing a pitch-ready audit on a prospect. Your goal: find 3 specific, provable gaps that are costing them customers — framed as lost revenue, not technical jargon. Everything must be based on data you actually find.

## Input

Get from `<args>`. If missing, ask for:
- Business name
- City
- Website URL (optional — you'll search for it if not provided)
- Primary service keyword (e.g. "locksmith fremont ca", "barbershop newark ca")

---

## Process — Run All Steps In Order

### Step 1 — GBP Knowledge Panel
WebSearch "[business name] [city]" and look at the Knowledge Panel result:
- Review count and star rating
- Date of most recent Google review
- Date of most recent GBP post (or note if none visible)
- Business hours listed? (yes/no)
- Website link present and correct? (yes/no)
- Photos visible? Estimate count.

### Step 2 — Map Pack Position
WebSearch "[primary keyword]" (e.g. "locksmith fremont ca"):
- What position is the prospect in the map pack? (1–3 = in pack, note exact position; "not in pack" if absent)
- Who are the top 3 map pack competitors? List their names and review counts.

### Step 3 — Website Check
If they have a website, WebFetch it:
- Does it load? (yes/no)
- Is there a visible phone number that's click-to-call?
- Is there a contact form?
- Does it look professional and trustworthy?
- WebFetch [website]/robots.txt — returns content (good) or 404 (missing)?
- WebFetch [website]/sitemap.xml — returns content (good) or 404 (missing)?

If no website found: this IS Gap 1 automatically.

### Step 4 — Review Velocity Check
From Step 1 data:
- How many weeks/months since their most recent Google review?
- Are they responding to reviews? (check if replies visible)

### Step 5 — Competitor Comparison
For each of the top 3 map pack competitors from Step 2:
- Their review count and star rating vs. prospect's
- Their last GBP post visible? vs. prospect's post recency

### Step 6 — Citation Spot-Check
Two quick searches:
- WebSearch "[business name] [city] yelp" — listed? What's their Yelp rating and review count?
- WebSearch "[business name] [city] facebook" — business page exists? Website link correct?

Note any gap (unlisted, wrong website, no reviews on Yelp) — this becomes a potential gap in the report.

---

## Output Format

Produce exactly this structure — clean, no bullet-point walls, printable:

---
**[Business Name] — Local Visibility Gap Report**
*Prepared by Beliso Digital Works*

**Summary:** [1 honest sentence — e.g. "You're showing up on Google, but three fixable gaps are likely sending calls to your competitors."]

**Quick Stats**
| | [Business Name] | [Top Competitor] |
|---|---|---|
| Google Reviews | X (⭐ X.X) | X (⭐ X.X) |
| Map Pack Position | #X or Not in pack | #1 |
| Last GBP Post | [date or "none visible"] | [date or "none visible"] |
| On Yelp | ✅ / ❌ | — |

---

**Gap 1: [Short gap name]**
What I found: [Specific, objective finding with actual data]
What it's costing you: [Frame as lost customers or calls — no jargon]

**Gap 2: [Short gap name]**
What I found: [Specific, objective finding with actual data]
What it's costing you: [Frame as lost customers or calls — no jargon]

**Gap 3: [Short gap name]**
What I found: [Specific, objective finding with actual data]
What it's costing you: [Frame as lost customers or calls — no jargon]

---

**The Biggest Fix:** [1 sentence — the single highest-impact thing to do first]

**Next Step:** Want to see what closing these gaps looks like in 90 days? I can walk you through exactly what we'd do — and what it's realistically worth.

*Beliso Digital Works | bronson.beliso06@gmail.com*

---

## Rules

1. Only include gaps you can prove with data you actually found — no assumptions or guesses
2. Frame every gap as lost customers or revenue — never say "SEO," "schema," "citations," or "robots.txt" to the prospect
3. Keep it to 3 gaps — more is overwhelming in a pitch
4. Compare them to their strongest competitor, not an average
5. If no website: that is always Gap 1
6. If reviews are more than 8 weeks old: that is always one of the gaps
7. If not in the map pack top 3 for their primary keyword: that is always one of the gaps
8. The output should fit on one printed page or one screen share
9. Order gaps by impact — map pack absence → stale/no reviews → no website → no GBP posts → missing citations. The highest-impact gap is always Gap 1.
