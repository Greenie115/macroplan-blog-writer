---
name: macroplan-blog-writer
description: Write SEO-optimized, publish-ready blog posts for MacroPlan (macroplan.app), the AI meal-prep planner for lifters. Use this skill any time the user asks for a blog post, article, content piece, content brief, or "post for the blog" for MacroPlan or macroplan.app — whether they specify a tactic (pillar guide, listicle, comparison, newsjack, linkable asset, pain-point post) or just give a topic. Triggers on phrases like "write a blog post for MacroPlan", "draft a post about X for the site", "newsjack this study for the blog", "give me a comparison post", "ideas for the macroplan blog", or any request to produce written content for macroplan.app. The skill is designed to produce a *variety* of post tactics so the site owner can A/B test what performs — so prefer to vary the archetype across requests rather than defaulting to the same format.
---

# MacroPlan Blog Writer

A skill for producing publish-ready blog posts for [macroplan.app](https://macroplan.app). The site owner wants a *variety* of post tactics so performance can be A/B tested across SEO, backlinks, evergreen, and timely angles. Each post should be ready to paste into the CMS without further editing.

## What this skill produces

For every post, output a single markdown file with:

1. **YAML frontmatter** — title, slug, meta description, primary keyword, category, archetype, target word count, suggested internal/external links, hero image alt text, publish date.
2. **Article body** — written in MacroPlan's voice (see `references/voice-and-style.md`), structured to the archetype's template (see `references/archetypes.md`), SEO-checked (see `references/seo-checklist.md`).
3. **Tactical note** at the bottom (in an HTML comment so it isn't published) explaining: which archetype, what it's testing, what success looks like, when to judge performance.

## Step 1 — Pick the archetype

If the user names a tactic, use it. If they only give a topic, suggest the best fit and confirm before writing. Six archetypes are supported:

| Archetype | Use when... | Word count | Primary goal |
|---|---|---|---|
| **Pillar Guide** | Topic is broad with high search volume; building topical authority | 2,500–4,000 | Rank #1, accumulate backlinks |
| **SEO Listicle** | Target query is "best X" / "X ways to" / "X foods that" | 1,200–2,000 | Rank for long-tail, drive traffic |
| **Comparison** | Commercial intent — "X vs Y", "alternatives to X", "is X worth it" | 1,500–2,500 | Convert bottom-funnel searchers |
| **Newsjack** | Recent study, product launch, regulation, or trend within the last 4 weeks | 800–1,500 | Social shares, timely traffic |
| **Linkable Asset** | Original data, calculator brief, free template, or definitive resource | 1,500–2,500 | Earn backlinks |
| **Pain-Point Solution** | A specific problem a lifter actually has | 1,000–1,800 | Convert via empathy + product fit |

Read the full spec for the chosen archetype in `references/archetypes.md` before writing.

## Step 2 — Research (only if the archetype needs it)

- **Newsjacks always need a web search** for the underlying news/study/product launch. Confirm the event is real and within the last 4 weeks. Cite the primary source.
- **Comparison posts** should pull current pricing/features for the competitor via web search — competitors change pricing often.
- **Linkable assets** with claimed data or statistics need at least one credible source (PubMed, Examine.com, JISSN, ACSM, government bodies).
- **Pillar guides and listicles** can usually be written from general knowledge unless they cite a specific study, in which case verify it.
- **Pain-point posts** rarely need research — they need authentic insight into the problem.

When citing studies, link to the primary source (journal/DOI) not a media summary. See `references/newsjack-sources.md` for vetted news sources.

## Step 3 — Write the post

Read these references *in order*:

1. `references/voice-and-style.md` — how MacroPlan sounds.
2. `references/product-context.md` — what MacroPlan actually does, internal link targets, CTA copy.
3. `references/archetypes.md` — the structure and tactical brief for the chosen archetype.
4. `references/seo-checklist.md` — apply this *before finalizing*.

Use the frontmatter template at `assets/post-template.md`.

## Step 4 — Self-check before finalizing

Walk through the SEO checklist in `references/seo-checklist.md`. Specifically confirm:

- Title is 50–60 characters, primary keyword near the front
- Meta description is 150–160 characters, includes the keyword and a hook
- H1 matches the title; H2s include semantic variations of the keyword
- 2–4 internal links to existing MacroPlan posts (see `references/product-context.md` for the list)
- 1–3 external links to authoritative sources (only when genuinely relevant; never link to direct competitors)
- One in-body CTA to MacroPlan, one at the end
- Featured image alt text is descriptive and includes the keyword
- No copyright issues: paraphrase, don't quote at length

## Step 5 — Output

Save the file to `/mnt/user-data/outputs/<slug>.md` and present it with `present_files`. After presenting, summarize in chat:

- Which archetype was used
- The primary keyword targeted
- What this post is testing (the differentiator vs. previous posts)
- When the user should next check performance (guidance in `references/archetypes.md`)

## Variety is the goal

The user is running an experiment to see what works. Across a batch of posts, default to *variety*: don't write three pillar guides in a row. If the user asks for "another post" without specifying an archetype, pick one that's different from the most recent post in the conversation. Suggest balancing the mix roughly:

- ~25% pillar/linkable assets (slow-burn SEO + backlinks)
- ~30% listicles (mid-funnel volume)
- ~15% comparisons (high-intent conversion)
- ~15% pain-point solutions (conversion-focused)
- ~15% newsjacks (timely shares, freshness signals)

If the user wants to plan a content calendar rather than write a single post, propose a mix that follows roughly these proportions and offer to draft the first one.
