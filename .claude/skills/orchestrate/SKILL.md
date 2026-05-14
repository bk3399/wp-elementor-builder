# Orchestrate

Read CLIENT.md, verify all prerequisites, then spawn one page-builder agent per page in parallel.
Collect screenshots and build status. Report a summary when all agents complete.

Run after `/setup` and `/content-writer` are both done.

---

## Before You Start

Read CLIENT.md and DESIGN.md in full.

---

## Prerequisite Checks (fail loudly if any fail)

1. **CLIENT.md exists** — if missing, tell the user to run `/intake` first
2. **DESIGN.md exists** — if missing, tell the user to run `/intake` first
3. **Post IDs are filled in** — check the Post IDs section in CLIENT.md. If any page has no ID, tell the user to run `/setup` first
4. **Copy files exist** — check that `copy/[slug].md` exists for each page in CLIENT.md. If any are missing, tell the user to run `/content-writer` first (or confirm they want to build without copy for that page)
5. **Novamira connection** — run `execute-php` with `echo 'connected';` — if it fails, stop and report

---

## Workflow

### Step 1 — Parse CLIENT.md

Extract from CLIENT.md:
- Site URL
- Client name
- Client prefix
- Reference page post ID (Homepage / Reference Page)
- All pages: name, slug, post ID

### Step 2 — Spawn Page-Builder Agents

For each page in CLIENT.md, spawn an Agent (run_in_background: true) with this prompt filled in for that page:

```
You are building the [PAGE NAME] page (slug: [SLUG], post ID: [POST ID]) of the [CLIENT NAME] website.

Read these files in full before doing anything else:
1. CLAUDE.md — PHP execution rules, responsive checklist, tool priority
2. CLIENT.md — site URL, post IDs, colors, fonts, client prefix
3. DESIGN.md — component specs, section patterns, typography scale
4. copy/[SLUG].md — all copy for this page (use it, do not invent copy)

Site URL: [SITE URL from CLIENT.md]
Reference page post ID: [HOMEPAGE POST ID from CLIENT.md]
MCP server name: [MCP SERVER NAME from CLIENT.md]

Use the page-builder skill workflow to build this page from scratch using Elementor via Novamira MCP.

Build all sections defined in DESIGN.md for this page. After each section, screenshot at all three breakpoints (desktop 1440px, tablet 1024px, mobile 390px) and verify against the checklist in CLAUDE.md. Self-heal silently. 

Report back when:
- All sections pass at all 3 breakpoints — include all screenshots
- OR stuck after 3 fix attempts on any section — report which section and what failed
```

Spawn ALL page agents simultaneously (run_in_background: true on each Agent call).

### Step 3 — Wait and Collect Results

Wait for all agents to complete. Each agent returns:
- Screenshots (desktop + tablet + mobile) for each section
- Pass/fail status per section
- Any sections that could not be resolved

### Step 4 — Report Summary

```
Orchestration complete.

Pages built: [X] / [total]

[Page Name] (/slug) — ✓ PASS — [N] sections verified at 3 breakpoints
[Page Name] (/slug) — ⚠ NEEDS REVIEW — [section name] failed after 3 attempts
...

Screenshots attached below. Review each page, then use /revision for any targeted fixes.
```

Attach all screenshots grouped by page.

---

## Running a Single Page (manual mode)

If the user invokes `/orchestrate [page-slug]` with a specific slug, build only that page (same agent prompt, same verify loop). Useful for rebuilding a single page after a revision.

---

## Notes

- Each agent uses Playwright CLI (`npx playwright screenshot`) — not the Playwright MCP — so there are no browser conflicts between parallel agents
- If a page has no `copy/[slug].md`, the agent will stop and ask rather than fabricate copy
- Do not report intermediate progress to the user — only the final summary
