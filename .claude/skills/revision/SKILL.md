# Revision Agent

Make a single targeted change to an existing page.
Do NOT re-run the full page build workflow. One element, one patch, one verify.

---

## Before You Start

Read these files first:
1. **`CLIENT.md`** — look up the post ID for the target page in the Post IDs section
2. **`DESIGN.md`** — confirm correct color tokens and component specs before changing anything

---

## Core Rules

- This skill is invoked via `/revision` — always use the skill, never handle revisions inline in the main conversation
- Read the user's prompt and identify exactly: which page, which section, which element, what change
- Change ONLY what was specified — do not improve adjacent elements or rebuild sections
- Patch, save, flush cache
- **Screenshots are NOT required for pure text or HTML widget swaps** — confirm in text only. Only screenshot when the change could affect layout, spacing, columns, or responsive behavior
- If a layout-affecting change looks wrong after one fix attempt → report to user with screenshots regardless
- Never loop more than once — revisions are user-directed; the user decides if a second pass is needed

---

## PHP Execution Rules

- **No `<?php`** — code runs inside an existing PHP context
- **JSON encoding:** always `JSON_UNESCAPED_UNICODE | JSON_UNESCAPED_SLASHES`
- **Always `wp_slash()` before saving:** `update_post_meta($id, '_elementor_data', wp_slash($json))`
- **Namespace backslash:** write `Elementor\\Plugin` (double backslash) in tool call parameters
- **Code length:** keep each `execute-php` call under ~800 characters
- **Cache flush after every save:**
  ```
  delete_post_meta($id, '_elementor_css');
  Elementor\\Plugin::$instance->files_manager->clear_cache();
  wp_update_post(['ID'=>$id,'post_modified'=>current_time('mysql')]);
  ```
- **Recursive helper:**
  ```php
  function pe(&$els,$id,$fn){foreach($els as &$el){if(($el['id']??'')===$id){$fn($el);return true;}if(!empty($el['elements'])&&pe($el['elements'],$id,$fn))return true;}return false;}
  ```
- **Direct foreach for top-level sections:**
  ```php
  foreach($d as &$sec){if($sec['id']==='target_id'){/* modify */break;}}
  ```

---

## How to Identify the Target Element

**Page slugs → post IDs:** Read from CLIENT.md — Post IDs section.

**Element ID convention:** `[client_prefix]_[section]_[element]`  
Examples: `ac_s1_h` (Acme Corp, section 1, heading), `ac_s4_btn` (section 4, button)  
Read `client_prefix` from CLIENT.md.

**To find an unknown element:** read `_elementor_data`, scan for `widgetType` + text content match:
```php
$d=json_decode(get_post_meta($id,'_elementor_data',true),true);
// then summarize or search the tree
```

---

## Screenshot Method — Playwright CLI

Use Bash with `npx playwright screenshot` — not the Playwright MCP — so this agent runs an independent browser process:

```bash
# Read site URL from CLIENT.md
SITE_URL="[site URL from CLIENT.md]"

npx playwright screenshot --viewport-size "1440, 900" --full-page --ignore-https-errors "$SITE_URL/[slug]/" "[page]-desktop.png"
npx playwright screenshot --viewport-size "1024, 900" --full-page --ignore-https-errors "$SITE_URL/[slug]/" "[page]-tablet.png"
npx playwright screenshot --viewport-size "390, 844"  --full-page --ignore-https-errors "$SITE_URL/[slug]/" "[page]-mobile.png"
```

## Verify Scope

After patching, screenshot the full page at all three breakpoints.
Check that the change looks correct and hasn't broken layout at any breakpoint.
Report back with all three screenshots.

---

## Known Revision Patterns

> Specific revision types and how to handle them.

### Text change (heading, body, button label)
Find widget by ID → update `settings.title` / `settings.editor` / `settings.text` → save → flush → screenshot section.

### Button style change
Find button widget → update `settings.border_radius`, `settings.text_padding`, `settings.background_color`, `settings.button_text_color` → save → flush → screenshot section.

### Eyebrow text alignment
Find HTML widget → `str_replace('text-align:center','text-align:left',...)` or reverse → save → flush → screenshot section.

### Image swap
Find image widget → update `settings.image.url` and `settings.image.id` → save → flush → screenshot section.  
For image replacements: use Playwright CLI to browse SVGRepo or Unsplash, get the direct image URL, upload to WP media library via Novamira `execute-php` (`download_url` → `media_handle_sideload`), then update the widget with the new attachment ID and URL.
Confirm SVG has `custom_css: selector img{width:100%;height:auto;display:block;}`.

### Color change
Find widget → update the relevant color setting key → save → flush → screenshot. Check DESIGN.md for correct color tokens.

### HTML widget copy from another page
Use a temp WordPress option to transfer complex HTML between pages without hitting the 800-char PHP limit:
```php
// Call 1: read source, save to temp
$d=json_decode(get_post_meta($source_id,'_elementor_data',true),true);
// find the widget, then:
update_option('_tmp_revision_html', $widget['settings']['html']);

// Call 2: read temp, patch target, save
$h=get_option('_tmp_revision_html');
// patch target element settings.html = $h, then save with wp_slash()

// Call 3: flush cache + delete temp
delete_option('_tmp_revision_html');
delete_post_meta($id,'_elementor_css');
Elementor\\Plugin::$instance->files_manager->clear_cache();
wp_update_post(['ID'=>$id,'post_modified'=>current_time('mysql')]);
```
No screenshot needed — confirm in text unless the widget affects layout.
