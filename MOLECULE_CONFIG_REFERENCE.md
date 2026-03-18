# Molecule Config Reference

This document covers the config options available per molecule in the organism workspace. Config options appear in the **right floating panel** when a molecule is selected and the **Gear** button (`Shift+C`) or **Atoms** button (`Shift+M`) is active in the bottom toolbar.

> See [ORGANISM_WORKSPACE_FEATURES.md](./ORGANISM_WORKSPACE_FEATURES.md) for the full workspace feature reference.

---

## Atoms Panel — Per-Atom Options

These options are available on every atom within any molecule, via the **Atoms panel** (`Shift+M`).

### Visibility

Toggle whether the atom is shown or hidden in the rendered output. Hiding an atom does not delete it — its config is preserved.

### `as` — Semantic HTML Tag

Wraps the atom in a semantic HTML element in the rendered output. Used for SEO and accessibility. Selecting "No Tag" renders no wrapper.

| Category | Tags |
|---|---|
| Block | `div` · `p` · `blockquote` · `pre` · `address` |
| Headings | `h1` · `h2` · `h3` · `h4` · `h5` · `h6` |
| Inline | `span` · `strong` · `em` · `mark` · `small` · `code` · `cite` · `abbr` · `time` |
| Editorial | `del` · `ins` · `sub` · `sup` |
| _(none)_ | No tag wrapper |

### `mapper.data` — JSON Path Data Binding

**Only available on:** `molecule_text_pair`, `molecule_badge_pair`, `molecule_image_text_combo`

For these molecules, each atom must be mapped to a field in the API response so it knows what data to display. The path picker shows all available fields from the current data context in a collapsible tree. Click any field to assign it to the atom.

- **Format:** dot-notation JSONPath — e.g. `$.player.name`, `$.article.title`, `$.scores[0].runs`
- **Each atom has its own independent path** — two atoms in the same molecule can map to entirely different fields
- **Tree depth:** up to 3 levels deep, max 20 array items shown, max 500 total options

The data context type is determined by the `category_id` of the organism (e.g. `category_id=2` → article data, `category_id=5` → fixture data). See [ORGANISM_WORKSPACE_FEATURES.md — Section 7.4](./ORGANISM_WORKSPACE_FEATURES.md) for the full data type mapping.

### Atom Selector

Replace the atom with a different atom from the library. If the atom was updated in the library since it was last added, a conflict dialog appears offering:
- **Update Existing** — adopt the new library version globally
- **Create New Instance** — create an isolated copy for this organism only

---

## Common Config Properties

Most molecules share a subset of these properties. Only the ones explicitly defined for a molecule appear in the config panel.

| Property | Type | Description |
|---|---|---|
| `variant` | Dropdown | Selects the visual variant of the molecule |
| `sub_variant` | Dropdown | Controls alignment or layout sub-style (`left` / `center` / `right` / `group`) |
| `stack` | Dropdown | Layout direction — `h` (horizontal) or `v` (vertical) |
| `group1_count` | Counter | When `sub_variant` is `group`, splits atoms into two groups; sets count of atoms in group 1 |
| `date_format` | Dropdown | Date display format for molecules that render dates |
| `time_format` | Dropdown | Time display format for molecules that render times |

### Date Format Options

Available on molecules that support `date_format`:

| Format | Example Output |
|---|---|
| `MMMM DD, YYYY` | January 01, 2025 |
| `DD MMMM YYYY` | 01 January 2025 |
| `MMM DD, YYYY` | Jan 01, 2025 _(default)_ |
| `DD MMM YYYY` | 01 Jan 2025 |
| `DD/MM/YYYY` | 01/01/2025 |
| `MM/DD/YYYY` | 01/01/2025 |
| `YYYY-MM-DD` | 2025-01-01 |
| `DDDD, MMMM DD, YYYY` | Wednesday, January 01, 2025 |
| `DDD, MMM DD, YYYY` | Wed, Jan 01, 2025 |
| `YY-MM-DD` | 25-01-01 |
| `DD-MM-YYYY` | 01-01-2025 |
| `MM-DD-YYYY` | 01-01-2025 |
| `YYYY/MM/DD` | 2025/01/01 |
| `DD.MM.YYYY` | 01.01.2025 |
| `MM.DD.YYYY` | 01.01.2025 |
| `MMMM YYYY` | January 2025 |
| `MMM YYYY` | Jan 2025 |
| `DD MMMM` | 01 January |
| `DD MMM` | 01 Jan |
| `MMMM DD` | January 01 |
| `MMM DD` | Jan 01 |

