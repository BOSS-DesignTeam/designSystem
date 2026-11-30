# Component status and style guide comparison: handoff, 2026-11-04

Read this first in a new chat about the component audit, then `COMPONENT-STATUS.md` (the sync audit at the top), then
`CLAUDE.md`. Two other handoffs exist and cover different work: `SESSION-HANDOFF-2026-11-04.md` (overlay tokens and the
WCAG 2.1 AA rule) and `NAVIGATION-HANDOFF-2026-11-04.md` (navigation research and build brief).

**Status in one line:** the audit was finished and pushed on 2026-10-22 (last commit of this work: `a9dbf4a`); nothing has
been done on it since. The style guide snapshot is now stale, and several decisions are waiting on the user.

## Do these first in a new chat

1. **The style guide snapshot is 15 days old.** `styleguideV2/Back Office.html` was saved 2026-10-20 from qe1.
   `CLAUDE.md` requires a refresh at least weekly. Say so, and ask the user to re-save from qe1
   `#/styleGuideV2/components` ("Save Page As, Webpage Complete") into `styleguideV2/`. Claude cannot open qe1 or qe2:
   both browsers are blocked by org policy. After the refresh: re-read the sidebar, re-run the comparison, update the sync
   audit in `COMPONENT-STATUS.md` and the gap report, then commit the folder.
2. **Raise the Accordion / Details naming question** (the user asked for this reminder when status is next updated). Web
   Awesome has `wa-details` (one collapsible item, since 2.0) and `wa-accordion` + `wa-accordion-item` (a grouped set with
   multiple / single / single-collapsible modes, heading levels and expand-all, since 3.8). The Figma "Accordion" page
   (`1142:2`, 12 variants) and v2 Details are both the single `wa-details`. Ask: (a) rename the Figma Accordion page and
   component set to Details, and (b) does the product need grouped accordions? Also saved in Claude's memory.

## What exists

| Item | Where |
|---|---|
| Sync audit (sections A to H), the to-do list | `COMPONENT-STATUS.md`, top of the file |
| Gap report, recompiled 2026-10-20 from qe1 | `COMPONENT-GAP-REPORT-2026-10-19.md` (the filename keeps its first date so links still work) |
| Saved style guide v2 | `styleguideV2/` (qe1 `Back Office.html` is the main source; `components/` holds two qe2 pages) |
| Weekly refresh rule | `CLAUDE.md`, "Style guide v2 snapshot" |

## How the comparison was made (to repeat it)

- **Style guide v2:** read the sidebar anchors (`#/styleGuideV2/...` links, with the status and tier labels) out of the
  saved HTML. qe1 had 24 components plus the Popup utility on 2026-10-20: Badge, Breadcrumb, Button, Callout, Checkbox,
  Combobox, Copy Button, Details, Divider, Dropdown, Input, Radio, Report Tree, Split Button, Select, Spinner, Switch,
  Tabs, Tag, Textarea, Toggle, Tooltip, Tree, Dialog.
- **Web Awesome:** fetch `https://webawesome.com/docs/components/` and read the component links.
- **Figma 0.1** (`B5j3nfocmShiBwqwy9dNXg`): list page names with `use_figma` (read-only); open a page only to read its
  component sets. Contents of most pages were not opened.
- **Old Figma library** (`wdwwm6VbBU89GFViEvcfkY`): page names for all pages, component names for 5 pages only.
- **Old style guide v1 and the Web Awesome registrations:** from the orderly master snapshot of 2026-10-02 in
  `~/Downloads/orderly-master-3657a07ecec-groups/` (RestaurantUI source). It is old; replace it if a newer export exists.
- Say how every finding was verified and scope every count (`CLAUDE.md`, "Reporting findings").

## Decisions made (do not reopen)

- **qe1 is staging, closest to production; qe2 is testing.** Their style guides differ on purpose (Tabs only on qe1,
  Document Viewer and Document Strip only on qe2). No investigation. 2026-10-21.
- **Copy Button and Report Tree need no Figma design.** 2026-10-21.
- **No Neutral + Outlined variant for Button or Icon Button.** Brand + Outlined is visually the same, so code `default`,
  `neutral` and no-variant calls map to it. 2026-10-20.
- **The gap between code names and Figma names is by design.** Dev wraps Web Awesome in Angular components
  (`orderly-button` wraps `wa-button`, `boss-*` wrap `wa-*`). Only differences inside a wrapper's own API are action items.
- **Document Viewer and Document Strip:** a Figma first pass was built and then deleted by the user; Jira story BOPD-1566
  is archived (2026-10-20). They exist only on qe2. If they reach qe1, restart as a new story.

## Done

