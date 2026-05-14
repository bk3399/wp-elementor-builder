# Page Builder

Build a complete website page from scratch using Elementor via Novamira MCP.
Verify at all three breakpoints. Self-heal silently. Only report back when done or genuinely stuck.

---

## Before You Start

Read these files in full before touching any code:

1. **`CLAUDE.md`** — PHP execution rules, responsive checklist, tool priority
2. **`CLIENT.md`** — site URL, post IDs, colors, fonts, client prefix, MCP server name
3. **`DESIGN.md`** — component specs, section patterns, typography scale, section anatomy
4. **`copy/[slug].md`** — all text for this page comes from here

**Never invent copy. Never invent colors. Never fabricate trust signals or statistics.**  
All copy comes from `copy/[slug].md`. All colors come from CLIENT.md and DESIGN.md.

---

## Core Rules

- Read the reference page Elementor data (homepage post ID from CLIENT.md) before building any section — it is the reference implementation
- Never report intermediate progress — fix and re-verify silently
- Report back only when: all sections pass all three breakpoints, OR stuck after 3 fix attempts on one section
- Build sections top to bottom in the order listed in DESIGN.md Page Guide

---

## Full Page Build Method

For any page with more than a couple of sections, use the **write-file technique** — it bypasses the 800-char PHP code limit entirely:

1. Write the complete Elementor JSON array to a file using the `write-file` ability:
   - Path: `ABSPATH . 'pagename-data.json'` (e.g. `contact-data.json`)
2. Load and save in one compact `execute-php` call:
   ```php
   $f=ABSPATH.'pagename-data.json';
   $d=json_decode(file_get_contents($f),true);
   $j=json_encode($d,JSON_UNESCAPED_UNICODE|JSON_UNESCAPED_SLASHES);
   update_post_meta($id,'_elementor_data',wp_slash($j));
   ```
3. Flush cache as a separate call.

Do not attempt to write full page Elementor arrays inline in `execute-php` — they will exceed the 800-char limit and fail silently.

---

## PHP Execution Rules

- **No `<?php`** — code runs inside an existing PHP context
- **JSON encoding:** always `JSON_UNESCAPED_UNICODE | JSON_UNESCAPED_SLASHES`
- **Always `wp_slash()` before saving:** `update_post_meta($id, '_elementor_data', wp_slash($json))`
- **Namespace backslash:** write `Elementor\\Plugin` (double backslash) in tool call parameters — single `\P` is invalid JSON
- **Code length:** keep each `execute-php` call under ~800 characters — split long operations into sequential calls
- **Cache flush after every save:**
  ```
  delete_post_meta($id, '_elementor_css');
  Elementor\\Plugin::$instance->files_manager->clear_cache();
  wp_update_post(['ID'=>$id,'post_modified'=>current_time('mysql')]);
  ```
- **Recursive helper for element edits:**
  ```php
  function pe(&$els,$id,$fn){foreach($els as &$el){if(($el['id']??'')===$id){$fn($el);return true;}if(!empty($el['elements'])&&pe($el['elements'],$id,$fn))return true;}return false;}
  ```
- **Direct foreach for top-level sections:**
  ```php
  foreach($d as &$sec){if($sec['id']==='target_id'){/* modify */break;}}
  ```
- **Always set `background_background => 'classic'`** alongside `background_color` — without it, Elementor ignores the color value
- **Never call `wp_update_post` with `post_content`** — causes content to render twice on the page

---

## Illustrations & Images — Playwright CLI

All illustrations and images are sourced using Playwright CLI to browse royalty-free sites.

**Preferred sources:**
- SVG illustrations: SVGRepo (`https://www.svgrepo.com`), Storyset (`https://storyset.com`)
- Photos: Unsplash (`https://unsplash.com`), Pexels (`https://www.pexels.com`)

**Workflow for every image in a section:**

Use Playwright CLI via Bash — never the Playwright MCP. Each page-builder agent runs in parallel; the Playwright MCP is a shared browser session and will conflict. CLI spawns an independent process per call.

