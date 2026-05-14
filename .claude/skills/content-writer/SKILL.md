---
name: content-writer
version: 1.0.0
description: |
  Generate or optimize website page copy with SEO structure and human voice.
  Use when writing copy for a new page, improving client-provided copy, or
  producing copy output for the page-builder workflow. Combines E-E-A-T SEO
  optimization (GEO/AI citation readiness, FAQ structure, keyword density)
  with humanization (removes AI writing patterns, adds personality and voice).
  Trigger when the user says "write copy", "generate content", "optimize copy",
  "humanize this", "write the pages", or when the orchestrator requests
  per-page copy before building.
allowed-tools:
  - Read
  - Write
  - Edit
  - AskUserQuestion
---

# Content Writer — SEO + Humanizer

Generate or refine website page copy. Two-pass workflow: SEO-optimized draft → humanized final.

---

## Inputs Required

Before writing, confirm you have all of the following. If any are missing, ask:

| Input | Source | Required? |
|---|---|---|
| Page name & slug | `CLIENT.md` | Yes |
| Page purpose (what it converts) | `CLIENT.md` | Yes |
| Target audience | `CLIENT.md` | Yes |
| Primary keyword(s) | `CLIENT.md` or ask | Yes |
| Brand voice notes | `CLIENT.md` | Yes |
| Section list for this page | `CLIENT.md` or `DESIGN.md` | Yes |
| Existing client copy | User-provided or none | Optional |

If `CLIENT.md` exists, read it first before asking the user anything.

---

## Workflow

### When client has provided copy
1. Read and parse the provided copy
2. Run SEO audit (Pass 1 below)
3. Identify gaps — missing sections, thin content, weak CTAs, no FAQ
4. Rewrite with SEO structure intact, filling gaps
5. Run humanizer (Pass 2 below)
6. Output final copy per section

### When no copy is provided
1. Read `CLIENT.md` for brand, audience, keywords, page purpose
2. Generate a full SEO-structured draft (Pass 1 below)
3. Run humanizer immediately on the draft (Pass 2 below)
4. Output final copy per section

---

## Pass 1 — SEO Structure

### Page-level requirements

Every page must have:
- **H1** — contains primary keyword, 6–12 words, matches search intent
- **First 100 words** — primary keyword appears naturally in the first paragraph
- **Keyword density** — primary keyword at 1–3%, semantic variations throughout
- **Internal link hooks** — at least 2–3 natural places to link to other site pages

### Section-by-section output

Write copy for each section listed in `CLIENT.md` or `DESIGN.md`. Standard sections:

**Hero**
- Eyebrow label (2–5 words, uppercase, brand accent color)
- H1 headline — direct, benefit-led, contains primary keyword
- Subheadline — 1–2 sentences expanding the H1, addresses the user's core pain point
- CTA button label — action verb + specific outcome (not just "Learn More")
- Trust signal line — 1 sentence with a concrete proof point (years, clients, rating)

**Body sections (coverage/features/services)**
- Section H2 — contains semantic keyword variation, 4–8 words
- Intro paragraph — 2–3 sentences, leads with the user's problem
- Card copy (per card) — headline 4–6 words + 1–2 sentence description, specific not vague
- No filler ("comprehensive solutions", "wide range of options") — name the actual thing

**Dark/CTA section**
- H2 — urgency or transformation framing
- Body — 2–3 sentences, addresses the "why now" objection
- CTA — specific action, not generic

**FAQ section**
Write 5–8 questions. Apply GEO optimization:
- Questions must sound like a real person talking, not keyword fragments
- Lead each answer with a direct, quotable sentence (40–80 words per answer)
- Cover the buying journey: awareness → consideration → decision
- Pull question phrasing from how customers actually ask (intake form language, reviews)

| Keyword-stuffed (avoid) | Conversational (use) |
|---|---|
| "insurance coverage options" | "What types of insurance do I actually need?" |
| "claims process timeline" | "How long does it take to get a claim paid out?" |
| "compare business insurance" | "Is my business too small to need commercial insurance?" |

**Bottom CTA**
- H2 — mirrors hero promise, different phrasing
- Body — 1–2 sentences, removes final objection
- CTA — same action as hero CTA, same specificity

### E-E-A-T signals to embed

