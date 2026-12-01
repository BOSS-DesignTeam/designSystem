## Handoff Spec: Daily Sales Entry — Approve / Draft / Un-Approve Flow
*(Figma: OR-12186 "Show Pending Sales – Post Approved Daily Entries", section `07/10/2026`, node `17545:10644`)*

### Overview
This is the **$ Sales** module's daily entry screen where a user balances a day's sales (bank deposit, tips, house bank reimbursement), reviews auto-polled POS revenue lines by GL code, and moves the day through a lifecycle: **Draft → Approved → (optionally) Un-approved**. A **Weekly** rollup view aggregates all 7 days with the same Approve/Draft actions. Approving locks the day (and reverses GL entries if later edited), which is why the flow gates edits behind confirmation dialogs with different copy depending on user role and data completeness.

### Layout
Standard app shell: 48px icon rail (Operations Navigation) + 32px top bar + content area. Content area is a fixed 1280×832 canvas (no responsive breakpoints observed in this section — flag with design if mobile/tablet behavior is in scope). Day-of-week tabs (Mon–Sun + "Review Week") sit above two side-by-side cards ("Balance the Day" inputs + Over/Short summary with CTAs), followed by a "Day Breakdown" table grouped by revenue line.

### Design Tokens Used
| Token | Value | Usage |
|-------|-------|-------|
| `brand-darker-blue` | `#23408F` | Primary button fill, links ("Refresh Custom Date Range", "Repoll Daily Sales") |
| `brand-orange` | `#FA9016` | Draft-state tab icon/underline |
| `brand-light-orange` | `#FEE9D0` | Draft badge background |
| `brand-green` | `#688F16` | Approved-state checkmark accent (verify exact shade with design — not 100% confirmed from token dump) |
| `brand-dark-grey` (Border Grey) | `#D3D8E0` | Input borders, table dividers |
| `brand-darker-grey` (Text Grey) | `#5F6272` | Secondary/label text |
| `brand-lightest-blue` (Background) | `#F8F8FA` | Table header row background |
| `brand-black` | `#060D21` | Primary body text |
| Radius — buttons | `4px` (`--Spacing/x-small`) | All buttons, dialog action buttons |
| Radius — cards/dialogs | `8px` | Cards, dialog container |
| Spacing — button padding | `8px` vert / `24px` horiz (`--spacing/small`, `--spacing/large`) | Button internal padding |
| Gap | `4px` / `8px` (most common) | Icon-to-label gaps, form field gaps |
| Typography `h3` | Roboto Medium 20px/100%, tracking 0.15 | Dialog titles |
| Typography `Body 1` | Roboto Regular 16px/100%, tracking 0.5 | Dialog body copy |
| Typography `Small Button` | Roboto Regular 12px/100%, tracking 1.25 | Button labels |
| Effect `Dialog Dropshadow` | `0px 4px 6-12px rgba(0,0,0,0.16-0.25)` | Dialog elevation |

### Components
| Component | Variant | Notes |
|-----------|---------|-------|
| Button | Primary (filled `#23408F`) / Secondary (outline, blue text) / Disabled (light-blue fill, no interaction) | Used for Approve, Save as Draft, Un-approve, dialog actions |
| Date Range Picker | Default | Top-level date filter + inline "Monday 00/00" stepper on Weekly view |
| Day tab | Default / Draft (orange pencil icon) / Approved (green check) | Status communicated via tab icon, not just the card |
| Data table (row cell types) | Grid Cell, header cell types, column header | Day Breakdown / Week Overview tables; supports expand/collapse per revenue-line group |
| Row checkbox | Only present in **Approved** state | Purpose not fully specified in this section — see Open Questions |
| Dialog | dialog-header / dialog-body / dialog-footer, Button Group | Documented at https://shoelace.style/components/dialog per Figma component notes |

### States and Interactions

| Screen state | Trigger | CTA(s) shown | Behavior |
|---|---|---|---|
| **Empty / needs input** | Day not yet balanced, $0 everywhere | `Approve` (disabled), `Save as Draft` (disabled) | Both CTAs disabled until at least one value is entered. "Beer" row shows a persistent **Missing GL ⚠** warning (inline, non-blocking). |
| **Editable, unsaved** | Values entered | `Approve` (enabled, primary blue), `Save as Draft` (enabled, secondary) | Both actions available once data is entered — a user with approve rights can skip drafting and approve directly. |
| **Saved as Draft** | User clicks "Save as Draft" | `Approve` (enabled), `Save as Draft` (disabled — nothing new to save) | Toast: **"Saved as Draft"** (green check, dismissible ✕, top-right, auto-dismiss timing TBD — confirm with design). Day tab switches to orange pencil/draft icon. |
| **Approved** | User confirms "Approve" dialog | `Un-approve` (only CTA, outline button) | Card header shows **"Approved on {timestamp}"**. Day tab switches to green check. Row-level checkboxes appear on the table (see Open Questions). `Approve`/`Save as Draft` are removed entirely, not just disabled. |
| **Post-unapprove ("back to the beginning")** | User confirms "Un-approve" dialog | Same as **Editable/Draft** state | Returns to the draft-editable appearance (orange tab icon, Approve enabled, Save as Draft disabled) — functionally loops back to the pre-approval state. |
| **Weekly rollup** | "Review Week" tab | `Approve Week`, `Save Week as Draft` | Same pattern as daily, applied to a 7-day matrix. Includes day-by-day stepper ("◂ Monday 00/00 ▸") for the input card, "Cash Paid Out" and "Repoll Weekly Sales" actions, and a collapsible "Other Sales" section below Total Sales. |

