# Intake

Collect all client assets and generate CLIENT.md and DESIGN.md for a new project.
Run this first — every other skill depends on these files.

---

## Core Rules

- Ask questions in groups — never dump a wall of fields at once
- Validate all inputs before writing any file
- Write CLIENT.md and DESIGN.md atomically — finish collecting everything before writing
- If CLIENT.md already exists, ask: "CLIENT.md already exists. Start fresh or update an existing field?"
- Illustrations and images are sourced via Playwright CLI browsing royalty-free sites — do not ask the user to choose a specific source

---

## Workflow

### Step 0 — Check for existing CLIENT.md

Read CLIENT.md if it exists. If it does, ask the user whether to start fresh or update specific fields.

### Step 1 — Group 1: Project Basics

Ask:
- Client name (company name as it appears on the site)
- Client prefix — 2–3 character shorthand for widget IDs (e.g. "ac" for Acme Corp, "mb" for Main Street Bakery). Must be lowercase letters only.
- Public-facing site URL (e.g. `https://example.com`)
- WordPress URL used by Novamira MCP — may differ from site URL on local dev (e.g. `https://mysite.local`)
- MCP server name — must follow the pattern `novamira-[project-name]` and match the key in `.mcp.json`
- Local dev tool (Local by Flywheel / MAMP / Docker / Kinsta DevKit / other)
- Deployment target (WP Engine / Kinsta / Hostinger / SiteGround / other)

### Step 2 — Group 2: Brand Colors

Ask for hex values. Accept "pick for me" — if the user says this, suggest a palette based on the industry and confirm before proceeding.

Colors needed:
- **Primary** — CTAs, highlights, links, icon fills, eyebrow labels
- **Secondary** — Urgency, warnings, trust badges (use sparingly)
- **Accent** — Supporting icon highlights (use sparingly)
- **Off-White** — Page/section alternating background fill
- **Dark** — Body copy, headings on light backgrounds

Validate: each hex must match `#[0-9A-Fa-f]{6}`. Reject and re-ask if invalid.

Derived tokens (calculate automatically — do not ask):
- `body-muted`: Dark color at 55% opacity on white background
- `border`: Dark color at 10% opacity
- `primary-muted`: Primary color at 12% opacity

### Step 3 — Group 3: Typography

Ask:
- Heading font name (H1–H4) — accept "pick for me" to suggest based on brand tone
- Body / UI font name — accept "pick for me"

Note: fonts must be available on Google Fonts. If the user provides a custom font, ask for the CSS embed URL.

### Step 4 — Group 4: Brand Voice

Ask:
- Tone (e.g. "professional but approachable", "technical and direct")
- Target audience (who visits the site, what they're trying to do)
- Key differentiators — 3 max, in the client's own words
- Competitors (for context, not copying)
- Words/phrases to avoid
- Words/phrases to emphasize

### Step 5 — Group 5: Site Structure

Ask:
- How many pages?
- For each page: name, slug (must start with `/`), one-sentence page purpose, primary keyword

Validate: slugs must start with `/` and contain only URL-safe characters (`a-z`, `0-9`, `-`, `/`). At least 1 page required.

### Step 6 — Group 6: Copy and Assets

Ask:
- Does the client have existing copy? YES / NO
  - If YES: file path relative to repo root (e.g. `copy/provided-copy.md`) or ask to paste it
  - If NO: confirm the content-writer skill will generate it after intake
- Logo file path (relative to repo root, e.g. `assets/logo.svg`) — or "TBD" if not yet received
- Logo format: SVG preferred, PNG acceptable

**Do not ask about illustration source** — illustrations and images are sourced via Playwright CLI at build time. This is handled automatically by the page builder.

### Step 7 — Group 7: WordPress Configuration

Ask:
- Novamira plugin active on WordPress? YES / NO (if NO, pause and instruct user to install it first)
- Elementor version: Free or Pro
- Active WordPress theme (run `wp theme list --status=active` in WP or check wp-admin)

---

## Validation Checklist

Before writing any file, verify:

- [ ] All hex colors match `#[0-9A-Fa-f]{6}`
- [ ] All slugs start with `/` and contain only `a-z`, `0-9`, `-`, `/`
- [ ] At least 1 page defined
- [ ] WordPress URL is a valid URL (starts with `http://` or `https://`)
- [ ] MCP server name follows pattern `novamira-[project-name]`
- [ ] Client prefix is 2–3 lowercase letters

If any validation fails, re-ask only the failing field.

---

## Writing CLIENT.md

After collecting and validating all inputs:

1. Read `CLIENT.md.template`
2. Fill in every field with the collected values
3. Write the result to `CLIENT.md` (this file is gitignored)

Create the `copy/` directory if it doesn't exist.

---

## Generating DESIGN.md

After CLIENT.md is written, generate DESIGN.md from the collected data:

1. Read `DESIGN.md.template`
2. Map collected values to template tokens:
   - `[primary]` → primary hex from CLIENT.md
   - `[secondary]` → secondary hex
   - `[accent]` → accent hex
   - `[off-white]` → off-white hex
   - `[dark]` → dark hex
   - `[body-muted]` → dark color at 55% opacity (calculate the rgba value)
   - `[border]` → dark color at 10% opacity
   - `[primary-muted]` → primary color at 12% opacity
   - `[Heading Font]` → heading font name
   - `[Body Font]` → body font name
   - `[dark-rgb]` → dark hex converted to R,G,B integers (e.g. `#1A1A2E` → `26,26,46`)
3. Generate the Visual Theme & Atmosphere section (Section 1) based on the colors and fonts chosen
4. Generate the Page-by-Page Section Guide (Section 9) from the site structure collected in Step 5
5. Write the result to `DESIGN.md` (this file is gitignored)

---

## Completion Report

After writing both files, report:

```
Intake complete.

CLIENT.md written — [X] pages defined, [client name] project.
DESIGN.md written — [heading font] + [body font], primary [primary hex].

Next steps (can run simultaneously):
  /content-writer  — generates page copy (SEO + humanized), writes copy/[slug].md for each page
  /setup           — creates WordPress pages, sets global colors/fonts, records post IDs

Run both, then /orchestrate to build all pages.
```