1. Use Bash to open the site and extract an image URL:
   ```bash
   npx playwright screenshot --full-page "https://www.svgrepo.com/search/?q=KEYWORD" "search-results.png"
   ```
   Read the screenshot to identify a suitable image, then get its direct URL.

2. Upload to WordPress media library via Novamira `execute-php`:
   ```php
   $url = 'DIRECT_IMAGE_URL';
   $tmp = download_url($url);
   $file = ['name'=>'image.svg','tmp_name'=>$tmp];
   $id = media_handle_sideload($file, 0);
   echo $id . '|' . wp_get_attachment_url($id);
   ```
3. Parse the returned `id|url` string and use both values in the Elementor image widget

---

## Screenshot Method — Playwright CLI

Each agent runs its own independent browser process via Bash. This enables true parallel builds with no browser conflicts.

```bash
# Read site URL from CLIENT.md
SITE_URL="[site URL from CLIENT.md]"
SLUG="[page-slug]"
NAME="[page-name]"

# Desktop
npx playwright screenshot --viewport-size "1440, 900" --full-page --ignore-https-errors "$SITE_URL/$SLUG/" "$NAME-desktop.png"

# Tablet
npx playwright screenshot --viewport-size "1024, 900" --full-page --ignore-https-errors "$SITE_URL/$SLUG/" "$NAME-tablet.png"

# Mobile
npx playwright screenshot --viewport-size "390, 844" --full-page --ignore-https-errors "$SITE_URL/$SLUG/" "$NAME-mobile.png"
```

Screenshots save to the current working directory. Read them back with the Read tool to inspect.

---

## Build Loop (per section)

```
1. Write Elementor data for the section
2. Flush cache
3. Screenshot at 1440px (desktop)  → run Desktop checklist
4. Screenshot at 1024px (tablet)   → run Tablet checklist
5. Screenshot at 390px  (mobile)   → run Mobile checklist
6. All pass → move to next section
   Any fail → fix → go back to step 2
   3 failed fix attempts → stop, report that section to user
```

---

## Verify Checklist

### Desktop — 1440px
- Section backgrounds alternate: white → off-white → white → dark → off-white → white → off-white
- H2 headings: 36px [heading font from CLIENT.md] 700
- Body text: 16px [body font from CLIENT.md] `[body-muted color from DESIGN.md]` (light sections) or `rgba(255,255,255,0.75)` (dark sections)
- Cards: white bg `#FFFFFF`, 12px radius, shadow `0 2px 16px rgba([dark-rgb],0.08)`, equal heights within each row
- Card grids render as columns (not stacked): 3-col or 4-col as designed
- Hero + bottom CTA buttons: pill style (border-radius 99px)
- Card inline buttons: standard style (border-radius 8px)
- Dark section: 2-column layout, 55% text left / 45% image right, eyebrow left-aligned
- SVG images: visible and sized correctly (not collapsed to 0×0)
- No horizontal overflow or scrollbar

### Tablet — 1024px
- 2-column split layouts (hero, dark section, bottom CTA) stack to a single column
- 3+ column card grids stack to a single column
- H2 headings: 30px
- Section padding: 60px top/bottom, 32px left/right
- Eyebrow labels centered on all stacked sections
- No horizontal overflow

### Mobile — 390px
- All layouts: single column
- H1: 34px, H2: 26px
- Section padding: 48px top/bottom, 24px left/right
- Pill buttons: centered
- All text in stacked sections: centered
- No horizontal overflow

---

## Section Patterns

> Proven Elementor PHP array structures. Copy these directly — do not invent new implementations.

### Hero Section (2-column: text left 55%, SVG illustration right 45%)

Outer section container key settings:
```php
'background_color' => '#FFFFFF',
'background_background' => 'classic',
'padding' => ['unit'=>'px','top'=>'80','right'=>'0','bottom'=>'80','left'=>'0','isLinked'=>false],
'padding_tablet' => ['unit'=>'px','top'=>'60','right'=>'32','bottom'=>'60','left'=>'32','isLinked'=>false],
'padding_mobile' => ['unit'=>'px','top'=>'48','right'=>'24','bottom'=>'48','left'=>'24','isLinked'=>false],
'content_width' => 'boxed', 'gap' => 'no',
```

