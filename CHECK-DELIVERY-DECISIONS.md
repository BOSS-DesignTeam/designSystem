# Check Delivery (Self-Print): decisions

Figma file `2wehH21hyWfRqvMM1E3HvY` "Check Delivery (Self-Print)", Back Office folder. Decisions from Figma
comments and review, newest first.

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
