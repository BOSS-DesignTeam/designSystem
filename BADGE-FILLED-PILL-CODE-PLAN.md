# Badge: one look only (Filled + Pill) — code plan

Hand-off plan for a development session in the `orderlyapp/orderly` repo. Written 2026-12-09 from a
read of `origin/master` @ `16a0cd69cd8` (2026-12-09). Re-check line numbers before editing; master moves.

## The decision (design side, already done)

Steve, 2026-12-09 (Figma comment "only use these" on the Badge set, then confirmed in chat):
**Back Office badges use one look only: `appearance="filled"` with `pill`.** Accent (solid),
Filled-Outlined, Outlined and square corners (Pill=False) are gone.

Figma, Back Office Design System 0.1, [Badge set `1528:4591`](https://www.figma.com/design/B5j3nfocmShiBwqwy9dNXg/Back-Office-Design-System-0.1?node-id=1528-4591):

- 5 variants, one variant property: `Intent` = Brand / Success / Warning / Danger / Neutral (default Brand).
- The `Appearance` and `Pill` properties no longer exist. **Also removed (same day, Steve): the start and end
  decorations** (Show Start Icon / Start Icon / Show End Icon / End Icon); badges are text only. Remaining
  properties: Intent, Label, Show Pulse, Show Bounce.
- Look: tint background `color/bg/{intent}/subtle`, text `color/text/{intent}` (Neutral uses
  `color/text/primary`), no border, `radius/full`.
- Figma text contrast (live read 2026-12-09): Brand 8.99:1, Success 4.95:1, Warning 4.68:1, Danger 5.68:1,
  Neutral 14.39:1. All pass WCAG 2.1 AA 1.4.3. This also closes the "Badge Accent fails contrast" exception.
- **Library not yet published.** Until Steve publishes DS 0.1, other Figma files still see the old 40-variant set.

## Goal for the code session

Make `<badge>` (RestaurantUI) always render `wa-badge appearance="filled" pill`, remove the options that
no longer exist from its API, update every call site and the style guide v2 docs page, and fix the
Code Connect file that reads the deleted Figma properties. Development work: branch, PR, Auto-fix on,
per the repo rules (no attribution lines; `machine-review-merge` label only if it fits the limits,
which this likely won't: probably ~20 files).

## 1. Wrapper — `RestaurantUI/src/app/components/badge/`

`Badge.component.ts` today has `variant` (default `'neutral'`), `pill` (default `false`),
`attention`, `appearance` (default `'accent'`), `badgeText`, `badgeIcon`, `projectContent`,
`classForCustomColor`.

- Remove the `appearance` and `pill` inputs.
- `badge.html`: hard-code `appearance="filled"` and `pill` on `<wa-badge>`; drop the two bindings.
- Narrow `variant` to the five intents, as AdminUi already does:
  `Extract<WaBadge['variant'], 'brand' | 'neutral' | 'success' | 'warning' | 'danger'>`.
  Keep the default `'neutral'` (changing it would recolour call sites that pass no variant; Figma's
  default being Brand is only because it is the first variant, not a spec).
- Remove `classForCustomColor` and the `ColoredClassNames` type, and the
  `wa-badge.brand-lightest-blue-background` rule in `badge.scss`. Its only job was a brand-subtle
  background, which is now just `variant="brand"` (see call sites below).
- Remove `badgeIcon` (text-only badges): drop the `@if (badgeIcon())` `<fa-icon>` in `badge.html`, the
  `.two-item-badge` icon/text layout in `badge.scss` if nothing else needs it, and the `IconDefinition` import.
- Keep `attention`, `badgeText`, `projectContent`. `projectContent` stays for rich text, but don't project
  `<fa-icon slot="start|end">` into it; say so in the style guide doc.

Removing the inputs makes any leftover `appearance=` / `[pill]=` / `[classForCustomColor]=` a compile
error, which is the point: the build finds anything this list misses.

## 2. Code Connect — `RestaurantUI/src/app/components/badge/badge.figma.ts`

It calls `instance.getEnum('Appearance', …)` and `instance.getEnum('Pill', …)`. Both properties are
gone in Figma, so the file is broken against the current library.

- Delete the `appearance` and `isPill` blocks and remove them from the `attributes` template.
- Delete the icon logic too: `toIconName`, `startIcon` / `endIcon` (they call `getBoolean('Show Start Icon')`
  etc., which no longer exist), the projected `fa-icon` example and the conditional `FaIconComponent` import.
  The example becomes a single `<badge … [badgeText]="…" />`.
- Keep `Intent` → `variant`, Label → `badgeText`, Pulse/Bounce → `attention`.
- Publish/refresh the mapping the same way it was first published (Figma Code Connect CLI), after the
  DS 0.1 library is published.

## 3. Call sites (RestaurantUI, `<badge>`)

Remove `appearance=` and `[pill]=` everywhere. Rows marked **look changes** render differently after
the change; check them in the app.

| File | Today | After |
|---|---|---|
| `assistant/assistant-message/assistant-action-plan.component.html:4, :17` | filled, square, `[badgeIcon]` | drop `appearance` and `[badgeIcon]`; now pill, **no icon**. Remove the `icon` field from the badge/stepBadge models in the component `.ts` if nothing else reads it |
| `pages/inventory/inventoriesOverview/InventoriesOverview.component.ts:276` | `badgeIcon: triangleExclamationRegular` when under adjustment | drop `badgeIcon` from that config (and from the type/template that passes it to `<badge>`). Check the label alone still says "under adjustment" clearly; it now carries the meaning |
| `assistant/assistant-panel/assistant-panel.component.html:87` | brand **accent** pill (new replies count) | drop `[pill]`; **look changes**: solid blue → tint |
| `components/boss-document-strip/boss-document-strip.component.html:18` | danger **accent**, square ("PDF" tile badge) | **look changes**: solid red → tint, pill. Check it still reads on the tile; `.document-tile-badge` may position it |
| `pages/bankReconciliation/drawers/dismissedMatchesDrawer/dismissedMatchesDrawer.html:5` | filled neutral | drop `appearance`; now pill |
| `pages/bankReconciliation/drawers/rulePreviewDrawer/rulePreviewDrawer.html:5` | filled neutral | same |
| `pages/bankReconciliation/transactionReconciliation/potentialMatchesTab/potentialMatchCard/potentialMatchCard.html:5` | filled | same |
| `pages/inventory/headerCards/completedInventoryOverview/completedInventoryOverview.html:7` | filled success pill | drop both; no visual change |
| `pages/inventory/headerCards/inProgressInventoryOverview/inProgressInventoryOverview.html:7` | filled warning pill | drop both; no visual change |
| `pages/payrolls/payrollDashboard/employeeMappings/employeeMappings.component.html:59` | neutral accent + `brand-lightest-blue-background` class, pill, projected | replace class with `variant="brand"`, drop `[pill]`. **Look changes**: text goes brand blue, border-inverse border goes. Confirm with Steve if that matters |
| `pages/payrolls/payrollDashboard/jobCodeMappings/jobCodeMappings.component.html:48` | same as above | same |
| `pages/settings/pos/posMapping/posMapping.html:106` | same as above | same |
| `pages/reports/financialReports/customReport/customReportTemplateDrawer/customReportTemplateDrawer.html:43, :46` | **outlined** neutral ("Recommended", "Advanced") | drop `appearance`; **look changes**: outline → grey tint, pill |
| `pages/settings/pos/pmixMappings/connectDrawer/MappedStatusCell.component.ts:12` (inline template) | filled neutral | drop `appearance`; now pill |
| `pages/style-guide-v2/components/boss-radio-group/boss-radio-group-doc.component.ts:166` (example code string) | `appearance="outlined"` | drop it from the string |

Find any added since this was written:

```bash
git grep -n -E "<badge[ >]" -- 'RestaurantUI/src/**' | grep -E "appearance|pill|classForCustomColor|badgeIcon"
git grep -n "badgeIcon" -- 'RestaurantUI/src/**'
```

Note: `assistant-panel.component.html:87` has `slot="end"` on the `<badge>` itself. That places the badge in
a button's end slot; it is not a badge decoration and stays.

## 4. Style guide v2 docs page — `pages/style-guide-v2/components/badge/`

- `badge-doc.component.html`: delete the "Appearance" gallery (lines ~14–20) and the "Pill vs square"
  gallery (~30–37), and any start/end icon example; drop `[pill]="true"` and `[badgeIcon]` from the remaining
  examples. Add one line of guidance: "Badges have one look: filled, pill, text only. Choose the intent for
  meaning; Neutral when it's just a label."
- `badge-doc.component.ts`: remove `badgeIcon` from the inputs table and the `projectContent` description.
- `badge-doc.component.ts`: drop the `appearances` array; update `basicExampleCode`
  (`'<badge badgeText="New" variant="success" />'`); narrow `variants` to the 5 intents if the type changes.
- The old v1 style guide (`pages/styleGuide/styleGuide.html:237–248`, `StyleGuide.component.ts:1277–1283`)
  uses `[pill]` and `[badgeIcon]` (and a stale `variant="primary"` / `[pulse]` in a code string). Drop
  `[pill]` and `[badgeIcon]` so it compiles. Don't spend more time there.

## 5. AdminUi `boss-badge` (decide first: in or out of scope)

`AdminUi/src/app/components/bossBadge/` is a separate wrapper (default `appearance='accent'`, `pill`
optional, `wa-badge[appearance='outlined']` style). ~20 call sites, mostly `pill`, all on the accent
default; `pages/style-guide/style-guide.component.html:136` shows an appearance gallery. AdminUi is
the internal admin tool, not Back Office. **Ask Steve whether the rule applies there** before touching it;
if yes, do the same changes (hard-code filled + pill, remove `appearance`/`pill` inputs and any start/end icon use, drop the
outlined style, drop `pill` from call sites) in a separate commit.

## 6. Contrast check in code (WCAG 2.1 AA, required)

Figma passes, but code colours come from the WA theme mapping, not from Figma, and `tokens.json` /
`$brand-green` still hold the old success green `#00a95d` (the 2026-12-07 Figma fix to `green/30`
`#00703e` was not carried into code). In the running app, measure the computed text colour on the
computed background of `wa-badge[appearance="filled"]` for all five variants (style guide v2 badge page
is enough). Need ≥ 4.5:1 (12px text). If Success (or Warning/Danger) fails, fix it in the badge wrapper's
SCSS by setting WA's filled text custom property for that variant to the darker role, e.g.
`--boss-color-text-success`, rather than changing the global brand green (which would hit buttons
and callouts too), and note it in the PR.

## 7. Verify

- `ng build` for RestaurantUI (and AdminUi if in scope): no unknown-input errors.
- Lint (`npm run lint` / the repo's lint target) for template attribute ordering rules.
- Open these in the local app and screenshot before/after: style guide v2 Badge page, Assistant panel
  (support strip count), a page with the document strip ("PDF" tile), Payroll employee mappings and job code
  mappings, POS mapping, Custom report template drawer, Inventory header cards, Bank rec drawers.
- Run e2e specs that touch those pages (search `cypress/` for the pages above and for `wa-badge`
  selectors such as `[appearance=`); fix any selector that keyed on appearance.

## Out of scope / follow-ups

- Publishing DS 0.1 (Steve's step in Figma), then refreshing Code Connect.
- Figma screens in other files that still use Accent / Outlined / Filled-Outlined badges (e.g. the
  BOPD-42 Period close epic file's Period Status Badge, which drew states with appearance only). After
  publish those instances must be swapped to Filled pill, and any state that was told apart by
  appearance alone needs a different cue (icon or label).
