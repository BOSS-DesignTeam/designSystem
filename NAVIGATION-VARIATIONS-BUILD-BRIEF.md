# Navigation variations: build brief

Hand this file to a new session in this folder (`designSystem`). It turns the navigation research into three Figma explorations built from the BOSS Design System. Written 2026-10-21.

**How this brief was checked:** every design system fact below was read from the docs in this folder (`CLAUDE.md`, `BOSS-Design-System-Project-Brief.md`, `BOSS_PD.md`, `tokens.json`, `manifest.json`, `COMPONENT-STATUS.md`, `FIGMA-WORKFLOW-NOTES.md`, `restaurantui-token-system-for-ux.md`). Nothing was read live from Figma. Node IDs and component state can have drifted, so read variants and fills live before building (see "Before you build").

---

## 1. Goal

Design three alternative ways to move between subcategories in Back Office, so the team can compare them side by side and pick one for the Navigation gap (COMPONENT-STATUS.md, section E: "Back Office Navigation, Global Settings Nav, Sub Nav, Restaurant Picker, nav icons", the largest gap in Figma 0.1).

Each variation answers the same question: **a user is on one page inside one area and wants a different page, in the same area or another one. How do they get there, and what do they see while doing it?**

Deliverable: one Figma page per variation (or one page with three labelled frames, see "Where to build") using real library instances, plus a notes frame with the comparison and open questions.

## 2. Context to respect

- Product: Back Office, restaurant management SaaS for independent operators through multi-unit franchise groups. Users move between financial and operational modules all day (invoices, GL, bank rec, inventory, period close, reports, settings).
- **The product already has navigation.** Code has a left sidebar (`$nav-sidebar-width` 200px), an invoice sub-navigation (`$invoicenav-width` 250px) and a page title bar (`$page-title-bar-height` 50px). Branch `thorn/sidebar-wa-refresh` (see `tokens.json` → `meta.ref`) is refreshing the sidebar on Web Awesome. Treat the three variations as options for that refresh, not a replacement of the product from scratch. Ask the user which current screens to use as the baseline.
- The product has a **restaurant picker** and multi-unit selectors. A navigation concept that ignores location context is incomplete, so every variation must show where the location switcher lives.
- Desktop first, 1440px frames (the size used by the BOPD-42 screens).
- No dark mode in the product. Design light only.

## 3. Research summary (why these three)

Sources are practitioner guides and design-system docs, not controlled studies.