- Figma page moves (2026-10-21): "Toast (Steve)" moved above the Archive divider; "Tabs (Steve)" moved into "In Style
  Guide V2" (name unchanged); "Datepicker (Priscilla)" renamed `[Archived]`. Nothing deleted.
- Switch, Tooltip, Dialog, Spinner and Tabs moved to Complete in the status file.
- Button review written up (section G of `COMPONENT-STATUS.md`).

## Open items, in order

1. Refresh the snapshot, then re-run (see above).
2. Accordion / Details (see above).
3. **v2 doc pages for components designed in Figma but missing in v2**: Card, Toast, Drawer, Popover first (their Web Awesome
   tags are already registered in code). Dev work; needs a ticket or handoff. The Drawer page exists on disk but is not
   in the nav.
4. **Untracked Web Awesome components:** decide which the product needs: grouped Accordion, Avatar, Carousel, Scroller,
   Pagination, Stepper, Slider, Rating. Button Group and Progress Ring are on the backlog but last.
5. **Old-guide-only custom components:** header-info, list-item, page-content, action-select, button-group, the multi-unit
   selectors, toast-action-bar. Decide migrate, replace or retire.
6. **Old Figma library chrome with no home in 0.1:** Navigation (the largest), Page Header and Top Bar, Menu, Audit/History
   Log, Financial Reporting Card, Multi Unit Selector, List, Price Range Picker, Password Input. The navigation work is in
   `NAVIGATION-HANDOFF-2026-11-04.md`. Also: only 5 of the old library's pages had their components read, so the list may
   be incomplete.
7. **Button review items still open** (section G): check how Danger renders in the running app (Figma draws accent, the
   wrapper may render filled); button label type (Figma raw 12/16/20px with no text style vs one code token, 14px);
   Warning and Success variants (8 and 2 calls, no Figma counterpart); pill, circle, caret, custom width; unused legacy
   text styles. Dev: finish the OR-11958 sweep (427 of 606 `orderly-button` calls use legacy `primary` / `text` /
   `default`), fix the one `variant="secondary"`, replace 37 raw `sl-button`.
8. **Housekeeping:** `manifest.json` lists 14 components and is missing about 11; no dev ticket found for Tabs; Jira
   statuses of the older tickets (OR-13001, OR-13002, OR-13003, BOPD-836) were not rechecked; qe1 vs prod not checked.
9. **Accessibility:** from 2026-10-29 all new work must meet WCAG 2.1 AA, and "Complete" in the status file now means it
   meets the standard. Components marked Complete before that date are not audited (Phase 4; see
   `SESSION-HANDOFF-2026-11-04.md`). That audit is file-wide and suits Opus.

## Repo state (2026-11-04)

- Branch `main`. This work is pushed through `a9dbf4a`. Three later commits from other sessions (`608f236`, `bd06016`,
  `64f3efc`: overlay tokens and WCAG) are local and **not pushed**; push only when the user says so.
- Untracked, leave out of unrelated commits: `BOPD-42-DECISIONS.md` (the user said to leave it out of everything),
  `NAVIGATION-VARIATIONS-BUILD-BRIEF.md`, `NAVIGATION-HANDOFF-2026-11-04.md`, `SESSION-HANDOFF-2026-11-04.md`, and this file.
- Commits carry the trailer `Co-Authored-By: Claude Sonnet 5.5 <noreply@anthropic.com>`.

## Tools and gotchas

- **Figma:** file key `B5j3nfocmShiBwqwy9dNXg`. Load the `figma-use` skill before `use_figma`; read-only calls need no
  other skill; switch pages at most once per call. Never delete existing nodes without explicit confirmation. Component
  sets and IDs used: Button `3941:32`, Icon Button `5182:343`, Tabs page `3900:2`, Accordion page `1142:2`.
- **Jira:** site `diningalliance.atlassian.net`, cloudId `5ab67c95-bdac-4466-931d-f5aa3c8f435b`, project BOPD, epic
  BOPD-826. Story conventions are in `FIGMA-WORKFLOW-NOTES.md` section 5. The connector cannot delete an issue; it can
  move one to Archived (transition id 2).
- **Blocked:** qe1 and qe2 cannot be opened in either browser. The auto-mode permission checker once blocked `git add
  styleguideV2` (saved logged-in pages going to GitHub); the user ran the command themselves with the `!` prefix. A scan
  found no tokens or personal data in those pages.
- **Mistakes to avoid:** a Figma component's variant options list can include combinations that do not exist (Icon Button
  Neutral is Plain only), so read the actual variants. The Dialog ID in the brief (`934:427`) no longer resolves; Dialog
  is `934:423`. Figma `spacing/4` is 16px, not 4px, so look variables up by value. In zsh, `echo =====` fails; quote it.
