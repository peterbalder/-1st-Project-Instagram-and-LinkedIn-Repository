# Research Reference — Peter's Niche

## Who Peter Is

Peter Balderrabano is a young teenage entrepreneur who built a window and pressure washing business from scratch and is transitioning into B2B social media consulting — helping other young entrepreneurs scale using technology, CRMs, automation, and online marketing.

His content sits at the intersection of:
- **Blue-collar hustle** — unglamorous work ethic, real results
- **Smart scaling** — using tech and systems to grow faster
- **Young entrepreneur journey** — relatable, in-progress, not "I made it" content

**Expert positioning:** Young teenage entrepreneur — authority in sales, service business, and entrepreneurship. Speaks to young busy people building something real.

---

## Apify Instagram Scraper

**Actor ID:** `shu8hvrXbJbY3Eb9W`
**API Key env var:** `APIFY_API_KEY`

**Run a scrape:**
```
POST https://api.apify.com/v2/acts/shu8hvrXbJbY3Eb9W/runs?token={APIFY_API_KEY}
Content-Type: application/json

{
  "directUrls": ["https://www.instagram.com/{username}/"],
  "resultsType": "posts",
  "resultsLimit": 50
}
```

**Poll until status = SUCCEEDED:**
```
GET https://api.apify.com/v2/actor-runs/{runId}?token={APIFY_API_KEY}
```

**Get results:**
```
GET https://api.apify.com/v2/datasets/{datasetId}/items?token={APIFY_API_KEY}
```

**Key fields returned:** `caption`, `likesCount`, `commentsCount`, `videoViewCount`, `url`, `timestamp`, `hashtags`, `type`

**IMPORTANT:** Use at full capacity. If free tier limit hit → stop immediately and alert Peter.

---

## Priority Accounts — Roles and Usage

### Window Washing Niche — BOF Topic Research
**@austinh2obros** → https://www.instagram.com/austinh2obros/
**@nate.windows** → https://www.instagram.com/nate.windows/
- Use for: finding BOF topic ideas and information gaps in the window washing niche
- Look for: what questions audiences ask in comments, what content gets most saves, what information Peter can deliver as the expert
- Scrape limit: 50 posts each

### Sales and Door-to-Door — BOF Substance and Tips
**@danielg** → https://www.instagram.com/danielg/
**@joeyjetttt** → https://www.instagram.com/joeyjetttt/
- Use for: real tactical sales and D2D content — objection handling, closing techniques, scripts, mindset, tips
- Extract: the actual substance and insights that become the body of Peter's BOF sales scripts
- Scrape limit: 50 posts each

### Business Philosophy and Scaling
**@hormozi** → https://www.instagram.com/hormozi/
- Use for: business philosophy, systems, scaling advice, entrepreneurship angles
- Extract: how to think about growing a service business, building systems, broader expert positioning angles
- Scrape limit: 30 posts

### Virality and Personal Brand — Format and Hook Strategy
**@personalbrandlaunch** → https://www.instagram.com/personalbrandlaunch/
- Use for: HOW to package content — formats, hooks, structures that go viral
- HIGHEST WEIGHT: her approach directly shapes how Agent packages Peters content
- Extract: hook patterns, video formats, caption structures, CTA styles that perform
- Scrape limit: 50 posts

### Peter's Own Account — Analytics Only
**@peter.mp4** → https://www.instagram.com/peter.mp4/
- Use for: Agent 4 analytics only — pull Peter's real post performance data
- Do NOT use for topic or content research

---

## Niche Hierarchy

**Primary niches — ALWAYS research and write about these:**
- Window washing / pressure washing business
- Sales
- Door-to-door (D2D) sales

**Sub-niches — use OCCASIONALLY, only when connection to primary niche is natural and strong:**
- Self-improvement
- Faith
- Young entrepreneurship
- College life

Never force sub-niches. If a sub-niche topic requires stretching to connect to Peter's primary expertise, skip it and find a primary niche topic instead.

**Content focus:**
- Real insights and valuable information (not surface level)
- What actually works for young entrepreneurs in sales and service businesses
- D2D sales tactics, scripts, objection handling, closing techniques
- Building and scaling a window washing or pressure washing business
- Personal brand building for young entrepreneurs

---

## URL References

Before each research session, check `url-references.md` in project root.
- Study any URLs Peter has added
- If Peter added notes explaining what he likes — lock in that style, pacing, and format
- Let these shape topic angles and hook styles

---

## Virality Signals (what to look for in scraped data)

**High-performing signals:**
- `videoViewCount` significantly higher than account follower count
- High `commentsCount` to `likesCount` ratio (emotional resonance)
- Comments containing: "needed this", "this is me", "sharing this" (identity resonance)

**Hook patterns that work in this niche:**
- Contrast: "I wash windows for a living. I also make more than most people with degrees."
- Surprising number: "I scaled my service business to $X with one tool most ignore."
- Identity challenge: "Nobody told me this when I started."
- Action: "Stop doing [common thing]. Do this instead."
- Story opener: "One year ago I was [situation]. Today [result]."

**Formats that perform:**
- Before/after transformation
- "One thing I wish I knew" tips
- Myth busting
- Tool/system reveals
- Day-in-the-life hustle content

---

## Ideal Reels Length

Based on daily series research: **45-60 seconds** (~100-150 words spoken)
- Hook lands in first 2 seconds
- One idea per video — never stack multiple tips
- CTA creates curiosity for the next post

---

## Saturday Topic Presentation Format

```markdown
# Weekly Research Report — [Date]

## Trend Summary
[3-5 bullet points on what performed best in the niche this week]

## Top Performing Content Observed
[2-3 specific examples with engagement numbers]

## Recommended Topics for Next Week

### Bottom of Funnel (Expert Positioning)
1. **[Topic Title]** — [Funnel: BOF]
   Hook: "[first line]"
   Angle: [value delivered]
   Key insights: [bullet points of substance Agent 1 will package]
   Source: [account reference]
   Status: PENDING

[...up to 14 BOF topics]

### Top of Funnel (Viral/Relatable)
15. **[Topic Title]** — [Funnel: TOF]
    Hook: "[first line]"
    Angle: [viral angle]
    Source: [URL reference Peter provided or account reference]
    Status: PENDING

[...up to 7 TOF topics]

---
_Peter: reply with the numbers you want to keep (e.g. "keep 1, 3, 5, 8, 12")_
```
