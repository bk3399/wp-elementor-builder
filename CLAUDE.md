# CLAUDE.md — WordPress / Elementor Website Builder

## Project Overview

**Project Type:** WordPress website build  
**Goal:** Design and build a polished, conversion-focused website using Elementor.

> **Source of truth:** All project-specific values (client name, site URL, post IDs, brand colors, fonts, prefix) are stored in [`CLIENT.md`](./CLIENT.md). Read it at the start of every task.  
> **Design system:** All pages are built from the design system defined in [`DESIGN.md`](./DESIGN.md). Read it before building or editing any page. The homepage (reference page ID in CLIENT.md) is the reference implementation.

---

## Stack

| Layer | Tool |
|---|---|
| CMS | WordPress |
| Page builder | Elementor Free or Pro (check CLIENT.md) |
| MCP connection | Novamira (`@automattic/mcp-wordpress-remote`) |
| Illustrations & images | Playwright CLI — browse royalty-free sites, grab URL, upload via Novamira |
| Screenshots | Playwright CLI (`npx playwright screenshot`) |

> Before making any structural changes, confirm the active theme. Run `wp theme list --status=active` or check wp-admin > Appearance > Themes.

---

## WordPress MCP — Novamira

Claude Code is connected to the WordPress installation via the **Novamira MCP server**. Use it to read and edit WordPress content directly without touching wp-admin.

**Config:** `.mcp.json` at the project root (auto-approved via `.claude/settings.json`)  
**MCP server name:** Read from CLIENT.md — `MCP Server Name` field  
**Package:** `@automattic/mcp-wordpress-remote`

### Available abilities

| Ability | What it does |
|---|---|
| `execute-php` | Run arbitrary PHP in the WordPress context — use for reading/writing Elementor data, post meta, options |
| `read-file` | Read any file in the WP installation |
| `write-file` | Write/overwrite a file |
| `edit-file` | Make targeted edits to an existing file |
| `list-directory` | List files in a directory |

### How to edit Elementor pages

Elementor page content is stored as JSON in the `_elementor_data` post meta field. To edit a page:

1. Get the page ID from CLIENT.md (Post IDs section)
2. Read the data: `get_post_meta($id, '_elementor_data', true)`
3. Decode, find the target widget by `widgetType` and text content, modify, re-encode
4. Save: `update_post_meta($id, '_elementor_data', wp_slash($json))`
5. Flush CSS cache: `delete_post_meta($id, '_elementor_css')` and `Elementor\Plugin::$instance->files_manager->clear_cache()`

> Always confirm the target page and section before writing. Decode → modify → re-encode in a single PHP execution to avoid partial saves.

### PHP execution rules

- **Never include `<?php`** — the `execute-php` ability runs code inside an existing PHP context. Adding the opening tag causes a parse error.
- **Always encode JSON with** `JSON_UNESCAPED_UNICODE | JSON_UNESCAPED_SLASHES` — Elementor expects clean JSON.
- **Always `wp_slash()` before saving** — `update_post_meta($id, '_elementor_data', wp_slash($json))` — without this, WordPress strips backslashes from the JSON.
- **Full cache flush after every save:**
  ```php
  delete_post_meta($id, '_elementor_css');
  Elementor\\Plugin::$instance->files_manager->clear_cache();
  wp_update_post(['ID' => $id, 'post_modified' => current_time('mysql')]);
  ```
