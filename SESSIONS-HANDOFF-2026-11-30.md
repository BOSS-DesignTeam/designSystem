# Open sessions handoff, 2026-11-30 (re-swept 13:45 CST)

Read this first in a new chat, then `CLAUDE.md`. It lists **every session that still has something open**, across all of
Steve's folders. Empty sessions and finished ones are left out; the last section names them in one line each so you can see
they were checked.

**How this was compiled (2026-11-30, 13:40 to 13:50 CST)**
- **Session list:** live read, 86 sessions.
- **Session content:** the first and last user message and the last assistant message of every transcript under
  `~/.claude/projects/`, plus fuller reads of the Monday session sweep (this morning) and the Period close session.
- **Live checks:** `gh pr view` for 10650, 10587, 9792, 10448, 10147 and BossCheck 75, plus `git status`, `git log` and
  `git stash list` in both repos. Jira and Figma were **not** opened for this sweep. Every Figma or Jira claim below is
  what a session reported, and says so.
- This replaces the 13:14 version of this file, written by [Session artifact continuity](#local_c2a5a105-8f59-4a5b-98f3-3f5fb03b22b5).
  After 13:14, a session titled "read session handoff and populate sessions here" started five helper sessions
  (period-close, color-controls, radio-color, color-audit, check-delivery). They reported between 13:24 and 13:40, and their
  findings are folded in below. **Those six sessions do not appear in this app's session list** (lookup by id fails), so they
  probably ran in the other Claude instance. Their transcripts are in `~/.claude/projects/-Users-steve-mings-Documents-Claude-work-designSystem/`
  (`b6aed025`, `9f3bc49c`, `644019bd`, `ab53bc3e`, `c3e5fede`, `a0529cc8`).
- Transcript file dates are unreliable. Most were rewritten on 11-21 to 11-30 when the sessions were copied, so the dates
  below come from the session list.

## Live state (checked today)

| Item | State |
|---|---|
| orderly PR [10587](https://github.com/orderlyapp/orderly/pull/10587) (BOPD-3156, brand-blue checkbox, switch, radio) | **Merged** 18:33 UTC today, approved by Tom Horn. Two commits landed after that approval (the disabled-checkbox fade `6e1c01ca8dc` and the orange-role removal), and Tom has not reviewed them. Master run [46485574209](https://github.com/orderlyapp/orderly/actions/runs/46485574209) succeeded, and `deploy_qe1` passed (the color-controls helper read this). |
| orderly PR [10650](https://github.com/orderlyapp/orderly/pull/10650) (BOPD-3306, merge duplicate colour roles) | **Open**, review required, **no reviewer requested**. Per the color-audit helper: all checks green, all 5 review threads resolved, 114 files, and `origin/master` 53 commits ahead (no role-file changes there, but a merge was not run to confirm). |
| orderly checkout | On `steve/BOPD-3306-merge-duplicate-colour-roles`. Two stashes: `stash@{0}` (Overview edits from 11-09, branch BOPD-1568) and `stash@{1}` (Commissary doc edits). |
| designSystem repo | `main` is level with `origin/main` at `35906cc`. Modified: `.gitignore` (adds `figma_token`) and `BOPD-42-DECISIONS.md` (about 71 added lines, rounds 8 and 9 and the 11-30 library update). Untracked: `COLOR-USAGE-AUDIT-2026-11-24.md`, the three 11-04 handoffs, `NAVIGATION-VARIATIONS-BUILD-BRIEF.md` and this file. |
| `figma_token` | Still in the designSystem folder. Never print it. Steve should revoke it in Figma when the Check Delivery work is done. |
| Style guide snapshot `styleguideV2/Back Office.html` | Saved 2026-10-20, so it is **41 days old**. `CLAUDE.md` requires a weekly refresh before any comparison, audit or `COMPONENT-STATUS.md` edit, and Claude can't open qe1. This blocks the Phase 4 accessibility audit. |

`CHECK-DELIVERY-DECISIONS.md` is tracked and has no local changes.

## Needs Steve now (most to least urgent)

1. **Get a reviewer on PR 10650.** It can't merge without a person's approval, and nobody is requested. A direct message to
   Tom Horn works better than a PR comment. This needs Steve's hands, but a session can draft the message.
2. **Say yes (or no) to moving BOPD-3156 to Testing (QE).** The deploy is confirmed. Draft the comment citing run
   46485574209 and show it to Steve before posting. Asked in [Action item detection skill](#local_59dda2e5-7a9e-480d-b274-05c8e181c3d5),
   [Color tokens overlay options](#local_ba92357e-21fa-48ab-99b7-f9efd74880e9) and the color-controls helper.
3. **Tell Liz Cole and Tom Horn the disabled-control decision.** Checkbox, radio and switch all fade to 50% when disabled,
   in code (`checkbox.scss`, `components.md`) and in Figma (Checkbox set `447:306`, according to the sessions). Nobody has told
   them yet. Draft for Steve's approval.
4. **Accept the library update in the Check Delivery file.** Per the check-delivery helper, the library is already
   republished in blue but `2wehH21hyWfRqvMM1E3HvY` still uses the old orange Checkbox. The radio-color helper could not
   confirm the republish. Steve or a designer does this in Figma (Assets, Libraries, Update). Then re-read the file to confirm.
5. **Commit the two modified designSystem files** (`.gitignore` and `BOPD-42-DECISIONS.md`), by file name, on Steve's yes.
   Never add `figma_token`.
6. **Re-save the style guide snapshot** from qe1 `#/styleGuideV2/components`.

## Open sessions: design system and Figma

### Period close design comparison ([`local_de5af491…`](#local_de5af491-0dd0-4019-a0eb-3d53540fa59b), active today)
- **Files:** Designs file `EqTRvuzLa6XppX82bd613h` is the live one. Epic file `zbs8jTlxXJzIXwFhJE0G8b` is superseded and was never edited.
  Every round is logged in `BOPD-42-DECISIONS.md` (header still says "Updated 2026-11-19" though it has 11-24 and 11-30 entries).
- **Last work (11-30):** all 342 checkboxes and other stale components updated to the current library on all 12 pages, and the
  prototype badges brought in line with the 11-17 rules (round 9 sections `216:2506`, `216:8831`, `216:14438`). **Not committed.**
- **Waiting:** the period-close helper summarised the open list and is waiting for Steve to pick the next item. The list: green
  success text 3.07:1 fails AA (needs a darker `color/text/success` in the library); DS 0.1 table and radio gaps; P3 end date
  (03/31 vs 4-4-5 calendar); two interpreted answers from Tim Thornburgh (BOPD-2603); BackpostToGL and rollout questions; old App
  sidebar still on AP, GL, Sales and Reports; hand-built pagination footers; answered Figma comments not resolved;
  history-upload rejection not drawn; BOPD-1355 and BOPD-1363 not read in full; a disabled reversing-entry checkbox that conflicts
  with the no-disabled rule. The four 11-13 fixes (P3 date, clipped Reopen options, clipped badge, Sysco amount) were not re-verified.

### Check Delivery (Self-Print): Figma rebuild ([`local_f4e17d6a…`](#local_f4e17d6a-243e-4b8e-b3b8-01ba57d9fb8b), last active 11-23; side sessions `local_9ccf8d68…` and `local_a8a8f085…`)
- **File:** `2wehH21hyWfRqvMM1E3HvY`, Back Office folder. Decisions are logged in `CHECK-DELIVERY-DECISIONS.md` through 11-23.
- **Open, from the check-delivery helper's 13:40 report:**
  - Accept the Checkbox library update (see "Needs Steve" 4). Suggested first, since it changes every page.
  - Contrast fixes for Dropdown Select and Date Input borders (may fail WCAG 1.4.11).
  - **New:** Figma comment 2019559284 (23 Nov, unresolved) says CTAs follow the dialog rules, on the right. It sits on "Email:
    checks ready to print (payroll)", page 4, whose only button is left-aligned at x=56. The comment is not in the decisions file.
    The helper inferred this from the comment's position and did not confirm it. 11 unresolved top-level comments in total; most
    are covered by the 19 to 23 Nov decisions.
  - Dialog/drawer/page standard (BOPD-3043) is still marked draft in the Brief; Liz Cole's answer was not checked.
  - The "Shipped" link colour-only exception (Steve said "Leave as is") is still not logged. Ask whether to log it.
  - "Draft" Badges 19:1107 and 19:1113; page 7's two mini tables have empty rows; status badges overflow narrow columns;
    Radio Group is fixed at 3 options; blank "10 Untitled" page name.

### Colour work: BOPD-3156 controls, BOPD-3306 role merges, radio groups
One thread across several sessions: [Color tokens overlay options](#local_ba92357e-21fa-48ab-99b7-f9efd74880e9),
[Action item detection skill](#local_59dda2e5-7a9e-480d-b274-05c8e181c3d5) (despite its title),
[Radio, checkbox, switch components style guide](#local_7276ee7d-9cab-4c6a-9f4e-814b7caf6147),
[Design color tokens audit](#local_69fbfc21-667f-4042-a227-1b5de2a4c107),
[Accessible color treatment for radio groups](#local_98a0b0af-0048-4e2b-9aff-e4f86099a6ff), and the color-controls,
radio-color and color-audit helpers. Open beyond "Needs Steve" 1 to 3:
- **`tokens.json` drift:** still has the old values for `text-danger` (#fa1616, build #9a261c), `text-warning` (#fa9016, build
  #a85800) and `border-focus` (#49a4da, build #23408f). Updating it touches Figma-named tokens, so Liz reviews it.
- **`reportShell.component.scss`** uses two undefined roles. The audit's fix is `border-base` to `border-default` and
  `text-subtle` to `text-tertiary`. Check whether 10650 already covers it before opening anything.
- **Figma doc node `445:276`** still says disabled variants were "unchanged (exempt)". Needs rewording.
- **Deprecated Radio Button** is still orange in the library. Decide: recolour, or delete (deletion needs Steve's explicit yes).
  `color/bg/control/checked` and `color/border/control/checked` still alias orange and are marked DEPRECATED.
- **Checkbox Hover variants are back** (`5730:2`, `5730:5`, `5730:9`), but the Brief still says Hover was removed on 2026-09-08.
  Update the Brief. Who added them is unknown.
- **Tom's suggestion** to scope the rule as `wa-radio:where([appearance='default'])` in `bossRadioGroup.scss` got no reply.
- **BossCheck** failed on master runs after 10461, 10462 and 10535, and nobody read which step failed. BossCheck screen-compare
  itself is retired (Mason Voorhees, 2026-11-02), so do not raise baselines.
- `6e1c01ca8dc` carries a `Co-Authored-By` line against Steve's orderly no-attribution rule. It is merged; leave it.

### Design system work: component status ([`local_f66eebc5…`](#local_f66eebc5-d34f-44c8-aa6c-9e1c46083a1d), 11-04)
Open list is in `COMPONENT-STATUS-HANDOFF-2026-11-04.md`: snapshot refresh, the Accordion vs Details naming question, v2 doc
pages for Card, Toast, Drawer and Popover, untracked Web Awesome components, old-guide-only components, Button review items,
`manifest.json` missing about 11 components. The session's last question (commit and push the handoff?) was never answered.

### SaaS navigation variations ([`local_c5634f81…`](#local_c5634f81-de55-4470-aa2f-49681af0c95e), 11-04)
See `NAVIGATION-HANDOFF-2026-11-04.md`. The build brief needs the WCAG 2.1 AA points added (it is Steve's file, so ask first),
and all 7 open questions are unanswered. No Figma work. The prototype source lives only in the published
[artifact](https://claude.ai/artifact/JdNxyrhhCsLqGL6U1N885E).

### Bank Rec match review UI ([`local_07ad7b32…`](#local_07ad7b32-5946-47f8-9c4a-2be8f328b5bd), 10-27) and Drawer ([`local_9290b84f…`](#local_9290b84f-b103-4177-bff4-8b4b8a352770), 10-21)
- **BOPD-1617** options A, B and C on file `Pbi4YhnzTqhJyQ88qXMT5U`. Claude recommended B. Unanswered: which option to take
  further, whether to keep the added Unmatch action, and the undrawn states (All bank accounts, empty, loading, C's drawer).
- **BOPD-1600 dismissed drawer:** Restore only. Unanswered: trim the 1360px frame to fit, or cut to 820 so the list scrolls.

### Screenshot Figma design ([`local_6c653c23…`](#local_6c653c23-9278-4bdf-a9b4-1568e25f081c), 11-05)
"Find Matched Duplicates dialog" was created in Drafts. Claude can't move files. Steve drags it to the Back Office folder, or a
session rebuilds it there. Not checked whether it was moved.

### Smaller design leftovers (old sessions, each one unanswered question)
- **Mark "In Style Guide V2" pages dev ready** (`/clear` session, 10-08, `local_c3f15eeb…`): Steve does it in Figma; Claude offered
  to record it in `COMPONENT-STATUS.md` afterwards. Accordion `3929:75` and Dialog `934:423` sit outside sections.
- **Table Cell swap in the Period close epic file** (`/clear`, 10-19, `local_ae4c79ee…`): blocked on publishing Table Cell. The epic
  file is now superseded, so this is **probably moot**. Confirm before dropping.
- **Salesforce API Add Vendor frame** (`/clear`, OR-13245, file `o88lzESoUwa0HoCB6OF3Fb`): the Form's own Cancel and Save repeat the
  drawer's buttons. Asked whether to hide them.
- **OR-13058 Import Vendors comments** (`/clear`, `~/Documents`): blocked; Claude asked Steve to paste the comment text.
- **BOPD-328 transaction data card** (`local_d59a187b…`, 10-14): 5 height-saving options built. Claude picked 5. Asked which to take further.
- **OR-12186 Daily Sales handoff spec** ([Figma design alignment with OR-12514](#local_b92a3adf-8bb0-40ae-a41f-5defb81c5c08), 07-13):
  the spec exists only in chat. Asked where to save it. It lists 5 open design questions (canonical approve dialog, "Cnacel" typo, etc.).

## Open sessions: orderly code and release

- **[Figma Code Connect GitHub integration](#local_bfb1fded-adcf-4c0a-a4fe-34d21b20028a)** (today): BOPD-3103 and BOPD-3104 are in
  Testing (QE) on QE1 (QE2 untested). Open: Steve tells Mason Voorhees both are ready (Slack, Steve's hands), and BOPD-3104 has no
  assignee.
- **[Branch cleanup](#local_8f69fc99-97a4-4385-b7bb-755175342c31)** (11-25): OR-13711 waits on the "QA LoE (Actual)" value
  before QE2 Verified. Use the `repodoctor` skill for any cleanup.
- **[Navigation center alignment regression](#local_4a56371b-fa2c-4f1f-9e62-436060167555)** (11-11): decide on `stash@{0}` (apply to a
  fresh `--no-track` branch off updated master, or drop it). Still present today.
- **[Ingredients header standardization](#local_422c41d8-0e93-41a4-8c7e-bfe53846edd3)** (11-19): an old `ng serve` held port 4200
  (PID 78561) and Claude's own server on :4201 was left running; check and stop them. Red recipe BossCheck tests on master need their
  owner. Follow-up PR for the test findings from 10463 and 10464 (search BOPD first, needs Steve's yes).
  Header and accessibility state is in `orderly/HEADER-WORK-HANDOFF.md` and `orderly/ACCESSIBILITY-WORK-HANDOFF.md` (both stale in places).
- **Release checklist** ([MCP release checklist](#local_cb33c5f3-c562-4fbe-8587-6075bd803644) and its two siblings, 11-17): done, but
  BOPD-2856 and BOPD-2857 were still To Do with no fix version even though they were verified in release.
- **BOPD-2033** ([`local_cbcac58a…`](#local_cbcac58a-9e81-407d-a2ae-18621565dccb), 10-27): `boss-dropdown` keyboard fix was left
  uncommitted in worktree `orderly-BOPD-2033/`, which no longer exists. Whether the fix landed was not checked; consumer e2e tests,
  docs and the AC4 visual check were never done.
- **Local DB** (`/clear` session in `orderly/SiftOrder/.../liquibase`, 10-19): local DB was missing `billingProcessFailure`. Claude
  recommended `tools/shFiles/dev-dbrestore.sh` (wipes local data). Unanswered; may be moot now.

## Open sessions: other folders

- **[Back office usability audit](#local_b8d74888-dd6d-4efe-a44e-981ecad60fe9)** (11-04, two side sessions): handoff at
  `Claude work/USABILITY-AUDIT-HANDOFF.md` with report and three decks beside it. Tickets BOPD-1568 to 1581 overlap epics BOPD-2119
  and BOPD-1721. Screenshots and probe scripts are gone. Side session `local_a0493ab3…` removed the "Machine Review" section from
  `orderly/CLAUDE.local.md` and asked whether to put it back; unanswered.
- **[user touchpoints app](#local_60eef7d2-2372-43f5-aa16-537dc9b4c7e7)** (11-04): handoff at `Claude work/user touchpoints/HANDOFF.md`.
  Next: start the app and re-sync. Open decisions: update host, who gets the Pendo and FullStory keys, a FullStory key that can read
  sessions. **The Zendesk, Pendo and FullStory keys were pasted into chat; rotate them.** Also asked whether to read more of Activity Lens.
- **[Pendo guide duplication for Bank Rec Refresh](#local_9a9f281a-8d94-49ed-b405-ae2441c38c1e)** (11-04): nothing done (Pendo not
  connected). The handoff `HANDOFF-bank-rec-refresh-pendo-guide.md` is **in a temporary app folder** that is deleted with the session:
  `~/Library/Application Support/Claude/scratch-workspaces/.../scratch-2026-10-28-0de43c/`. Copy it out before archiving.
- **[Screen Connect messaging when disconnected](#local_1736ac46-d54c-41ba-8130-c433fd667fbf)** (11-02): ask IT whether they pushed
  ScreenConnect instance `nax27q` (installed 3:33 AM). Offer to run the MDM enrollment check.
- **[Productivity skill implementation](#local_8e6f3829-e599-494a-90e4-df02fcf9fc66)** (10-29): asked whether to run
  `/productivity:start`, which creates files in `Claude work/`. Unanswered.
- **[Session export tool](#local_dfee4290-2d72-40cf-95ab-882f16af02a0)** (today): built the porting artifact. Its advice still
  stands: keep the `~/Documents/Claude work` path the same on the new machine, move keys by hand, copy the Pendo note out first,
  push or copy unpushed work.
- Two old one-offs in `~/Documents` that may just be stale: a Redis checklist waiting for a target IP ("What PRs do I have
  outstanding", 09-25), and "assign the PRs to you?" in the 09-21 Commissary session.

## Left out (checked and finished, or empty)

- **Empty:** `local_ceeada93…`, `local_819afe10…`, `local_c7efbcf6…`, `local_6080db3f…`, `local_1c30f5ca…` and the other `/clear` rows with no request.
- **Finished:** Monday session sweep; Session artifact continuity; Keyboard navigation WCAG compliance (BOPD-1568 Pending Release,
  10448 merged); Figma documentation update (BOPD-3029 closed); BOPD-2286 (10147 merged); Commissary work (9792 merged); Chrome local
  environment window; Salesforce API vendor flows; Jira tickets dashboard; Back office roadmap display; Microsoft Office reset; Navigation
  variations prototypes (exploration, reverted on request); the Code Connect side sessions (BOPD-2998, DS 0.1 question); the Ingredients
  side session; the usability audit's agent side session; the "btw" Check Delivery side sessions (their leftovers are under Check Delivery);
  and the `/clear` sessions for BOPD-1113/1114, Form, Split View, Card, Spinner, Toast, Select/Combobox errors, BOSS Table, model choice,
  tokens/manifest, ledger/prep loaders (committed `7dfa42e`), BOPD-662, Stepper, Input padding and hug, md zip, WCAG baseline, loop GIF,
  Radio Group story (OR-13675), and the CI key fix for Priscilla.

## Facts a new chat will need

- **Figma:** design system `B5j3nfocmShiBwqwy9dNXg` (Back Office Design System 0.1). New files go in the Back Office folder, projectId
  273560869. Existing nodes may be edited; **never delete without Steve's explicit yes**; hide replaced layers instead. Load the
  `figma-use` skill before `use_figma`; one page switch per call. New revisions go in a dated section to the right, with a yellow note.
  Link the exact node, file or ticket in every question.
- **Jira:** `diningalliance.atlassian.net`, project BOPD. Epics: BOPD-826 (design system), BOPD-42 (Period close), BOPD-1721 (headers),
  BOPD-2119 (accessibility). Steve's accountId `712020:2e27cda6-9e3d-47e7-afb1-04af67fde8cd`. Search before creating; assign new tickets
  to Steve. Transitions: Code Review 41, Testing (QE) 51, Done 31. A Testing (QE) comment cites the deploy run id. Mentions need
  `contentFormat: "html"`. Show Steve any comment before posting.
- **People:** Liz Cole (design system reviewer), Tom Horn (`thorn91`, code reviewer), Mason Voorhees (QE), Tim Thornburgh and James
  (Period close spec), Hung Nguyen Huu (Tabs, BOPD-1075).
- **Rules:** WCAG 2.1 AA for everything new; always build with DS 0.1 components, variables and styles (tables use BOSS Flexible
  Table); no disabled buttons (hide, or explain on click); say how each finding was verified and scope every count.
- **orderly rules:** branch with `git checkout -b <name> --no-track origin/master`; never `git add -A`; no em dashes in anything posted;
  **no attribution lines** in orderly commits, PR bodies or replies; `machine-review-merge` only on Steve's yes; Steve signs in to the
  local build; after a merge, report the master run id.
- **designSystem commits** end with the `Co-Authored-By` trailer the current session's attribution reminder gives.
- **Model:** Sonnet by default; Opus for file-wide audits or repeated variant/override failures.
- `gh` is logged in as BOSS-DesignTeam.

## Suggested order for the next chat

1. Draft the Tom message for a review of 10650 (recommended first: it is the only thing between that PR and a merge).
2. Ask about BOPD-3156 to Testing (QE), then draft the Liz and Tom note on the disabled fade.
3. Have Steve accept the library update in Check Delivery, then re-read the file.
4. Commit `.gitignore` and `BOPD-42-DECISIONS.md` on Steve's yes.
5. Ask for the style guide re-save.
6. Work down the Period close and Check Delivery open lists, then the older leftovers.
