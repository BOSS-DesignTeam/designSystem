# Navigation exploration: handoff, 2026-11-04

Read this first in a new chat about the navigation work, then `NAVIGATION-VARIATIONS-BUILD-BRIEF.md`, then `CLAUDE.md`.
`SESSION-HANDOFF-2026-11-04.md` is a different handoff (overlay tokens and the WCAG rule); it is not about navigation,
but its WCAG section applies to everything below.

**Status in one line:** research done, an HTML prototype published, a Figma build brief written. **No Figma work has
started and the user has not answered any of the brief's open questions.**

## What this work is

The user asked for research on how complex SaaS products solve "navigate from one subcategory to another", with three
variations of the best ways to solve it. The follow-up was an md file a new session can use to build from the BOSS
design system. This chat produced both. The wider aim is to feed the biggest gap in `COMPONENT-STATUS.md` section E:
Navigation (Back Office Navigation, Sub Nav, Global Settings Nav, Restaurant Picker, nav icons) is not in Figma 0.1.

## What exists

| Item | Where | State |
|---|---|---|
| Research + 3 clickable prototypes | Claude artifact https://claude.ai/artifact/JdNxyrhhCsLqGL6U1N885E | Published, private to the user. Read it with the Artifact tool (`action: "read"`), not WebFetch. |
| Prototype source file `navigation-variations.html` | A scratch folder the app made for the original session | **Not copied into this folder** (the app's copy did not finish; the app deletes that folder after a week). The published artifact is the durable copy. Ask the user before copying anything out. |
| Figma build brief | `NAVIGATION-VARIATIONS-BUILD-BRIEF.md` (this folder) | Written 2026-10-21. Untracked in git. |
| This handoff | `NAVIGATION-HANDOFF-2026-11-04.md` | Untracked. Nothing from this work is committed. |

## The research (five points, practitioner sources only)

No controlled studies. I did not retrieve Nielsen Norman Group's own pages, and I dropped speed and retention figures that
had no primary source. Links are in the brief, section 3.

1. Top bars suit about 3–6 primary areas. Sidebars scale to depth. Hybrids are common.
2. Sub-navigation inside a section (tabs or a secondary sidebar) keeps the main navigation stable. Breadcrumbs are for nested records.
3. Cap depth at three levels (Adobe Spectrum, Queensland Government), label each level, mark the current page.
4. A command palette complements visible navigation and does not replace it.
5. Linear limited its redesign to hierarchy, density and visual noise, then added a personalised sidebar.

The "familiar from" product names in the artifact's comparison table (Slack, Teams, Salesforce, HubSpot, Linear, Notion) come
from general knowledge, not from the sources.

## The three variations

All three use the same example procurement content in the prototype (invented; the Figma build should use real Back Office areas).

- **A. Rail + contextual panel.** Icon rail for areas, a second panel for subpages, last subpage remembered per area.
- **B. Top bar + tabs.** Areas across the top, subpages as tabs, breadcrumb on the page.
- **C. Tree + command palette.** One expandable tree with a Pinned section and a ⌘K palette.

Recommendation given to the user: start with A and add C's palette as a shortcut layer; choose B only for six areas or fewer.
This was not tested with users, only reasoned from the sources.

## Decisions the user has made

None for this work. Standing decisions from the project that the brief relies on:

- Tabs keep the blue active state (decision 2026-10-07), even though `BOSS_PD.md` §3 says secondary navigation should be grayscale. The brief has the build session add one grayscale comparison frame and ask the user.
- The project's Figma permission rule (`designSystem/CLAUDE.md`: may edit existing nodes, never delete without confirmation) overrides the stricter rule in the parent folder's `CLAUDE.md` and the user's global one. The brief says not to edit library components for this exploration anyway.
- Selected rows use `color/surface/row-active`. The Tree's shipped "look A" was chosen 2026-10-09.

## The brief needs one update before anyone builds

**The brief predates the WCAG 2.1 AA rule (effective 2026-10-29).** `CLAUDE.md` now says all new design must meet it, and
the Project Brief has an "Accessibility standard" section with a checklist. The brief's acceptance criteria (section 9) say
nothing about it. Add these navigation-specific points, then follow the checklist in `BOSS-Design-System-Project-Brief.md` → "Accessibility standard":

- Current-page state must not rely on colour alone (1.4.1): pair `color/surface/row-active` or the tab underline with a weight change or marker.
- Contrast of active, hover and disabled states against their ground: text 4.5:1, indicators and control edges 3:1 (1.4.3, 1.4.11). Check the grey selected row and the blue tab underline specifically.
- Design a focus state for every nav item, tab, tree row, rail icon, pin button and palette result (2.4.7). `color/border/focus` is a known fail at about 2.6:1 on white (recorded in `tokens.json`), so the frames need an explicit note or a stronger focus treatment.
- Keyboard paths documented per variation (2.1.1, 2.4.3): tab order, arrow keys in the tree and tab group, Escape to close the palette, no trap, palette returns focus to its trigger.
- Roles and state annotated on the frames (1.3.1, 4.1.2): `nav` landmarks with labels, `aria-current` on the current page, `aria-expanded` on tree groups and the location picker, tab roles on the tab group, dialog role on the palette.
- Collapsed rail: tooltips must be dismissible, hoverable and persistent (1.4.13), and an accessible name is required on every icon button.
- Reflow at 320px width and 200% text (1.4.4, 1.4.10): at minimum state how each variation collapses (the brief's phone row is only a sketch).
- The prototype artifact itself was not audited against WCAG and uses its own colours. Do not treat it as a compliant reference.

Also review: the brief says "design light only". The Figma file has Light and Dark modes (Dark values are placeholders). That is consistent, so leave it.

## Open questions waiting on the user

From the brief, section 10. None answered.

1. Which real areas and subpages to use as content? Is Settings in the main navigation or a separate global menu?
2. Design system file or a new epic file? (Required by `CLAUDE.md` and `FIGMA-WORKFLOW-NOTES.md` §12. Recommended: a new file "Navigation exploration", with one page per variation, and any missing component built in the design system file first.)
3. Tabs: keep blue active state, or grayscale for secondary navigation?
4. Is a command palette in scope for the product, or only an exploration? Does engineering have a view on a Web Awesome component for it?
5. Location switching: one picker for the whole product, or per area?
6. Any phone or tablet requirement?
7. Is there a Jira story (BOPD) to link? Every PR needs one (`FIGMA-WORKFLOW-NOTES.md` §4).

## How to continue

1. Read `NAVIGATION-VARIATIONS-BUILD-BRIEF.md` in full, then the "Accessibility standard" section of `BOSS-Design-System-Project-Brief.md`.
2. Update the brief with the accessibility points above (small edit, ask the user to confirm first since it changes their file).
3. Ask the user the open questions, starting with 1, 2 and 3. Do not start Figma work before 2 is answered.
4. Check the age of `styleguideV2/Back Office.html` before editing `COMPONENT-STATUS.md` or comparing against the style guide. It was saved 2026-10-20, so it is stale (15 days old on 2026-11-04). Ask the user to re-save the pages first.
5. Then follow the brief's section 8 build order, with a checkpoint after each variation.
6. Library scope for any `search_design_system` call, per the brief: pass the two `includeLibraryKeys` and never call `get_libraries`.

**Model note:** one variation at a time is fine on Sonnet. Suggest Opus if variant or override problems keep breaking.

## Not done, and why

- No Figma file was read or written. Every design system fact in the brief comes from the docs in this folder, not a live read, so node IDs may have drifted.
- Not committed or pushed. The user did not ask.
- The existing three unpushed commits and the stale `overlay-subtle` items are in `SESSION-HANDOFF-2026-11-04.md`, not repeated here.
