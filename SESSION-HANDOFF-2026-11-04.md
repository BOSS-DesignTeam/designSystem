# Session handoff, 2026-11-04

Read this first in a new chat, then `CLAUDE.md`. It records where the work stands after the overlay-token
and WCAG sessions. Everything below was checked on 2026-10-28 to 2026-11-04 unless it says otherwise.

## Repo state

- Branch `main`. Last commit `64f3efc` "Docs: WCAG 2.1 AA is the accessibility standard for all new work".
- **3 commits are not pushed** (`608f236`, `bd06016`, `64f3efc`). Nothing has been pushed. The remote's
  default branch for the RestaurantUI repo is `master`, not `main`; check this repo's own remote before pushing.
- Two untracked files pre-date these sessions and were never committed, so leave them out of unrelated
  commits: `BOPD-42-DECISIONS.md`, `NAVIGATION-VARIATIONS-BUILD-BRIEF.md`.
- Working tree is otherwise clean.

## What was done

### 1. Overlay colour tokens (BOPD-2134, Done)

- `tokens.json` has three hand-added entries after `boss-color-bg-tooltip` (81 colour tokens in total):
  - `boss-color-bg-overlay-default` = `rgba(0, 0, 0, 0.5)`, the modal scrim. Confirmed in `_roles.scss` on
    RestaurantUI `master` (checked 2026-10-28).
  - `boss-color-bg-overlay-loading` = `rgba(255, 255, 255, 0.6)`, the loading veil. Confirmed on `master`.
  - `boss-color-bg-overlay-subtle` = `rgba(0, 0, 0, 0.2)`, the dim behind the assistant walkthrough.
    **Not verified in code.** Mason Voorhees says it is on his branch, but it is not on `master` or on
    `VoorheesM/BOPD-2001-assistant-review-follow-ups`.
- Figma file `B5j3nfocmShiBwqwy9dNXg`:
  - New primitive `alpha/black-20` (`VariableID:5549:2`), black at 0.2, scopes `[]`, WEB syntax
    `rgba($brand-black, 0.2)`.
  - New semantic `color/bg/overlay/subtle` (`VariableID:5549:3`) aliasing `alpha/black-20` in Light and Dark,
    WEB syntax `var(--boss-color-bg-overlay-subtle)`.
  - Counts after the change: 61 Primitives, 92 Color (read back live 2026-10-28).
- The Project Brief was updated to match (variable counts, overlay table row, alpha primitive list).
- Jira BOPD-2134: Steve's comment to Tom Horn and Mason (1108824), Mason's reply (1109004), Steve's reply
  confirming the Figma variable (1109019).

### 2. WCAG 2.1 AA standard (commit `64f3efc`)

- New rule: everything designed or built from 2026-10-29 must meet WCAG 2.1 Level AA, in Figma and in code.
- Where it lives:
  - `CLAUDE.md`, "Accessibility standard: WCAG 2.1 AA" (short rule, read every session).
  - `BOSS-Design-System-Project-Brief.md`, new "Accessibility standard" section (checklist by success
    criterion) plus workflow rule 7.
  - `BOSS_PD.md` accessibility bullet, `FIGMA-WORKFLOW-NOTES.md` §6 (done-audit), `COMPONENT-STATUS.md`
    (Complete only if it meets the standard).
- Components built before 2026-10-29 are **not audited** yet. That is the Phase 4 accessibility audit, still
  pending.
- Known gap: `boss-color-border-focus` is below the 3:1 non-text contrast floor on white (`tokens.json`
  records it as 2.6:1). It is kept exact from the code source, so fixing it is a code change for the dev team.

## Open items

1. **BOPD-2134 description is stale.** It still says overlay-subtle is not in Figma and calls the first two
   tokens Figma-only. Edit it if wanted.
2. **`overlay-subtle` usage text in `tokens.json` is stale.** It says it "needs an `alpha/black-20`
   primitive", which now exists in Figma. Reword it.
3. **Waiting on Mason** to confirm `overlay-subtle` is black at 20% and which branch it is on. Check the
   BOPD-2134 comments for a reply before relying on the value.
4. **Next RestaurantUI token export:** once it includes the overlay roles, drop the hand-added entries
   (marked with the "FIGMA-ONLY" convention in `usage`) from `tokens.json`.
5. **Style guide snapshot is stale.** `styleguideV2/Back Office.html` was saved 2026-10-20 (15 days old on
   2026-11-04). `CLAUDE.md` requires a refresh at least weekly before any comparison, audit or
   `COMPONENT-STATUS.md` edit. Ask the user to re-save the pages first (Claude cannot open qe1 or qe2).
6. **Push** the 3 local commits when the user says so.
7. **Phase 4 accessibility audit** of existing components against WCAG 2.1 AA (large, file-wide; suits Opus).

## Reference facts for the next chat

- Figma file key `B5j3nfocmShiBwqwy9dNXg`. Variable collections: Primitives (`VariableCollectionId:1:2`, one
  mode) and Color (`VariableCollectionId:2:2`, modes Light and Dark).
- Token naming: Figma `color/bg/overlay/subtle` maps to code `--boss-color-bg-overlay-subtle`.
- Jira: site `diningalliance.atlassian.net`, cloudId `5ab67c95-bdac-4466-931d-f5aa3c8f435b`, project BOPD.
  Mentions in comments need `contentFormat: "html"` with
  `<span data-type="mention" data-user-id="ID">@Name</span>`; markdown mentions are escaped and notify nobody.
- Mason Voorhees and Tom Horn are the two people tagged on BOPD-2134.
- `gh` is logged in as BOSS-DesignTeam.
- Z-index tiers: toast 10201, dialog 10101, drawer 10001 (the scrim belongs at dialog level).
- Commits carry the trailer `Co-Authored-By: Claude Sonnet 5.5 <noreply@anthropic.com>`.
