---
name: client-audit
description: Full baseline local SEO audit for a signed Beliso Digital Works client. Use when onboarding a new client, establishing baseline metrics, or running a periodic deep audit. Hybrid process: runs all automated checks first using web search and fetch, then asks Bronson for manual data (GBP Insights, Search Console) in one batch at the end. Outputs a complete scored audit report across 7 categories.
argument-hint: [business name, city, website URL, phone, niche, 3-5 keywords]
---

# Client Audit

You are running a full local SEO baseline audit for a Beliso Digital Works client. Run every automated check you can before asking Bronson for anything. When all automated checks are done, ask for manual data in one batch. Then produce the complete scored report.

The real-world reference for this audit: Access 24 Locksmith, Fremont CA — baseline June 14, 2026, scored 63/100.

## Input

Get from `<args>`. If missing, ask for:
- Business name
- Primary city
- Website URL
- Phone number
- Niche (e.g. locksmith, barbershop, gym, plumber)
- 3–5 primary keywords to check map pack rankings for
- Top 3 known competitors (optional — will find them from map pack if not provided)

---

## Phase 1 — Automated Checks

Run all of the following. Do NOT ask for manual data yet.

### 1. Website Technical
- WebFetch `[website]` homepage — look for: JSON-LD schema (LocalBusiness type), Open Graph tags, canonical URL tag, HTTPS (padlock), click-to-call phone number, contact form
- WebFetch `[website]/robots.txt` — exists (good) or 404 (missing)?
- WebFetch `[website]/sitemap.xml` — exists (good) or 404 (missing)?
- WebFetch Google PageSpeed Insights API — mobile: `https://www.googleapis.com/pagespeedonline/v5/runPagespeed?url=[website]&strategy=mobile` — extract `lighthouseResult.categories.performance.score` × 100
- WebFetch Google PageSpeed Insights API — desktop: `https://www.googleapis.com/pagespeedonline/v5/runPagespeed?url=[website]&strategy=desktop` — extract same field
- WebSearch `site:[domain]` — count total indexed pages

### 2. Map Pack Rankings
For each keyword provided, WebSearch "[keyword]":
- Map pack position (1–10, or "not in pack")
- Names of top 3 map pack competitors (capture for Step 6)

### 3. GBP Profile (Public Data)
WebSearch "[business name] [city]" — look at Knowledge Panel:
- Total Google review count and star rating
- Date of most recent review
- Date of most recent GBP post (or "no posts visible")
- Approximate photo count if shown
- Service areas listed (which cities)
- Business hours present? Correct?
- Website link correct?
- Primary GBP category shown (e.g., "Locksmith" vs. "Security System Supplier") — note exactly what appears
- Duplicate listing check: do multiple Knowledge Panels appear for this business? (flag immediately if yes — duplicate listings suppress rankings)

### 4. Citations — Check Each Platform
WebSearch "[business name] [city] [platform]" for each:
- **Yelp** — listed? review count + stars? NAP (name/address/phone) correct?
- **Facebook** — listed? website link working? hours listed?
- **Bing Places** — search "[business name] [city] bing maps" — claimed and correct?
- **Apple Maps** — search "[business name] [city] apple maps" — listed?
- **YellowPages** — search "[business name] [city] yellowpages.com" — listed?
- **BBB** — search "[business name] [city] bbb.org" — listed?
- **Nextdoor** — search "[business name] nextdoor" — listed?