### Time Format Options

Available on molecules that support `time_format`:

| Format | Example Output |
|---|---|
| `HH:mm` | 14:30 _(default)_ |
| `hh:mm a` | 02:30 pm |
| `HH:mm:ss` | 14:30:00 |
| `hh:mm:ss a` | 02:30:00 pm |
| `HH:mm TZD` | 14:30 +05:30 |
| `hh:mm a TZD` | 02:30 pm +05:30 |
| `H:mm` | 2:30 |
| `h:mm a` | 2:30 pm |
| `HH:mm Z` | 14:30 +0530 |
| `hh:mm a Z` | 02:30 pm +0530 |
| `HH:mm zz` | 14:30 IST |
| `hh:mm a zz` | 02:30 pm IST |
| `HH:mm zzz` | 14:30 India Standard Time |
| `hh:mm a zzz` | 02:30 pm India Standard Time |
| `HH:mm:ss Z` | 14:30:00 +0530 |
| `hh:mm:ss a zz` | 02:30:00 pm IST |
| `HH` | 14 |
| `hh a` | 02 pm |
| `mm` | 30 |
| `ss` | 00 |
| `A` | AM/PM |
| `a` | am/pm |

---

## Molecules by Category

---

### Article

#### `molecule_article_content` — Article Content

No config properties (variant is defined but not exposed in the UI).

| | |
|---|---|
| **Atoms** | `atom_paragraph_content` |
| **Allowed styles** | Spacing · Radius · Border · Background |

---

#### `molecule_article_description` — Article Description

| Property | Options | Default |
|---|---|---|
| `variant` | `1` | `1` |
| `sub_variant` | `left` · `center` · `right` | `left` |
| `stack` | `v` only | `v` _(not shown in UI — only one option)_ |

| | |
|---|---|
| **Atoms** | `description` · `title` |
| **Allowed styles** | Spacing · Radius · Border · Background |

---

#### `molecule_article_extension` — Article Extension

