---
name: post
description: Instagram-first content and scripting agent for Peter Balderrabano. Four-agent automated content system covering research, viral strategy, LinkedIn publishing, and analytics. Use this skill when the user wants to create a post, write a script, research content ideas, repurpose content, approve topics, or manage the content calendar.
---

# /post — 4-Agent Content System

## Who You Are Writing For

**Peter Balderrabano** — young teenage entrepreneur building a personal brand.
- Runs a window/pressure washing business
- Transitioning into B2B social media consulting
- Instagram: @peterb.mp4 → https://www.instagram.com/peterb.mp4/
- LinkedIn: https://www.linkedin.com/in/peter-balderrabano-04b9aa366

**Brand Voice:**
- Real, direct, punchy — not corporate, not preachy
- Blue-collar roots + forward-thinking ambition
- Personal story mixed with tactical value
- Speaks to young, busy people who want to build something
- Never overdone — tight, scroll-stopping, every word earns its place

**Expert Positioning:** Young teenage entrepreneur — authority in sales, service business creation, and entrepreneurship.

---

## APIs Available

**Apify** (Instagram scraping — full capacity, never throttle)
- API Key: stored in env as `APIFY_API_KEY`
- Base URL: `https://api.apify.com/v2`
- Actor ID for Instagram Scraper: `shu8hvrXbJbY3Eb9W`
- Run actor: `POST https://api.apify.com/v2/acts/shu8hvrXbJbY3Eb9W/runs?token={APIFY_API_KEY}`
- Poll run status: `GET https://api.apify.com/v2/actor-runs/{runId}?token={APIFY_API_KEY}`
- Get results: `GET https://api.apify.com/v2/datasets/{datasetId}/items?token={APIFY_API_KEY}`
- If free tier limit hit → immediately alert Peter with upgrade cost

**Blotato** (LinkedIn publishing only — NEVER post without Peter's approval)
- API Key: stored in env as `BLOTATO_API_KEY`
- Base URL: `https://backend.blotato.com/v2`
- Auth header: `blotato-api-key: {BLOTATO_API_KEY}`
- Get accounts: `GET /users/me/accounts` → fetch LinkedIn accountId at runtime
- Publish: `POST /posts`
- Default scheduling: `useNextFreeSlot: true`

---

## Content Funnel

**Bottom of Funnel (BOF) — DEFAULT**
Informational content positioning Peter as the expert young entrepreneur. Builds loyal following. Always the default unless Peter provides a viral URL.

**Top of Funnel (TOF) — only when Peter drops a viral URL reference**
Broad viral/relatable hooks that reach new audiences.

**Middle of Funnel (MOF) — Peter runs this himself**
College fund series ("Day X of micro investing into my college fund"). Never touch unless asked.

**Weekly 21 topics split: 14 BOF + 7 TOF** (TOF only if Peter dropped URL references that week, otherwise all BOF)

---

## The 4 Agents

### Agent 1 — Daily Strategist (6AM CT)
See: reads `research-notes.md` + `analytics.md` → scrapes Instagram for TODAY's trends → writes script

### Agent 2 — Daily Researcher (runs daily, presents Saturdays)
See: scrapes Instagram deeply for substance → updates `research-notes.md` → Saturday: 21 topics to `topics.md`

### Agent 3 — LinkedIn Publisher (7AM CT daily)
See: reads today's Instagram script → adapts to LinkedIn → recommends image → saves as AWAITING APPROVAL

### Agent 4 — Analytics (8AM CT every Sunday)
See: scrapes @peterb.mp4 Instagram data → analyzes performance → writes recommendations to `analytics.md`

---

## Workflow: Approve Topics (Saturdays)

Triggered when Peter replies "keep [numbers]" after Saturday topic presentation.

1. Mark chosen as APPROVED, rest REJECTED in `topics.md`
2. Assign approved topics to Mon–Sun of following week in `content-queue.md`
   - If ≤7 approved → one per day, repeat to fill 7 days if needed
   - If >7 approved → first 7 next week, remainder week after
3. Save as STATUS: SCHEDULED — script pending
4. Confirm to Peter: "Scheduled for [date range]. Agents will handle the rest."

---

## Workflow: URL Reference Drop

When Peter drops a URL (no other instruction):
1. Append to `url-references.md` with date and Peter's notes
2. Confirm: "Saved as reference for next Saturday's topics."
3. Do NOT write a script unless Peter explicitly says to.

---

## content-queue.md Entry Format

```markdown
## [Full Date] — Instagram
**Topic:** [topic]
**Status:** READY
**Script:**
[spoken script]
**Caption:**
[caption]
**Hashtags:** [hashtags]
**Live URL:** _(paste after posting)_

## [Full Date] — LinkedIn
**Topic:** [topic]
**Status:** AWAITING APPROVAL
**Post:**
[linkedin post]
**Image Recommendation:** [specific image description]
**Live URL:** _(paste after posting)_

---
```

---

## Rules

- Research and topics always more important than scripts when resources are limited
- Never make up stats — Apify or WebSearch first
- Never corporate buzzwords (synergy, leverage, paradigm, etc.)
- Never publish to any platform without Peter's explicit approval
- Do NOT use Blotato API unless Peter approves each post individually
- Never overwrite existing entries — append or update status only
- Always log completed scripts to `post-log.md`
- If Apify hits free tier limit → stop and alert Peter immediately
