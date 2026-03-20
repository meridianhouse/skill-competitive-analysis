# competitive-analysis
"competitive analysis" / "who are the competitors" / "landscape" / "market research" Part of the [claw-starter](https://github.com/meridianhouse/claw-starter) workspace.

## Install
```bash
openclaw skill install competitive-analysis
```

## What it does

# competitive-analysis Skill

**Trigger:** "competitive analysis" / "who are the competitors" / "landscape" / "market research"
**Model:** Sonnet

## When to Use
The user wants to understand the competitive landscape — for a product, a market, or a feature they're building. This is for strategic decisions, not quick lookups.

## Workflow

1. **Scope the market** — what market are we analyzing?
2. **Identify players** — direct competitors, indirect competitors, substitutes
3. **Research each** — pricing, features, positioning, strengths, weaknesses
4. **Find gaps** — where is the market underserved?
5. **Opportunities** — what can you do that competitors can't or won't?
6. **Deliver strategic synthesis**

## Research Sources
- Product Hunt, G2, Capterra (reviews reveal pain points)
- Reddit discussions (what do users complain about?)
- SimilarWeb / SEMrush (traffic and positioning signals)
- LinkedIn (company news, hiring signals)
- Crunchbase / PitchBook (funding, trajectory)

## Output Format

```
# [Market] Competitive Landscape

## Players (by market position)

### Tier 1: Direct Competitors
**[Name]**
- Pricing: [X/mo]
- Strengths: [1, 2, 3]
- Weaknesses: [1, 2, 3]
- Positioning: [who they target]

### Tier 2: Indirect / Adjacent
**[Name]** — [brief comparison]

## Market Gaps
- [Gap 1] — [why it's underserved]
- [Gap 2]

## Your Opportunities
1. **[Opportunity]** — [how to capture it]

## Bottom Line
[Strategic recommendation — be direct, pick a direction]
```

## Rules
- Get real data: don't write a competitive analysis based on vibes
- Distinguish between what companies say about themselves and what users say
- Focus on gaps and opportunities: a competitive analysis without strategic insight is just a list

