# SEO Checklist

Run through this every post before finalizing.

## Keyword strategy

Every post has **one primary keyword** and **2–4 semantic variants** (LSI keywords).

- The primary keyword goes in the title, the H1, the first 100 words, the meta description, the URL slug, and the first H2.
- Don't keyword-stuff. Use the primary keyword maybe 4–8 times naturally across a 1,500-word post. Use semantic variants for the rest.
- Semantic variants are *synonyms or related concepts*, not just plurals. For "high protein meal prep", variants could include: "protein-rich meal prep", "muscle-building meal prep", "high-protein lunches", "macro-friendly batch cooking".

If you don't have a confirmed keyword from the user, propose one in the frontmatter and explain your reasoning in the tactical note. Use search-volume intuition: simpler = more searches but more competition.

## Title (the most important SEO element)

- **50–60 characters** (including spaces). Anything over 60 gets truncated in Google.
- Primary keyword **near the front** of the title.
- Add a hook: a number ("7"), a year ("2026"), a benefit, a curiosity gap, or a "[without/no Y]" qualifier.
- Use sentence case or title case consistently — match the existing blog (it uses title case).

**Examples:**

- ❌ "How to make sure you're getting enough protein in your diet" (61 chars, weak hook)
- ✅ "How to Hit 200g of Protein a Day (Without Cottage Cheese)" (56 chars, specific, has a hook)
- ❌ "Macros and meal prep" (too short, no hook)
- ✅ "Macro-Friendly Meal Prep: A 7-Day Plan for Lifters" (50 chars, specific, has a number)

## Meta description

- **150–160 characters**.
- Includes the primary keyword (Google bolds it in results).
- Has a hook or benefit, not just a description.
- Implicitly or explicitly answers the searcher's question.
- Don't write a teaser that hides the answer — Google rewards clarity.

**Example:**
> "How much protein do lifters actually need? The science says 1.6–2.2 g per kg of bodyweight. Here's how to hit it without living on chicken and rice." (148 chars)

## URL slug

- Short. 3–5 words ideal.
- Lowercase, hyphenated, no stop words ("a", "the", "and", "of") unless removing them is awkward.
- Includes the primary keyword.
- Don't include the date — date-stamped URLs age badly.

**Examples:**
- ✅ `/blog/protein-per-day-lifters`
- ❌ `/blog/how-to-figure-out-how-much-protein-you-should-eat-per-day-as-a-lifter`

## Headings

- **One H1 per page**, matching the post title.
- **H2s** structure the post. Each should include either the primary keyword or a semantic variant if it can be done naturally.
- **H3s** subdivide H2 sections. Use them when sections get long; they help skimmers and earn featured snippets.
- Don't skip levels (H2 → H4 is bad).
- Question-style H2s ("How much protein do I need?") earn featured snippets and "People Also Ask" placements.

## First 100 words

- State the topic clearly.
- Include the primary keyword.
- Tell the reader what they'll get.
- No throat-clearing.

## Internal linking

- **2–4 internal links per post** (more for pillar guides, fewer for short newsjacks).
- Link to existing MacroPlan posts (see `product-context.md` for the list).
- Use **descriptive anchor text**, not "click here". The anchor text should describe the linked page.
- Link contextually within the body — don't dump them all in a "related posts" footer (the CMS adds those automatically).
- Always link to the homepage at least once via a CTA.

## External linking

- **1–3 external links** to authoritative sources, *only when relevant*.
- Acceptable sources: PubMed (pubmed.ncbi.nlm.nih.gov), Examine.com, JISSN (jissn.biomedcentral.com), Mayo Clinic, NIH, government nutrition bodies (NHS, USDA, EFSA), peer-reviewed journals.
- Acceptable for industry news: Reuters, AP, Bloomberg, the original company press release, court filings, FDA/FTC announcements.
- **Never link to direct competitors** (MyFitnessPal, Cronometer, MealPrepPro, Eat This Much, Lose It!, Carbon, RP Diet App). Mention them by name without a link if a comparison is needed.
- Open external links in a new tab (the CMS likely handles this; mention in the tactical note if not).
- Add `rel="nofollow"` only when linking to anything you don't want to vouch for (the CMS likely handles this for external links).

## Images

- **Featured/hero image** is required.
- Alt text describes the image *and* includes the primary keyword if natural. Bad: "image1.jpg". Good: "high-protein meal prep containers with chicken, rice, and broccoli".
- File names should be keyword-rich: `high-protein-meal-prep-containers.jpg`, not `IMG_4831.jpg`.
- Aim for at least one image per ~500 words in long-form posts.
- Where the post would benefit from a custom diagram (decision tree, comparison chart, flowchart), call this out in the frontmatter under `image_suggestions` so Dan knows to commission/generate one.

## FAQ section

For pillar guides, listicles, and comparison posts, include an FAQ block at the end. This earns "People Also Ask" snippets in Google.

- 3–8 questions phrased as a real person would ask them ("Is X better than Y?" not "X versus Y comparison").
- Each answer is 40–60 words.
- The first sentence of each answer fully answers the question (snippet-friendly).

## FAQ schema

The CMS may or may not generate FAQ schema markup automatically. In the tactical note, flag whether the post has an FAQ section so Dan can verify schema is being added.

## Word count

Match the archetype's target. Word count *signals* depth; it doesn't equal depth. A bloated 3,000-word listicle ranks worse than a tight 1,500-word one. Don't pad.

## Featured snippets

To target featured snippets, include at least one of:

- A direct, definitional answer to a question, ~40–60 words, immediately after a question-style H2.
- A numbered or bulleted list (Google often pulls these as snippets).
- A comparison table.

## Mobile readability

Most blog readers are on mobile. Make sure the post:

- Has paragraphs of 2–4 sentences (longer paragraphs become walls of text on mobile).
- Uses formatting (bold, lists, headers) every 2–3 paragraphs to give the eye a break.
- Has a clear visual hierarchy.

## E-E-A-T (Expertise, Experience, Authoritativeness, Trustworthiness)

Google rewards content that demonstrates real-world experience. Where possible:

- Reference specific protocols, numbers, or experiences ("I tested this for 12 weeks", "we ran the numbers across 1,000 plans").
- Cite primary sources, not Pinterest-style aggregators.
- Be specific. Vagueness signals AI-generated content.
- Acknowledge tradeoffs and uncertainty rather than always sounding 100% confident.

## Final pre-publish checklist

Before saving the file, confirm:

- [ ] Title is 50–60 chars with primary keyword near the front
- [ ] Meta description is 150–160 chars with keyword and hook
- [ ] URL slug is short, hyphenated, keyword-focused
- [ ] H1 matches title
- [ ] At least 3 H2s, each with keyword or semantic variant where natural
- [ ] Primary keyword appears in first 100 words
- [ ] 2–4 internal links with descriptive anchor text
- [ ] 1–3 external authoritative links (where relevant)
- [ ] Featured image alt text written
- [ ] At least one in-body CTA + closing CTA
- [ ] FAQ section if archetype calls for one
- [ ] Word count matches archetype target (±20%)
- [ ] No competitor links
- [ ] No AI-content tells from the avoid list in `voice-and-style.md`
- [ ] Quotes from external sources are paraphrased or under 15 words; one quote per source max