Inner row container (holds left + right columns):
```php
'flex_direction' => 'row', 'flex_align_items' => 'center',
'flex_direction_mobile' => 'column',
'flex_gap' => ['unit'=>'px','size'=>48,'column'=>'48','row'=>'48'],
'flex_gap_mobile' => ['unit'=>'px','size'=>32,'column'=>'32','row'=>'32'],
```

Left column (text): `'width'=>['unit'=>'%','size'=>55]`, `'width_mobile'=>['unit'=>'%','size'=>100]`
Right column (image): `'width'=>['unit'=>'%','size'=>45]`, `'width_mobile'=>['unit'=>'%','size'=>100]`

Left column children (in order):
1. Eyebrow — HTML widget with [primary color] uppercase label
2. H1 heading — [heading font] 700, 48px desktop / 36px tablet / 34px mobile, `align_mobile: center`
3. Body text — [body font] 16px [body-muted], `align_mobile: center`
4. Pill button — border_radius 99px, `align_mobile: center`
5. Trust signals — HTML widget. **Read trust signal copy from `copy/[slug].md` — never fabricate stats.**

Right column: image widget sourced via Playwright CLI (SVGRepo or Unsplash), with `width: 100%` and `custom_css: selector img{width:100%;height:auto;display:block;}`

### Coverage / Feature Cards (3-column grid)

Row container (holds 3 cards):
```php
'content_width' => 'full',
'custom_css' => 'selector{display:flex!important;flex-wrap:wrap!important;gap:16px!important;}selector>.e-con{flex:0 0 calc(33.333% - 11px)!important;max-width:calc(33.333% - 11px)!important;min-width:0;}@media(max-width:1024px){selector>.e-con{flex:0 0 100%!important;max-width:100%!important;width:100%!important;}}@media(max-width:767px){selector{flex-direction:column!important;}selector>.e-con{flex:0 0 100%!important;max-width:100%!important;width:100%!important;}}',
```

Each card container:
```php
'background_color' => '#FFFFFF',
'background_background' => 'classic',
'border_radius' => ['unit'=>'px','top'=>12,'right'=>12,'bottom'=>12,'left'=>12,'isLinked'=>true],
'box_shadow_box_shadow_type' => 'yes',
'box_shadow_box_shadow' => ['horizontal'=>0,'vertical'=>2,'blur'=>16,'spread'=>0,'color'=>'rgba([dark-rgb],0.08)'],
'flex_direction' => 'column', 'flex_justify_content' => 'space-between',
'padding' => ['unit'=>'px','top'=>'32','right'=>'28','bottom'=>'32','left'=>'28','isLinked'=>false],
'width_mobile' => ['unit'=>'%','size'=>100], 'width_tablet' => ['unit'=>'%','size'=>100],
```

### Coverage / Feature Cards (4-column grid)

Row container CSS (replaces 3-col CSS above):
```php
'custom_css' => 'selector{display:flex!important;flex-wrap:wrap!important;gap:16px!important;}selector>.e-con{flex:0 0 calc(25% - 12px)!important;max-width:calc(25% - 12px)!important;min-width:0;}@media(max-width:1024px){selector>.e-con{flex:0 0 calc(50% - 8px)!important;max-width:calc(50% - 8px)!important;}}@media(max-width:767px){selector{flex-direction:column!important;}selector>.e-con{flex:0 0 100%!important;max-width:100%!important;width:100%!important;}}',
```

### Dark Section (2-column: text left 55%, SVG illustration right 45%)

Outer section:
```php
'background_color' => '[dark color from CLIENT.md]',
'background_background' => 'classic',
'flex_direction_tablet' => 'column', 'flex_align_items_tablet' => 'center',
'padding_tablet' => ['unit'=>'px','top'=>'60','right'=>'32','bottom'=>'60','left'=>'32','isLinked'=>false],
'padding_mobile' => ['unit'=>'px','top'=>'48','right'=>'24','bottom'=>'48','left'=>'24','isLinked'=>false],
```