- **Namespace backslash in tool call parameters** — PHP namespace separators (`\`) must be written as `\\` inside tool call JSON string values. Single `\P` is not a valid JSON escape sequence and causes the MCP proxy to fail silently with "input is not of type object". Always write `Elementor\\Plugin`, never `Elementor\Plugin`, in tool call code strings.
- **Keep each PHP code block under ~800 characters** — longer blocks fail through the MCP proxy with "input is not of type object". Split long operations into multiple sequential `execute-php` calls: patch and save, then add the next piece and save, then flush cache as a final call.
- **Use a recursive `patch_el()` helper** for all element edits — avoids partial saves and keeps scripts readable:
  ```php
  function patch_el(&$els, $id, $fn) {
      foreach($els as &$el) {
          if(($el['id']??'') === $id) { $fn($el); return true; }
          if(!empty($el['elements']) && patch_el($el['elements'], $id, $fn)) return true;
      }
      return false;
  }
  ```
- **For top-level sections, direct traversal is shorter** — when the target is always a direct child of the root data array, skip the recursive helper:
  ```php
  foreach($d as &$sec) {
      if($sec['id'] === 'target_id') { /* modify $sec */ break; }
  }
  ```
- **Never call `wp_update_post` with a `post_content` argument** — doing so writes raw HTML into `post_content` and causes content to appear twice on the page. Only use `update_post_meta` for `_elementor_data`, and use `wp_update_post(['ID'=>$id,'post_modified'=>current_time('mysql')])` with no `post_content` key.
- **Always set `background_background => 'classic'`** alongside `background_color` on every section container — without this key, Elementor ignores the `background_color` value.

### Template IDs

Read from CLIENT.md — Template IDs section:

| Template | Field in CLIENT.md |
|---|---|
| Global Header | `Global Header` |
| Global Footer | `Global Footer` |
| Reference Page (Homepage) | `Homepage / Reference Page` |

---

## Illustrations & Images — Playwright CLI

All illustrations and images are sourced at build time using Playwright CLI to browse royalty-free sites. No external MCP server is needed.

**Royalty-free sources (use in this order of preference):**
- **SVG illustrations:** [SVGRepo](https://www.svgrepo.com), [Storyset](https://storyset.com), [Humaaans](https://humaaans.com)
- **Photos:** [Unsplash](https://unsplash.com), [Pexels](https://www.pexels.com)

**Workflow for sourcing an image:**

Use Playwright CLI via Bash for all image sourcing — never the Playwright MCP. The MCP is a shared browser session; page-builder agents run in parallel and will conflict if they share it. CLI spawns an independent process per call.

1. Screenshot the search results page to find a suitable image:
   ```bash
   npx playwright screenshot --full-page "https://www.svgrepo.com/search/?q=KEYWORD" "search-results.png"
   ```
2. Read the screenshot to identify a good match, then get its direct URL
3. Upload to WordPress media library via Novamira `execute-php`:
   ```php
   $url = 'DIRECT_IMAGE_URL';
   $tmp = download_url($url);
   $file = ['name'=>'image.svg','tmp_name'=>$tmp];
   $id = media_handle_sideload($file, 0);
   echo $id . '|' . wp_get_attachment_url($id);
   ```
4. Use the returned attachment ID and URL in the Elementor image widget

All sources listed above are free for commercial use without attribution required.

---

## Responsive Build Checklist

Apply these settings to **every new section and widget** when building pages.

### Every section container

```php
'padding_tablet' => ['unit'=>'px','top'=>'60','right'=>'32','bottom'=>'60','left'=>'32','isLinked'=>false],
'padding_mobile' => ['unit'=>'px','top'=>'48','right'=>'24','bottom'=>'48','left'=>'24','isLinked'=>false],
```

### Every multi-column row container (2+ columns side by side)

```php
'flex_direction_mobile' => 'column',

// Stack to column on tablet for 3+ column grids (card grids, testimonials, steps)
'flex_direction_tablet' => 'column',

'flex_gap_mobile' => ['unit'=>'px','size'=>20,'column'=>'20','row'=>'20'],
'flex_gap_tablet' => ['unit'=>'px','size'=>20,'column'=>'20','row'=>'20'],
```

For **2-column split layouts** (hero, CTA, dark section) — stack on mobile only, keep side-by-side on tablet:
```php
'flex_direction_mobile' => 'column',
'width_tablet' => ['unit'=>'%','size'=>'55'],   // text column
'width_tablet' => ['unit'=>'%','size'=>'45'],   // image column
```

### Every child container inside a stacking row

```php
'width_mobile' => ['unit'=>'%','size'=>'100'],
'width_tablet' => ['unit'=>'%','size'=>'100'],  // only for 3+ column grids
```

### Every heading widget (H1 and H2)

```php
// H1 (hero only)
'typography_font_size_tablet' => ['unit'=>'px','size'=>36,'sizes'=>[]],
'typography_font_size_mobile' => ['unit'=>'px','size'=>34,'sizes'=>[]],
'align_mobile'                => 'center',

// H2 (all section headings — must be identical across all sections)
'typography_font_size_tablet' => ['unit'=>'px','size'=>30,'sizes'=>[]],
'typography_font_size_mobile' => ['unit'=>'px','size'=>26,'sizes'=>[]],
```

### Every button widget

```php
// CORRECT responsive alignment key — 'button_align_mobile' does NOT exist in Elementor
'align_mobile'  => 'center',
'align_tablet'  => 'center',  // only when section stacks on tablet
```

### Every SVG image widget

SVGs have no intrinsic dimensions and collapse to 0×0 if no width is set. **Always do both:**

```php
'width'        => ['unit'=>'%','size'=>100,'sizes'=>[]],
'align'        => 'center',
'align_mobile' => 'center',
'custom_css'   => 'selector img { width:100%; height:auto; display:block; }',
```

### Hiding elements on mobile/tablet

**Do not use `_hidden_mobile`** — it is unreliable in Elementor Flexbox containers. Use CSS instead:

```php
'custom_css' => '@media (max-width:767px) { selector .elementor-element-WIDGET_ID { display:none !important; } }'
```

### Centering text in stacked sections

```php
// Heading
'align_mobile' => 'center',
// Button
'align_mobile' => 'center',  // NOT 'button_align_mobile'
// Eyebrow HTML widget — add to section's custom_css:
'custom_css' => '@media (max-width:767px) { selector .elementor-widget-html { text-align:center; } }'
```

### Dark sections on tablet

```php
'flex_direction_tablet'   => 'column',
'flex_align_items_tablet' => 'center',
'padding_tablet'          => ['unit'=>'px','top'=>'60','right'=>'32','bottom'=>'60','left'=>'32','isLinked'=>false],

// Text container
'width_tablet'            => ['unit'=>'%','size'=>'100'],
'flex_align_items_tablet' => 'center',

// Image container
'width_tablet'            => ['unit'=>'%','size'=>'100'],
'custom_css'              => '@media (max-width:1024px) { selector .elementor-widget-image img { max-width:320px; width:100%; height:auto; margin:0 auto; display:block; } }',
```

### Multi-column card grids that won't render as columns

Add `!important` CSS to the row container and set `content_width: full`:

```php
// 3-column grid
'content_width' => 'full',
'custom_css'    => 'selector{display:flex!important;flex-wrap:wrap!important;gap:16px!important;}selector>.e-con{flex:0 0 calc(33.333% - 11px)!important;max-width:calc(33.333% - 11px)!important;min-width:0;}@media(max-width:767px){selector{flex-direction:column!important;}selector>.e-con{flex:0 0 100%!important;max-width:100%!important;width:100%!important;}}',

// 4-column grid
'content_width' => 'full',
'custom_css'    => 'selector{display:flex!important;flex-wrap:wrap!important;gap:16px!important;}selector>.e-con{flex:0 0 calc(25% - 12px)!important;max-width:calc(25% - 12px)!important;min-width:0;}@media(max-width:1024px){selector>.e-con{flex:0 0 calc(50% - 8px)!important;max-width:calc(50% - 8px)!important;}}@media(max-width:767px){selector{flex-direction:column!important;}selector>.e-con{flex:0 0 100%!important;max-width:100%!important;width:100%!important;}}',
```

### Equal-height cards with bottom-pinned button

```php
'flex_justify_content' => 'space-between',
// Do NOT set flex_align_items: flex-start — that prevents stretching.
```

### Reliable right-alignment in flex rows

Use `margin-left: auto` in `custom_css` — it cannot be overridden by Elementor's generated styles:

```css
@media (max-width: 767px) {
    selector .elementor-element-NAV_ID { margin-left: auto !important; }
}
```

---

## Build Conventions

### General

- **Read `CLIENT.md` before starting any task** — it has the site URL, post IDs, colors, fonts, and client prefix
- **Read `DESIGN.md` before building any page** — it is the single source of truth for colors, typography, components, and section patterns
- Build all pages inside **Elementor** — do not edit page content directly in the WordPress block editor
- Use **Elementor Global Colors** mapped to the brand palette in CLIENT.md — do not hardcode hex values in individual widgets
- Use **Elementor Global Fonts** — set globally in Elementor, not per-widget
- Widget ID convention: `[client_prefix]_{section}_{element}` — read `client_prefix` from CLIENT.md (e.g. `hi_hero_h1`)

### CSS

- Custom CSS goes in **Elementor > Custom CSS** at the widget, section, or page level as appropriate
- Site-wide custom CSS goes in **Appearance > Customize > Additional CSS** or a child theme stylesheet
- Use BEM-style class naming for any custom classes: `.[prefix]-hero__title`, `.[prefix]-cta--primary`
- `!important` **is required** when overriding Elementor's inline styles inside `@media` queries — use it freely in responsive overrides, avoid it in non-responsive rules

### WordPress

- Do not modify core WordPress files
- Any functional additions go through plugins — confirm plugin choices before installing
- Keep the plugin list lean

---

## Claude Code Behavior

- **Read CLIENT.md at the start of every task** — never assume URLs, IDs, or colors
- When asked to make changes, confirm the target page and section before editing
- If a page slug or structure is ambiguous, ask before building
- Default to **mobile-first** thinking — flag any desktop-only designs that may break on mobile

### Default Tool Priority

**Novamira MCP is the primary tool for all website work.** Do NOT open Playwright or navigate to the site as a first step.

| Task type | Tool |
|---|---|
| Reading/editing page content, Elementor data, post meta | Novamira MCP (`execute-php`, `read-file`, etc.) |
| Sourcing illustrations & images | Playwright CLI — browse SVGRepo, Unsplash, Pexels |
| Verifying the result of a change (screenshots, layout check) | Playwright CLI (`npx playwright screenshot`) |
| Design audit or responsive check requested by user | Playwright CLI |
| Testing navigation, CTAs, forms, scroll behavior | Playwright MCP |

**Never use Playwright as a starting point.** The workflow always starts with Novamira MCP.

### Design & Edit Workflow

Every change follows this loop — no exceptions:

1. **Make the changes** via Novamira MCP, flush cache
2. **Verify after** — screenshot at all three breakpoints using Playwright CLI:

   ```bash
   # Read site URL from CLIENT.md
   SITE_URL="[site URL from CLIENT.md]"
   SLUG="[page slug]"
   NAME="[page-name]"

   npx playwright screenshot --viewport-size "1440, 900" --full-page --ignore-https-errors "$SITE_URL/$SLUG/" "$NAME-desktop.png"
   npx playwright screenshot --viewport-size "1024, 900" --full-page --ignore-https-errors "$SITE_URL/$SLUG/" "$NAME-tablet.png"
   npx playwright screenshot --viewport-size "390, 844"  --full-page --ignore-https-errors "$SITE_URL/$SLUG/" "$NAME-mobile.png"
   ```

   | Viewport | Width | What to check |
   |---|---|---|
   | Desktop | 1440px | Layout, spacing, typography, colors |
   | Tablet | 1024px | 2-column splits stack correctly, font sizes scale, nav works |
   | Mobile | 390px | Full stack, centered text, pill buttons centered, no overflow |

   Every layout change must pass all three before reporting done.

3. **Send screenshots to user** and wait for approval before closing the task

Fix and re-verify if screenshots reveal issues. Do not report done without user confirmation.

---

## Skill Command Reference

| Skill | Trigger | What it does |
|---|---|---|
| `/intake` | First run on any new project | Prompts for all client assets, writes CLIENT.md and DESIGN.md |
| `/content-writer` | After intake, before setup | Generates or optimizes page copy (SEO + humanizer), writes `copy/[slug].md` |
| `/setup` | After intake | Creates WP pages, sets global colors/fonts, records post IDs to CLIENT.md |
| `/orchestrate` | After setup + content-writer | Spawns one page-builder agent per page in parallel, collects screenshots |
| `/page-builder` | Manual or from orchestrate | Builds a single page from scratch using Elementor via Novamira MCP |
| `/revision` | After build, for targeted edits | Patches a single element; one change, one verify |

Steps 4a (`/content-writer`) and 4b (`/setup`) can run simultaneously — content-writer doesn't touch WordPress.
