# Check Delivery (Self-Print): decisions

Figma file `2wehH21hyWfRqvMM1E3HvY` "Check Delivery (Self-Print)", Back Office folder. Decisions from Figma
comments and review, newest first.

## 2026-12-01

**Checkboxes are brand blue (library update accepted).** Steve accepted the Checkbox library update on
2026-11-30. Live read: every Checkbox instance is the remote library set; checked boxes fill #23408f with a white
icon. Counts: page 1 74 (22 checked), page 6 12 (2 checked), page 10 55 (11 checked); pages 2, 3 and 5 have none.

**Form control borders now pass WCAG 1.4.11.** The library Input and Single Select use `color/border/default`
(#d3d8e0, 1.43:1 on white), and the nav location Dropdown Select uses `Color/Border/primary` (#d7d8dc). Most
instances here had been overridden to the local `color/border/input (proposed)` (#858b97, 3.4:1), but 5 on page 3
(frames 8:47, 8:186, 8:293) and all 28 nav Dropdown Selects still failed. Every resting border of Input, Single
Select, Dropdown Select, Date Input and Textarea is now bound to the library `color/border/control` (gray/55
#737380, 4.67:1), the same token Checkbox and Radio use: 222 stroke layers (page 1 85, page 2 18, page 3 17,
page 5 1, page 6 18, page 10 83; read back). No focus or error strokes were touched. The local proposed variable
is now unused and was not deleted. Screenshot of 8:293 checked.
- **Library follow-up (Liz):** the DS 0.1 Input, Single Select, Textarea, Date Input and Back Office Navigation's
  Dropdown Select should bind `color/border/control` in the main components, so files don't need overrides. Code
  has no `border-control` role yet (BOPD-3156).

**Email CTA is on the right (comment 2019559284).** Steve's comment, pinned to the payroll email 8:389 on page 4
(confirmed live), says CTAs follow the dialog rule, primary on the right. "View and print checks" in 8:389 and in
the AP email 27:1482 now sits in a full-width "CTA row" (353:28661, 353:28662) aligned right. Screenshot checked.

**"Shipped" links are colour-only: recorded exception (WCAG 1.4.1).** In the Shipping and Checks tables the
"Shipped" status is a blue link with no underline. Steve said "Leave as is" (2026-11). Recorded here as a known
exception; underline it or add the tracking icon if it ships.

**Radio Group supports 3 options only: DS gap, logged.** The 2-option carrier group works by hiding Option 3
(see 2026-11-23). The library group should support 2 to 8 options.

**Closed without change:**
- "10 Untitled" page: now named "10 Prototype (one flow)" (live read).
- Page 7 mini tables (44:2601, 44:2929): every row has content (live read and screenshot).
- Status badge overflow: table statuses became text on 2026-11-11; pages 1, 6 and 10 have no Badge in a table
  cell (live read).
- BOPD-3043 (dialog, drawer or page): still To Do, assigned to Liz Cole, no comments since 2026-11-19 (Jira read).
  The Brief's rule stays a draft.

**"Draft" stays a Badge in the drawer header (Steve).** The two Badges on page 5 (19:1107 Pay options menu,
19:1113 Schedule Run dialog) sit next to the "Payment Run" drawer title, as on today's AP screen. They stay
badges. The 2026-11-11 switch to plain text covered table cells and View Details chips, not drawer headers.

## 2026-11-23

**Row Print and Re-print buttons are Plain on page 1 (Steve).** In all 16 "Runs table" instances on page 1
(starting from 41:1244), 80 row buttons (32 Print, 48 Re-print) switched from Appearance=outlined to plain.
Label, icon, width (102px) and prototype links are unchanged (read back). Buttons in dialogs and drawers were not
touched. Page 10 followed the same day: 40 row buttons (16 Print, 24 Re-print) in the tables of 8 Shipping and
Checks frames, same checks, all links kept.

**Callouts use Appearance=Outlined everywhere (Steve).** All 32 Callout instances in the file were Filled; all
are now Outlined, with Intent, message and other properties unchanged (read back after the switch):
- Page 1: 4 (Warning 3, Danger 1).
- Page 2: 4 (Neutral 2, Brand 2).
- Page 3: 3 (Brand 2, Warning 1).
- Page 5: 3 (Brand 2, Neutral 1).
- Page 6: 1 (Warning).
- Page 7: 4 (Success).
- Page 10: 13 (Warning 5, Brand 5, Neutral 2, Danger 1).

Pages 4 and 8 have none. Boxes that look like callouts but are hand-built frames (for example "What you'll need" in
the Self-Print settings) were not touched.

**We Print & Deliver is always the first delivery card (comment 2016488600).** Every delivery choice already had
it first except the two re-print dialogs, 4:1754 (page 1) and its prototype copy 234:3767 (page 10). Their cards
are now reordered. Each card keeps its own selection state, and the cards have no prototype links.

**Radios now use the DS Radio Group, Appearance=Button (comments 2016489470 and 2019340964).**
- Steve's call: side-by-side radio buttons for consistency. First Steve published the brand blue Radio and Radio
  Group (2026-11-23); I confirmed this file gets the new versions by importing both keys.
- Carrier picker ("USPS standard mail" / "FedEx"): the hand-built "Carrier/…" frames are replaced by a Radio Group,
  Horizontal, Button, full width, in 9 frames: page 2 (2:216, 223:240), page 3 (8:293), page 5 (8:645) and
  page 10 (234:7736, 234:7767, 234:8690, 234:8760). The settings drawers used to stack the two options; they are
  now side by side like the dialogs.
- FedEx shipping speed in the settings drawers: the 3 basic orange Radio rows are replaced by a Radio Group,
  **Vertical**, Button, in 4 frames: page 2 (2:126, 223:240) and page 10 (234:7657, 234:7767). Labels read
  "FedEx 2Day · $18.00". Not side by side: at the drawer's 472px each button gets 158px, and "FedEx Standard
  Overnight · $30.00" needs 248px.
- Each choice keeps the selection it had, and the prototype links were copied to the new options (page 10 swap
  links, page 2 navigate links). The old hand-built rows are hidden, not deleted.
- Radio Group has a fixed 3 options. For the 2-option carrier group, Option 3 is hidden and Option 2's right
  corners are bound to the same radius variable as Option 1's left corners. A DS gap: the library group should
  support 2 options (the brand blue proposal copy had a 2–8 item count).
- **Update, same day: FedEx shipping speed is a dropdown everywhere** (Steve: "change all shipping speed to the
  drop down treatment"). In the 4 settings drawers (page 2: 2:126, 223:240; page 10: 234:7657, 234:7767) the
  vertical Radio Group is replaced by the same DS Single Select the dialogs use (label "Shipping speed (charged
  once per shipment)", value "FedEx 2Day – $18.00", Required and help text off), plus the "Prices are placeholders
  pending Finance confirmation." caption. The Radio Groups and old label text are hidden, not deleted. The
  carrier choice (USPS / FedEx) stays a side-by-side Radio Group. The entry below is superseded.
- Flag (from screenshots, not measured): the Single Select's border is much lighter than the text inputs'
  borders next to it. It may fail WCAG 1.4.11 (3:1 for control boundaries). Check it in the Phase 4 audit.
- ~~**The FedEx speed dropdown stays in the confirm and re-print dialogs** (Steve, 2026-11-23).~~ There the speed is
  pre-filled and rarely changed, side by side doesn't fit (~650px of labels in ~600px), and stacked buttons
  would add ~64px to dialogs that are already too tall. The settings drawer, where the default is chosen,
  uses radios.

**Confirm check payments, FedEx (234:8760) now fits without scrolling.** It was fixed at 1004px, clipping content
that ran to 1217px, so the footer buttons were cut off entirely. It's the screen you reach by clicking FedEx on
the US Mail dialog (234:8690), but it didn't match it. Now:
- The payments table is hidden. The subtitle, the "Pre-selected from your AP check delivery settings…" note and the
  primary button ("Confirm and pay", was "Submit payment") match 234:8690, so switching carriers no longer jumps
  the layout.
- The five address fields (Deliver to, Attention, Phone, Address, Delivery instructions) are hidden and replaced
  by a read-only "Ship to" summary with a Plain Small "Edit" button. The speed dropdown stays.
- The dialog hugs its content: 894px, at y32 like 234:8690. The dismiss areas are refitted.
- Edit expands the fields in place (Steve, 2026-11-23). The new frame 326:10169 "OVERLAY Confirm check payments –
  FedEx, editing ship-to" (page 10, x11140 y3900) is a copy of 234:8760 with the summary hidden and the five
  fields shown. The dialog is 1024px tall and still fits the 1084px frame. Edit in 234:8760 opens it (on click,
  swap overlay). The copy keeps its other links: Self-Print to 234:8607, USPS to 234:8690, Confirm and pay to
  234:1514. There is no collapse back: edits apply to this payment only, and the fields stay open.
- Old layers are hidden, not deleted: 234:8766 (table), 234:8789, 234:8792, 234:8795 (fields).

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