### Dialogs (8 total — confirm canonical set with design, see Open Questions)

| Dialog | Title | Body copy | Buttons |
|---|---|---|---|
| Approve w/o polling (v1) | "Are you sure you want to approve?" | "Confirm that you want to approve even though the data hasn't been polled.\n\nBy approving this day you agree that all values are accurate and final." | Cancel · Approve |
| Approve w/o polling (v2) | "Are you sure you want to approve?" | *(identical copy to v1)* | **No, Cancel** · **Yes, Approve** — button labels differ from v1 |
| Approve w/o polling (v3) | "Mark day approved?" | "By approving this day you agree that all values are accurate and final.\n\nIf you're unsure cancel and save the day as a draft until you're ready." | Cancel · Approve |
| BOSS Un-approve | "Are you sure you want to un-approve?" | "Are you sure you want to edit an approved day?\n\nBy editing an approved day, all entries in the General Ledger will be reversed." | Cancel · Un-Approve |
| Not BOSS accounting | "Are you sure you want to un-approve?" | "Are you sure you want to edit an approved day?" *(no GL-reversal warning — shorter copy for this role)* | **"Cnacel"** *(typo — should be "Cancel")* · Un-Approve |
| Override | "Override POS Value" | "These values have been pulled directly from the POS. Please carefully review your entries.\n\nPolling will override your manual entry." | Cancel · Override |
| Mark week approved | "Mark week approved?" | "By approving this week you agree that all values are accurate and final.\n\nIf you're unsure cancel and save the day as a draft until you're ready." *(copy says "day" — should probably say "week")* | Cancel · Approve |
| Approve with missing data | "Approve with missing data" | "There are one or more fields missing data in this week.\n\nIf all fields are correct click \"Approve\" to clear the warning.\n\nReview all fields to ensure proper tax remittance." | Cancel · Approve |

### Edge Cases
- **Missing GL mapping** (e.g., "Beer" row): shown as a persistent inline warning icon + "Missing GL" label; does not block Save/Approve at the daily level, but triggers the "Approve with missing data" confirmation at the **weekly** level. Confirm whether daily approve should have an equivalent gate.
- **Un-approving an approved day**: copy — and therefore the compliance warning about GL reversal — differs by role (BOSS vs. not-BOSS). Confirm this is intentional and not a missed copy sync.
- **Re-polling after manual edits**: "Override POS Value" dialog warns that repolling will overwrite manual entries — applies to both "Repoll Daily Sales" and "Repoll Weekly Sales" actions.
- **Zero/empty state**: all currency fields render as `$0.00` / `000.00` placeholders; both primary CTAs stay disabled until input exists.

### Accessibility Notes
- Toast ("Saved as Draft") includes a dismiss (✕) control — confirm it's keyboard-reachable and auto-dismiss (if any) doesn't remove it before it's been announced to screen readers.
- Day-of-week tabs carry status via icon only (checkmark/pencil) — needs a text-equivalent (`aria-label` or visually-hidden text) for non-visual status, not just color/icon.
- Dialog header "CLOSE" icon button needs an accessible name (currently only a Font Awesome glyph in the design).
- Disabled buttons (Approve/Save as Draft in empty state) should be `aria-disabled` with a reason exposed (e.g., via tooltip or helper text) rather than silently non-interactive.

### Open Questions for Design/PM
1. Three near-duplicate "Approve without polling" dialogs exist for the daily flow with slightly different copy/button labels (v1 "No, Cancel/Yes, Approve" vs v2/v3 "Cancel/Approve"). Which is canonical?
2. What do the row-level checkboxes that appear only in the **Approved** state do? No corresponding action button is visible in this section.
3. "Not BOSS accounting" un-approve dialog omits the GL-reversal warning that the "BOSS" version includes — intentional simplification for that role, or a gap?
4. Typo: "Cnacel" button label in the Not-BOSS un-approve dialog.
5. "Mark week approved?" dialog copy says "...save **the day** as a draft..." — likely should read "week."
