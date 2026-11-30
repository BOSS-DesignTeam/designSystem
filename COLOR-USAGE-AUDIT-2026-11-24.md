# Colour usage audit: build vs design tokens (2026-11-24)

## What was compared

| | |
|---|---|
| Build | Local checkout `Claude work/orderly`, branch `steve/BOPD-3156-control-colours-brand-blue` @ `28812648b25` (a feature branch, not master). `RestaurantUI/src`, 3,314 `.scss/.css/.ts/.html` files. |
| Design tokens | `tokens.json` (82 colour tokens, last synced 2026-10-05 plus hand-added entries). The build's `_roles.scss` defines 129 `--boss-color-*` roles. |
| Method | Static scan of source (verified by script, not by rendering). Counts are **references in source**, not pixels on screen. `pages/style-guide-v2`, `pages/styleGuide` (legacy) and `src/assets` are excluded from usage counts because they document or sample colours rather than use them. |
| Not checked | Figma variables were not read live, so "design token" here means `tokens.json`. Rendered screens were not inspected. |

"Palette" below means a Sass constant used directly (`colors.$brand-grey`), which skips the role layer. "Raw" means a hex or rgba literal typed into a component file.

## Headline numbers

- **129 roles in the build, 82 in `tokens.json`.** All 82 exist in the build. 47 build roles are not in `tokens.json` (the roles from the colour review, shadows, tree, spec and so on).
- **3 values differ from `tokens.json`:** `text-danger` #fa1616 → #9a261c, `text-warning` #fa9016 → #a85800, `border-focus` #49a4da → #23408f. `tokens.json` is behind the build.
- **129 roles resolve to only 66 distinct values.** 29 colours are shared by two or more roles.
- **74 distinct colour values are actually referenced** in product code, counting roles, palette constants and raw literals together.
- **455 raw colour literals in product code** (excluding charts, assets and style guides). 242 of them equal a palette value or are black/white alpha, so they should be roles. 213 are off-palette (101 distinct values).
- **2 undefined roles** are referenced: `--boss-color-border-base` (`reports/dynamicReports/reportShell.component.scss:3`) and `--boss-color-text-subtle` (`:15`). Both rely on off-palette fallbacks (#d9e2ec, #627d98).

## 1. Every colour in use: how and where

Sorted by total references. "Role" counts `var(--boss-color-*)` references in product code. Classes in brackets are what the role is for (text, border, fill = bg + surface, icon, shadow).

| Colour | Design token(s) in build | How it is used | Refs: role / palette / raw | Top places |
|---|---|---|---|---|
| `#d3d8e0` | `border-default`, `border-neutral`, `bg-separator` +1 | Default hairline: card, table, divider borders. Three other roles alias it. (border 967, fill 48, text 3) | 1018 / 26 / 44 | reports, payrolls, inventory |
| `#ffffff` | `text-on-filled`, `icon-on-filled`, `surface-default` +3 | Page/panel ground, text and icons on filled controls, inverse borders. (fill 444, text 140, border 45, icon 1) | 630 / 20 / 14 | reports, payrolls, settings |
| `#5f6272` | `text-table-header`, `icon-default`, `text-secondary` +1 | Secondary text, default icon ink, table header text. (text 610, icon 27, border 1) | 638 / 8 / 9 | reports, settings, recipeMenuItems |
| `#23408f` | `bg-brand-default`, `bg-button-brand-default`, `text-brand` +5 | Brand navy: primary buttons, brand text, selected states, focus ring, brand borders. 8 roles. (text 268, border 164, fill 90, icon 38) | 560 / 22 / 11 | recipeMenuItems, payrolls, reports |
| `#18191d` | `bg-neutral-default`, `text-primary`, `text-label` +1 | Body text, labels, report total rules. (text 159, border 61) | 220 / 3 / 0 | reports, bankReconciliation, invoices |
| `#f8f8fa` | `bg-brand-subtle` | Tinted brand ground: selected nav, info panels, striping. (fill 211) | 211 / 4 / 2 | payrolls, reports, settings |
| `#000000` | `text-strong`, `bg-strong` | Pure-black text and fills. Competes with #18191d for body text. (text 190, fill 7) | 197 / 2 / 2 | reports, settings, payrolls |
| `#fa9016` | `bg-warning-default`, `border-warning`, `icon-warning` +2 | Warning: icons, borders, fills. Also drawn directly, 29 palette + 14 raw. (icon 47, border 25, fill 11) | 83 / 29 / 14 | settings, recipeMenuItems, ingredientManagement |
| `#e8e8ee` | `surface-secondary`, `bg-neutral-subtle` | Secondary panel ground, neutral tint. 89 direct palette refs bypass the roles. (fill 20) | 20 / 89 / 3 | reports, invoices, accounting |
| `#fa1616` | `bg-danger-default`, `border-danger`, `icon-danger` | Danger fills, borders and icons. (border 54, icon 42, fill 8) | 104 / 6 / 2 | payrolls, settings, dailySales |
| `rgba(0,0,0,0.25)` | `shadow-md` | Medium elevation shadow. (shadow 107) | 107 / 0 / 5 | payrolls, reports, globalReporting |
| `#9a261c` | `text-danger`, `text-danger-strong` | Danger text (darkened from #fa1616 for contrast). (text 106) | 106 / 3 / 0 | payrolls, supplier, inventory |
| `#dee2ee` | `bg-brand-subtle-hover`, `border-brand-subtle` | Brand tint on hover, subtle brand borders. (fill 76, border 19) | 95 / 6 / 4 | settings, reports, payrolls |
| `#0071ce` | `text-info`, `bg-info-default`, `border-info` | Info blue: text, fills, borders. Designer decision 3 says fold this away. (text 42, border 21, fill 16) | 79 / 6 / 2 | reports, settings, invoiceExport |
| `#737380` | `border-control`, `bg-control-thumb`, `text-tertiary` | Tertiary text, unchecked control border, switch thumb. (text 80, border 4, fill 1) | 85 / 0 / 0 | reports, payrolls, settings |
| `#49a4da` | _no role_ ($brand-active-blue) | OLD focus blue. No role; role border-focus is now navy. Still hard-wired in 69 places. (—) | 0 / 44 / 25 | globalReporting, settings, inventory |
| `#f0f0f0` | `surface-row-active` | Selected table, list and sidebar row. (fill 66) | 66 / 0 / 1 | reports, settings, supplier |
| `#9a9aa3` | `border-tertiary`, `bg-tertiary`, `border-secondary` | Mid-grey borders and fills. border-secondary and border-tertiary are the same value. (border 51, fill 3) | 54 / 6 / 1 | settings, payrolls, reports |
| `#484848` | `bg-neutral-hover` | Neutral hover fill; 46 direct palette refs (outline neutral button borders and text). (fill 2) | 2 / 46 / 7 | reports, sass, settings |
| `#00a95d` | `bg-success-default`, `text-success`, `border-success` +1 | Success text, fills, borders, icons. Text fails 4.5:1 (3.07). (text 31, icon 6, fill 4, border 4) | 45 / 3 / 0 | payrolls, settings, bankReconciliation |
| `#8d8d90` | `text-on-disabled`, `text-disabled`, `icon-disabled` +2 | Disabled text, disabled icons, inactive borders. (text 27, border 11, fill 3, icon 2) | 43 / 2 / 1 | recipeMenuItems, inventory, reports |
| `#f7f7f8` | `surface-table-header`, `bg-option-hover`, `bg-tag-resting` | Table header ground, option hover, resting tag. (fill 34) | 34 / 5 / 5 | reports, payrolls, accountsPayable |
| `#060d21` | `text-spec`, `bg-spec` | Recipe spec text/fill. (text 33, fill 1) | 34 / 0 / 10 | recipeMenuItems, reports, payrolls |
| `#688f16` | `bg-success-hover` | Second success green. Mostly drawn as text colour; 34 of 40 refs bypass roles. (fill 6) | 6 / 14 / 20 | recipeMenuItems, settings, overview |
| `#698ff8` | `text-link-accent`, `border-link-accent` | Light "more link" blue, datepicker borders. 3.05:1 on white. (text 24, border 4) | 28 / 5 / 2 | c/datepicker, ingredientManagement, globalReporting |
| `#5e5e5e` | `text-muted`, `border-muted`, `bg-muted` | "Muted" text/border/fill. Within a few points of #5f6272. (text 17, border 6, fill 2) | 25 / 2 / 0 | payrolls, reports, accounting |
| `#555555` | _no role_ ($marketing-dark-grey) | Marketing dark grey (kept raw by designer decision 6). (—) | 0 / 12 / 13 | payrolls, subscriptions, settings |
| `#edf6fb` | `surface-table-hover` | Table row hover (blue tint). (fill 24) | 24 / 0 / 0 | reports, recipeMenuItems, bankReconciliation |
| `#cfd1d9` | `bg-disabled`, `border-disabled` | Disabled control fill and border. (border 10, fill 8) | 18 / 3 / 3 | reports, payrolls, settings |
| `#e5e5e5` | `bg-neutral-subtle-hover` | Neutral subtle hover fill. (fill 21) | 21 / 1 / 0 | globalReporting, recipeMenuItems, c/orderlySidebarNavigation |
| `#237db1` | `text-button-brand-accent-default`, `text-link` | Link text (4.53:1). (text 21) | 21 / 0 / 0 | payrolls, adminSearch, bankReconciliation |
| `#f2f5fd` | `bg-brand-faint`, `border-brand-faint` | Faint brand ground and border (reports). (fill 18, border 1) | 19 / 1 / 0 | reports, settings, adminSearch |
| `#999999` | _no role_ ($marketing-light-grey) | Marketing light grey (kept raw by designer decision 6). (—) | 0 / 20 / 0 | subscriptions, foodUsage, sass |
| `#d7d8dc` | `border-select` | Select and combobox resting border. 3.7 away from #d3d8e0. (border 17) | 17 / 0 / 0 | reports, invoices, assistant |
| `#ffc061` | `text-caution`, `border-caution`, `bg-caution` | Caution yellow. Designer decision 2 folds this into orange warning. (border 9, fill 3) | 12 / 1 / 4 | ingredientManagement, dailySales, recipeMenuItems |
| `#fed0d0` | `bg-danger-subtle-hover`, `bg-danger-disabled`, `bg-danger-subtle` | Danger tint and disabled danger. (fill 6) | 6 / 7 / 3 | commissary, reports, payrolls |
| `#f8faff` | `surface-table-expanded` | Expanded table row ground. (fill 14) | 14 / 0 / 0 | dailySales, c/bossTable, settings |
| `rgba(73,164,218,0.4)` | `shadow-focus` | (shadow 14) | 14 / 0 / 0 | c/bossTable, assistant, reports |
| `#002790` | `bg-brand-hover`, `bg-button-brand-hover` | (fill 3) | 3 / 10 / 0 | sass/external, c/bossHeaderInfo, reports |
| `#d77138` | _no role_ ($marketing-orange) | (—) | 0 / 13 / 0 | subscriptions |
| `#fee9d0` | `bg-warning-subtle-hover` | (fill 5) | 5 / 6 / 1 | payrolls, settings, recipeMenuItems |
| `#868995` | `text-table-header-subtle` | (text 9) | 9 / 1 / 2 | ingredientManagement, c/boss-select, settings |
| `#336699` | _no role_ ($brand-active-blue-hover, $marketing-blue) | (—) | 0 / 12 / 0 | sass, teamMeeting, reports |
| `#e1e9d0` | `bg-success-subtle-hover`, `bg-success-subtle` | (fill 1) | 1 / 6 / 4 | bankReconciliation, ingredientManagement, recipeMenuItems |
| `#c8cfe3` | `bg-button-brand-subtle-hover` | (fill 11) | 11 / 0 / 0 | assistant, c/bossTable, c/orderlyButton |
| `#fff2df` | `bg-warning-subtle` | (fill 7) | 7 / 1 / 1 | ingredientManagement, bankReconciliation, dailySales |
| `#f4f4f5` | `surface-tree-selected` | (fill 8) | 8 / 0 / 0 | c/bossMultiUnitSelector, payrolls, c/boss-report-tree |
| `rgba(0,0,0,0.5)` | `bg-overlay-default` | (fill 7) | 7 / 0 / 0 | reports, modals, adminSearch |
| `rgba(255,255,255,0.6)` | `bg-overlay-loading` | (fill 7) | 7 / 0 / 0 | settings, modals, c/loadingSpinner |
| `#a85800` | `text-warning` | (text 7) | 7 / 0 / 0 | settings, payrolls, sass/external |
| `rgba(0,0,0,0.1)` | `shadow-sm` | (shadow 7) | 7 / 0 / 0 | assistant, c/progressBar, payrolls |
| `rgba(0,0,0,0.3)` | `shadow-lg` | (shadow 4) | 4 / 0 / 3 | globalReporting, assistant, adminSearch |
| `#b44e15` | _no role_ ($marketing-dark-orange) | (—) | 0 / 7 / 0 | subscriptions |
| `#919fc7` | `bg-button-brand-disabled`, `text-button-brand-disabled`, `border-button-brand-disabled` | (text 3, border 2, fill 1) | 6 / 0 / 0 | c/orderlyButton, assistant |
| `#8a322b` | _no role_ ($marketing-dark-red) | (—) | 0 / 6 / 0 | subscriptions, payrolls |
| `#fcfdff` | `surface-drawer` | (fill 4) | 4 / 0 / 1 | c/00_deprecated, c/filterDrawer, settings |
| `rgba(250,22,22,0.3)` | `shadow-focus-danger` | (shadow 5) | 5 / 0 / 0 | supplier, assistant, c/bossForm |
| `#ebebeb` | _no role_ ($marketing-lighter-grey) | (—) | 0 / 4 / 1 | settings, subscriptions, payrolls |
| `#e60c0c` | `bg-danger-hover` | (fill 2) | 2 / 2 / 0 | c/orderlyButton, enterSales, sass |
| `#fef1e3` | `surface-table-row-highlight` | (fill 4) | 4 / 0 / 0 | ingredientManagement |
| `#efeff1` | `surface-tree-header-hover` | (fill 4) | 4 / 0 / 0 | reports, c/boss-report-tree, invoices |
| `rgba(255,255,255,0.2)` | `bg-on-filled-subtle` | (fill 3) | 3 / 0 / 0 | payrolls, ordering, recipeMenuItems |
| `#1b1d26` | `bg-tooltip` | (fill 1) | 1 / 2 / 0 | sass, c/boss-tooltip, sass/external |
| `#e1e1e1` | `bg-neutral-grey` | (fill 3) | 3 / 0 / 0 | accounting, dailySales |
| `#3f3f46` | `text-tree` | (text 3) | 3 / 0 / 0 | c/boss-report-tree, c/bossTree, c/multiUnitSelector |
| `rgba(0,0,0,0.2)` | `bg-overlay-subtle` | (fill 1) | 1 / 0 / 1 | assistant, sass |
| `#dfe0e3` | `bg-input-disabled`, `bg-tag-disabled`, `border-select-disabled` | (fill 1, border 1) | 2 / 0 / 0 | sass/external, c/checkbox |
| `#e8178a` | `text-markup` | (text 2) | 2 / 0 / 0 | assistant, reports |
| `#cbdeeb` | _no role_ ($chart-spend-blue) | (—) | 0 / 2 / 0 | overview |
| `#b33431` | _no role_ ($marketing-red) | (—) | 0 / 2 / 0 | subscriptions |
| `#f08100` | `bg-warning-hover` | (—) | 0 / 1 / 0 | sass/external |
| `#19597e` | `text-button-brand-accent-hover` | (text 1) | 1 / 0 / 0 | c/orderlyButton |
| `#71b9e3` | `text-button-brand-accent-disabled` | (text 1) | 1 / 0 / 0 | c/orderlyButton |
| `#ffffb3` | `bg-highlight` | (fill 1) | 1 / 0 / 0 | invoices |

## 2. Colours we don't use

**Roles with no product reference** (only the in-app style guide page shows them). 9 are in `tokens.json`:

| Role | Value | In tokens.json | Note |
|---|---|---|---|
| `bg-danger-subtle-hover` | #fed0d0 | yes | Value is also `bg-danger-subtle` and `bg-danger-disabled` |
| `bg-success-subtle-hover` | #e1e9d0 | yes | Same value as `bg-success-subtle` |
| `bg-warning-hover` | #f08100 | yes | Only a palette reference in the Web Awesome mapping |
| `bg-input-disabled` | #dfe0e3 | yes | Same value as `bg-tag-disabled`, `border-select-disabled` |
| `text-on-disabled` | #8d8d90 | yes | Duplicate of `text-disabled` |
| `text-combobox-disabled` | #b4b8c4 | yes | **Value appears nowhere else.** 2.0:1 on white |
| `bg-neutral-default` | #18191d | yes | Same value as `text-primary`; the neutral callout may reach it via Web Awesome |
| `bg-control-checked` | #fa9016 | yes | Deprecated 2026-11-23 |
| `border-control-checked` | #fa9016 | yes | Deprecated 2026-11-23 |
| `text-caution` | #ffc061 | no | Designer decision 2 folds caution into warning |
| `icon-tree-expand` | #52525b | no | **Value appears nowhere else** |

Colour values with no use anywhere: **#b4b8c4**, **#52525b**, **#878995** (palette `$content-text-input-primary-disabled`, no role, no reference), and **#f08100** (one Web Awesome mapping line only).

**Palette constants nothing references:** `$content-text-icons-body-secondary` (duplicate of #5f6272), `$content-text-input-primary-disabled`.

**Nearly unused (1–2 product refs, all inside one component):** the button state roles (`bg-button-brand-hover`, `bg-button-brand-disabled`, `border-button-brand-disabled`, `text-button-brand-accent-*`) are used by `orderlyButton` only. That is fine for state roles, but they should be marked component-scoped.

## 3. Colours the build uses that the tokens do not cover

| Colour | Where | Refs | Issue |
|---|---|---|---|
| #49a4da | `$brand-active-blue`, raw. `globalReporting` 18 raw, `moreOptionsMenu`, `tableAction`, `breadcrumb`, `navRestaurantPicker`, deprecated date pickers | 69 | The old focus blue. No role, and `border-focus` is now navy. 2.76:1 on white. |
| #688f16 | `$alert-green`, raw. Text colour in `tabBar`, `quantitySelector`, `userDetails`, `addUserStepper`, `accountingInvoices` | 40 (34 bypass roles) | A second success green next to #00a95d. Only has a hover role. 3.8:1. |
| #6929c4, #1192e8, #55bae7, #005d5d | Chart series in `globalReporting` and `GraphUtils` | 50+ | A chart palette with no tokens. |
| rgba(192,192,192,.5) | `reports` | 20 | Raw, off-palette. |
| #cccccc, #8c8c8c, #f5f5f5, #bbbbbb, #666666, #edeef1, #f6f7f8, #dde2eb | Misc | 2–4 each | Stray greys one step from an existing token. |
| 8 marketing colours | `subscriptions`, `payrolls`, `sass` | 77 | Kept raw on purpose (designer decision 6). |

## 4. Consolidation suggestions

Ordered from no visible change to needs a design call. Anything touching a `tokens.json` name also needs a Figma variable change and Liz's review.

### A. Merge roles that share a hex (no visual change, about 18 roles)

| Retire | Into | Why |
|---|---|---|
| `bg-button-brand-default` (20) | `bg-brand-default` | Same #23408f |
| `text-button-brand-default` (74) | `text-brand` | Same |
| `border-button-brand-default` (53) | `border-brand` | Same |
| `text-button-on-fill`, `icon-on-filled` | `text-on-filled` | Same #ffffff |
| `border-neutral` (63), `bg-separator` (48) | `border-default` (904) | Same #d3d8e0; separator is a rule line |
| `text-label` (9) | `text-primary` | Same #18191d |
| `text-on-disabled` (0) | `text-disabled` | Same #8d8d90 |
| `text-danger-strong` (2) | `text-danger` | Same #9a261c |
| `border-tertiary` (33), `bg-tertiary` (4) | `border-secondary` (18) | Same #9a9aa3; the colour review names it `border/secondary` |
| `bg-input-disabled`, `border-select-disabled` | `bg-tag-disabled` (one `disabled-subtle` role) | Same #dfe0e3 |
| `text-faint` (3) | remove | #d3d8e0 as text is 1.4:1 |
| `bg-input-resting` (4) | `surface-default` | Same #ffffff |
| `bg-control-checked`, `border-control-checked` | delete | Deprecated |

### B. Collapse the near-duplicates (barely visible shifts)

**Text greys, 12 → 4.** Today: #000000, #18191d, #060d21, #3f3f46, #555555, #5e5e5e, #5f6272, #737380, #868995, #8d8d90, #999999, #9a9aa3.
Keep `text-primary` #18191d, `text-secondary` #5f6272, `text-tertiary` #737380 (4.67:1), `text-disabled` #8d8d90.
- `text-strong` #000 (190 refs) → `text-primary`. Pure black (190 product refs) and #18191d (150) are both used as body text.
- `text-spec` #060d21 (34) → `text-primary`.
- `text-muted` #5e5e5e (25) → `text-secondary`.
- `text-table-header-subtle` #868995 (10, 3.5:1) → `text-tertiary` (also fixes contrast).
- `text-tree` #3f3f46 (3) → `text-primary`.
- `bg-tooltip` #1b1d26 → alias `bg-neutral-default`.

**Light grounds, 12 → 5.** Today: #fcfdff, #f8faff, #f8f8fa, #f7f7f8, #f4f4f5, #f2f5fd, #f0f0f0, #efeff1, #edf6fb, #fef1e3, #fff2df (plus white).
Keep white, `bg-brand-subtle` #f8f8fa, `surface-row-active` #f0f0f0, `surface-table-hover` #edf6fb, `bg-warning-subtle` #fff2df.
- #f7f7f8 (table header, option hover, tag: 35 refs) → #f8f8fa. 2.4 apart.
- #f4f4f5 (tree selected) and #efeff1 (tree header hover) → #f0f0f0.
- #f8faff (expanded row), #f2f5fd (brand-faint) and #fcfdff (drawer) → #f8f8fa or white.
- #fef1e3 (ag-grid highlight) → #fff2df.

**Mid greys, 9 → 5.** Today: #e8e8ee, #e5e5e5, #e1e1e1, #dfe0e3, #d7d8dc, #d3d8e0, #cfd1d9, plus brand tints #dee2ee and #c8cfe3.
- #e5e5e5 (22) and #e1e1e1 (3) → #e8e8ee.
- `border-select` #d7d8dc (17) → `border-default` #d3d8e0.
- Keep #cfd1d9 (disabled) and #dfe0e3 (disabled tint) as the disabled pair.

### C. Retire hues the colour review already folded (needs wiring, decisions exist)

- **Focus blue #49a4da (69 refs)** → `border-focus` navy, and `shadow-focus` rgba(73,164,218,.4) → a navy alpha. The role changed but components were not updated.
- **Info blue #0071ce (87), link-accent #698ff8 (35, 3.05:1), link #237db1 (21)** → one link blue, #237db1 (4.53:1). Designer decision 3: no info family; links to `text-link`.
- **Caution yellow #ffc061 (17)** → orange warning (decision 2).
- **Success green:** #00a95d (3.07:1) and #688f16 (3.8:1) both fail as text. Pick one darker success text colour at 4.5:1, as was done for danger and warning, and retire #688f16 as a standalone green. Needs a design call on the value.

### D. Move raw and bypassed values onto roles

- 242 raw literals in product code already equal a role value. Largest: #d3d8e0 (44), #ffffff, #688f16 (20), #fa9016 (14), #23408f (11), #060d21 (10), #5f6272 (9).
- Direct palette use that skips roles: `$brand-lightest-grey` 89 (roles: 20), `$brand-grey` 46 (role: 2), `$brand-active-blue` 44, `$brand-orange` 29.
- Fix the 2 undefined roles in `reportShell.component.scss`: `border-base` → `border-default`, `text-subtle` → `text-tertiary`.
- Give charts their own data-viz token set instead of raw Carbon-style hexes.

### Result if all of A–C land

About 74 distinct values → roughly 50, of which 8 are the marketing palette. Roles drop from 129 to roughly 95. This is an estimate from the counts above, not a computed result.

## Other findings

- `tokens.json` should be re-synced: 3 value drifts and 47 missing roles.
- The designer decisions say no `*-strong` text roles; the build has `text-strong` (#000, 190 refs) and `text-danger-strong`. Worth confirming which is right before merging.

## Applied 2026-11-24 (not committed)

Worktree `Claude work/orderly-color-merge`, branch `steve/color-role-merges` (from BOPD-3156 head `565c2fff124`). RestaurantUI only; AdminUi has its own `_roles.scss` and was not touched.

- Repointed 310 references in 142 files: `bg-button-brand-default` → `bg-brand-default`, `text-button-brand-default` → `text-brand`, `border-button-brand-default` → `border-brand`, `text-button-on-fill` → `text-on-filled`, `border-neutral` and `bg-separator` → `border-default`, `text-label` → `text-primary`, `text-danger-strong` → `text-danger`, `border-tertiary` → `border-secondary`. Each pair has the identical hex, so nothing changes on screen.
- Deleted from `_roles.scss` and the style guide list (code-only roles): `bg-separator`, `text-danger-strong`, `border-tertiary`, `bg-control-checked`, `border-control-checked`. Roles 129 → 124.
- Kept as marked deprecated aliases (they are Figma variables): `bg-button-brand-default`, `text-button-brand-default`, `border-button-brand-default`, `text-button-on-fill`, `border-neutral`, `text-label`. Delete them when the Figma variables are merged.
- Skipped on purpose: `icon-on-filled`, `bg-input-resting`, `bg-input-disabled`, `border-select-disabled`, `text-on-disabled` (different property or Figma-owned), `bg-tertiary` (a fill, not a border), `text-faint` (needs a replacement colour).
- Updated `.agents/skills/back-office-design-system` to name the canonical roles.
- Verified: re-scan shows no new undefined roles and `src/styles.scss` compiles with sass. A full `ng build` and visual check were not run.