1. Top bars suit about 3–6 primary areas. Sidebars scale to deeper hierarchies. Hybrids are common: global items on top, sections on the side. ([saasui.design](https://www.saasui.design/blog/saas-navigation-ux-patterns))
2. Sub-navigation inside a section (tabs or a secondary sidebar) keeps the primary navigation stable. Breadcrumbs are for nested records. ([saasui.design](https://www.saasui.design/blog/saas-navigation-ux-patterns))
3. Cap depth at three levels, label each level, mark the current page. ([Adobe Spectrum](https://spectrum.adobe.com/page/side-navigation), [Queensland design system](https://www.designsystem.qld.gov.au/components/side-navigation))
4. A command palette complements visible navigation and does not replace it. ([saasui.design](https://www.saasui.design/blog/saas-search-command-palette-ux-patterns))
5. Linear limited its redesign to hierarchy, density and visual noise, then let users reorder and hide sidebar items. ([Linear](https://linear.app/blog/how-we-redesigned-the-linear-ui), [changelog](https://linear.app/changelog/2024-12-18-personalized-sidebar))

A working HTML prototype of all three exists as a Claude artifact: https://claude.ai/artifact/JdNxyrhhCsLqGL6U1N885E (private to the user). It uses an invented procurement example, a teal palette and no BOSS tokens. Use it for behaviour and structure only, never for visual styling.

## 4. The three variations

Use the same content in all three so the comparison is fair. Suggested content: take six areas from the real product (confirm with the user; for example Accounts payable, General ledger, Bank rec, Inventory, Period close, Reports, plus Settings) with four or five subpages each. Mark every label that is invented as an example.

### A. Rail + contextual panel

- A narrow icon rail holds the top-level areas. Selecting one swaps a second panel to that area's subpages. The rail never changes.
- Rail icon-only is **not allowed** by BOSS_PD §3 (anti-pattern "Mystery Navigation: never hide core functionality behind obscure icons or gestures without labels"). Design the rail with visible labels under each icon, and show the icon-only collapsed state as a secondary frame with Tooltips.
- Returning to an area reopens the last subpage visited. Show this in the notes, not as a separate screen.
- Location switcher at the top of the rail.
- Frames: default, collapsed rail, hover/tooltip state, a long subpage list (8+) to show scrolling behaviour.

### B. Top bar + tabs

- Areas run across a top bar. Subpages appear as tabs under it, with a breadcrumb above the page title.
- Uses the existing Tabs component and Breadcrumb. See "Colour conflict to resolve" below before choosing the active-tab colour.
- Frames: default, a tab row that overflows (more tabs than fit), a seventh and eighth area to show how the bar overflows (a "More" menu is acceptable), a detail page three levels deep (area → subpage → record) showing the breadcrumb.
- Location switcher at the right end of the top bar.

### C. Tree + command palette

- One sidebar holds every area as an expandable group, with a Pinned section at the top. A search field opens a command palette that jumps to any page by name.
- Built on the Tree component (see below). Levels: area → subpage (stop there, no third level in the sidebar).
- Pins: show pinned, empty-pinned, and the pin action on a page.
- Command palette: closed (search field in the sidebar), open with results, open with no matches. Keyboard hints shown with a Badge or Tag style, not a new component.
- Location switcher at the top of the sidebar.

## 5. Components and tokens to use

Reuse before building. Every `search_design_system` call must pass `includeLibraryKeys` (see below).

**Existing in Figma 0.1** (IDs from the Project Brief; confirm live):

| Need | Component | ID / note |
|---|---|---|
| Subpage tabs (B) | Tab / Tab Group | page `3900:2`, Tab set `3904:183`, Tab Group `3904:203`. Placement=Top only. No scroll affordance and no closeable tabs, so the overflow frame needs a design decision (see gaps). |
| Tree rows (C) | Organizational Tree: Tree Item, Tree | page `5176:162`, Tree Item set `5177:306`, Tree `5177:307`. 40px rows, FA icon, 20px indent per level, `Level` 1-5 × `Expanded`. Look A (shipped look) was chosen. |
| Breadcrumb (B) | Breadcrumb | In "In Style Guide V2" section; look up the page ID live. Hover colour was changed to `color/text/brand` in October 2026. |
| Palette and location switcher popups | Popover | page `4692:164`, set `4692:219` |
| Icon-only actions (pin, collapse) | Icon Button | page `5182:198`, set `5182:343`. Icon-only defaults use Brand + Outlined. Neutral stays Plain. |
| Search field in the palette | Search Bar | page `5221:3845`, sets `5221:19847` / `5221:3920` |
| Palette input | Input (`boss-input`) | Use the Search Bar if it fits, else Input. |
| Keyboard hints, counts | Badge, Tag | Badge has no keyboard-hint variant. Use a Neutral Outlined Badge and note the gap. |
| Hover labels for the collapsed rail | Tooltip | set `3925:3223` |
| Primary action | Button | set `3941:32`. Brand colour is for the single primary action on a screen only. |
| Dividers, groups | Divider, Details | Details only if a group needs an accordion. |
| Page content stand-ins | Card, Table Row, Callout | Keep content generic and quiet so the navigation is the subject. |

**Not built in Figma 0.1 (the gap this exploration feeds):** Back Office Navigation, Sub Nav, Global Settings Nav, Restaurant Picker, Top Bar, Page Header, Menu, Multi Unit Selector. These exist only in the old Back Office Design Library. Check the old library first (see below) and read how they look before designing new versions, but do not copy its raw colours.

**Tokens:** use Figma variables, never raw hex. The code names are in `tokens.json` and each `--boss-color-*` role maps to a Figma `color/*` variable (for example `color/text/brand`, `color/border/brand`, `color/surface/row-active`, `color/bg/neutral/subtle-hover`). Read the Variables tables in the Project Brief before querying Figma.

- Spacing ladder: 4, 8, 12, 16, 20, 24, 32px (Figma `spacing/*`; 24 and 32 have no WA match).
- Radius: `radius/s` 3px tags, `radius/m` 4px buttons and inputs, `radius/l` 8px cards, `radius/xl` 16px drawers and dialogs, `radius/full` pills.
- Control heights: xs 26px, s and m 32px, l 50px, xl 64px.
- Type: Roboto only. Sidebar and tab labels use `Subtitle/2` (14/20, 500) or `Body/2`. Page title uses `Heading/1` (36/42) or smaller per the existing page header.
- Layout dimensions to match or deliberately change (and note the change): sidebar 200px, invoice sub-nav 250px, title bar 50px. Z-index: `z-index-nav-max` is 25, `z-index-standard` 1050, drawers 10001, dialogs 10101, toasts 10201. A palette overlay belongs at dialog level.
- Selected rows use `color/surface/row-active` (grey, no brand bar). This is the existing Tree and sidebar convention.

**Colour conflict to resolve (ask the user, do not guess).** BOSS_PD §3 says secondary navigation (tabs, segmented controls) should default to black/grayscale and reserve brand colour for the single primary action. The Tabs component, by user decision on 2026-10-07, uses blue active state (`color/text/brand` + `color/border/brand`). Build variation B with the shipped Tabs as they are, and add one extra frame showing a grayscale active tab built from `color/text/primary` + `color/border/neutral`, so the user can choose. Do not edit the Tabs component to do this.

## 6. Rules for working in this project

Read `CLAUDE.md` first. The points that matter here:

- **Library scope.** `search_design_system` must always pass these two keys, and `get_libraries` must not be called:
  - Web Awesome kit: `lk-46ccc9e51e4a78ca22bcd7c54d570a2abcb180a8699a396f28d23e4d3514e3b4efde5caaf5d9993f83b52f24198d3f6cc083954e8526a5e338593f5466ed4f26`
  - Back Office Design Library (old BOSS): `lk-890204ffe946154f7c57b4204cf9a32584d66b1f850893304b780d0f40675c0d3e90934973a0f8a16f9b0cf229ad7f5f215ccf9ee5bc421135d6264e911db065`
- **Figma file:** Back Office Design System 0.1, key `B5j3nfocmShiBwqwy9dNXg`. Idempotency tag `bo-ds-2026-001` (check `sharedPluginData('dsb','key')` before creating).
- **Skills:** load `figma:figma-use` and `figma:figma-generate-library` before any `use_figma` call. Load `figma:figma-generate-design` for screen assembly.
- **Figma permissions (project `CLAUDE.md` wins over the older text in the Brief and the user's global file):** you may create new nodes and edit existing ones where a component needs to match its spec. You are never permitted to delete existing nodes without explicit confirmation. Do not edit Tab, Tree, Breadcrumb or other library components for this exploration; if one needs a change, record it as a gap.
- **Where to build.** Ask first, as `FIGMA-WORKFLOW-NOTES.md` §12 requires: design system file, or a new epic file with one page per variation. Recommendation: this is screens that mostly instance existing components plus a few missing ones, so a **new file, "Navigation exploration", with a cover page and one page per variation**. Any missing reusable component (Restaurant Picker, Top Bar, Nav Item) gets built in the design system file first, on its own `(Steve)` page. Note that a component can only be instanced from a library after it is published, and publishing is manual. Tell the user what needs publishing.
- **Workflow:** `resize()` before setting `layoutMode`; `await figma.setCurrentPageAsync(page)`; append a child before positioning it; return all created node IDs; batch validation screenshots (one per variation grid, not per frame); stop for a user checkpoint after each variation before starting the next.
- **Reporting:** say how each finding was verified (live read, screenshot, or inference) and scope every count. Read variant options and fills live before building from a variant (`FIGMA-WORKFLOW-NOTES.md` §13).
- **Model:** default Sonnet is fine for one variation at a time. Suggest switching to Opus if variant or override problems keep breaking.
- Style guide v2 snapshot is only relevant if you compare against it. If you do, check its age first (`CLAUDE.md`, weekly refresh rule).

## 7. Before you build

1. Ask: design system file or new epic file (see above). Ask which real screens and area names to use as content, and whether there is a Jira story to link (BOPD project, see `FIGMA-WORKFLOW-NOTES.md` §4–5).
2. Read the old library's Navigation, Sub Nav, Global Settings Nav and Restaurant Picker components (screenshot once). Note anything worth keeping.
3. Read Tab, Tree Item and Breadcrumb variants live and list the property names you will use.
4. Confirm colour variables you need exist by name from the Project Brief tables, not by dumping the Color collection.

## 8. Build order

1. Cover page: purpose, the three variations, link to this brief and to the prototype artifact.
2. Shared content frame: the area and subpage list used by all three.
3. Variation A frames, then **checkpoint with the user**.
4. Variation B frames (including the grayscale-tab comparison frame), checkpoint.
5. Variation C frames, checkpoint.
6. Comparison frame: a table of always-visible context, width cost, scale (areas × subpages), learnability, phone adaptation, main risk. Seed it from the artifact's comparison table, then correct it against what was actually built.
7. Notes frame: decisions to confirm, gaps, open questions. Add gaps to `COMPONENT-STATUS.md` (section E) rather than leaving them only in Figma.

## 9. Acceptance criteria

- Every screen is built from library instances and bound variables. No raw hex, no detached copies.
- Each variation has the frames listed in section 4 and the same shared content.
- The current page is unmistakable in every frame, at every level shown.
- No icon-only navigation without a label or Tooltip, except in the explicitly labelled collapsed state.
- Brand colour appears only on the single primary action, unless the user decides otherwise on the Tabs question.
- Location switching is shown in every variation.
- Depth never exceeds three levels.
- The notes frame lists every gap, every invented label, and every decision awaiting the user.

### Accessibility: WCAG 2.1 AA (required, `CLAUDE.md` rule effective 2026-10-29)

Follow the checklist in `BOSS-Design-System-Project-Brief.md` → "Accessibility standard", plus these navigation-specific points. Note on the frames how each is met, or record the exception.

- **Current page without colour alone (1.4.1).** Pair `color/surface/row-active` or the tab underline with a weight change or a marker, at every level shown.
- **Contrast (1.4.3, 1.4.11).** Active, hover and disabled states against their ground: text 4.5:1, indicators and control edges 3:1. Check the grey selected row and the blue tab underline specifically.
- **Focus (2.4.7).** Design a focus state for every nav item, tab, tree row, rail icon, pin button and palette result. Use `color/border/focus`, which is navy (9.5:1 on white) in light mode since BOPD-2252. Use `color/border/accent` (light blue) for decoration only, never for focus.
- **Keyboard (2.1.1, 2.4.3).** Document per variation: tab order, arrow keys in the tree and the tab group, Escape closes the palette, no trap, focus returns to the palette trigger.
- **Roles and state (1.3.1, 4.1.2).** Annotate `nav` landmarks with labels, `aria-current` on the current page, `aria-expanded` on tree groups and the location picker, tab roles on the tab group, dialog role on the palette.
- **Collapsed rail (1.4.13, 4.1.2).** Tooltips must be dismissible, hoverable and persistent. Every icon button needs an accessible name.
- **Reflow (1.4.4, 1.4.10).** State how each variation collapses at 320px width and at 200% text. The phone row in section 10 is only a sketch.
- The prototype artifact was not audited against WCAG and uses its own colours. It is not a compliant reference.

## 10. Open questions for the user

1. Which real areas and subpages should the exploration use? Is Settings part of the main navigation or a separate global menu (the old library has a Global Settings Nav)?
2. Design system file or new epic file?
3. Tabs: keep the shipped blue active state, or move secondary navigation to grayscale per BOSS_PD §3?
4. Is a command palette in scope for the product at all, or only an exploration? Does engineering have a view on `wa-` components for it?
5. How do multi-unit users switch location: one picker for the whole product (current behaviour) or per area?
6. Is there a phone or tablet requirement? The research suggests a bottom tab bar (five items at most) for A, a drawer for B and C, but the product is desktop-first today.

## 11. Known gaps to expect

- Tabs: no scroll affordance, no closeable tabs, Placement=Top only.
- Tree: `boss-tree` has no selection input in code yet; look A deliberately differs from Web Awesome (40px rows, 20px indent).
- Badge: no keyboard-hint variant.
- No Restaurant Picker, Top Bar, Nav Item or Menu in 0.1.
- Tab and Tree dev component names are unconfirmed (`boss-tabs` vs `boss-tab-group`).
- Components must be published before another file can instance them. Table Cell is an example of a set that reports UNPUBLISHED yet works nested inside Table Row.
