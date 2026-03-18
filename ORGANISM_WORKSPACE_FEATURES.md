# Organism Workspace — Feature Reference

## Overview

The Organism Workspace is the core design environment for building organisms — compositions of molecules and atoms that form reusable UI components. Each workspace session is scoped by a `category_id` query parameter that controls which molecules and organisms are available.

**URL shape:** `/:clientCode/layout-builder/organism/:id/edit?category_id=<id>`

---

## Table of Contents

1. [Category ID & Scoping](#1-category-id--scoping)
2. [Workspace Canvas](#2-workspace-canvas)
3. [Bottom Floating Toolbar](#3-bottom-floating-toolbar)
4. [Left Floating Panel](#4-left-floating-panel)
   - [Assets — Molecules](#41-assets--molecules)
   - [Layers](#42-layers)
5. [Right Floating Panel — Styles](#5-right-floating-panel--styles)
6. [Right Floating Panel — Data](#6-right-floating-panel--data)
7. [Right Floating Panel — Config](#7-right-floating-panel--config)
   - [Composition Panel](#71-composition-panel)
   - [Organism & Molecule Layout (Stack / Division)](#72-organism--molecule-layout-stack--division)
   - [Molecule-Specific Options](#73-molecule-specific-options)
   - [Atoms List & Data Binding](#74-atoms-list--data-binding)
8. [Top Toolbar](#8-top-toolbar)
9. [Drag & Drop Behavior](#9-drag--drop-behavior)
10. [Selection & Selector Indicator](#10-selection--selector-indicator)
11. [Undo / Redo](#11-undo--redo)
12. [Save](#12-save)
13. [Dialogs & Confirmations](#13-dialogs--confirmations)
14. [Preview](#14-preview)
15. [Version History](#15-version-history)
16. [Multi-State Organisms](#16-multi-state-organisms)
17. [Keyboard Shortcuts](#17-keyboard-shortcuts)
18. [Organism Hierarchy Reference](#18-organism-hierarchy-reference)

---

## 1. Category ID & Scoping

Everything in the workspace is driven by the `category_id` query parameter.

| `category_id` | Meaning | Organism Types |
|---|---|---|
| `1` | Section Header | Section header → goes to template header |
| `2` | News Card | News card / News detail organism |
| `5` | Sports Fixture | Multi-state organism (Upcoming / Live / Super Over / Multi Innings) |
| _(others)_ | Custom categories | Depends on configuration |

**What `category_id` controls:**
- Which **molecules** appear in the Assets panel (filtered via API)
- The organism's own category metadata on creation
- Multi-state rendering (only when `category_id === '5'`)

> If `category_id` is absent or invalid, the Assets panel will be empty.

---

## 2. Workspace Canvas

The central canvas renders the organism in real-time.

### Device Modes

Three device widths are available. The organism renders at the selected width and the column grid changes accordingly:

| Device | Grid Columns |
|---|---|
| Desktop | 12 |
| Tablet | 8 |
| Mobile | 4 |

### Canvas Controls

- **Zoom & Pan** — Supports scroll/pinch zoom and drag-to-pan. Initial scale is `0.29` for overview fit. Min zoom `0.1x`, max `10x`.
- **Grid overlay** — Toggle a visible grid over the canvas (does not affect the rendered output).
- **Undo / Redo** — Step backward or forward through change history (see [Section 11](#11-undo--redo)).
- **Theme selection** — Choose a theme from the theme listing (sourced from the Theme module). If no themes have been created, the preview may not render correctly.
- **Dark / Light mode** — Toggle dark/light rendering of the selected theme.
- **Device selection** — Switch between desktop / tablet / mobile canvas widths.
- **Column span** — Set the responsive column span for the selected device.
- **Refresh atoms** — Re-fetch the atom library from the server.

> **These are reference controls only.** Theme, dark/light mode, device, and column span are preview reference points — they do not affect how the organism is saved or how it behaves on the live website. If the website uses a different theme or mode, the live appearance will differ from what you see in the editor.

### Empty State

On first entry with no selection, the canvas shows an empty placeholder.

**Default state on first load:** Assets panel (left) and Config panel (right) open by default. At least one panel on each side must always remain open.

---

## 3. Bottom Floating Toolbar

The bottom floating toolbar is the **control hub** of the workspace. Every panel — on both the left and right — is opened and controlled from here. The toolbar is context-aware: buttons appear or are disabled based on what is currently selected.

> Hover over any button to see its keyboard shortcut tooltip.

**Always visible:**

| Button | Shortcut | Opens |
|---|---|---|
| Layers icon | `Shift+L` | Left panel — Layers view |
| Assets icon | `Shift+A` | Left panel — Assets view |
| Database icon | `Shift+D` | Right panel — Data config (click action, plugin, tags) |

**When an organism is selected:**

| Button | Shortcut | Opens |
|---|---|---|
| Composition icon | `Shift+R` | Right panel — Composition / hierarchy |
| Fill | `Shift+F` | Right panel — Background / fill styles |
| Spacing | `Shift+S` | Right panel — Spacing styles |
| Border | `Shift+B` | Right panel — Border styles |
| Offset | `Shift+O` | Right panel — Offset / alignment |
| Tags | `Shift+G` | Right panel — CSS class tags |
| Gear icon | `Shift+C` | Right panel — Config (stack, division) |

**When a molecule is selected (same as organism, plus):**

| Button | Shortcut | Opens |
|---|---|---|
| Atoms icon | `Shift+M` | Right panel — Atoms list & data binding |

**When an atom is selected (additional buttons):**

| Button | Shortcut | Opens |
|---|---|---|
| Text | `Shift+T` | Right panel — Typography styles _(not available for thumbnail atoms)_ |
| Icon | `Shift+I` | Right panel — Icon styles _(button / badge / tab atoms only)_ |
| Dimensions | `Shift+X` | Right panel — Width / height _(thumbnail atoms only)_ |

**Toggle behavior:** Clicking the active button again closes the panel. Clicking a different button switches the content shown on that side.

---

## 4. Left Floating Panel

A floating panel anchored to the left side of the workspace. Its content is driven entirely by the active button in the bottom toolbar.

### 4.1 Assets — Molecules

Activated by the **Assets** button (`Shift+A`).

Lists all molecules available for the current `category_id`.

- **Search** — Filter by molecule name (minimum 2 characters).
- **Expand / Collapse** — Click a molecule row to reveal its variants.
- **Add by click** — Click a variant to add it to the currently selected organism slot. Does nothing if nothing is selected.
- **Add by drag** — Drag a variant thumbnail onto the canvas and drop it on a target slot.

**Auto-atom creation:** Adding a molecule (click or drag) automatically creates all required atom instances for that variant — no manual wiring needed.

**Special case — `molecule_header`:**
- Navigation frame slots (`frame_navigation_1` through `frame_navigation_7`) are auto-populated with menu IDs from the current navigation tree.

### 4.2 Layers

Activated by the **Layers** button (`Shift+L`).

Shows the full hierarchy tree of the current organism:

```
Organism
  └─ Molecule
       └─ Atom
```

| Feature | Detail |
|---|---|
| **Expand / Collapse** | Arrow icons on nodes with children |
| **Selection** | Click any row to select that organism / molecule / atom |
| **Type icons** | Organism, molecule, atom — each has its own icon |
| **Rename** | Double-click an organism row to rename inline. Tooltip: "Double-click to rename". Min 3 chars, alphanumeric / hyphens / underscores only. Molecules and atoms cannot be renamed here. |
| **Drag to reorder** | Molecules and organisms can be reordered by drag; atoms cannot be moved |
| **Drop indicators** | Visual before/after position indicators while dragging |
| **Keyboard on rename** | `Enter` to confirm · `Escape` to cancel |

---

## 5. Right Floating Panel — Styles

Anchored to the right side. Activated by the style category buttons in the bottom toolbar (Fill, Spacing, Border, Offset, Text, Icon, Tags, Dimensions).

### Style Categories

#### Fill
- Background color
- Background image
- Background opacity
- Gradient
- Shadow

#### Spacing
- Padding (top / right / bottom / left)
- Gap (between children)

#### Border
- Border radius (all 4 corners individually)
- Border color
- Border width

#### Offset
- Alignment — positions the organism within its container
- Offset px values — fine-grained pixel nudge applied on top of alignment

#### Text _(atoms only)_
- Text color
- Typography token
- Font size · weight · line height · letter spacing

#### Icon _(atoms only — button / badge / tab)_
- Icon size · color · rotation · opacity

#### Dimensions _(thumbnail atoms only)_
- Width · height
- Min / max width · height constraints

#### Tags
Used as CSS class names injected into the rendered HTML. Used for:
- Web-side style overrides
- Plugin targeting

> **Style changes apply across all devices.** There is no per-device styling — a change made while previewing on desktop applies to tablet and mobile as well. The device selector is a reference preview only. If different values are needed per device, a separate organism must be created for that breakpoint.

### Atom Interaction States

For button and tab atoms, styles can be set per interaction state. States follow a strict **cascade hierarchy**:

```
default → active → hover → pressed → disabled
```

| State | Description |
|---|---|
| `default` | Base appearance |
| `active` | Currently active / selected |
| `hover` | Mouse hover |
| `pressed` | Click / tap held |
| `disabled` | Non-interactive |

Changes cascade **downward**: setting a value on a state propagates it to every state below it unless those states have an explicit override.
- Changing `default` updates all five states.
- Changing `active` updates `active`, `hover`, `pressed`, `disabled` — but not `default`.
- Changing `hover` updates `hover`, `pressed`, `disabled` — but not `default` or `active`.

---

## 6. Right Floating Panel — Data

Activated by the **Database** button (`Shift+D`) in the bottom toolbar. Applies to whichever element is currently selected (organism, molecule, or atom). Shows "No Selection" if nothing is selected.

### Click Action _(organisms only)_

Enables a click/tap action on the entire organism card.

| Field | Description |
|---|---|
| **Type** | Action type — currently `link` or `navigation` |
| **URL** | Select which field in the API response provides the destination URL. The dropdown is populated from the keys of the current data context (recursively flattened). |

- "Add Action" button appears when no action is set.
- Remove action via the remove button on the existing action entry.
- Only one click action per organism is supported.

### Tags

An array of string tags assigned to the selected element. Used as CSS classes on the rendered output and for plugin targeting.

### Plugin

Attach a code-level plugin to the selected organism, molecule, or atom.

| Field | Description |
|---|---|
| **Plugin selector** | Dropdown of available plugins for the current component type (ATOM / MOLECULE / ORGANISM scoped separately) |
| **Plugin config fields** | Dynamically rendered form based on the plugin's schema |

**Plugin config field types:**

| Schema Type | UI Control |
|---|---|
| `String` | Text input |
| `Integer` | Numeric input (positive integers only) |
| `Boolean` | Checkbox |
| `Enum` | Dropdown with the schema's options array |

Config is stored as an array: `[{ name: 'fieldName', default: value }, ...]`. Changing the selected plugin resets config to the schema defaults.

---

## 7. Right Floating Panel — Config

Activated by the **Gear** (`Shift+C`), **Composition** (`Shift+R`), or **Atoms** (`Shift+M`) button in the bottom toolbar.

### 7.1 Composition Panel

Activated by the **Composition** button (`Shift+R`). Shows the child composition of the currently selected organism.

**Header:** "Hierarchy (N)" — N is the child count.

**Features:**

| Feature | Detail |
|---|---|
| **Reorder** | Drag-and-drop children using the grab handle. Visual before/after drop indicators appear. |
| **Width control** _(horizontal stack only)_ | Each child has a width value input and a unit selector: `fill` / `%` / `px` |
| **Component badge** | Each row shows "ORGANISM" or "MOLECULE" label |
| **Empty state** | "Empty Composition — Build your organism by dragging components from the Assets or Layers panel." |
| **No selection state** | "No Organism Selected — Select an organism from the canvas to manage its internal hierarchy." |

**Width unit rules:**
- `fill` — takes up remaining space after fixed-width siblings
- `%` — percentage of parent width (1–95)
- `px` — fixed pixel width
- The last `fill` item cannot be changed to `%` or `px` (at least one `fill` must remain in a horizontal stack)

### 7.2 Organism & Molecule Layout (Stack / Division)

Activated by the **Gear** button (`Shift+C`).

#### Stack

| Stack | Behavior |
|---|---|
| `h` (Horizontal) | Children placed left-to-right |
| `v` (Vertical) | Children placed top-to-bottom |
| `z` (Z-Stack / Overlay) | Children stacked on top of each other |

#### Division

Controls how many child slots exist:

- For `h` and `v`: 1–10 children (limit can be increased if needed)
- For `z`: exactly 1–2 children (child 1 = back, child 2 = front — order is fixed)
- Increasing division auto-creates new empty sub-organism slots with `fill` width unit

### 7.3 Molecule-Specific Options

When a molecule is selected, the Gear panel shows molecule-specific config options. Which options appear depends on the molecule type.

| Option | Description |
|---|---|
| `variant` | Selects the visual variant |
| `sub_variant` | Alignment / layout sub-style (`left` / `center` / `right` / `group`) |
| `stack` | Layout direction — `h` or `v` |
| `group1_count` | When `sub_variant = group`: number of atoms in the first group (0–10) |
| `date_format` | Date display format (molecules that render dates) |
| `time_format` | Time display format (molecules that render times) |

For the full per-molecule breakdown — all options, allowed values, atoms, and style permissions — see **[MOLECULE_CONFIG_REFERENCE.md](./MOLECULE_CONFIG_REFERENCE.md)**.

#### Fixture States Panel _(sports / cricket molecules)_
- Configure appearance for winning side vs non-winning side
- Set token overrides per frame state (team name / score / overs)
- Separate typography and color tokens per state

### 7.4 Atoms List & Data Binding

Activated by the **Atoms** button (`Shift+M`). Shows when a molecule (or atom within a molecule) is selected.

#### Atom List Items

Each atom in the molecule is shown as an expandable row with:

| Feature | Detail |
|---|---|
| **Visibility toggle** | Show or hide the atom in the rendered output |
| **Atom selector** | Replace with a different atom from the library. If the existing atom has been updated in the library, a conflict dialog appears. |
| **Reorder** | Drag atoms within the list to change their order within the molecule |

#### `as` — Semantic HTML Tag

Each atom can be wrapped in a semantic HTML tag. This controls the HTML element rendered in the output, useful for SEO and accessibility.

Available tags:

| Category | Tags |
|---|---|
| Block | `div` · `p` · `blockquote` · `pre` · `address` |
| Headings | `h1` · `h2` · `h3` · `h4` · `h5` · `h6` |
| Inline | `span` · `strong` · `em` · `mark` · `small` · `code` · `cite` · `abbr` · `time` |
| Editorial | `del` · `ins` · `sub` · `sup` |
| _(none)_ | No tag wrapper |

#### `mapper.data` — JSON Path Data Binding

**Only available on:** `molecule_text_pair`, `molecule_badge_pair`, `molecule_image_text_combo`

These molecules display dynamic data fetched from an API. Each atom inside these molecules needs to know which field in the API response it should display. This is configured via a JSON path.

**How it works:**
1. The data panel shows the current **data context** — a structured API response object (e.g. article, player, fixture data).
2. The JSON path tree renders all available fields from that response, collapsed into a navigable hierarchy.
3. Click any field to assign it as the `mapper.data` path for that atom.
4. The renderer resolves the path against the live API response at render time.

**Path format:** dot-notation JSONPath, e.g. `$.player.name`, `$.article.title`, `$.scores[0].runs`

**Each atom has its own independent path** — two atoms in the same molecule can map to completely different fields.

**Data context types** — the data structure used to build the path picker depends on the current data type selection:

| Data Type | Used For |
|---|---|
| `article` | News cards, article content |
| `player` | Player cards, player stats |
| `fixture` | Cricket/sports fixture cards |
| `section_header` | Section header organisms |
| `section_footer` | Section footer organisms |
| `standing` | Standings tables |
| `stats` | Stats display |
| `navigation_tabs` | Tab navigation |
| `header` | Header molecules |
| `sponsor` | Sponsor molecules |
| `breadcrumb` | Breadcrumb molecules |
| `video` | Video player molecules |

> The `category_id` parameter pre-selects the appropriate data type context when the workspace loads.

---

## 8. Top Toolbar

Always visible. Provides workspace-level controls.

| Control | Description |
|---|---|
| **Organism name** | Inline editable. Min 3 chars, alphanumeric / hyphens / underscores / spaces. Validated on save with toast error if invalid. |
| **Grid toggle** | Show/hide grid overlay on the canvas |
| **Undo** (with count badge) | Step backward through history |
| **Redo** (with count badge) | Step forward through history |
| **Theme selector** | Choose a theme from the theme listing _(reference only)_ |
| **Dark / Light mode** | Toggle theme rendering mode _(reference only)_ |
| **Device selector** | Desktop / tablet / mobile _(reference only)_ |
| **Column span selector** | Column span for selected device _(reference only)_ |
| **Refresh atoms** | Re-fetch atom library (shows loading spinner; success/failure toast) |
| **Save** | Save organism. Disabled if no changes or user lacks update permission. |
| **Preview** | Open full-screen preview modal |
| **Version history** | Open version history side panel |

> **Reference-only controls:** Theme, dark/light mode, device, and column span do not affect how the organism is saved or behaves on the live website. A mismatch with the live site configuration will cause visual differences.

---

## 9. Drag & Drop Behavior

### From Assets Panel → Canvas

1. Drag a molecule variant thumbnail from the Assets panel.
2. Drop onto a valid organism slot on the canvas.
3. Atoms are auto-created for that variant.
4. The molecule is appended to the organism's composition.
5. The newly added molecule is auto-selected and the Atoms panel opens.

### Dropping onto an Existing Molecule

Dropping a molecule onto an existing molecule does **not replace** it. Instead:
- The parent organism's division increases by 1.
- The new molecule is added as a **sibling**.
- Both molecules share the same parent organism container.

### Click-to-Add

Clicking a molecule variant in the Assets panel adds it to the currently selected organism slot. Does nothing if nothing is selected.

### Reordering

- Drag rows in the **Layers panel** to reorder molecules and organisms.
- Drag items in the **Composition panel** to reorder within the same organism.
- Cross-organism moves are not supported.
- Atoms can only be reordered inside the Atoms panel (not from Layers).

---

## 10. Selection & Selector Indicator

### Default State on Entry
- Nothing selected. Assets panel (left) and Config panel (right) open.
- At least one panel on each side must always remain open.

### Selecting an Element
Click any element on the canvas to select it. A **selector indicator** appears — a blue outline box around the selected element — with:

| UI Element | Detail |
|---|---|
| **Element name** | Name of the selected organism / molecule / atom |
| **Parent breadcrumbs** | Clickable chain of parent layers — click to jump to a parent |
| **Edit button** _(pencil icon)_ | Opens inline rename for organisms |
| **Delete button** | Available on **atoms only** — not shown for molecules or organisms |
| **Zoom compensation** | The indicator scales inversely with the canvas zoom level so it always appears at a consistent visual size |
| **Hidden during zoom/pan** | Indicator is hidden while the canvas is being zoomed or panned, then reappears |

### Selection Types

| Selected | Bottom Toolbar | Right Panel |
|---|---|---|
| Organism | Composition · Fill · Spacing · Border · Offset · Tags · Data · Config | Stack / division config |
| Molecule | Fill · Spacing · Border · Offset · Tags · Data · Config · Atoms | Variant config + atoms list |
| Atom | Fill · Spacing · Border · Offset · Text · Icon · Tags · Dimensions · Data | Atom state styles |

Clicking empty canvas space deselects.

---

## 11. Undo / Redo

| Property | Value |
|---|---|
| Max history size | 50 entries |
| Scope | Current session only — does not persist across page reloads |
| Tracked during load | No — initial data load is excluded from history |

Undo and Redo buttons in the top toolbar show badge counts indicating available steps.

---

## 12. Save

### Save Flow

1. Click **Save** (disabled if no changes or insufficient permissions).
2. **Global conflict check** — if the organism replaces a globally shared organism, a confirmation dialog shows the list of affected items. User must confirm before proceeding.
3. **Atom conflict check** — if any atoms have been updated in the library since last save, the `AtomUpdateConfirmDialog` appears (see [Section 13](#13-dialogs--confirmations)).
4. **Screenshot capture** — a WebP screenshot (quality 0.9, max 2MB) is captured automatically:
   - Grid and guide lines are hidden during capture for a clean image.
   - Screenshot is uploaded to CDN and stored as the organism thumbnail.
   - For multi-state organisms, the Multi Innings state is used for the screenshot.
5. **Diff payload** — only changed organisms / molecules / atoms are sent (add / update / delete).
6. On success → navigates back to the organism list.

A **loading overlay** ("Saving organism...") is shown for the duration of the save.

---

## 13. Dialogs & Confirmations

### Atom Update Confirm Dialog

Triggered when saving if any atoms used by this organism have been updated in the global atom library.

- Warning banner: "Critical Update Warning — Updating these atoms will affect ALL organisms that reference them across the platform."
- Table shows each affected atom with two choices per row:
  - **Update Existing** _(default)_ — adopts the new library version globally
  - **Create New Instance** — creates an isolated copy just for this organism, leaving the global atom unchanged
- Long atom names are truncated to 30 chars with a tooltip showing the full name.
- Confirm button shows a loading state while saving.
- Dialog cannot be closed while saving is in progress.

### Global Replace Dialog

Triggered when saving an organism that is used as a global/shared component.

- Message: "This will replace existing {type} for: {affected list}. Do you want to proceed?"
- **Cancel** / **Replace** buttons.

### Unsaved Changes Dialog

Triggered when navigating away from the workspace if there are unsaved changes.

- Message: "Are you sure you want to leave this page? Any unsaved changes will be lost."
- **Leave** — discards changes and navigates away.
- **Save** — saves first, then navigates. Disabled if user lacks update permission.

---

## 14. Preview

Click **Preview** in the top toolbar to open a full-screen preview modal.

- Device selector (desktop / tablet / mobile) inside the preview.
- Live data binding — renders using the current data context.
- Theme CSS and fonts applied (same as canvas).
- Read-only — no editing within preview.
- Uses the same custom renderers (`FanxpOrganismRenderer`, `FanxpMoleculeRenderer`) as production.

---

## 15. Version History

Click the **Version History** button in the top toolbar to open a side panel (292px wide, fixed position).

- Paginated list of all previously saved versions with timestamps.
- **Preview** per version — opens a read-only preview of that version's state.
- **Restore** per version — reverts the workspace to that version (requires confirmation).
- **Load more** button for pagination.
- Close button dismisses the panel.

---

## 16. Multi-State Organisms

Applies when `organism_category === '5'` (Sports Fixture).

The canvas renders **four parallel previews** simultaneously:

| State | Description |
|---|---|
| Upcoming | Pre-match / scheduled fixture |
| Live | In-progress match |
| Super Over | Super over phase |
| Multi Innings | Multi-innings format |

Each state uses its own temp data fixture. Styling changes apply to all states simultaneously. The Multi Innings state is used for the save screenshot.

---

## 17. Keyboard Shortcuts

### Global

| Shortcut | Action |
|---|---|
| `Ctrl + Z` / `Cmd + Z` | Undo |
| `Ctrl + Y` / `Cmd + Y` | Redo |

### Bottom Toolbar Panel Toggles _(Shift + key)_

| Shortcut | Panel |
|---|---|
| `Shift + L` | Layers |
| `Shift + A` | Assets |
| `Shift + D` | Data config |
| `Shift + F` | Fill styles _(disabled for text/typography atoms)_ |
| `Shift + S` | Spacing _(disabled for text/typography atoms)_ |
| `Shift + B` | Border _(disabled for text/typography atoms)_ |
| `Shift + O` | Offset _(organisms / molecules only)_ |
| `Shift + R` | Composition / reorder _(only when composition exists)_ |
| `Shift + T` | Text properties _(atoms only, not thumbnail)_ |
| `Shift + I` | Icon properties _(button / badge / tab atoms only)_ |
| `Shift + X` | Dimensions _(thumbnail atoms only)_ |
| `Shift + G` | Tags |
| `Shift + C` | Config / Settings |
| `Shift + M` | Atoms list _(molecules / atoms only)_ |

### Inline Rename

| Shortcut | Action |
|---|---|
| `Enter` | Confirm rename |
| `Escape` | Cancel rename |

---

## 18. Organism Hierarchy Reference

```
Organism
├── action?: { click: [{ type: 'link'|'navigation', url: string }] }
├── tags: string[]
├── plugin?: string
├── plugin_config?: [{ name: string, default: any }]
├── properties
│   ├── stack: 'h' | 'v' | 'z'
│   ├── division: number
│   └── width_unit: '%' | 'px' | 'fill'
└── composition[]
    └── Molecule
        ├── tags: string[]
        ├── plugin?: string
        ├── plugin_config?: [{ name: string, default: any }]
        ├── properties
        │   ├── variant: string
        │   ├── sub_variant: string
        │   ├── stack: 'h' | 'v'
        │   ├── date_format?: string
        │   ├── time_format?: string
        │   └── token_overrides?: {}     (frame-level overrides, molecule_header)
        └── atoms[]
            └── Atom
                ├── visibility: boolean
                ├── as?: string           (semantic HTML tag: div, h1, span, etc.)
                ├── mapper?: { data: string }  (JSONPath — only on text_pair, badge_pair, image_text_combo)
                ├── tags: string[]
                ├── plugin?: string
                ├── plugin_config?: [{ name: string, default: any }]
                └── properties
                    └── [state]: { text_color, typography, dimensions, ... }
```

**Nesting rules:**
- Organisms contain molecules or other organisms via their composition array.
- Molecules contain atoms via their atoms array.
- Atoms are leaf nodes — they cannot contain other elements.
- Division creates sub-organisms; stack defines how they are arranged.
- Z-stack is limited to 2 divisions: child 1 = back, child 2 = front (fixed).
- Click actions (`action`) exist only on organisms, not molecules or atoms.