Text column (left):
```php
'width' => ['unit'=>'%','size'=>55], 'width_tablet' => ['unit'=>'%','size'=>100],
'flex_align_items_tablet' => 'center',
```

Image column (right):
```php
'width' => ['unit'=>'%','size'=>45], 'width_tablet' => ['unit'=>'%','size'=>100],
'custom_css' => '@media (max-width:1024px){selector .elementor-widget-image img{max-width:320px;width:100%;height:auto;margin:0 auto;display:block;}}',
```

Eyebrow HTML widget — add to section's `custom_css`:
```php
'custom_css' => '@media (max-width:1024px){selector .elementor-widget-html{text-align:center;}}',
```

All text widgets on dark sections: body color `rgba(255,255,255,0.75)`, heading color `#FFFFFF`.

### FAQ (accordion)

Use `accordion` widgetType (not `nested-accordion`). Items go in the `tabs` array:
```php
'tabs' => [
  ['tab_title'=>'Question text','tab_content'=>'Answer text'],
  // ...
],
'title_html_tag' => 'div',
'border_color' => 'rgba([dark-rgb],0.1)',
```

### Bottom CTA (2-column: text left 55%, illustration right 45%)

Same structural pattern as hero (55/45 split, stacks on mobile). Differences:
- Background: white `#FFFFFF` (or off-white depending on alternation)
- No trust signals widget
- Eyebrow label from `copy/[slug].md`
- Button is pill style (99px radius)
- Illustration sourced via Playwright CLI (SVGRepo or Unsplash)

### Testimonial Cards (3-column grid)

Row container: same CSS as 3-column grid above.

Each card container:
```php
'background_color' => '#FFFFFF',
'background_background' => 'classic',
'border_radius' => ['unit'=>'px','top'=>12,'right'=>12,'bottom'=>12,'left'=>12,'isLinked'=>true],
'box_shadow_box_shadow_type' => 'yes',
'box_shadow_box_shadow' => ['horizontal'=>0,'vertical'=>2,'blur'=>16,'spread'=>0,'color'=>'rgba([dark-rgb],0.08)'],
'flex_direction' => 'column',
'padding' => ['unit'=>'px','top'=>'28','right'=>'28','bottom'=>'28','left'=>'28','isLinked'=>true],
'width_mobile' => ['unit'=>'%','size'=>100], 'width_tablet' => ['unit'=>'%','size'=>100],
```

Card internal structure:
1. Star rating + source — HTML widget, [accent] color stars, [body-muted] 12px label
2. Quote — Text Editor 15px [body font] 400 [dark], line-height 1.7
3. Reviewer name — HTML widget 14px [body font] 600 [dark]

---

## Known Gotchas

- **H1 heading size not matching other pages:** Never set `typography_typography: 'custom'` on H1 heading widgets. Let the global preset control the size — omit all `typography_*` keys on H1 widgets.

- **Duplicate content rendering below Elementor sections:** Never call `wp_update_post` with a `post_content` argument. Only use `update_post_meta` for `_elementor_data`.

- **Section background color not rendering:** Always set `'background_background' => 'classic'` on every section container alongside `background_color`.

- **Multi-column card grids not rendering as columns:** Add `!important` CSS to the row container (see CLAUDE.md). Also set `content_width: full`.

- **Equal-height cards:** set `flex_justify_content: space-between` on each card container. Do NOT set `flex_align_items: flex-start`.

- **SVG images collapsing:** always set `width: 100%` on the image widget AND add `custom_css: 'selector img{width:100%;height:auto;display:block;}'`.

- **`Elementor\Plugin` in tool calls:** always write `Elementor\\Plugin` (double backslash) — single backslash is invalid JSON and causes silent failure.

- **Never fabricate stats or trust signals.** All copy comes from `copy/[slug].md`. If trust signal copy is missing, ask the user rather than inventing numbers.
