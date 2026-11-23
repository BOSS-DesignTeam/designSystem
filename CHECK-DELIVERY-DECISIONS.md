# Check Delivery (Self-Print): decisions

Figma file `2wehH21hyWfRqvMM1E3HvY` "Check Delivery (Self-Print)", Back Office folder. Decisions from Figma
comments and review, newest first.

## 2026-11-23

**We Print & Deliver is always the first delivery card (comment 2016488600).** Every delivery choice already had
it first except the two re-print dialogs, 4:1754 (page 1) and its prototype copy 234:3767 (page 10). Their cards
are now reordered. Each card keeps its own selection state, and the cards have no prototype links.

**Radios: Radio Group, side by side (comments 2016489470 and 2019340964): blocked on a library publish.**
- Steve's call: side-by-side radio buttons everywhere for consistency.
- To change:
  - The hand-built "Carrier/USPS standard mail" and "Carrier/FedEx" picker, in 9 frames: page 2 (2:216,
    223:240), page 3 (8:293), page 5 (8:645) and page 10 (234:7736, 234:7767, 234:8690, 234:8760).
  - The stacked FedEx shipping speed (3 basic Radio instances, orange), in 4 frames: page 2 (2:126, 223:240)
    and page 10 (234:7657, 234:7767).
- Blocker (checked by importing both keys in this file):
  - The published library still has the old Radio: 4 variants, orange, no Appearance axis.
  - Radio Group's button items in the published version are still the deprecated Radio Button.
  - The 2026-11-23 brand blue changes in the design system file are not published. If we swap now, the radios
    render orange, and the update that follows replaces Radio Button with Radio, whose label property has a
    different name. That would drop every label override.
- Next: Steve publishes Radio and Radio Group from Back Office Design System 0.1 and accepts the update in this
  file, then the 13 frames are swapped.
- Also noted: the re-print dialogs pick FedEx speed from a dropdown ("FedEx 2Day – $18.00"), not radios.

## 2026-11-19

**Print dialog shows a summary, not a preview (option 5A, comment 2016251618).** The modal couldn't show every
check. The print dialog now shows a summary (checks, check numbers, total, pages), the "Before you print" steps and
the Positive Pay callout. Print opens the browser's own print window, which previews every page.
- Applied to all 12 print dialog frames: page 1 (4:1034, 84:3919, 220:7813, 220:8157), page 6 (9:493, 85:2206),
  page 10 (234:1722, 234:2171, 234:2938, 234:3344, 234:9709, 234:9897). The old PDF preview layers are hidden,
  not deleted.
- Step 2 now reads "In your browser's print window, set scale to 100%…".
- No preview means nothing to load, so every Print trigger now opens the dialog directly: 22 links on page 10,
  9 on page 1 and 3 on page 6. The six "loading preview" frames (84:3919, 220:7813, 85:2206, 234:1722,
  234:2938, 234:9709) are no longer reached; they are renamed "UNUSED, delete: …" for Steve to delete.
- The five Self-Print re-print dialogs (85:7322, 173:15431, 173:15715, 234:4111, 234:4395) got the same
  "Print opens your browser's print window…" line.
- Dev note: open the browser print window straight from the Print click (hidden iframe plus `print()`, or a new
  tab opened in the click handler). Browsers block a tab opened after an async wait. If generating the PDF takes
  time, show the loading state on the Print button.
- The AP summary (4 checks, #40305 – #40308, $2,755.70) is mock data; View Details lists 40308 twice.

**Whole-row click opens details (item 4, comment 2016249076): parked.** Needs more process before a decision.
Options on the table:
- A. Match AP: a row opens a "Run details" drawer (check list, selection, Print/Re-print, shipping details or
  print history); the chevron column goes.
- B. A row click expands the row.
- C. Both (not recommended: two actions a few pixels apart).
Questions to answer first: do people need to scan the checks of several runs at once without opening anything,
and does Payroll need print history? Today a Self-Print row on the prototype opens the FedEx shipping drawer.

**Dialog or drawer (item 6, comment 2016251142).** No written standard existed. Draft written into
BOSS-Design-System-Project-Brief.md, "Dialog, drawer or page", and sent to Liz Cole for review in BOPD-3043.
Confirm check payments stays a dialog under the draft.
