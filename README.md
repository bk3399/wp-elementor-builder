# WordPress / Elementor Website Builder

An AI-driven website builder powered by Claude Code and Novamira MCP. Clone this repo, fill in your client's details, and build a polished multi-page WordPress/Elementor site from scratch — with parallel sub-agents, SEO-optimized copy, and verified responsive layouts at every breakpoint.

---

## How It Works

```
/intake          ← collect client assets → write CLIENT.md + DESIGN.md
    │
    ├── /content-writer   ← generate SEO + humanized copy → write copy/[slug].md
    │                        (runs in parallel with /setup)
    │
    └── /setup            ← create WP pages, set global colors/fonts → record post IDs
                             (runs in parallel with /content-writer)

/orchestrate     ← spawn one page-builder agent per page (parallel)
                    each agent: reads CLIENT.md + DESIGN.md + copy/[slug].md
                    → builds Elementor JSON → verifies at 3 breakpoints

/revision        ← targeted single-element patch for any page
```

Steps `/content-writer` and `/setup` are independent — run them simultaneously in two Claude Code sessions to save time.

---

## Prerequisites

| Requirement | Notes |
|---|---|
| [Claude Code CLI](https://docs.anthropic.com/en/docs/claude-code) | `npm install -g @anthropic-ai/claude-code` |
| Node.js 18+ | Required for MCP servers (`node --version` to check) |
| npx | Comes with Node.js |
| Playwright CLI | `npm install -g playwright && npx playwright install chromium` |
| WordPress installation | Self-hosted, with wp-admin access |
| Novamira plugin | Free version at [novamira.ai](https://novamira.ai) — setup steps below |

---

## Setup

### Part 1 — Install Novamira on WordPress

Novamira is the WordPress plugin that gives Claude Code direct access to your site. This is the only MCP you need to set up manually.

**1. Download the plugin**

Go to [novamira.ai](https://novamira.ai) and download the free Novamira ZIP file.

**2. Upload and activate**

In your WordPress admin:
- Go to **Plugins > Add New Plugin > Upload Plugin**
- Select the ZIP file and click **Install Now**
- Click **Activate Plugin**

**3. Enable AI abilities**

- Go to **Novamira > Settings** in your WordPress admin sidebar
- Check **"Enable AI Abilities"**
- A security dialog will appear: *"AI agents will be able to execute PHP code and access the filesystem. For development and staging environments only."*
- Click **OK**, then save settings
- You'll see a red **"Novamira ON"** indicator in the WordPress admin bar — this confirms it's active

> **Local development without HTTPS?** Add this line to your `wp-config.php`:
> ```php
> define( 'WP_ENVIRONMENT_TYPE', 'local' );
> ```
> This lets Novamira accept connections over HTTP without SSL errors.

**4. Create an Application Password**

- Go to **Novamira > Connect** in your WordPress admin
- In the Application Passwords section, optionally enter a name (e.g. "Claude Code")
- Click **Create New Application Password**
- **Copy the password immediately** — it won't be shown again after you leave the page

> The Novamira > Connect page also generates ready-made config snippets for Claude Code. You can copy the snippet directly from there instead of filling in `.mcp.json` manually.

---

### Part 2 — Clone and Configure the Repo

**5. Clone the repo**

```bash
git clone https://github.com/YOUR-ORG/wp-elementor-builder my-project
cd my-project
```

**6. Set up your MCP credentials**

```bash
cp .mcp.json.example .mcp.json
```

Open `.mcp.json` and fill in these three values:

```json
"WP_API_URL": "https://your-site.com/wp-json/mcp/mcp-adapter-default-server",
"WP_API_USERNAME": "your-wordpress-username",
"WP_API_PASSWORD": "the-application-password-from-step-4"
```

Also rename the server key from `novamira-[PROJECT-NAME]` to match your project, e.g. `novamira-acme-corp`. This name must match `MCP Server Name` in CLIENT.md when you run `/intake`.

> **Note on `NODE_TLS_REJECT_UNAUTHORIZED: "0"`** — this is pre-set for local development with self-signed SSL certificates (common with Local by Flywheel). Remove it for production deployments.

> **Username is case-sensitive.** Use exactly the username shown in WordPress admin > Users.

---

### Part 3 — Run the Build Workflow

**7. Open in Claude Code**

```bash
claude
```

Claude Code automatically loads both MCP servers from `.mcp.json`. You should see Novamira tools available (Execute PHP, Read File, Write File, etc.).

**Verify the connection** by typing:
```
Run execute-php with: echo 'connected';
```
If it returns `connected`, you're ready to build.

**8. Run intake**

```
/intake
```

Follow the prompts — about 7 groups of questions covering colors, fonts, pages, and copy preferences. Takes ~5 minutes. Produces `CLIENT.md` and `DESIGN.md`.

**9. Run content and setup simultaneously**

Open a second Claude Code session in the same repo directory and run both at once:

| Session 1 | Session 2 |
|---|---|
| `/content-writer` | `/setup` |
| Generates SEO copy for every page | Creates WP pages, sets Elementor global colors + fonts |
| Writes `copy/[slug].md` | Writes post IDs back to CLIENT.md |

Neither blocks the other — they work independently.

**10. Build all pages**

Once both are done:

```
/orchestrate
```

One agent per page spawns in parallel. Each one builds all sections, verifies at desktop/tablet/mobile, and self-heals. When done, you get screenshots of every page at all three breakpoints.

**11. Review and revise**

Check the screenshots. For any targeted fix:

```
/revision
```

Tell me what to change in plain English — "update the hero headline on the About page" or "swap the Contact page illustration." One element, one patch, one verify.

---

## Skill Reference

| Skill | When to use | What it does |
|---|---|---|
| `/intake` | First — before anything else | Prompts for all client assets, writes `CLIENT.md` and `DESIGN.md` |
| `/content-writer` | After intake, before orchestrate | Two-pass SEO + humanizer — writes `copy/[slug].md` for each page |
| `/setup` | After intake, before orchestrate | Creates WP pages, sets Elementor global colors/fonts, records post IDs |
| `/orchestrate` | After setup + content-writer | Spawns one page-builder agent per page in parallel |
| `/page-builder` | Manual build or debugging | Builds a single page from scratch using Elementor |
| `/revision` | After build, for targeted fixes | Patches one element on one page — one change, verify, done |

---

## Playwright CLI Setup

Playwright CLI is used for two things in this repo: **QA screenshots** (verifying page layout at desktop/tablet/mobile after every build) and **image sourcing** (browsing royalty-free sites to find illustrations and photos).

Every page-builder agent that `/orchestrate` spawns gets its own independent Playwright CLI process via Bash. This is intentional — the Playwright MCP is a shared browser session and would cause conflicts when multiple agents run in parallel. CLI spawns a fresh process per call, so 5 agents building 5 pages simultaneously each have their own browser with no interference.

### Install

```bash
npm install -g playwright
npx playwright install chromium
```

### Verify it works

```bash
npx playwright screenshot --viewport-size "1440, 900" "https://example.com" "test.png"
```

If `test.png` appears in the current directory, you're ready.

### How it's used

**QA screenshots (after every section build):**
```bash
npx playwright screenshot --viewport-size "1440, 900" --full-page --ignore-https-errors "https://your-site.com/slug/" "page-desktop.png"
npx playwright screenshot --viewport-size "1024, 900" --full-page --ignore-https-errors "https://your-site.com/slug/" "page-tablet.png"
npx playwright screenshot --viewport-size "390, 844"  --full-page --ignore-https-errors "https://your-site.com/slug/" "page-mobile.png"
```

**Image sourcing (when building a section that needs an illustration or photo):**
```bash
npx playwright screenshot --full-page "https://www.svgrepo.com/search/?q=KEYWORD" "search-results.png"
```

The agent reads the screenshot, picks a suitable image, grabs the direct URL, and uploads it to WordPress via Novamira.

---

## MCP Endpoint Format

Once Novamira is installed and AI abilities are enabled, the MCP endpoint is always:

```
https://your-site.com/wp-json/mcp/mcp-adapter-default-server
```

Replace `your-site.com` with your WordPress URL. For local dev with Local by Flywheel, it looks like:

```
https://mysite.local/wp-json/mcp/mcp-adapter-default-server
```

This is the value that goes in `WP_API_URL` in `.mcp.json`.

See [Novamira documentation](https://novamira.ai/docs) for the full reference.

---

## What Gets Created

After a full run:

```
CLIENT.md          ← filled in by /intake (gitignored)
DESIGN.md          ← generated by /intake (gitignored)
.mcp.json          ← your credentials (gitignored)
copy/
  home.md          ← generated by /content-writer
  about.md
  [slug].md        ← one file per page
*.png              ← screenshots from page-builder agents (gitignored)
```

None of the generated files are committed. Everything regenerates from `CLIENT.md`.

---

## Troubleshooting

### Novamira / MCP connection issues

**"Connection refused" or Novamira tools not appearing in Claude Code**
AI abilities are disabled by default. Go to **Novamira > Settings** in wp-admin, check **Enable AI Abilities**, and confirm the red "Novamira ON" badge appears in the admin bar. Then restart Claude Code.

**"Authentication failed"**
Your WordPress username is case-sensitive — use exactly the username shown in wp-admin > Users. Regenerate the Application Password in **Novamira > Connect** if needed.

**HTTPS errors on local development**
Add `define( 'WP_ENVIRONMENT_TYPE', 'local' );` to `wp-config.php`. Also ensure `NODE_TLS_REJECT_UNAUTHORIZED: "0"` is set in `.mcp.json` (it's included by default in `.mcp.json.example`).

**"npx: command not found"**
Install Node.js 18+ from [nodejs.org](https://nodejs.org), then reopen your terminal.

**MCP tools not appearing after configuring `.mcp.json`**
Restart Claude Code completely after any change to `.mcp.json`. The MCP servers are only loaded at startup.

### Build issues

**"input is not of type object" from Novamira MCP**
Your PHP snippet is over ~800 characters. Split the operation into two sequential `execute-php` calls.

**Page content appears twice on the site**
You passed `post_content` to `wp_update_post`. Never do this — Elementor renders its own output; adding `post_content` duplicates it. Use only `update_post_meta` for `_elementor_data`.

**Section background color not showing**
Always set `'background_background' => 'classic'` alongside `background_color`. Elementor ignores `background_color` without it.

**SVG illustration is invisible (0×0)**
SVGs have no intrinsic dimensions. Always set `width: 100%` on the image widget AND add `custom_css: 'selector img{width:100%;height:auto;display:block;}'`.

**Multi-column grid stacking vertically instead of showing as columns**
Add `!important` CSS to the row container and set `content_width: full`. See CLAUDE.md for the exact CSS snippets.

**Playwright screenshot command fails**
Run `npx playwright install chromium` to install the browser. Run the screenshot command from the repo root directory.

---

## File Reference

| File | Purpose | Committed? |
|---|---|---|
| `README.md` | This file | Yes |
| `CLAUDE.md` | Universal rules for Claude Code (PHP, responsive, workflow) | Yes |
| `CLIENT.md.template` | Blank intake form — copy of what `/intake` fills out | Yes |
| `DESIGN.md.template` | Blank design system skeleton — filled by `/intake` | Yes |
| `.mcp.json.example` | Credentials template with placeholders | Yes |
| `.gitignore` | Excludes client data, credentials, screenshots | Yes |
| `CLIENT.md` | Filled in by `/intake` — single source of truth | No (gitignored) |
| `DESIGN.md` | Generated by `/intake` from CLIENT.md | No (gitignored) |
| `.mcp.json` | Your MCP credentials | No (gitignored) |
| `copy/[slug].md` | Page copy generated by `/content-writer` | No (gitignored) |
| `.claude/skills/` | All skill SKILL.md files | Yes |
