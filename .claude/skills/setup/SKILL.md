# Setup

Connect to WordPress via Novamira MCP and build the structural foundation:
global colors, global fonts, and all pages with their post IDs.

Run after `/intake`. Can run simultaneously with `/content-writer`.

---

## Before You Start

Read CLIENT.md. Fail loudly if any of these required fields are missing:
- Client Name
- WordPress URL
- MCP Server Name
- Brand Colors (all 5 hex values)
- Typography (heading font + body font)
- Site Structure (at least 1 page with slug)

---

## Prerequisite Check

Verify the Novamira connection is live before doing anything else:

```php
echo 'connected';
```

If this returns `connected`, proceed. If it errors or returns nothing, stop and tell the user:
"Cannot connect to Novamira MCP. Check that:
1. The MCP server name in CLIENT.md matches the key in `.mcp.json`
2. The WP_API_URL in `.mcp.json` is correct and reachable
3. The Novamira plugin is active on WordPress"

---

## Step 1 — Set Elementor Global Colors

Map the CLIENT.md brand colors to Elementor's global color system.

Read the current global colors option:
```php
$colors = get_option('elementor_global_settings');
```

Set all color tokens. One `execute-php` call per color to stay under the 800-char limit:

```php
// Primary
$c = get_option('elementor_global_settings',[]);
$c['colors'][] = ['id'=>'primary','title'=>'Primary','color'=>'[primary hex from CLIENT.md]'];
update_option('elementor_global_settings',$c);
```

Repeat for: secondary, accent, off-white, dark, body-muted, border, primary-muted, white (#FFFFFF).

Then flush Elementor's CSS cache:
```php
Elementor\\Plugin::$instance->files_manager->clear_cache();
```

---

## Step 2 — Set Elementor Global Fonts

Set the heading and body fonts as Elementor's global typography presets:

```php
// Heading font — read font name from CLIENT.md
$fonts = get_option('elementor_global_settings',[]);
$fonts['typography'][] = [
  'id' => 'heading',
  'title' => 'Heading',
  'typography_font_family' => '[Heading Font from CLIENT.md]',
  'typography_font_weight' => '700',
];
$fonts['typography'][] = [
  'id' => 'body',
  'title' => 'Body',
  'typography_font_family' => '[Body Font from CLIENT.md]',
  'typography_font_weight' => '400',
];
update_option('elementor_global_settings',$fonts);
```

---

## Step 3 — Create WordPress Pages

For each page in CLIENT.md Site Structure table:

```php
$id = wp_insert_post([
  'post_title'  => '[Page Name from CLIENT.md]',
  'post_name'   => '[slug without leading slash]',
  'post_status' => 'publish',
  'post_type'   => 'page',
]);
update_post_meta($id, '_elementor_edit_mode', 'builder');
update_post_meta($id, '_elementor_data', '[]');
echo $id;
```

Run one call per page. Record each returned post ID.

Set the homepage (slug `/`) as the static front page:
```php
$home_id = [post ID for / page];
update_option('show_on_front', 'page');
update_option('page_on_front', $home_id);
```

---

## Step 4 — Write Post IDs Back to CLIENT.md

After creating all pages, use the Edit tool to fill in the Post IDs section of CLIENT.md.

For each page, write:
```
| [Page Name] | [slug] | [post ID] |
```

Also fill in the Template IDs section if the global header and footer Elementor templates already exist (look them up via `get_posts(['post_type'=>'elementor_library','posts_per_page'=>-1])`).

---

## Step 5 — Verify

Run a final check:
```php
foreach([list of post IDs you just created] as $id) {
  $p = get_post($id);
  echo $p->post_name . ': ' . get_post_meta($id,'_elementor_edit_mode',true) . "\n";
}
```

Every page should return its slug and `builder`.

---

## Completion Report

```
Setup complete.

[X] pages created and verified.
Global colors and fonts set in Elementor.
Post IDs written to CLIENT.md.

Ready to build. Run /orchestrate to build all pages in parallel.
(If /content-writer is still running, wait for it to finish first.)
```