Include at least 3 of these in every page:
- A specific number or statistic (years in business, clients served, rating, response time)
- A named process or methodology ("our 3-step claims process")
- A concrete geographic reference if location-relevant
- A direct answer to the #1 objection your audience has
- A trust marker (license, certification, association membership)

### Content length minimums (topical coverage floors, not targets)

| Page type | Minimum words |
|---|---|
| Homepage | 500 |
| Service/coverage page | 800 |
| Location page | 500 |
| Contact page | 300 |
| Customer experience | 700 |

---

## Pass 2 — Humanizer

After the SEO draft is complete, run the full humanizer pass. Do not skip this.

### Patterns to eliminate

Scan every line. Remove or rewrite every instance of:

**Inflation words** — pivotal, testament, enduring, underscores, highlights, reflects broader, marks a shift, key turning point, evolving landscape, crucial, vital, significant role, transformative

**Promotional language** — boasts, vibrant, rich (figurative), profound, breathtaking, nestled, in the heart of, groundbreaking, renowned, must-visit, stunning, showcasing

**Vague attributions** — "industry experts say", "observers note", "research shows" (without a specific source), "many clients find"

**Copula avoidance** — "serves as", "stands as", "functions as", "marks a", "represents a" → replace with "is" / "are" / "has"

**Superficial -ing phrases** — "ensuring client satisfaction", "fostering trust", "highlighting our commitment", "contributing to better outcomes" — cut these entirely or replace with a specific fact

**Negative parallelisms** — "It's not just X, it's Y" → cut

**Rule of three overuse** — don't force every idea into groups of three

**AI vocabulary** — additionally, align with, delve, interplay, intricate, landscape (abstract), tapestry, garner, foster, showcase, emphasize

**Filler phrases** — "in order to", "due to the fact that", "at this point in time", "it is important to note that", "has the ability to"

**Generic conclusions** — "the future looks bright", "exciting times ahead", "a major step in the right direction" → replace with a specific next action or concrete fact

**Excessive hedging** — "could potentially", "might possibly", "it could be argued" → commit to a statement

**Em dash overuse** — one em dash per paragraph maximum. Replace extras with commas or periods.

**Bold overuse** — bold only terms that are genuinely technical or require emphasis. Not entire phrases.

### What to add (the soul pass)

After removing patterns, actively inject:

- **Rhythm variation** — mix short sentences with longer ones. "Short. Punchy. Then a longer sentence that explains the why behind it." Not every sentence the same length.
- **Specificity** — replace every vague claim with a number, name, or concrete detail. "We respond fast" → "We respond within 2 hours on business days."
- **Direct address** — use "you" and "your" consistently. Talk to the reader, not about them.
- **One opinion or stance** — the copy should have a point of view. What does this company actually believe? State it plainly.
- **A real objection addressed** — name the thing the reader is skeptical about. "You've probably heard this before." Acknowledge it, then answer it.

### Self-audit (mandatory final step)

After the humanizer pass, ask yourself:
> "What makes this obviously AI-generated?"

List any remaining tells. Then fix them. Present the final version only after this step.

---

## Output Format

Deliver copy as a structured document, one section per block:

```
PAGE: [Page Name]
PRIMARY KEYWORD: [keyword]
WORD COUNT: [count]

---
SECTION: Hero
Eyebrow: [text]
H1: [headline]
Subheadline: [text]
CTA: [button label]
Trust signal: [text]

---
SECTION: [Section Name]
H2: [heading]
Intro: [paragraph]
Cards:
  - [Card Title]: [description]
  - [Card Title]: [description]
  - [Card Title]: [description]

---
SECTION: FAQ
Q: [question]
A: [answer]
...

---
SECTION: Bottom CTA
H2: [heading]
Body: [text]
CTA: [button label]
```

After the structured output, provide a one-paragraph **SEO summary** noting:
- Primary keyword placement
- E-E-A-T signals embedded
- FAQ count and GEO optimization notes
- Any gaps the page builder or client should fill (e.g., "insert actual client testimonial here")

---

## Integration with Page Builder

When running as part of the `/orchestrate` workflow:
- The orchestrator passes the page brief to this skill
- This skill outputs the structured copy document above
- The page builder reads that document and populates Elementor widgets
- Copy is never fabricated by the page builder — it always comes from this skill's output

The copy document is saved to `copy/[page-slug].md` in the project root so the page builder can reference it.