| Property | Options | Default |
|---|---|---|
| `variant` | `1` | `1` |
| `sub_variant` | `left` · `center` · `right` · `group` | `left` |
| `stack` | `h` · `v` | `h` |
| `group1_count` | 0–10 | — _(shown only when `sub_variant` = `group`)_ |
| `date_format` | See [Date Formats](#date-format-options) | `MMM DD, YYYY` |
| `time_format` | See [Time Formats](#time-format-options) | `HH:mm` |

| | |
|---|---|
| **Atoms** | `atom_primary_category` · `atom_secondary_category` · `atom_date` · `atom_timestamp` · `atom_author` · `atom_status` · `atom_duration` · `atom_photo_count` · `atom_read_more` · `atom_like` · `atom_share` · `atom_views` · `atom_bookmark` · `atom_comment` · `atom_view_details` |
| **Allowed styles** | Spacing · Radius · Border · Background · Position |

---

#### `molecule_article_thumbnail` — Article Thumbnail

| Property | Options | Default |
|---|---|---|
| `variant` | `1` | `1` |
| `sub_variant` | `image` only | `image` _(not shown in UI — only one option)_ |

| | |
|---|---|
| **Atoms** | `thumbnail` · `button` |
| **Allowed styles** | Spacing · Radius |

---

### Video

#### `molecule_video_player` — Video Player

No config properties.

| | |
|---|---|
| **Atoms** | `thumbnail` · `atom_video_player` |
| **Allowed styles** | Spacing · Radius · Border · Background · Position |

---

### Section

#### `molecule_section_header` — Section Header

| Property | Options | Default |
|---|---|---|
| `variant` | `1` | `1` |
| `sub_variant` | `left` · `center` · `right` · `group` | `left` |
| `stack` | `h` · `v` | `h` |
| `group1_count` | 0–10 | — _(shown only when `sub_variant` = `group`)_ |

| | |
|---|---|
| **Atoms** | `atom_title` · `atom_section_title_small` · `button_view_more` |
| **Allowed styles** | Spacing · Radius · Border · Background · Position |

---

#### `molecule_section_footer` — Section Footer

| Property | Options | Default |
|---|---|---|
| `variant` | `1` | `1` |
| `sub_variant` | `left` · `center` · `group` | `left` |
| `stack` | `h` · `v` | `h` |
| `group1_count` | 0–10 | — _(shown only when `sub_variant` = `group`)_ |

| | |
|---|---|
| **Atoms** | `button_view_more` · `pagination` |
| **Allowed styles** | Spacing · Radius · Border · Background · Position |

---

#### `molecule_navigation_tabs` — Tabs

| Property | Options | Default |
|---|---|---|
| `variant` | `1` | `1` |
| `sub_variant` | `left` · `center` · `right` | `center` |
| `stack` | `h` · `v` | `h` |

| | |
|---|---|
| **Atoms** | `atom_master_tabs_1` |
| **Allowed styles** | Spacing · Radius · Border · Background · Position |

---

### Text

#### `molecule_text_pair` — Text Pair ⚑ _requires JSON path_

| Property | Options | Default |
|---|---|---|
| `variant` | `1` | `1` |
| `sub_variant` | `left` · `center` · `right` | `left` |
| `stack` | `h` · `v` | `h` |

| | |
|---|---|
| **Atoms** | `atom_text_data` · `atom_text_title` |
| **Allowed styles** | Spacing · Radius · Border · Background · Position |
| **Data binding** | Each atom requires a `mapper.data` JSON path — see [Atoms Panel — JSON Path](#mapperdata--json-path-data-binding) |

---

### Badge

#### `molecule_badge_pair` — Badge Pair ⚑ _requires JSON path_

| Property | Options | Default |
|---|---|---|
| `variant` | `1` | `1` |
| `sub_variant` | `left` · `center` · `right` | `left` |
| `stack` | `h` · `v` | `h` |

| | |
|---|---|
| **Atoms** | `atom_badge_1` · `atom_badge_2` |
| **Allowed styles** | Spacing · Radius · Border · Background · Position |
| **Data binding** | Each atom requires a `mapper.data` JSON path — see [Atoms Panel — JSON Path](#mapperdata--json-path-data-binding) |

---

### Image

#### `molecule_image_text_combo` — Image Text Combo ⚑ _requires JSON path_

| Property | Options | Default |
|---|---|---|
| `variant` | `1` | `1` |
| `sub_variant` | `left` · `center` · `right` | `left` |
| `stack` | `h` · `v` | `h` |

| | |
|---|---|
| **Atoms** | `atom_text_title` · `atom_logo` |
| **Allowed styles** | Spacing · Radius · Border · Background · Position |
| **Data binding** | Each atom requires a `mapper.data` JSON path — see [Atoms Panel — JSON Path](#mapperdata--json-path-data-binding) |

---

### Fixture

#### `molecule_fixturecard_matchinfo` — Fixture Match Info

| Property | Options | Default |
|---|---|---|
| `sub_variant` | `left` · `center` · `right` · `group` | `left` |
| `stack` | `h` · `v` | `h` |

| | |
|---|---|
| **Atoms** | `atom_venue` · `atom_match_update` · `atom_venue_icon` · `atom_match_update_icon` |
| **Allowed styles** | Spacing · Radius · Border · Background · Position |

---

#### `molecule_fixturecard_meta_extension` — Fixture Meta Extension

| Property | Options | Default |
|---|---|---|
| `sub_variant` | `left` · `center` · `right` · `group` | `left` |
| `stack` | `h` · `v` | `h` |
| `group1_count` | 0–10 | — _(shown only when `sub_variant` = `group`)_ |
| `date_format` | See [Date Formats](#date-format-options) | `MMM DD, YYYY` |
| `time_format` | See [Time Formats](#time-format-options) | `HH:mm` |

| | |
|---|---|
| **Atoms** | `atom_tournament` · `atom_match` · `atom_date` · `atom_time` · `atom_status_live` · `atom_status_recent` · `atom_status_upcoming` |
| **Allowed styles** | Spacing · Radius · Border · Background |

---

#### `molecule_fixturecard_scores_cricket` — Fixture Scores Cricket

| Property | Options | Default |
|---|---|---|
| `variant` | `1` · `2` · `3` · `4` | `1` |
| `sub_variant` | `counter` · `none` | `counter` |

| | |
|---|---|
| **Atoms** | `atom_team_score` · `atom_team_name` · `atom_team_logo` · `atom_team_overs` · `atom_yet_to_bat` · `atom_versus` · `atom_counter_badge` · `atom_counter_label` |
| **Allowed styles** | Spacing · Radius · Border · Background |

---

#### `molecule_fixturecard_action_extension` — Fixture Action Extension

| Property | Options | Default |
|---|---|---|
| `sub_variant` | `left` · `center` · `right` · `group` | `left` |
| `stack` | `h` · `v` | `h` |
| `group1_count` | 0–10 | — _(shown only when `sub_variant` = `group`)_ |

| | |
|---|---|
| **Atoms** | `atom_match_center` · `atom_highlights` · `atom_calendar` · `atom_buy_tickets` |
| **Allowed styles** | Spacing · Radius · Border · Background |

---

### Player

#### `molecule_player_extension` — Player Extension

| Property | Options | Default |
|---|---|---|
| `sub_variant` | `left` · `center` · `right` · `group` | `left` |
| `stack` | `h` · `v` | `h` |
| `group1_count` | 0–10 | — _(shown only when `sub_variant` = `group`)_ |

| | |
|---|---|
| **Atoms** | `atom_captain` · `atom_overseas` |
| **Allowed styles** | Spacing · Radius · Border · Background |

---

#### `molecule_player_thumbnail` — Player Thumbnail

| Property | Options | Default |
|---|---|---|
| `variant` | `1` | `1` |

| | |
|---|---|
| **Atoms** | `thumbnail` |
| **Allowed styles** | Spacing · Radius · Border · Background |

---

### Header

#### `molecule_header` — Header Molecule

| Property | Options | Default |
|---|---|---|
| `variant` | `1` · `2` · `3` · `4` · `5` · `6` | `1` |
| `sub_variant` | `center` · `left` · `right` | `center` |

| | |
|---|---|
| **Atoms** | `atom_logo` · `atom_hamburger` · `atom_link_1`–`atom_link_7` · `atom_close_button` · `atom_text` |
| **Allowed styles** | Spacing · Radius |

**Frame Overrides** — `molecule_header` exposes additional per-frame config options. Frames represent the structural regions of the header and can be individually configured.

When no frame is selected, a **Frame Visibilities** panel appears showing which navigation slots are active for the current variant:

| Frame | Visible in Variants |
|---|---|
| Navigation 1 | 1, 2, 3, 4, 5, 6 |
| Navigation 2 | 1, 2, 3, 4, 6 |
| Navigation 3 | 1, 2, 6 |
| Navigation 4 | 6 |
| Navigation 5 | 1, 2, 6 |
| Navigation 6 | 1, 2, 6 |
| Navigation 7 | 6 |

When a specific frame is selected, its config options appear:

| Frame | Config Fields |
|---|---|
| `frame_container` | Stack (h/v) |
| `frame_logo` | Visibility · Logo Image (upload) · Logo Link URL · Width (px) · Height (px) · Stack |
| `frame_logo_mobile` | Visibility · Logo Image (upload) · Logo Link URL · Width (px) · Height (px) · Stack |
| `frame_logo_desktop` | Visibility · Logo Image (upload) · Logo Link URL · Width (px) · Height (px) · Stack |
| `frame_text` | Visibility · Text Content · Stack |
| `frame_menu_items` | Stack |
| `frame_mobile_drawer` | Stack (h/v) · Alignment (left/center/right) |
| `frame_large_devices` | Stack (h/v) · Alignment (left/center/right) |
| `frame_small_devices` | Stack (h/v) · Alignment (left/center/right) |
| `frame_top_row` | Stack (h/v) · Alignment (left/center/right) |
| `frame_bottom_row` | Stack (h/v) · Alignment (left/center/right) |
| `frame_navigation_1`–`7` | Visibility · Menu (dropdown from API) · Sub Variant (alignment) · Stack |
| `frame_mobile_nav_footer` | Alignment (left/center/right) |
| `frame_hamburger` | Stack |
| `frame_mobile_nav` | Stack |
| `frame_mobile_nav_container` | Stack |
| `frame_mobile_main_nav` | Stack |

> Navigation frames (`frame_navigation_1`–`7`) pull their Menu dropdown values from the navigation tree API. The menu ID is what gets linked to that navigation slot. These are auto-populated with existing menu IDs when a molecule_header variant is first added to the workspace.

---

### Sponsor

#### `molecule_sponsor` — Sponsor

No standard config properties (variant/sub_variant/stack are not defined).

| | |
|---|---|
| **Atoms** | `atom_logo` · `atom_logo_text` · `atom_section_title` |
| **Allowed styles** | Spacing · Radius |

**Sponsor-Specific Config** — `molecule_sponsor` has its own dedicated config panel distinct from the standard properties:

| Field | Type | Description |
|---|---|---|
| **Main Title** | Text input | Section heading shown above the sponsor grid (default: `"Our Sponsors"`) |
| **Sponsor Count** | Counter (1–20) | How many sponsor entries to show |
| **Logo Height (Global)** | Counter (20–500px, step 10) | Applies the same height to all sponsor logos |

**Sponsors Grid Wrapper** (frame styling):

| Field | Description |
|---|---|
| Background Color | Token-based color picker |
| Padding | Per-side padding (top/right/bottom/left) using spacing tokens |
| Gap | Gap between sponsor cards using spacing tokens |

**Sponsor Card** (frame styling applied to each individual card):

| Field | Description |
|---|---|
| Background Color | Token-based color picker |
| Padding | Per-side padding using spacing tokens |
| Gap | Gap inside card using spacing tokens |
| Border Radius | Per-corner radius using radius tokens |

**Per-Sponsor Entry** (accordion panels, 1–20 entries shown based on Sponsor Count):

| Field | Description |
|---|---|
| Title | Sponsor name / label |
| Image | Upload sponsor logo image |
| Link URL | URL the sponsor logo links to |

---

### Breadcrumb

#### `molecule_breadcrumb` — Breadcrumb

| Property | Options | Default |
|---|---|---|
| `variant` | `1` | `1` |
| `sub_variant` | `left` · `center` · `right` | `left` |

| | |
|---|---|
| **Atoms** | `breadcrumb_first_item` · `atom_separator_badge` · `breadcrumb_middle_item` · `breadcrumb_last_item` |
| **Allowed styles** | Spacing · Radius · Border · Background |

---

## Allowed Styles Summary

The style panels shown in the bottom toolbar for a selected molecule are controlled per-molecule. This table shows which style panels are available for each molecule.

| Molecule | Spacing | Radius | Border | Background | Position |
|---|:---:|:---:|:---:|:---:|:---:|
| molecule_article_content | ✓ | ✓ | ✓ | ✓ | |
| molecule_article_description | ✓ | ✓ | ✓ | ✓ | |
| molecule_article_extension | ✓ | ✓ | ✓ | ✓ | ✓ |
| molecule_article_thumbnail | ✓ | ✓ | | | |
| molecule_video_player | ✓ | ✓ | ✓ | ✓ | ✓ |
| molecule_section_header | ✓ | ✓ | ✓ | ✓ | ✓ |
| molecule_section_footer | ✓ | ✓ | ✓ | ✓ | ✓ |
| molecule_navigation_tabs | ✓ | ✓ | ✓ | ✓ | ✓ |
| molecule_text_pair | ✓ | ✓ | ✓ | ✓ | ✓ |
| molecule_badge_pair | ✓ | ✓ | ✓ | ✓ | ✓ |
| molecule_image_text_combo | ✓ | ✓ | ✓ | ✓ | ✓ |
| molecule_fixturecard_matchinfo | ✓ | ✓ | ✓ | ✓ | ✓ |
| molecule_fixturecard_meta_extension | ✓ | ✓ | ✓ | ✓ | |
| molecule_fixturecard_scores_cricket | ✓ | ✓ | ✓ | ✓ | |
| molecule_fixturecard_action_extension | ✓ | ✓ | ✓ | ✓ | |
| molecule_player_extension | ✓ | ✓ | ✓ | ✓ | |
| molecule_player_thumbnail | ✓ | ✓ | ✓ | ✓ | |
| molecule_header | ✓ | ✓ | | | |
| molecule_sponsor | ✓ | ✓ | | | |
| molecule_breadcrumb | ✓ | ✓ | ✓ | ✓ | |