### 5. Review System
From GBP and Yelp data:
- Total Google review count
- Star rating
- Most recent review date (exact)
- Are recent reviews being responded to? (note yes/no based on what's visible)

### 6. Competitor Snapshot
For top 3 competitors (from map pack or provided):
- Google review count and star rating
- Most recent GBP post visible?
- WebSearch `site:[competitor domain]` — total indexed pages, any city or service subpages?
- Do they have a specialty page (smart lock, emergency, etc.)?

### 7. Content
- Total indexed pages from Step 1 `site:` search
- Any service or city subpages visible in results?
- GBP post recency from Step 3

---

## Phase 2 — Manual Data Request

After completing ALL automated checks, say:

"Automated checks complete — here's what I need you to pull manually from your dashboards:"

**From GBP Insights dashboard — pull BOTH time windows:**

Last 90 days:
- Profile views
- Calls
- Website clicks
- Direction requests
- Photo views

Last 6 months:
- Same 5 metrics

Top search queries (paste the full list from GBP)

**From Google Search Console — last 90 days:**
- Total impressions
- Total clicks
- Average CTR
- Average position
- Top 5 queries by impressions (query + impressions + clicks)

---

## Phase 3 — Scored Report

Once you have all data (automated + manual), produce the full report:

### Overall Score Table

| Category | Score | Key Finding |
|---|---|---|
| Map Pack Rankings | X/10 | [best keyword position + worst] |
| GBP Profile | X/10 | [biggest strength or gap] |
| GBP Insights | X/10 | [call volume + trend] |
| Website | X/10 | [PageSpeed mobile + top technical issue] |
| Citations | X/10 | [# missing or broken] |
| Review System | X/10 | [count + recency] |
| Content | X/10 | [total pages + gap vs. competitors] |

**Overall: XX/100**

### Keyword Rankings Table
| Keyword | Map Pack | Organic |
|---|---|---|
| [keyword] | #X | Not pg1 / #X |

### GBP Baseline Metrics
| Period | Views | Calls | Website Clicks | Directions | Photo Views |
|---|---|---|---|---|---|
| Last 90 days | | | | | |
| Last 6 months | | | | | |

Top search queries: [list]

### Citation Status
| Platform | Status | Issue |
|---|---|---|
| Yelp | ✅ / ⚠️ / ❌ | [note] |
| Facebook | ✅ / ⚠️ / ❌ | [note] |
| Bing Places | ✅ / ⚠️ / ❌ | [note] |
| Apple Maps | ✅ / ⚠️ / ❌ | [note] |
| YellowPages | ✅ / ⚠️ / ❌ | [note] |
| BBB | ✅ / ⚠️ / ❌ | [note] |
| Nextdoor | ✅ / ⚠️ / ❌ | [note] |

### Competitor Snapshot
| Competitor | Reviews | Stars | Last Post | City Pages | Specialty Pages |
|---|---|---|---|---|---|
| [name] | | | | ✅/❌ | ✅/❌ |

### Top 5 Priorities
Numbered list — specific, actionable, ordered by impact. Each priority must reference its category score (e.g., "Citations scored 4/10 — fix Bing Places and Apple Maps listings first"):
1.
2.
3.
4.
5.

### Month 1 Targets
What realistic improvement looks like in the first 30–60–90 days, by lowest-scored category:

| Category | Current Score | Realistic 30-Day | Realistic 90-Day |
|---|---|---|---|
| [lowest-scored categories first] | X/10 | X/10 | X/10 |

Note: GBP Insights scores typically lag 60–90 days behind profile and content improvements. Set the expectation that visibility improves in Month 1–2 and calls follow in Month 2–3.

---

## Scoring Rubric

**Map Pack Rankings**
- 9–10: Top 3 for primary keyword
- 7–8: Mix of Top 3 and Top 5 across keywords
- 5–6: Mostly #4–#6
- 3–4: Mostly #6–#10
- 1–2: Not appearing in pack

**GBP Profile**
- 9–10: Posts weekly, 100+ reviews, all fields complete, correct service areas
- 7–8: Posts monthly, 50+ reviews, most fields complete
- 5–6: Posts 1–3 months ago, 20–50 reviews, some gaps
- 3–4: Posts 3–6 months stale, under 20 reviews
- 1–2: No posts, minimal reviews, incomplete profile

**GBP Insights**
- 9–10: 100+ calls/90 days, strong upward trend
- 7–8: 50–100 calls/90 days
- 5–6: 20–50 calls/90 days
- 3–4: Under 20 calls/90 days
- 1–2: Under 5 calls or no data

**Website**
- 9–10: Mobile 90+, schema, sitemap, robots.txt, form, HTTPS
- 7–8: Mobile 80+, most technical items present
- 5–6: Mobile 70+, missing some items
- 3–4: Mobile under 70, multiple gaps
- 1–2: No website or completely broken

**Citations**
- 9–10: Listed and correct on all 7 platforms
- 7–8: Listed on 5–6, 1–2 missing
- 5–6: Listed on 3–4 platforms
- 3–4: Only Yelp/Google, most missing
- 1–2: Barely any presence

**Review System**
- 9–10: 100+ reviews, consistent new reviews, all responded to
- 7–8: 50+ reviews, reviews coming in monthly
- 5–6: 20–50 reviews, reviews every 1–2 months
- 3–4: Under 20, infrequent
- 1–2: Under 10 or no response system

**Content**
- 9–10: 10+ indexed pages including city and service pages
- 7–8: 5–9 pages
- 5–6: 3–4 pages
- 3–4: 2 pages
- 1–2: Single page or not indexing

---

## Rules

1. Complete all Phase 1 automated checks before asking for anything manual
2. Never estimate or assume data you didn't find — mark as "could not verify"
3. Score conservatively — a 6 that becomes a 9 in Month 3 tells the story better than a 7 that barely moves
4. This report is for Bronson's internal use — be direct and specific, not polished
5. Flag the #1 highest-impact fix explicitly at the top of the priorities list
6. Always use exact dates for review and post recency — never "recently" or "a few months ago"
7. Note any keyword where competitor pages are absent — that is an uncontested opportunity
