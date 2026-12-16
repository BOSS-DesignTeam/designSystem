# BOSS Design System — Project Brief
*Paste this entire document as the Project Instructions when creating the "BOSS Design System" project on Claude.ai or Cowork.*

---

## What this project is

We are building **RestaurantUI** — a Figma design system for Back Office (bepbackoffice.com), a restaurant management SaaS targeting independent operators and franchise networks. The system mirrors the **WebAwesome (WA)** semantic token model used in the codebase.

**Figma file key:** `B5j3nfocmShiBwqwy9dNXg`
**Figma file URL:** https://www.figma.com/design/B5j3nfocmShiBwqwy9dNXg/Back-Office-Design-System-0.1
**RUN_ID for idempotency tagging:** `bo-ds-2026-001`

---

## Reference files (always read these first)

Both files live in the Claude work folder / project knowledge:

- `restaurantui-token-system-for-ux 1 (1).md` — source of truth for all tokens (color, typography, spacing, component APIs). Critical sections: §0 WA gotchas, §2 color, §3 typography, §4 spacing/radius, §5 form-control sizing, §7 button variants, §9 component catalog.
- `BOSS_PD.md` — UX/UI craft standards, design heuristics, anti-patterns, Figma file organization, component governance, token values.
- `tokens.json` — **machine-readable token export synced from real code** (`orderlyapp/orderly`, package `RestaurantUI`; `meta.ref` and `meta.synced` record the branch/commit and date — first sync 2026-10-05 from `thorn/sidebar-wa-refresh@a689fc70d03`). Generated from `_roles.scss`, `_colors.scss`, `_sizing.scss`, `_text.scss`. Contents: `color` (76 `--boss-color-*` roles from code, resolved to hex, each with a `usage` note; light theme only, as the product has no dark mode; plus 2 **Figma-only** entries added by hand 2026-10-06, `boss-color-bg-control-checked` and `boss-color-border-control-checked`, whose `usage` starts with "DEPRECATED" since 2026-11-23 (the orange checked colour is gone, Radio, Switch and Checkbox are brand blue); plus 1 **Figma-only** entry added 2026-11-23, `boss-color-border-control` (`#737380`, unchecked border; `usage` starts with "FIGMA-ONLY" because code has no matching role yet, BOPD-3156); plus 2 **Figma-only** entries added 2026-11-24, `boss-color-border-control-hover` (`#5f6272`) and `boss-color-bg-control-thumb` (`#737380`), for the two roles in code PR #10587 (BOPD-3156; not verified on master); plus 3 overlay entries added by hand 2026-10-28, `boss-color-bg-overlay-default` / `-loading` (already in `_roles.scss` on master; they were missing from the 2026-10-05 sync file) and `boss-color-bg-overlay-subtle` (black 20%, on Mason Voorhees's branch, Figma `color/bg/overlay/subtle`), 84 colour tokens in all; drop the hand-added overlay entries once a fresh export includes them), `type` (Roboto, `heading-1`…`subtitle-2` etc. with size/line-height/weight/tracking), `spacing` (11-step Sass ladder; no `--boss-*` spacing roles exist yet), `radius` (5), `control` (heights + inline padding for the five control sizes). **Use this as the first check for a token value** before the markdown token doc, which is hand-written and can lag code. Values only, no Figma variable IDs: still read Figma variables live when checking for drift.
- `manifest.json` — index of the "Back Office Design System" package (namespace `BackOffice`): the 14 documented components with group + one-line summary and the real tag each wraps (e.g. Button → `orderly-button`, Callout → `boss-callout`, Combobox → `boss-combobox`/`boss-multi-combobox`), plus the Logos asset group (`back-office-wordmark.png`, `back-office-mark.png`). Use it to confirm a component's real tag name and grouping before building or documenting it.
- Both JSON files are the canonical copies. The `.rtf` files next to them are the original TextEdit saves; don't read or edit those. When a newer export arrives, replace the `.json` contents (saved as **plain text**, not RTF) and update the counts above. **Re-add any "FIGMA-ONLY" entries the new export doesn't include**, or drop them once code ships the matching role.

---

## Reference libraries — ONLY these two, never search broadly

Exactly two Figma libraries are in scope for this project. **Every `search_design_system` call
MUST pass `includeLibraryKeys` scoped to the two keys below — never an unscoped search.** An
unscoped search also pulls in Material 3, every Apple OS kit (iOS/macOS/watchOS/visionOS), Ant
Design, Blueprint, Paper Wireframe, and Simple Design System — none relevant to this project. Their
descriptions alone (Material 3's full multi-year changelog, for one) can add tens of thousands of
tokens to a single `get_libraries`/`search_design_system` response for zero benefit — this is
exactly what happened during the Accordion build on 2026-07-30.

```js
includeLibraryKeys: [
  "lk-46ccc9e51e4a78ca22bcd7c54d570a2abcb180a8699a396f28d23e4d3514e3b4efde5caaf5d9993f83b52f24198d3f6cc083954e8526a5e338593f5466ed4f26", // Web-Awesome-3-Design-Kit-v2-0-0
  "lk-890204ffe946154f7c57b4204cf9a32584d66b1f850893304b780d0f40675c0d3e90934973a0f8a16f9b0cf229ad7f5f215ccf9ee5bc421135d6264e911db065", // Back Office Design Library ("the old BOSS design system")
]
```

1. **Web-Awesome-3-Design-Kit-v2-0-0** — the real WebAwesome component library (also reachable as
   a standalone file, key `UAtCpcylvJ96X02SbIVSeM`, confirmed reachable — its Cover page loads
   fine). Primary reference for generic web-component structure/naming/variants (Button, Details/
   Accordion, Progress Bar, etc.).
2. **Back Office Design Library** — the existing "old BOSS" library, already subscribed to this
   file (appears under `libraries_added_to_file`). Check this FIRST for anything that's a
   BO-specific pattern rather than a generic web primitive (e.g. table-row text styles). It has
   no entry for every component — absence here just means fall through to the WebAwesome kit.

**These keys are stable — do not call `get_libraries` to rediscover them.** Only re-run
`get_libraries` if a key above stops resolving, or to check whether a genuinely new library was
subscribed to the file. `get_libraries` is one of the most expensive calls available in this
project (full changelog text for every community library in the org) — treat it as a last resort,
not a routine discovery step.

**Before building or "porting" ANY component:** go straight to `search_design_system` scoped to
the two keys above (skip `get_libraries` entirely). If the component exists in either, import it
(`figma.importComponentSetByKeyAsync` / `importComponentByKeyAsync`), create an instance of the
needed variant, `detachInstance()`, and rebind colors to this file's own tokens — do not hand-draw
geometry from web research or memory. Only hand-build from scratch once absence from *both*
libraries is confirmed via search, not assumed.

**Why this rule exists:** Radio/Switch/Tooltip were hand-built from CSS research on 2026-07-20,
wrong, then had to be rebuilt from the real WebAwesome library after the user called it out twice
("why are you still building your own thing?") — despite both the library and the standalone file
key (documented since Button, 2026-07-13) being available the whole time. **This is still the
single most important lesson in this brief — read this section before writing a single line of
component geometry.**

**Match WebAwesome's *variant model*, not just its geometry — same rule, one level deeper.**
Sourcing a component's shapes/colors from the real WA kit isn't sufficient on its own if the
*states and axes* it exposes get silently added to or trimmed from along the way. This exact
pattern cost a full afternoon of retroactive fixes on 2026-09-08:

- **Radio, Switch, and Checkbox** had all quietly gained a `Hover` state this file's own
  Default/Hover/Disabled convention called for, but the real WA kit does not model (`Selected`/
  `Checked` × `Disabled` only) — had to be removed from all three, plus an undocumented duplicate
  legacy Radio component discovered along the way.
- **Tooltip** had been silently reduced from WA's real 12 `Placement` options (adding Start/End to
  each direction) down to 4, and was missing WA's `With Arrow` boolean entirely — had to be
  expanded back to all 12 plus the boolean.
- **Accordion** had `Icon Placement` hard-locked to `End`, dropping WA's real `Start` option —
  had to be added back.
- **Modal** was named and tagged inconsistently with WA's own `wa-dialog` naming — renamed to
  `Dialog` throughout.

None of these were correctness bugs in the traditional sense — every one of them "worked" and
looked reasonable in isolation. They were **undocumented, silent deviations from WA's own
variant/property model**, each one individually defensible ("this file already has a
Default/Hover/Disabled convention," "4 placements covers this reference's scope") but collectively
adding up to a component library that quietly drifted away from being an accurate WA mirror.

**Going forward, treat the real WA component's `componentPropertyDefinitions` as the default scope
for any component built or updated from it** — same variant axes, same option values, same
boolean/text properties, unless a deviation is a **flagged, explicit decision** (recorded in that
component's own section of this brief and, ideally, confirmed with the user first) rather than
something that happens quietly while solving a different problem. Concretely, before calling a
component "done" or "updated":
1. Re-import the real WA component fresh (`importComponentSetByKeyAsync`) and read its
   `componentPropertyDefinitions` — don't rely on memory or an old note in this brief, which can
   itself be stale (see the Radio/Switch color-drift findings from the same day, caught the same
   way).
2. Diff that property list against what's actually live in this file's version.
3. Every difference is either (a) something WA doesn't model that this file added on purpose (state
   it and why), or (b) something WA models that this file is deliberately not building yet (state
   it as a known limitation, don't just omit it silently).
4. See [FIGMA-WORKFLOW-NOTES.md §7](FIGMA-WORKFLOW-NOTES.md#7-checking-and-fixing-variant-model-drift-against-the-real-wa-kit) for the mechanical how-to (cloning
   variants, fixing the `combineAsVariants` malformed-name bug that tends to fire when doing this,
   etc.).

---

## Session token-efficiency rules

Lessons from a 2026-07-30 usage review (the Accordion build ran unexpectedly high on tokens even
though the chat had just been `/clear`ed — the cost was all live-session tool output, not stale
history):

- **Skip `get_libraries`.** See the library-keys block above — they're hardcoded now.
- **Always scope `search_design_system`** to the two `includeLibraryKeys` above.
- **Check the Variables reference tables below (Spacing/Radius/Height/Padding, and Color) before
  querying Figma directly.** Only call `figma.variables.getLocalVariablesAsync()` /
  `getLocalVariableCollectionsAsync()` for a token that's genuinely missing from those tables, and
  filter to the specific collection/name needed — never dump a whole collection. A full Color-
  collection dump during the Accordion build ran past 20KB and got truncated mid-response; that
  single call was likely the largest line item of the session.
- **Batch validation screenshots.** One combined `screenshot()` of a variant grid (or ComponentSet)
  beats one screenshot per individual variant — images cost meaningfully more tokens than text,
  and this adds up fast across an iterative build.
- **Not reducible:** the Figma MCP tool schemas and the mandatory `figma-use`/
  `figma-generate-library` skill docs load in full every time `use_figma` work starts, regardless
  of `/clear`. That's a fixed cost of this workflow, not something to optimize away.

---

## Figma permissions

- You have pre-authorized permission to create new Figma elements, frames, components, and files.
- You are **NEVER** permitted to modify or delete existing Figma nodes.

---

## Critical token knowledge

### WA tint scale is INVERTED
Higher number = lighter. `50` = KEY (most saturated).

| Primitive | Hex | Meaning |
|---|---|---|
| `blue/50` | `#23408f` | Brand primary (KEY) |
| `blue/70` | `#49a4da` | Dark-mode focus ring and brand, decorative accent border (`color/border/accent`); no longer the light-mode focus or link |
| `blue/link` | `#237db1` | Link text, accent button (`$brand-link-blue`, 4.5:1) |
| `blue/30` | `#002790` | Hover / pressed |
| `red/50` | `#fa1616` | Danger (KEY) |
| `orange/50` | `#fa9016` | **Warning = orange, NOT yellow** |
| `green/50` | `#00a95d` | Success (KEY) |
| `green/30` | `#00703e` | Success text on light grounds (added 2026-12-07; 6.2:1 on white, 4.95:1 on green/90) |
| `gray/10` | `#18191D` | Body text primary |
| `gray/50` | `#5f6272` | Secondary text |
| `gray/border` | `#d3d8e0` | Border (extra primitive, not in WA scale) |
| `white` | `#ffffff` | Surface / on-filled text |
| `black/spec-dark` | `#060d21` | Dark mode surface |

### Dark mode strategy
Codebase has no dark theme — dark values were designed net-new:
- Brand buttons keep `blue/50` fill (readable on dark)
- Text inverts (`gray/10` → `white`)
- Surfaces use `black/spec-dark` (`#060d21`)
- Secondary text uses `gray/70` in dark (vs `gray/50` in light)

---

## What's already built in the Figma file

### Variables (Primitives 61, Color 95 as of 2026-11-24; table counts below are from 07-30)

**Primitives collection** (`VariableCollectionId:1:2`, mode `1:0`)
- 42 COLOR variables, all `scopes=[]` (hidden from pickers), WA CSS var code syntax
- Includes all blue, red, orange, green, gray tints plus accent colors and surface primitives

**Color collection** (`VariableCollectionId:2:2`, Light mode `2:0`, Dark mode `2:1`)
- 53 semantic COLOR variables aliased to Primitives
- Targeted scopes: backgrounds = `FRAME_FILL/SHAPE_FILL`, text = `TEXT_FILL`, borders = `STROKE_COLOR`
- Key semantic tokens:

**Color collection now has 76 tokens (verified live 2026-10-05) — the tables below cover the
original 53.** Checked by code-syntax name against the RestaurantUI `--boss-color-*` export: every code
role exists in Figma and every Light value matches. The 23 added since 07-30, not in the tables:
- Status hover/disabled: `color/bg/{danger,success,warning}/subtle-hover` (red/90, green/90,
  orange/90), `color/bg/danger/disabled` (red/90)
- Component roles: `color/text/label`, `color/border/select` + `select-disabled`, `color/bg/option-hover`
  (surface/table-header), `color/text/combobox-disabled`, `color/bg/tooltip` (gray/tooltip-bg),
  `color/bg/input/{resting,disabled}`, `color/bg/tag/{resting,disabled}`
- Button (`678:x`/`683:x`): `color/{bg,border,text}/button/brand-*`, `brand-accent-{default,hover,disabled}`
  (blue/link family), `color/bg/button/brand-subtle-hover`, `color/text/button/on-fill`

17 of these had `ALL_SCOPES`; set to the collection's convention 2026-10-05 (bg → frame/shape fill,
text → text fill, border → stroke). **Open (Dark mode only — code has no dark theme to copy):**
`color/bg/input/*` and `color/bg/tag/*` Dark are raw `#ffffff`, not aliases — placeholders; and the
status `subtle-hover` tokens alias light tints (red/90 etc.) in Dark while their `subtle` siblings use
gray/10. Needs a design decision.

**2026-10-08 colour role review: +10 Primitives (50 → 60), +13 Color variables (78 → 91), and 2 Light
value changes** (`color/text/danger`, `color/text/warning`). They are folded into the tables below; details in
"Colour role review (2026-10-08)".

**2026-10-28 (BOPD-2134): +1 Primitive (60 → 61, `alpha/black-20`) and +1 Color variable (91 → 92,
`color/bg/overlay/subtle`).** Both created live and read back (Light and Dark alias `alpha/black-20`; scopes
`FRAME_FILL`/`SHAPE_FILL`; WEB syntax `var(--boss-color-bg-overlay-subtle)`). The name is Mason Voorhees's
request, to match `overlay/default` and `overlay/loading`. It is the dim behind the assistant walkthrough, and the
code role is on his branch. `overlay/default` and `overlay/loading` are already in `_roles.scss` on master.

**Full semantic Color token reference** (verified live 2026-07-30 — supersedes any earlier partial
table). "Light"/"Dark" columns name the **Primitives** variable each mode aliases to, not raw hex —
look up the primitive in the Primitives list below if you need the actual value.

*Surface*

| Token | Light | Dark |
|---|---|---|
| `color/surface/default` | white | black/spec-dark |
| `color/surface/secondary` | gray/95 | gray/10 |
| `color/surface/drawer` | surface/drawer | gray/10 |
| `color/surface/table-header` | surface/table-header | gray/10 |
| `color/surface/table-hover` | surface/table-hover | gray/30 |
| `color/surface/row-active` | surface/row-active | gray/30 |
| `color/surface/table-expanded` | surface/table | gray/10 |

*Background*

| Token | Light | Dark |
|---|---|---|
| `color/bg/brand/default` | blue/50 | blue/50 |
| `color/bg/brand/hover` | blue/30 | blue/70 |
| `color/bg/brand/subtle` | blue/95 | gray/10 |
| `color/bg/brand/subtle-hover` | blue/90 | gray/30 |
| `color/bg/danger/default` | red/50 | red/50 |
| `color/bg/danger/hover` | red/40 | red/40 |
| `color/bg/danger/subtle` | red/90 | gray/10 |
| `color/bg/success/default` | green/50 | green/50 |
| `color/bg/success/hover` | green/40 | green/40 |
| `color/bg/success/subtle` | green/90 | gray/10 |
| `color/bg/warning/default` | orange/50 | orange/50 |
| `color/bg/warning/hover` | orange/40 | orange/40 |
| `color/bg/warning/subtle` | orange/95 | gray/10 |
| `color/bg/neutral/default` | gray/10 | gray/40 |
| `color/bg/neutral/hover` | gray/30 | gray/50 |
| `color/bg/neutral/subtle` | gray/95 | gray/10 |
| `color/bg/control/checked` (DEPRECATED 2026-11-23) | orange/50 | orange/50 |
| `color/bg/neutral/subtle-hover` | gray/90 | gray/30 |
| `color/bg/disabled` | gray/80 | gray/40 |
| `color/bg/option-hover` | gray/option-hover | gray/30 |
| `color/bg/overlay/default` | alpha/black-50 | alpha/black-50 |
| `color/bg/overlay/loading` | alpha/white-60 | alpha/black-50 |
| `color/bg/overlay/subtle` | alpha/black-20 | alpha/black-20 |
| `color/bg/on-filled-subtle` | alpha/white-20 | alpha/white-20 |

*Text*

| Token | Light | Dark |
|---|---|---|
| `color/text/primary` | gray/10 | white |
| `color/text/secondary` | gray/50 | gray/70 |
| `color/text/tertiary` | gray/55 | gray/60 |
| `color/text/on-filled` | white | white |
| `color/text/on-disabled` | gray/60 | gray/60 |
| `color/text/disabled` | gray/60 | gray/60 |
| `color/text/brand` | blue/50 | blue/70 |
| `color/text/link` | blue/link | blue/70 |
| `color/text/danger` | red/30 (was red/50 until 2026-10-08) | red/90 ⚠️ |
| `color/text/success` | green/30 (was green/50 until 2026-12-07) | green/90 |
| `color/text/warning` | orange/30 (was orange/50 until 2026-10-08) | orange/90 |
| `color/text/table-header` | gray/50 | gray/70 |
| `color/text/label` | gray/10 | white |

**Link color (verified live 2026-10-05):** `color/text/link` Light now aliases `blue/link`
(`#237db1`, `$brand-link-blue`, 4.5:1 on white) instead of `blue/70` (`#49a4da`, ~2.6:1), matching
RestaurantUI `--boss-color-text-link`. Already done in the file before this check (primitives
`4777:162–164`, not recorded here at the time). Same family drives the link-style button text:
`color/text/button/brand-accent-default|hover|disabled` → `blue/link|link-hover|link-disabled`
(Dark: `blue/70` / `blue/30` / `blue/button-disabled`). Button link appearance (was Accent) and Breadcrumb
labels confirmed bound to these. The 3 new primitives' scopes set to `[]` to match the rest of
Primitives. Note the RestaurantUI source is the `thorn/sidebar-wa-refresh` branch — re-check if
it changes before merging.

⚠️ `color/text/danger` (and `color/icon/danger` below) alias to `red/90` — a *light* tint — in Dark
mode. That looks like a bug (danger text should stay legible-strong in dark mode, not go pale) but
it's what's live in the file as of 2026-07-30. Flagging, not silently "fixing" — confirm with
design team before touching it. **2026-10-08:** `color/text/danger` Light moved to red/30 (#9a261c, 7.87:1)
for contrast. `color/icon/danger` Light is still red/50, and the Dark red/90 question is still open.

*Border*

| Token | Light | Dark |
|---|---|---|
| `color/border/brand` | blue/50 | blue/70 |
| `color/border/danger` | red/50 | red/50 |
| `color/border/success` | green/50 | green/50 |
| `color/border/warning` | orange/50 | orange/50 |
| `color/border/neutral` | gray/border | gray/40 |
| `color/border/default` | gray/border | gray/30 |
| `color/border/disabled` | gray/80 | gray/40 |
| `color/border/focus` | blue/50 | blue/70 |
| `color/border/accent` (Figma-only, no code role yet) | blue/70 | blue/70 |
| `color/border/select` | gray/select-border | gray/40 |
| `color/border/select-disabled` | gray/select-disabled | gray/40 |
| `color/border/control` | gray/55 | gray/60 |
| `color/border/control-hover` | gray/50 | gray/70 |
| `color/bg/control/thumb` | gray/55 | gray/60 |
| `color/border/control/checked` (DEPRECATED 2026-11-23) | orange/50 | orange/50 |
| `color/border/strong` | gray/10 | gray/70 |
| `color/border/secondary` | gray/70 | gray/50 |
| `color/border/inverse` | white | gray/10 |

**Focus color (BOPD-2252, 2026-12-03):** `color/border/focus` Light now aliases `blue/50` (navy, 9.5:1 on white,
WCAG 1.4.11), matching RestaurantUI `--boss-color-border-focus` (BOPD-1569, PR 10091). Dark stays `blue/70`: navy
would fail on dark surfaces, and it mirrors `color/border/brand`. This is the deliberate exception to BOPD-929 (code
moved first for accessibility). The `Focus/Ring` halo effect style is unchanged (`#49a4da` at 0.3) because code's
`shadow-focus` is still `rgba(73,164,218,0.4)`; the colour audit proposes a navy alpha, which would be a code change
first. New `color/border/accent` (`VariableID:5753:2`, both modes `blue/70`, scope `STROKE_COLOR`, WEB syntax
`var(--boss-color-border-accent)`) holds the old light blue for decorative uses only: callout, assistant glow, row left
border, hover outlines. Code has no such token yet, so its syntax name is proposed and engineering needs to add it.
Nothing in Figma was bound to the focus variable for those four uses (callout uses `color/border/brand`; the others
are not drawn), so no layers were rebound. Decided 2026-12-03: the hidden `resize-handle` bar in the table header cells (12 nodes,
BOSS Table and BOSS Flexible) stays bound to `color/border/focus`, so it is navy. It is an operable control's
indicator, so it keeps the 3:1 colour.

*Icon*

| Token | Light | Dark |
|---|---|---|
| `color/icon/brand` | blue/50 | blue/70 |
| `color/icon/danger` | red/50 | red/90 ⚠️ (see note above) |
| `color/icon/success` | green/50 | green/90 |
| `color/icon/warning` | orange/50 | orange/90 |
| `color/icon/default` | gray/50 | gray/70 |
| `color/icon/on-filled` | white | white |
| `color/icon/disabled` | gray/60 | gray/60 |

*Shadow* (added 2026-10-08, scope `EFFECT_COLOR`, same in both modes; no effect styles yet)

| Token | Light | Dark |
|---|---|---|
| `color/shadow/sm` | alpha/black-10 | alpha/black-10 |
| `color/shadow/md` | alpha/black-25 | alpha/black-25 |
| `color/shadow/lg` | alpha/black-30 | alpha/black-30 |
| `color/shadow/focus` | alpha/focus-40 | alpha/focus-40 |
| `color/shadow/focus-danger` | alpha/danger-30 | alpha/danger-30 |

**Primitives collection** quick name list (1 mode, `scopes=[]`, hidden from pickers) — look these up
by name in Figma if you need the exact hex: `blue/95`, `blue/90`, `blue/secondary-hover`,
`blue/light-bluish-grey`, `blue/70`, `blue/60`, `blue/50`, `blue/30`, `blue/link`, `blue/link-hover`,
`blue/link-disabled`, `red/90`, `red/50`, `red/40`,
`red/30`, `orange/95`, `orange/90`, `orange/70`, `orange/50`, `orange/40`, `green/90`, `green/50`,
`green/40`, `green/30`, `gray/95`, `gray/90`, `gray/border`, `gray/80`, `gray/70`, `gray/60`, `gray/50`,
`gray/40`, `gray/30`, `gray/10`, `white`, `black`, `black/spec-dark`, `surface/drawer`,
`surface/table`, `surface/table-header`, `surface/table-hover`, `surface/table-row-highlight`,
`surface/row-active`, `accent/highlight`, `accent/system-blue`, `accent/magenta`,
`gray/spec-dark`, `gray/select-border`, `gray/select-disabled`, `gray/option-hover`,
`gray/combobox-disabled`, `gray/tooltip-bg`, `gray/tag-resting`, `blue/button-disabled`.
Added 2026-10-08: `orange/30` #a85800 (warning text), `gray/55` #737380 (tertiary text). Their code syntax holds
proposed SCSS names (`$brand-warning-text-orange`, `$brand-tertiary-grey`) that are not yet in `_colors.scss`.
Alpha primitives: `alpha/black-10|20|25|30|50`, `alpha/white-20|60`, `alpha/focus-40` (#49a4da),
`alpha/danger-30` (#fa1616).

**Spacing collection** (`VariableCollectionId:3:2`, mode `3:0`) — **control height/padding re-synced
2026-10-05** to RestaurantUI `_sizing.scss` (export from `thorn/sidebar-wa-refresh@a689fc70d03`). The
2026-07-30 "correction" recorded here had it backwards: it overwrote the correct code values
(m=32px height, 14px padding) with Figma's drifted ones. Fixed values: `height/control/m` 40→32,
`height/control/l` 48→50, `padding/control/s` 4→12, `padding/control/m` 8→14, `padding/control/l`
12→20. Each variable's description now cites its `sizing.$control-*` source.

Before the value change, every misuse of the padding variables as generic spacing was rebound,
value-neutral, so nothing else moved: `padding/control/s` (used as 4px gaps/padding) → `spacing/1`
on Listbox `124:2` main components, Select listbox, Combobox, Textarea, and Tabbing Focus
checkboxes; `padding/control/m` top/bottom on the Select `Input` frame (`365:130` etc.) and
Datepicker `4540:15005` → `spacing/2`. Left/right stay on `padding/control/m` (correct use, now
14px). **Rule going forward: `padding/control/*` is inline (left/right) padding of a control only —
never gaps or vertical padding; use `spacing/*` for those.** Visible effects: Radio Group / Radio
Button height 40→32 (bound to `height/control/m`); Select/Datepicker field text inset 8→14px.
Foundations height/padding labels updated to the new values and `--boss-control-*` names.

**Select height fixed same day (page `53:2`, sets `1258:149` Single / `1258:150` Multi).** Every
variant's `Input` field was a hardcoded 40px; now bound to `height/control/m` (32px) with 0
top/bottom padding and centered content (the WA pattern — a 26px Multi Select tag wouldn't fit
32px with 8px vertical padding). Variants switched from fixed 80px to hug height (80px after matching Input's padding, below).
Select has no Size axis — only `m` is modeled.

**Combobox, Button, Split Button, Dropdown Trigger fixed same day.** Every control in the file now
takes its height and inline padding from the control variables, with 0 vertical padding and
centered content:
- **Combobox** (`749:107`, 7 variants): field 40→32 (`height/control/m`), sides `padding/control/m`,
  plus 4px `spacing/1` outer padding to match Select/Input at 80px.
- **Button** (`3941:32`, 60), **Split Button** (`540:7`, 18 — both `main` and `caret` segments),
  **Dropdown Trigger** (`472:74`, 18): Small/Medium/Large heights were padding-driven 30/35/39px;
  now `height/control/s|m|l` = 32/32/50, sides `padding/control/s|m|l` = 12/14/20 (Split Button's
  caret keeps its 12px sides — code has no caret token). Split Button and Dropdown Trigger sets
  resized to fit (Large grew 11px). Dropdown Item (menu row, 30px) intentionally untouched.
- **Open:** button labels are 12/16/20px per size with no text style; code's `label-button` is
  14px/20px. Left as-is pending dev confirmation of per-size label sizes. Priscilla's standalone
  Datepicker field (`4540:15005`) is still 40px — left for her.

**Input height fixed same day (page `50:2`, set `210:72`, 6 State variants).** Same 40px
hardcoded field. Now: height → `height/control/m` (32px), left/right → `padding/control/m` (14px),
top/bottom 0, centered. Its padding had been bound to `Spacing/small` — a **remote** variable from
another library's "Semantics" collection, not this file's Spacing collection — now replaced with
local variables. Variants hug, 88→80px. Select variants then given the same 4px top/bottom
outer padding (`spacing/1`, as Input already used), so both are 80px overall with a 32px field.

| Category | Token | Value |
|---|---|---|
| Spacing | `spacing/1` | 4px |
| Spacing | `spacing/2` | 8px |
| Spacing | `spacing/3` | 12px |
| Spacing | `spacing/4` | 16px |
| Spacing | `spacing/5` | 20px |
| Spacing | `spacing/6` | 24px |
| Spacing | `spacing/8` | 32px |
| Spacing | `spacing/12` | 48px |
| Spacing | `spacing/16` | 64px |
| Spacing | `spacing/18` | 72px |
| Spacing | `spacing/32` | 128px |
| Radius | `radius/s` | 3px |
| Radius | `radius/m` | 4px |
| Radius | `radius/l` | 8px |
| Radius | `radius/xl` | 16px |
| Radius | `radius/full` | 9999px |
| Height | `height/control/xs` | 26px |
| Height | `height/control/s` | 32px |
| Height | `height/control/m` | 32px |
| Height | `height/control/l` | 50px |
| Height | `height/control/xl` | 64px |
| Padding | `padding/control/xs` | 8px |
| Padding | `padding/control/s` | 12px |
| Padding | `padding/control/m` | 14px |
| Padding | `padding/control/l` | 20px |
| Padding | `padding/control/xl` | 24px |

### Text styles (10 total)
All Roboto. Heading/1 (36px/42px Regular — was 34px, synced to code 2026-10-05), Heading/3 (20px/Medium), Subtitle/1 (16px/Medium), Subtitle/2 (14px/Medium), Body/1 (16px/Regular), Body/2 (14px/Regular), Label/Button (14px/Medium), Caption (12px/Regular), Column Header (12px/Medium), Page Header (16px/24px Regular, 0.08px, upper case).

**Page Header (added 2026-12-15, verified live).** Style `S:802c2bb7742146f744b7f833b1674331cf14ac89` (key
`802c2bb7742146f744b7f833b1674331cf14ac89`) for the app-shell page/module header ("TRANSFERS" next to the module
icon), coloured `color/text/secondary`. Bound to the same `Typography` variables as Body/1 (`font-family/body`,
`font-weight/normal`, `font-size/m`, `line-height/m`, `letter-spacing/body-1`); the style itself carries
text case UPPER, so screens need no case override (applying Body/1 and then setting upper case detaches the
style). Code has no `--boss-font-page-header` role yet: it is body-1 + `text-transform: uppercase`. Specimen
row `5832:3` added to the Foundations Typography section. Needs a library publish before other files can use it.

**Typography sync (2026-10-05, verified live).** All 9 styles (at the time) are bound to the `Typography`
variable collection. Checked against RestaurantUI `_text.scss` (`--boss-font-*`): 8 already matched
on size, line height, weight and letter spacing. Only Heading/1 differed — `font-size/2xl`
(`4740:174`, used by Heading/1 only) changed 34→36. Foundations page now has a **Typography**
section (`4887:162`, below Focus / Interaction States) with live-style specimens per row, spec,
`--boss-font-*` role and usage. The file also still carries ~25 legacy unbound styles (`h1`, `Body 1`,
`Small/Medium/Large Button`, icon styles…) from the old library — not touched, not part of the scale.

### Pages
**2026-10-08:** every page in the `1065:721` "--- In Style Guide V2 ---" section had its
parenthetical owner/status note stripped (e.g. "Button (Steve in styleguide but not updated)" →
"Button") and the section was alphabetized: Accordion, Alert, Breadcrumb, Button, Checkbox,
Combobox, Dialog, Divider, Dropdown, Input, Radio, Select, Split Button, Switch, Tabbing Focus State
Guidelines, Tag, Textarea, Toggle, Tooltip. Page IDs are unchanged. The list below is the older
build log and does not reflect current section order.

- `0:1` Cover
- `5:2` Foundations — Colors documentation added 2026-07-17 (see Colors Foundations section below); Spacing documentation added 2026-07-21/22; Typography added 2026-10-05
- `5:3` --- (divider)
- `5:4` Button
- `460:2` Split Button — added 2026-07-13
- `468:2` Dropdown — not previously logged in this brief; found during the 2026-07-22 Code Connect audit. "Dropdown Trigger" (ComponentSet `472:74`) was already built; "Dropdown Item" (new section, ComponentSet `3945:3188`) was built 2026-09-08 — see Dropdown component section below.
- `741:2` --- Atoms --- (divider) — added 2026-07-20, marks the start of the atomic-design-tier section
- `741:3` Radio — added 2026-07-20
- `741:4` Switch — added 2026-07-20
- `741:5` Tooltip — added 2026-07-20
- `905:598` Alert — not previously logged in this brief; found live in the file during the
  2026-07-30 Accordion build (`figma.root.children` fan-out check). 15 variants, Intent x Size.
- `934:6` Dialog — not previously logged in this brief; found live in the file during the
  2026-07-30 Accordion build. Header/Footer boolean combos. **Renamed 2026-09-08** from "Modal
  (Steve)" (ComponentSet `934:427` renamed "Modal" → "Dialog") to match WebAwesome's own naming
  (`wa-dialog`) ahead of the Tabs/Toast/Popover build-order additions — see the Dialog page's own
  To-Do item 4 for the resolved `boss-dialog` tag-name note.
- `942:2` Floating Action Bar (Steve decisions keep and improve) — not previously logged in this brief; found live in
  the file during the 2026-07-30 Accordion build. Iteration 1 chosen and rebuilt from 0.1 components
  2026-10-06 — see Floating Action Bar component section below.
- `1142:2` Accordion — added 2026-07-30, see Accordion component section below.
- `1617:2` Alert Banner (Steve) — added 2026-08-14, see Alert Banner component section below.
- `3900:2` Tabs (Steve) — added 2026-09-08, see Tab component section below.
- `4692:163` --- Base Components --- (divider, plus `4692:162` spacer) — added 2026-09-25, new page
  section placed between WOrK In Progress and To do.
- `4692:164` Popover (Steve) — added 2026-09-25, first page in the Base Components section, see
  Popover component section below.
- `4699:249` Card (Steve) — added 2026-09-25, second page in the Base Components section, see Card
  component section below.
- `4754:162` Radio Group (Steve) — added 2026-09-29, third page in the Base Components section, see
  Radio Group component section below.
- `5689:2` Radio Group Brand Blue (Steve | Pending Review by Liz Cole) — added 2026-11-19, right after
  Radio Group (Steve). **Proposal, not in the library.** Copies of Radio (`5689:3`), Radio Button (`5689:22`)
  and Radio Group (`5689:35`) recoloured to brand blue because orange `#fa9016` (2.32:1) and the pale
  `border/default` unchecked ring (1.43:1) fail 3:1 non-text contrast [1.4.11]. Checked ring/dot →
  `color/border/brand` + `color/bg/brand/default`; selected Radio Button fill likewise with
  `color/text/button/on-fill` label; unchecked borders → `gray/55` primitive (4.67:1, bound directly so the Color
  collection is untouched). Reverses the 2026-10-07 "orange/50 wins" ruling (Steve's decision, 2026-11-19).
  The page holds a review note for Liz Cole and a current-vs-proposed comparison. The originals
  (`771:432`, `4754:176`, `4754:381`) were unchanged at the time; on 2026-11-23 Steve applied brand blue to the library Radio and Radio Group (see the Radio component section). **Pending Liz's review.** Done 2026-11-23 (BOPD-3156): `color/border/control` added
  (Light gray/55, Dark gray/60) and the library controls rebound, Switch is brand blue too. Still open: Liz's
  approval, and the code side (BOPD-1041, BOPD-3156).
  **Same day, second pass (Steve):** Radio Group copy takes 2–8 items. Option 1 and `Last Option` always show (so
  the Button appearance keeps its rounded ends, which are set per instance); `With Option 2`–`With Option 7`
  booleans toggle the middle options, default 3 items. All three copies got a `Color` variant axis (Brand Blue
  default, Orange = current library look, comparison only; Orange fails 1.4.11 and is to be removed on approval).
  Radio Group is now 16 variants. Gotchas hit: cloning variants inside a set dropped the clones'
  `componentPropertyReferences` (Radio Button `Label` text and `Focused` ring); `setProperties` on nested instances
  dropped their visibility refs; both were re-applied and verified. An "Item count examples" frame shows 2, 8, 5 and 4 items.
  **2026-11-23 (Steve):** Orange removed from all three copies (16 variants deleted) and the one-value `Color` axis
  dropped, so the copies' variant API matches the originals again (Radio Group back to 8 variants). The 4-item
  example was repointed to brand blue first. The "Current vs proposed" panel still shows the library's orange for reference.
- `5012:162` File Upload (Steve) — added 2026-10-07, placed right after Radio Group, which now sits in
  the "--- Ready to be Picked Up ---" section (not Base Components). See File Upload component section below.
- `5027:162` BOSS Table (Steve) — added 2026-10-07 in the "--- WOrK In Progress ---" section. See BOSS
  Table component section below.
- **Archived 2026-10-07 (user decision):** `1483:112` "Reporting Table (Chance) [Archived]" (moved from
  the WIP section to the end of the Archive section) and `3101:5065` "Data Grid (Priscilla's Experiment)
  [Archived]" (already in the Archive section, renamed). BOSS Table replaces both. Note: BOSS Table's Report
  size is still built from instances of the Reporting Table components, so they live on an archived page
  but must not be deleted until they are merged into BOSS Table's own building blocks.

**Note (2026-07-30):** the three pages above (Alert, Modal — renamed Dialog 2026-09-08, Floating
Action Bar) exist and are
built out in the live file but were absent from this brief's page list — same drift pattern as the
Split Button ID correction on 2026-07-22. `get_metadata` with no `nodeId` also under-reported the
page list (returned only Cover); `figma.root.children` via `use_figma` was the source that actually
matched the file. Prefer that method over `get_metadata`'s bare page listing when auditing this file.

### Button component (page `5:4` "Button", ComponentSet ID `3941:32`)
**ID corrected 2026-10-06:** this heading previously said `455:92`, which no longer resolves. The live
Button ComponentSet is `3941:32` (60 variants: Variant × Appearance × Size × State, plus Leading/Trailing
Icon + Glyph properties), confirmed via an Iteration 2 FAB instance's `mainComponent.parent`.
**NOTE (2026-07-13):** the original ComponentSet `13:2` (30 variants, described below in the
pre-2026-07-13 spec) was deleted in error while rebuilding this component — a violation of
the "never delete existing Figma nodes" rule. Recovery from Figma version history is on the
design team to confirm; this section describes the replacement that currently exists in the
file.

**Live check 2026-10-13 (the text below lags the file):** `3941:32` now has **75 variants**. The `Appearance`
axis is `link` | `accent` | `outlined` | `plain` (lower case; there is no `Filled`; `accent` is the solid brand
button) and `State` is `Active` | `Default` | `Hover` | `Disabled` | `Loading`. Variant names look like
`Variant=Brand, Appearance=accent, Size=Medium, State=Default`. Anything built by variant name must use
these. Instances made before the change (for example on "Period Close States (Steve)") still work.

**Appearance rename, 2026-10-13 (page Button):** Figma was renamed to match the code and the live style guide.
`Filled` → `accent`, `Outlined` → `outlined`, `Plain` → `plain`, `Accent` → `link` (the old `Accent` was the
link-style text button, not a solid fill). Brand has accent / outlined / plain / link (15 variants each), Danger has
accent only (15), 75 in total, none lost, sizes unchanged at 32 / 32 / 50. Usage notes `456:5` and `456:6` were
updated to match (`orderly-button`, `size="small|medium|large"`; the stray `boss-button` prefix was removed from
`456:5` on 2026-10-14). Published 2026-10-14; verified live (publish status `CURRENT`), and all 494 Button instances in
the BOPD-42 epic file resolve to the new names. The Appearance, colour table and column-order text below still
uses the old names, read as: Filled = accent, Accent = link.

**Why code and Figma names differ.** Dev wraps the Web Awesome library in Angular components: `orderly-button` wraps `wa-button`,
and the `boss-*` components wrap their `wa-*` counterparts. Figma follows WA's own variant model, so the Figma component
name, the wrapper tag and the `wa-*` tag do not match one for one. That is by design, not drift. Only differences inside a
wrapper's own API (the legacy `default` / `primary` / `text` variants, options with no Figma counterpart) need action; the
full list is the Button review (section G) in COMPONENT-STATUS.md.

**45 variants** = 2 Variants × 4 Appearances × 3 Sizes × 3 States — combined into one
ComponentSet named `Button`.

- **Variant axis:** `Brand` | `Danger` (reduced from the prior brand/neutral/danger/success/
  warning — the BO Design Library's Buttons & Button Groups reference only defines blue and
  red; no green/orange/black tokens exist there. Flag design team if Neutral/Success
  semantics are still needed on other BO screens.)
- **Appearance axis:** now `accent` | `outlined` | `plain` | `link` (was `Filled` | `Outlined` | `Plain` | `Accent`, renamed
  2026-10-13 to match the code; the original naming followed the WebAwesome Figma kit, file `UAtCpcylvJ96X02SbIVSeM`)
- **Size axis:** `Small` (12px label) | `Medium` (16px, default) | `Large` (20px) — all use
  16px/8px padding, 4px gap, 4px corner radius
- **State axis:** `Default` | `Hover` | `Disabled` (no `Active` — not defined in the library)

**Colors — BOSS_PD.md is the source of truth (resolved 2026-07-13, supersedes raw Design
Library hex where they conflicted):**

| Variant \| Appearance | Default | Hover | Disabled |
|---|---|---|---|
| Brand \| Filled (now accent) | bg `$brand-darker-blue` #23408f, text white | bg `$brand-hover-blue` #002790, text white | Default look @ opacity 0.6 |
| Brand \| Outlined | border/text `$brand-darker-blue` #23408f, transparent bg | bg `$brand-secondary-hover-blue` #c8cfe3 | Default look @ opacity 0.6 |
| Brand \| Plain | text `$brand-darker-blue` #23408f, no border/bg | bg `$brand-secondary-hover-blue` #c8cfe3 | Default look @ opacity 0.6 |
| Brand \| Accent (now link) | text `$brand-active-blue` #49a4da, no border/bg | text `$brand-hover-blue` #002790 | Default look @ opacity 0.6 |
| Danger \| Filled (now accent) | bg `$brand-warn` #fa1616, text white | bg `$brand-warn-hover` #e60c0c, text white | Default look @ opacity 0.6 |

Disabled uses component-level `opacity=0.6` on the Default appearance (matches the original
BOSS convention) rather than distinct lighter hex tints — the Design Library uses the latter,
but BOSS_PD.md's established opacity convention wins per source-of-truth resolution.

Labels use **Roboto Medium** per BOSS_PD.md §4.3 (not Roboto Regular as the Design Library's
own Button reference uses).

**Known limitation:** no dedicated BOSS_PD.md tokens exist for Outlined-hover border,
Plain-hover, or Accent-hover — reused the closest existing token (`$brand-secondary-hover-blue`
for hover surfaces, `$brand-hover-blue` for Accent's hover text) rather than inventing new
values. Flag to design team if dedicated tokens should be added.

**Audited 2026-09-08 against the real WA Button, as part of a sweep of every remaining `(Steve)`
page.** This file's own To-Do already correctly flagged the gap ("No Active state or Pill property
built yet, though WebAwesome's own kit defines both") — confirmed still accurate via a fresh
import (componentKey `c7a5004eda26694c66b513124bc9169525434547`, 600 real variants: `Variant`
Brand/Success/Warning/Danger/Neutral × `Appearance` Accent/Filled-Outlined/Filled/Outlined/Plain ×
`Size` × `Pill` × `State` Default/Hover/**Active**/Disabled, plus Label/icon-slot/Focused
properties). Per explicit direction, added **just** the `Active` state — now 60 variants (was 45).

**Color decision for Active, confirmed with the user first:** the real WA kit derives Active
mathematically from Default (a 20%-black overlay vs Hover's 10%) — verified directly by comparing
`Background` frame paint stacks between WA's real Hover and Active variants across all 5
Brand/Danger×Appearance combos (identical base colors, only the black-overlay opacity differs:
10%→20%). Replicating that exact math would require a new primitive darker than `blue/30`, which
this file's own palette doesn't have (`blue/30` is already documented as serving double duty for
"Hover / pressed"). Rather than invent a new tint, Active reuses Hover's exact resolved colors —
confirmed with the user before building, not assumed.

**Built by cloning the 15 Hover variants** (one per Variant×Appearance×Size combo) and renaming to
`State=Active` — no new colors needed given the decision above. Hit the same
`combineAsVariants`-mangles-previously-grouped-variants bug as Tooltip/Accordion when recombining;
fixed by identifying each of the 45 original variants via structural fingerprint (bound
fill/stroke/label variable names + width + opacity), not by trusting an assumed array order — an
initial attempt at positional-order fixing produced wrong names silently and had to be redone.
Also caught, while updating this page's own doc text: a genuinely new gap, not previously flagged
— this file's `Appearance` axis is missing WA's real `Filled-Outlined` option. Not built (out of
scope for this pass), logged as a new item in the page's own To-Do.

**Pre-existing issue found, not caused by this update:** the Button ComponentSet was already
overlapping its own "Button / Documentation" section before this session touched anything (captured
its pre-edit position/size and confirmed the original 411×1019 box already exceeded the
Documentation section's bounds at the same origin). Left alone — out of scope for this audit, and
not a regression.

**State=Loading added 2026-10-09** (15 variants, one per Variant×Appearance×Size, cloned from
Default, in a fifth column at x=680). Matches `orderly-button [loading]`, which passes straight to
`wa-button`'s `loading` attribute. Per WA's button CSS: the label, start/end icons and caret get
`visibility: hidden` (opacity 0 in Figma, so the width holds), and a `wa-spinner` is centered at 1em
(12/16/20px) with `--indicator-color: currentColor` and `--track-color` = currentColor at 10%. In Figma it's
a Spinner instance (`5135:166`) with Indicator and Track strokes overridden to the variant's label color
variable, and the track at 10% opacity. The fill isn't dimmed. Loading is a separate boolean in code;
Figma models it as a State, like Disabled. The WA 3 kit's Button has no loading state to copy.

---

### Split Button component (page `460:2` "Split Button", ComponentSet ID `540:7`)
**Added 2026-07-13.** **ID correction (2026-07-22):** this brief previously listed the ComponentSet
ID as `461:110`. That node no longer exists — confirmed via direct lookup during the Code Connect
audit. The live component now lives at `540:7` ("Split Button (FA chevron-down)" section), created
when the hand-built chevron caret was swapped for the real Font Awesome `chevron-down` glyph. The
`461:110` → `540:7` change was never recorded here at the time; flagging so future audits don't
chase a dead ID. Real tag: `orderly-split-button` — a primary-action button fused with a
caret-triggered dropdown of plain string options in one control. Identified from the live
style guide's own Dropdown docs, which name-drop it as the simpler alternative to
`boss-dropdown` for "a simple primary-action-plus-variants menu with plain string options."

**18 variants** = 1 Variant × 2 Appearances × 3 Sizes × 3 States, combined into one
ComponentSet named `Split Button`.

- **Variant axis:** `Brand` only — the BO Design Library's Split Button reference only models
  Brand; no Danger split-button exists there.
- **Appearance axis:** `Filled` | `Outlined` only — `Plain`/`Accent` are borderless and use
  the simpler single-button `with-caret` pattern instead of a two-segment split (confirmed via
  the live style guide HTML).
- **Size axis:** `Small` | `Medium` | `Large`, matching Button.
- **State axis:** `Default` | `Hover` | `Disabled` — extrapolated from Button's resolved
  BOSS_PD.md spec; the Design Library reference only shows one static state per size/type.

**Structure:** two adjacent segments in one auto-layout row (`itemSpacing: 0`) — `main`
(label, rounded left corners only) and `caret` (hand-built vector chevron, rounded right
corners only). Filled divider between segments uses `$brand-border-primary` #d3d8e0 (BOSS_PD.md);
Outlined segments share the brand border with no doubled seam (`main` has no right stroke,
`caret` has no left stroke).

**Colors:** identical to the Button component's resolved Brand/Filled and Brand/Outlined
values (BOSS_PD.md source of truth) — see the Button component section above for the table.
Disabled = opacity 0.6 on the Default look, same convention as Button.

**Known limitations (see page's own To-Do section for detail):**
1. `orderly-split-button`'s real prop/event names in the doc's usage snippet are inferred from
   Button/`boss-dropdown-item` conventions — unconfirmed against the live
   `/styleGuideV2/components/split-button` page (only the Dropdown page was captured for
   reference). Verify before dev handoff.
2. Caret icon is a hand-built vector chevron, not the real Font Awesome 7 Pro glyph the live
   app uses (font may not be installed in this Figma file).
3. No hover/disabled reference existed in the Design Library — extrapolated from Button.

**Audited 2026-09-08 as part of the `(Steve)`-page sweep — no real WA equivalent exists to audit
against.** WA's real kit has no "Split Button" component (`search_design_system` returns only
`Button` and an unrelated `Cluster` layout primitive for that query); this is a genuine BOSS-
original composite, already documented as such above. No changes made to the component.

**Stale To-Do item found and corrected 2026-09-08** (during a pass checking every page's To-Do
list for staleness): item 2 claimed the caret icon was "a hand-built vector chevron... not the real
Font Awesome 7 Pro glyph." Confirmed via direct node inspection that this is no longer true — the
caret is already a real `Font Awesome 7 Pro` Solid glyph. This matches what this section's own
history above already says (the caret was swapped for the real glyph when the component moved to
its current ComponentSet, `540:7`, "FA chevron-down") — the on-canvas To-Do just never got updated
after that fix shipped. Marked resolved on the page itself.

---

### Dropdown component (page `468:2` "Dropdown")

**Dropdown Trigger** (ComponentSet `472:74`) was already built (see the 2026-07-22 Code Connect
audit section below) — audited 2026-09-08, no real standalone WA equivalent to diff against (WA's
"Dropdown" is a single, non-configurable component that's actually a composed *example* menu, not
a trigger-button variant set; the trigger itself is conceptually just Button-with-caret, which
inherits Button's own audit findings above). No changes made to Dropdown Trigger.

**Dropdown Item — built 2026-09-08** (new page section "Dropdown Item", ComponentSet `3945:3188`),
closing the gap this brief had flagged since 2026-07-22 ('"Dropdown Item" is documented in text but
was never built as an actual Figma component'). Sourced from the real WA Dropdown Item
(componentKey `7f2e2e8f4837cf7bfb701667c9b08397d5c1a5e6`): horizontal auto-layout row, 16px
horizontal / 8px vertical padding (`spacing/4`/`spacing/2`), 8px gap (`spacing/2`), `radius/s`
(3px) corners, matching WA's real geometry exactly. **6 variants** = `Variant` (Default/Danger) ×
`State` (Default/Hover/Disabled) — `State` is this file's own established convention (Radio/
Switch/Accordion/Tab/Dropdown Trigger precedent) layered on top of WA's real `Disabled` axis, same
pattern as everywhere else. Plus WA's real boolean/text properties: `Label`, `Details`, `Checked`,
`With Submenu`, `With Details`, `With Icon`, `Checkbox` — all present, matching WA's property
surface. Leading icon, checkbox glyph, and submenu chevron are plain Font Awesome text glyphs
(`gear`/`check`/`chevron-right` as defaults), not INSTANCE_SWAP — matches this file's established
icon convention (Badge/Tag/Tab), not a gap.

**Course-corrected mid-build after finding this page already had a detailed, research-backed spec
for this exact component that generic WA sourcing alone didn't match.** This page's own
Documentation text (written before Dropdown Item existed as a component) already specified real
colors from the live style guide: hover should use the same blue family tint as Trigger/Split
Button/Button's Outlined hover (`#c8cfe3`), not a generic gray option-hover. The first build pass
used `color/bg/option-hover` (this file's generic dropdown/select hover token) and Roboto Regular
labels — both wrong against this page's own spec. Fixed to `color/bg/button/brand-subtle-hover`
(the bound token resolving to that same `#c8cfe3`, keeping "one consistent hover color across the
whole family" as the spec requires) and Roboto Medium labels (matching "bold label" in the spec).
**Lesson, not just a fix:** should have read this page's existing Documentation text before
building from WA structure alone — the "inspect before creating, match existing conventions" rule
applies to a single page's prior research notes just as much as to the whole file's token system.

**Known simplification, not full parity:** `Checked` exists as a real property but doesn't yet
visually distinguish from unchecked (the checkbox glyph is a static checkmark, not swapped based on
`Checked`'s value) — flagged on the page's own To-Do, not silently overclaimed. Danger variant
allows `With Details`/`With Submenu`/`With Icon` to be toggled even though the live style guide's
own example only shows Danger as a single-line label — matches WA's own unrestricted property
model rather than hand-locking Danger down further; flagged for design team if BO wants it
restricted.

**Layout bug found and fixed while updating this page's own documentation text (unrelated to
Dropdown Item's structure, but caught in the process):** the Dropdown page's `desc`/`body` text
nodes have `textAutoResize='NONE'` (a fixed-size box), unlike most other pages in this file which
use `'HEIGHT'` (auto-grows). Appending text left `.height` completely unchanged, so a
position/resize calculation based on that stale height concluded no fix was needed when the text
was actually badly overlapping/clipped — caught only by opening the actual rendered screenshot, not
by trusting reported dimensions. Fixed by forcing `textAutoResize='HEIGHT'` first to get the true
height, then repositioning; the resulting growth cascaded into the To-Do section below it and (in
turn) the new Dropdown Item section below *that*, requiring all three to be repositioned in
sequence. Documented as a new gotcha in `FIGMA-WORKFLOW-NOTES.md` §2.

**Dropdown Trigger updated 2026-10-06 — Plain appearance + leading icon** (driven by the Floating
Action Bar rebuild below, which needed both). Now **27 variants** = `Appearance` (Filled / Outlined /
**Plain**) × `Size` × `State`. The 9 Plain variants were cloned from Outlined and restyled to match
Button's own Plain variants token-for-token: no stroke, `color/bg/button/brand-subtle-hover` fill on
Hover, `color/text/button/brand-default` / `brand-disabled` on label + caret. New properties
**`Leading Icon`** (BOOLEAN, default `false`) and **`Leading Icon Glyph`** (TEXT, default `star`):
the same names as Button's, rendered as a Font Awesome 7 Pro text glyph (`leading-icon`) at the label's
font size and color, before the label on all 27 variants. Default off so every existing instance
renders unchanged. Preview frame "Dropdown Trigger — Leading Icon examples" (`4930:13023`) sits right
of the set. **Filled/Outlined tokenized the same day:** all 18 were bound to the same tokens as their Button
counterparts (fills, strokes, label, caret, icon). Default/Hover were already the exact token values.
The 6 Disabled variants changed color: they had used base brand `#23408f` at 60% opacity, and now use
`color/*/button/brand-disabled` at 60% opacity, matching Button exactly. Plain Disabled was aligned to
the same 60% opacity.

---

### Floating Action Bar component (page `942:2`, v0.1 rebuild section `4929:523`)
**Iteration 1 chosen and rebuilt from 0.1 components 2026-10-06.** The page holds three earlier
iterations (1: plain icon+label `Action Item` rows, component `942:6`; 2: button-group, `952:45`;
3: card, `952:65`) plus old-library reference instances. All are left as-is. The new section
"Iteration 1 — v0.1 rebuild (Button | Dropdown actions)" holds:
- **`FAB Action`** (ComponentSet `4929:540`) is the slot component. `Type` = `Button` (nested 0.1 Button
  `3941:32`, Small/**Plain**, leading icon) or `Dropdown` (nested Dropdown Trigger `472:74`,
  Small/**Plain**). The nested instance is exposed (`isExposedInstance`), so Appearance/State/glyph/label
  are editable from the bar. Dropdown = Dropdown Trigger, not the form Select. That was the user's call
  (2026-10-06): action menus like the old FAB's "More Actions ▾", not value-picking fields.
- **`Floating Action Bar`** (Component `4929:542`) uses Iteration 1's shell and tokens unchanged:
  `color/surface/default`, `radius/m`, `Elevation/Overlay`, `spacing/4` padding, `spacing/6` between
  groups, `spacing/2` within groups, vertical Divider `601:8`. Properties: `Count Label`,
  `Show Secondary Actions`, `Show Primary Actions` (each hides its group + preceding divider). It has 3
  secondary + 2 primary FAB Action slots. Default: Export, Duplicate (Buttons), Move to (Dropdown,
  `folder-open` icon) | More Actions (Dropdown), Approve (Button).
- **All actions Plain, with no Filled primary button (user decision, 2026-10-06).** The bar floats
  over table content, so the actions stay quiet and the selection count leads. This replaced the
  first-pass Outlined slots with one Filled "Approve". *Gotcha hit while switching:* changing the
  nested instance's `Appearance` (a variant swap) reset every slot's label and icon overrides on the
  bar and its instances. They were restored explicitly. `findOne` also skips the children of a
  group hidden by a boolean property, so the slots in a hidden group need separate handling.
- Examples (buttons only / mixed / primary-only with 12 selected), a doc frame and a To-Do frame.
- **Decisions 2026-10-08:** tag name is `boss-floating-action-bar`. The old FAB's Metric Group is
  still required. Dev ticket BOPD-897 is ready to be picked up and assigned to Hung.
- **Metric Group + No Actions Available added 2026-10-08**, rebuilt from the old library's
  `floating action bar` (`.metric group`, `.metric`, `.no actions`):
  - **`FAB Metric`** (Component `5105:321`) is the metric slot: Caption label
    (`color/text/secondary`) over a Body/2 value (`color/text/primary`), `spacing/1` gap. Properties:
    `Label`, `Value`, `Leading Icon` (off) + `Leading Icon Glyph` (Font Awesome, default `star`).
  - On the bar: `Show Metric Group` (off by default) shows a divider + `Metric Group` (4 FAB Metric
    instances, `spacing/6` gap) after the count. `No Actions Available` (off by default) shows a
    divider + a Body/2 "No Actions Available" message. Like the old FAB, it doesn't hide the action
    groups by itself: turn off Show Secondary/Primary Actions with it.
  - Two new examples: metric group (4 invoices, Subtotal/Tax/Total, primary actions only) and
    no actions available.
- To-Do still open: fixed slot count (5 actions, 4 metrics). No WA equivalent exists
  (audited 2026-09-08).

---

### Accordion component (page `1142:2` "Accordion", ComponentSet ID `1154:512`)
**Added 2026-07-30.** A single collapsible disclosure item. Real tag: `wa-details` — checked
`get_libraries` FIRST per this brief's standing rule (see "Real WebAwesome Figma library" section
above); the Back Office Design Library and BOSS_PD.md have no accordion/details spec of their own,
so this is the one BOSS component built directly from the real WebAwesome kit (file/library key
`lk-46ccc9e51e4a78ca22bcd7c54d570a2abcb180a86...` , component key `f13440c5b3bf248f65b6254aabd97799e6c26f64`)
rather than from a resolved Design Library + BOSS_PD.md spec. Two throwaway reference instances of
the real WA `Details` component were imported onto the page to study structure before building —
relocated to a labeled "Reference only" area at x=1400 rather than deleted, per the standing
never-delete-existing-nodes rule.

**12 variants** (was 6 before 2026-09-08, see update below) = Open (`False`/`True`) × State
(`Default`/`Hover`/`Disabled`) × IconPlacement (`Start`/`End`), combined into one ComponentSet
named `Accordion` (ID `3929:75` as of the rebuild — was `1154:512`).

- **Open axis:** `False` (header only) | `True` (header + Body content panel).
- **State axis:** `Default` | `Hover` | `Disabled` — matches the Radio/Switch/Tooltip convention
  (no `Active`, same as Button's resolved reasoning: not defined in the library).
- **IconPlacement axis (added 2026-09-08):** `Start` | `End` — matches WA's own real axis exactly.
  `End` (chevron after the label) was the only option before this update; `Start` moves the chevron
  before the label in the Header row.
- **Still reduced from WA:** the real WebAwesome `Details` ComponentSet has 32 variants (`Open` ×
  `Icon Placement` [Start/End] × `Appearance` [Outlined/Filled-outlined/Filled/Plain] × `Disabled`).
  BOSS now covers the full `Icon Placement` axis but still keeps only the bordered `Appearance` —
  see Known Limitations below.

**Updated 2026-09-08: added Icon Placement (Start/End)**, per explicit direction to match
WebAwesome exactly. Built the 6 `Start` variants by cloning the existing 6 (now-`End`) variants and
reordering the Header row's children (`insertChild(0, chevron)` to move the chevron before the
Label) — no other changes needed, since the Label already used `layoutSizingHorizontal='FILL'` and
the Header's `itemSpacing`/padding apply the same regardless of child order. Hit the same two
Tooltip-rebuild bugs on recombining all 12: `combineAsVariants` mangled the 6 *original* variants'
names (fixed by renaming back, per `FIGMA-WORKFLOW-NOTES.md` §2) and the ComponentSet grew tall
enough to overlap the page's own To-Do frame below it (caught via a page-layout check, not a
screenshot, and fixed by repositioning To-Do below the new taller grid).

**Structure:** vertical auto-layout panel, `color/surface/default` fill, 1px `color/border/default`
stroke, `radius/l` (8px) corners — this radius choice came from the Dialog component's own resolved
panel convention (`--wa-border-radius-l,8px`) in this same file, not from WA's raw Details value
(12px), since Dialog is the closer in-file precedent for a bordered/panel container. Header row:
horizontal auto-layout, `spacing/4` (16px) padding + gap, `Subtitle/1` label text
(`color/text/primary`), Font Awesome 7 Pro Solid chevron icon (`color/icon/default`,
16px/"Med Solid Icon" style) — `chevron-right` (U+F054) when closed, `chevron-down` (U+F078) when
open. Body panel (Open=True only): `spacing/4` padding, `Body/1` content text
(`color/text/secondary`, matching Dialog's body-message convention rather than WA's own
text-normal). Hover fills the header row with `color/bg/neutral/subtle-hover`. Disabled uses
component-level `opacity=0.6` on the Default look — same convention as Button/Split Button, not
distinct disabled tokens.

**Component properties:** `Label` (TEXT, default "Accordion Item") bound on all 12 variants;
`Content` (TEXT, default placeholder copy) bound on the 6 `Open=True` variants only — mirrors the
editable-instance pattern already used on Alert's `Message` property. Both properties' bindings
carried over automatically through the clone-and-reorder process used to add IconPlacement.

**Known limitations (see page's own To-Do section for detail):**
1. **Resolved 2026-09-08 (Icon Placement):** Appearance axis is still reduced to bordered-only —
   WA's Filled/Filled-outlined/Plain appearances were dropped since nothing in this file or
   BOSS_PD.md calls for them, and remain out of scope. Flag design team if needed.
2. No live bepbackoffice.com style-guide page for Accordion was found or confirmed reachable this
   session (unlike Dropdown/Split Button, which had a captured live HTML reference) — this build
   leans on the WA kit + this file's own Dialog/Alert conventions only. Verify against the live app
   before dev handoff.
3. Only a single collapsible item is modeled — a multi-item "Accordion Group" wrapper (matching
   WA's own scope split) was not built.

---

### Alert Banner component (page `1617:2` "Alert Banner (Steve)", ComponentSet ID `1621:156`)
**Added 2026-08-14.** A slim, full-width, single-line notice bar — icon + message + optional
inline action link — distinct from the card-style "Alert" component already on the "Alert"
page (`910:77`, Title/Message/Close pattern).

**5 variants** = `Intent` (Brand/Success/Warning/Danger/Neutral), combined into one ComponentSet
named `Alert Banner`.

**Source:** the old Back Office Design Library actually has *three* distinct "Alert"-family
components, discovered via `search_design_system` scoped to both project libraries:
1. **Alert** (componentKey `a11fdcace6d19b459d4158f2bf5ccce0b7483525`, older) — the 993px-wide
   Title/Message/Action/Close card, already ported into this file as `925:16`.
2. **Alert** (componentKey `6f131d438f0bfd828865a1edffb65477c84e9e97`, newest) — turned out to be
   an unrelated small notification-dot/badge indicator (`Alert Type`: Medium/High/Number
   High/Number Medium/Alert Dot × `Size`: Large/Small) — confirmed by importing and screenshotting
   it, not assumed from the name. Not relevant to this build.
3. **Alert Banner** (componentKey `7caad3eba09b8f4e85e88b02f65a6f4ac04ca058`) — the real source for
   this component: a slim single-line bar (icon + "Warning Text." + inline blue "Action Link."),
   `Property 1` (Alert Banner - Non Rounded/Rounded) × `Property 2` (Medium/High/Success). Imported
   and screenshotted to confirm before building — see reference instances left on this page's
   `Reference only` area (x=1400) per the standing never-delete-existing-nodes convention (same
   pattern as the Accordion build's reference instances).

Also imported and inspected the real WebAwesome **Callout** component (`wa-callout`, componentKey
`f2aa406ca85264e4b0aaa4fcc75696256fb9fd82`) as the closest WA atom — WA has no component named
"Alert" or "Banner". Inspecting its node tree directly (not just the screenshot) confirmed its
"circular icon badge" look is baked into the Font Awesome glyph itself (e.g. `circle-info` already
contains a circle) — there is no separate wrapping shape. This meant the existing compact Alert
component's icon convention (plain Font Awesome glyph text, no wrapper) already matched the real
WA structure; no new icon pattern was introduced.

**Decisions locked with the user before building (2026-08-14), since the old library source
conflicted with this file's own established Alert conventions:**
- **Color scope:** extended from the old library's 3 severities (Warning/Danger/Success) to all 5
  semantic intents (Brand/Success/Warning/Danger/Neutral) — matches the compact Alert component and
  the project brief's locked build-order note ("Alert / Banner — uses all 5 semantic colors").
- **Corner radius:** the old library's Rounded/Non-Rounded variant axis was dropped in favor of a
  single fixed value. Initially set to `0` (flush/non-rounded), matching the old library's own
  default variant and the typical top-of-page/banner placement — **updated 2026-08-18 to `4px`**
  per user request across all 5 variants. Deliberately **not** bound to a radius token — no
  4px-specific radius token exists in this file's Spacing collection, so this remains an
  intentional fixed-geometry value, not an oversight.
- **Icon treatment:** flat single-color Font Awesome glyph (no wrapper), reusing the compact
  Alert's exact glyphs and `color/icon/*` tokens for consistency: `circle-info` (Brand),
  `circle-check` (Success), `triangle-exclamation` (Warning), `circle-exclamation` (Danger),
  `gear` (Neutral, using `color/icon/default` — no dedicated `color/icon/neutral` token exists).

**Structure:** horizontal auto-layout, `spacing/2` (8px) gap and vertical padding, `spacing/4`
(16px) horizontal padding, background `color/bg/{intent}/subtle` (same subtle tone as the compact
Alert, for family consistency). Message text uses `Body/2` style + `color/text/primary`. Action
link text uses the file's own `Link` text style + `color/text/link` (`blue/70`) — kept the same
link color regardless of severity, matching the old library reference (all three severities showed
the same blue action link).

**Component properties:** `Show Icon` (BOOLEAN, default true), `Message` (TEXT, default "Alert
message text."), `Show Action` (BOOLEAN, default **false**), `Action Text` (TEXT, default "Action
Link.") — added for instance editability; the old library source had no exposed properties at all
(static text only). Wired via the Badge-established pattern: minted once via `addComponentProperty`
on the `ComponentSetNode` after combining, then `componentPropertyReferences` set per-variant child
— not re-minted per variant. Verified with a test instance toggling `Show Action` to `true`.

**Updated same day (2026-08-14):** added an optional `Title` line per user request, mirroring the
old system's card-style Alert (`925:16`), which stacks a Medium-weight Title above a Regular-weight
Message. New properties: `Show Title` (BOOLEAN) + `Title Text` (TEXT, default "Title") — `Title`
uses `Subtitle/2` (14px Medium) vs `Message`'s `Body/2` (14px Regular), same color
(`color/text/primary`) as the card Alert's Title/Message pair, one step down in scale to match this
component's slimmer banner footprint. Structurally, `Message` + `Action` were re-parented into a
new `Message Row` (horizontal) inside a new `Copy` (vertical) wrapper alongside `Title`. Both new
wrapper frames needed `fills = []` set explicitly — `figma.createAutoLayout()` defaults to an
opaque white fill (a gotcha already documented in `FIGMA-WORKFLOW-NOTES.md` §6 from the Badge
build) — caught via screenshot verification before shipping, not left in.

**`Show Title` default flipped to `true` same day**, per follow-up user request — the two-line
Title + Message look is now the default across all 5 variants (verified via screenshot; icon
recenters correctly against the taller stack). Toggle off per-instance for the original
single-line look.

**Added `Show Close` same day**, per user feedback that both Title and Close were clearly present
in the old card-style Alert (`925:16` — `Show close` boolean + a `"close"` Font Awesome glyph) and
should have been carried over from the start, not just Title. New property: `Show Close` (BOOLEAN,
default **true** — matching parity with the old card Alert's own default and with `Show Title`).
Close icon reuses the same `"close"` Font Awesome 7 Pro glyph name as the old card Alert (renders
as an X), but at this component's own Solid-weight/16px (`Med Solid Icon`) convention rather than
the old card Alert's Regular/22px — kept internally consistent with Alert Banner's own leading
icon rather than matching the card Alert 1:1. Fill bound to `color/text/primary` (severity-
independent, matching the card Alert precedent). Positioned as the third row child, top-aligned via
a per-child `layoutAlign` override so it doesn't follow the row's own center-aligned leading icon.
Hit one bug along the way: setting `Copy`'s `layoutSizingHorizontal` to `FILL` (intending to push
Close to the far right once the banner is stretched full-width) clipped the Message text, because
`FILL` inside a HUG-width base component has no real space to fill — reverted `Copy` to `HUG`;
FILL should be set on real page instances instead, not baked into the base variant. Verified both
`Show Close=true` (default) and `=false` via test instances before removing them.

**Re-positioned same day, per follow-up user request:** Close needed to stay fixed at the banner's
top-right corner regardless of resizing, not drift based on sibling flow width (the FILL-vs-HUG
fix above only solved clipping, not this). Switched Close to `layoutPositioning = 'ABSOLUTE'` with
`constraints = { horizontal: 'MAX', vertical: 'MIN' }` — the same escape-auto-layout-flow pattern
already documented in `FIGMA-WORKFLOW-NOTES.md` §2 for Textarea's resize-grip and Checkbox's focus
ring. `Copy`'s reserved space for Close was moved into the root row's own `paddingRight` (now `16 +
close.width(12) + 8` gap = `36px`, a deliberate composite value, not bound to a single spacing
token) so Title/Message/Action never render underneath the now-absolutely-positioned icon. Verified
by resizing a test instance to `500px` wide — Close tracked to stay `16px` from the new right edge
instead of following the text flow.

**Known limitations:**
1. No direct WebAwesome tag maps to "banner" as its own component — the closest real primitive is
   `wa-callout`. Real dev-facing tag/prop mapping for this BOSS component is unconfirmed — flag
   before dev handoff / Code Connect.
2. Not yet published or Code Connect–mapped.
3. Default variant width hugs content (178px at default text) rather than the old library's fixed
   613px — matches this file's existing atom/molecule convention (compact Alert also hugs content);
   intended to be set to `FILL` width when instanced into a real page layout.

**Audited 2026-09-08 as part of the `(Steve)`-page sweep — no real WA equivalent to diff against**
(confirmed above: closest is `wa-callout`, already documented as structurally incompatible — WA
Callout uses `Variant`×`Appearance`×`Size` with INSTANCE_SWAP content, nothing like this
component's Title/Message/Action/Close pattern). **Documentation drift found and corrected while
auditing, unrelated to WA:** the live component actually has 10 variants — `Intent` × `Appearance`
(`Filled`/`Outlined`), confirmed directly via `compSet.children` — not the 5 (`Intent` only)
documented above and throughout this section. This wasn't caught until this pass; the `Appearance`
axis was apparently added to the live file at some point after this write-up without an update here
— same drift pattern this brief has hit before (Split Button's ID, Alert/Modal/Floating Action
Bar's undocumented existence). Not investigating further or changing the component itself (out of
scope for this pass) — flagging the discrepancy so the "5 variants, Intent only" language elsewhere
in this section is understood as stale, not currently accurate.

**Compact "Alert" component (page `905:598`, two ComponentSets `910:77` and `925:16`) and
"Floating Action Bar" (page `942:2`) also audited 2026-09-08 — no real WA equivalent for either.**
Alert: same `wa-callout` mismatch as Alert Banner above. Floating Action Bar: no matching WA
component exists at all (`search_design_system` for the term returns nothing relevant). No changes
made to either component. **2026-10-08:** `910:77` no longer exists. In `925:16`, Type=Warning's top stroke and
icon moved from the old library's `Color/Alert/warning` to `color/bg/warning/default` / `color/icon/warning`, and the
Type=Error icon moved from `color/text/danger` to `color/icon/danger`. See "Colour role review (2026-10-08)".

**Stale To-Do item found and corrected on Floating Action Bar** while checking every page's To-Do
list for staleness: item 7 flagged that Modal (now Dialog) needed the same `spacing/N`-resolves-to-
`N×4px` fix applied to it and said to "revisit and fix Modal's spacing bindings for consistency."
That's already done — Dialog's own To-Do independently records the identical fix as completed on
2026-07-28, the same day this note was written on Floating Action Bar's page, just never
cross-referenced back. Marked resolved on the page itself.

---

### Tab component (page `3900:2` "Tabs (Steve)", ComponentSet ID `3904:183`)
**Added 2026-09-08.** Three pieces, matching WebAwesome's own three-part split: **Tab**
(ComponentSet `3904:183`, WA: `wa-tab`), **Tab Panel** (Component `3904:186`, WA:
`wa-tab-panel`), and **Tab Group** (Component `3904:203`, WA: `wa-tab-group`) — a composed
example, not its own variant set (same scope decision as Accordion's Group wrapper).

**Source:** checked `search_design_system` scoped to both project libraries first, per this
brief's standing rule. Two real candidates existed for Tab/Tab Group:
1. **Real WebAwesome kit** — `Tab` (componentKey `f29bf46e55895a85d1d3bf4505e0cfa8e6e34a66`, 3
   variants: `Active=False/Disabled=False`, `Active=True/Disabled=False`,
   `Active=False/Disabled=True` — no Active+Disabled combo modeled) and `Tab Group` (componentKey
   `716807692bb148b7148c1d2807f30bc782a6abc0`, `Placement` [Top/Bottom/Start/End] ×
   `Scrolling` [False/True]).
2. **Old Back Office Design Library** — a full BO-specific system: `tab group` (componentKey
   `40119ee6012c39d43b4b160c63e06f7eb8c37bdb`, real `Show Left Scroll`/`Show Right Scroll`
   booleans + `Group Type` [Standard/Closeable]), `Tab Elements` (componentKey
   `961065637de5f635bd8ce079f7b440f16ac165f7`, the per-tab atom, `Tab State`
   [Active/Inactive] × `Icon` boolean), and `Tab Line` (a decorative line-extension component).

Both were imported and screenshotted (reference instances kept in a "Reference only" frame on this
page, `3907:160`, per the standing never-delete-existing-nodes convention). **No dedicated
`Tab Panel`/panel component exists in either library** — confirmed absent via search before
hand-building it, per this brief's standing rule.

**Fixed 2026-09-08 (same day):** the reference area was originally built as a Figma `SECTION`
(`3900:3`) with children positioned by setting `x`/`y` *before* `appendChild` — this produced a
broken export (a `get_screenshot` of the section returned a bounding box stretched back to the
page origin, and two of the five imports visually overlapped on canvas). Rebuilt as a plain
vertical auto-layout frame instead, with each import in its own captioned `label + instance` row
(auto-layout handles spacing, no manual `x`/`y`) — matches the append-before-position rule already
documented for other absolute-positioned children in this file (see
`FIGMA-WORKFLOW-NOTES.md` §2). Re-verified clean with a screenshot before moving on.

**Decision:** built the `Tab` atom's variant axes and default color treatment from the **real WA
kit** (Active × State, State replacing WA's plain `Disabled` boolean to reuse this file's own
Default/Hover/Disabled convention already established on Radio/Switch/Accordion/Dialog — Hover is
synthesized, same as those). Did **not** port the old BO library's scroll-affordance or
Closeable-tab behavior, or its raw active-tab color — see Known Limitations below for why each was
left out rather than silently guessed.

**Structure — Tab:** horizontal auto-layout, `spacing/4` (16px) horizontal / `spacing/3` (12px)
vertical padding, `Subtitle/2` label text. Inactive default: `color/text/secondary`. Hover:
`color/bg/neutral/subtle-hover` fill on the tab itself (reused directly from Accordion's header
hover treatment). Disabled: component-level `opacity=0.6` (same convention as
Button/Split Button/Accordion/Dialog). Active: `color/text/brand` label + a 2px bottom
`color/border/brand` indicator bar (`layoutPositioning='ABSOLUTE'`, anchored bottom, hidden on all
other variants) — matches the real WA Tab Group's own default blue underline styling.

**Structure — Tab Panel:** vertical auto-layout, `spacing/4` (16px) padding all sides, `Body/1`
content text in `color/text/secondary`. No border/background of its own — matches WA's real
minimal scope (content continues visually from the tab strip above it).

**Structure — Tab Group (composed example):** vertical stack of a `Tab Row` (horizontal
auto-layout, 1px `color/border/default` bottom divider) holding 4 `Tab` instances (one
`Active=True`) + one `Tab Panel` instance below, demonstrating the pairing.

**Examples section (added 2026-09-08, frame `Tab / Examples`, `3908:160`):** three realistic
compositions beyond the base variant grid, all built from live `Tab` instances (not detached
copies, so they stay in sync with the component) — (1) an instance of the `Tab Group` component
itself (active tab first), (2) a hand-assembled row with the active tab in the third position, to
confirm the active state isn't hardcoded to "first," and (3) a row mixing a `Disabled` tab in with
`Active`/inactive ones, the combination the base variant grid doesn't show on its own. Positioned
between Documentation and To-Do, matching the order used elsewhere in this file.

**Component properties:** `Label` (TEXT, default "Tab") on the `Tab` ComponentSet, bound across
all 4 variants; `Content` (TEXT, default placeholder copy) on `Tab Panel` — same editable-instance
pattern as Accordion's `Label`/`Content` and Alert's `Message`.

**Known limitations (see the page's own To-Do section, `3905:164`, for full detail):**
1. Scroll affordance (`Show Left/Right Scroll`) from the old BO library not modeled — flag if a BO
   screen has more tabs than fit on one row.
2. Closeable tabs (old library's `Group Type=Closeable`, per-tab close icon) not modeled.
3. **Active-tab color deviates from the old library on purpose:** the old library's own
   `Tab Elements` Active variant uses a raw stroke that resolves to this file's `orange/50`
   (Warning) primitive — confirmed `accent/highlight` is actually pale yellow (`#FFFFB3`) and
   unrelated, so this wasn't an aliased "highlight" token, just a raw orange value. Used
   `color/border/brand` (blue/50) instead, matching the real WA kit's own default and this file's
   established selected-state convention. Flagging for design team confirmation rather than
   silently picking a side, in case orange was actually intentional for tabs specifically.
   **Resolved 2026-10-07 (user decision): Tabs stay blue.** Orange/50 is the checked color for
   Radio/Switch (see Open Questions), but that covers form-control checked states only. Tabs' active
   state stays on `color/border/brand` (blue/50), so the old library's orange tab-active stroke is
   deliberately not ported. No change needed in Figma.
4. Only `Placement=Top` is modeled — the real `wa-tab-group` also supports Bottom/Start/End and a
   `Scrolling` variant; out of scope here, matching this file's other Medium-only/reduced-axis
   scope decisions.
5. Component tag name (`boss-tabs` vs `boss-tab-group`) and real prop/event names unconfirmed with
   dev team.
6. Not yet published or Code Connect–mapped.
7. Focus state / focus ring not yet added (same open item as Button/Dialog).

**Re-audited 2026-09-08 as part of the `(Steve)`-page sweep — confirmed still fully compliant, no
changes needed.** Re-imported the real WA Tab fresh and diffed: `Active`/`State`
(Default/Hover/Disabled) matches WA's `Active`/`Disabled` exactly, same established
State-replaces-Disabled convention as Radio/Switch/Accordion/Dropdown Item.

---

### Colors Foundations page (page `5:2` "Foundations", root frame `701:2`)
**Added 2026-07-17.** A "Colors" documentation section built on the previously-empty Foundations
page, covering 8 hue families / 42 swatches: Brand-Blue, Danger-Red, Success-Green,
Warning-Orange, Neutral-Gray, Base (White/Black), Surfaces, and Accents. Layout mirrors the
Design Library's own Colors page (file `wdwwm6VbBU89GFViEvcfkY`, page "✏️ Colors", frame
`490:205`): a swatch block + variable name + hex + legacy `$brand-*` SCSS alias, grouped by
family. Every swatch rectangle is bound live to its Primitives variable (not a flat hex fill),
so it stays in sync if the token changes.

**Source of truth used:** live-app CSS extracted from the saved `Back Office_Bankrec.html` and
`Back Office_GL_Alltransactions.html` captures (their bundled `styles-*.css`), cross-checked
against BOSS_PD.md / the restaurantui token doc and the Design Library's Colors page. Only
non-legacy categories were included — the Marketing/legacy palette from BOSS_PD.md §4.1 was
deliberately excluded as out of scope for the live app shell.

**Component-scoped grays intentionally excluded:** `gray/spec-dark`, `gray/select-border`,
`gray/select-disabled`, `gray/option-hover`, `gray/combobox-disabled`, `gray/tooltip-bg`,
`gray/tag-resting`, `blue/button-disabled` are component-implementation tokens (Select/Combobox/
Tooltip/Tag specific), not part of the general foundational palette — left off this page by
design.

**Bugs found and fixed while building this page (existing variables, not new — see the
"never modify existing nodes" rule; user explicitly authorized both fixes):**

1. **Brand semantic Light-mode values were scrambled.** `color/bg/brand/default`,
   `color/bg/brand/hover`, `color/text/brand`, `color/border/brand`, and `color/icon/brand` had
   Light-mode values hardcoded to stray orange/magenta raw hex instead of aliasing the correct
   blue primitives. Corrected all 5 to alias `blue/50` (default/text/border/icon) or `blue/30`
   (hover), matching the table above. Also aligned `codeSyntax` on all 5 to the WebAwesome
   role+tint convention (`var(--wa-color-brand-50)`, `var(--wa-color-brand-30)`), matching the
   pattern already used correctly on the danger tokens — previously these 5 used an
   inconsistent legacy `--color-bg-brand-hover`-style syntax. Did not touch the Button
   component's own tokens (`color/bg/button/brand-*`, `683:x` series) — those were already
   correct throughout.
2. **Two Primitives had drifted hex values vs. the live app.** `gray/border` was `#D7D8DC`
   (should be `#D3D8E0`) and `gray/60` was `#8D8D95` (should be `#8D8D90`). Confirmed against
   the live app's own compiled CSS in both HTML captures (`border:1px solid #d3d8e0` appears
   throughout `.boss-table-row` etc.; `--wa-color-gray-60: #8d8d90` is set directly in the
   WebAwesome variable block) — the HTML captures were treated as source of truth over BOSS_PD.md
   for this correction, though BOSS_PD.md's documented values already happened to match. Both
   primitive variables corrected; swatch labels on the Colors page updated to match.

---

## Atomic Design pass (2026-07-20)

**Method:** surveyed all 72 pages of the old Design Library (`wdwwm6VbBU89GFViEvcfkY`) for
atom-tier components (Button, Checkbox, Input, Tag, Divider — already ported into this file
earlier), cross-referenced against WebAwesome's real component catalog and the live codebase
(`restaurantui-token-system-for-ux 1 (1).md` §9). This surfaced one true gap already present in
the old library (Tooltip) and two gaps that exist in neither Figma library but are real,
WA-defined, codebase-used atoms (Radio, Switch). Everything else in the old library (Alert,
Toasts, Empty State, Menu, Table, Drawer, Navigation, Datepicker, etc.) is a molecule/organism —
composed of atoms, not one itself — and was excluded from this pass.

**Icon was evaluated and NOT built as a component.** The old library has no formal Icon
component (only raw Font Awesome exploration/instruction pages), and building one was
considered, but the user's direction instead was a standing policy: **use Font Awesome icons
directly (as literal glyph text, per the established convention from the Split Button caret)
any time a component needs an icon, rather than building/maintaining a separate Icon atom
component.** Apply this to all future component work in this file.

Per explicit user direction, each new atom got its **own page** (matching the existing
one-page-per-component convention — Button, Checkbox, Input, etc. each have their own page),
NOT bundled onto a single shared "Atoms" page. A new divider page `--- Atoms ---` (`741:2`)
was added instead, marking the start of the atomic-tier section in the page list.

### Radio component (page `741:3` "Radio", ComponentSet ID `771:432`)
**Added 2026-07-20, rebuilt from the real WebAwesome library same day (see below).** Sourced from
the real "Web-Awesome-3-Design-Kit-v2-0-0" org library (component key `53761025bdb44a5b9c7a4880b25
681646d038bf0`) via `importComponentSetByKeyAsync` — imported the Appearance=Default/Size=Medium
variants, detached, and rebound colors to this file's tokens. 20px circle (real WA size — the
first draft guessed 14px to match Checkbox and was wrong), 8px gap to label, 1px border
(`gray/border` unselected). A "Focus Ring" element from the kit is present but hidden
(`visible=false`), kept for future focus-state work. Disabled = 0.5 component opacity, imported
directly from the kit's own Disabled variants. Maps to `wa-radio` / `bossRadioGroup`. Real prop
mapping still inferred for `bossRadioGroup` specifically — flag before dev handoff.

**Updated 2026-09-08: Hover variant removed to match WebAwesome exactly.** Now 4 variants =
`Value` (Unselected/Selected) × `RadioState` (Default/Disabled) — down from 6. The real WA Radio
has no Hover variant at all (confirmed by re-importing componentKey `53761025...` fresh and
reading its `componentPropertyDefinitions`: only `Selected` × `Disabled`, plus a `Focused` boolean
and Appearance/Size axes this file already doesn't model). The Hover variant removed here had been
a same-day synthesized addition (darkened border/dot), not something ported from WA — removing it
was requested explicitly, per user direction to make Radio and Checkbox match WA's real state
model rather than this file's own Default/Hover/Disabled convention. No instances referenced the
removed variants (checked before deleting), so nothing else broke.

**A second, undocumented legacy "Radio" ComponentSet was found on this same page** (inside a frame
named "Radio Button", `3897:11001`, ComponentSet `3897:11002`) — an older component using its own
`Status`/`State`/`With Text` properties, never mentioned anywhere in this brief. Its 4 Hover
variants (`State=Hover`) were removed too, per user confirmation, for consistency with the
canonical Radio above — same never-delete-without-confirmation rule applied (only the Hover
variants were removed, not the whole duplicate; the duplicate itself was left in place since
consolidating/removing it entirely wasn't what was asked). While fixing the resulting layout grid,
caught and corrected a row-order bug introduced during this same edit (an early pass put `Status=On`
row before `Status=Off`, which didn't match this legacy set's own pre-existing static row labels
— "Unselected" then "Checked" — before the Hover column was removed; fixed by re-reading the
original label positions and matching row order to them, verified via screenshot).

**Selected-state color: `orange/50` is correct (resolved 2026-10-07).** Found 2026-09-08: the
Selected variant's dot and border were bound to `orange/50` (this file's Warning token), not
`blue/50` as this section previously documented. Confirmed via `boundVariables` inspection. The
user ruled 2026-10-07 that **orange/50 wins** — it is the intended checked color for form controls,
not drift. Radio now binds `color/bg/control/checked` + `color/border/control/checked` (both alias
`orange/50`, added in the 2026-10-06 token audit) instead of the primitive. Documentation that says
`blue/50` for Radio's selected state is wrong.

**Updated 2026-11-23 (Steve): brand blue + Button appearance, in the library.** Supersedes the orange ruling
above (orange 2.32:1 and the `#d3d8e0` ring 1.43:1 fail WCAG 2.1 AA 1.4.11). Steve chose to apply it to the
library now rather than wait; Liz Cole's review is still pending (see page `5689:2`). Changes to `771:432`:
- Default variants rebound: checked ring `color/border/brand`, dot `color/bg/brand/default`, unchecked ring
  `gray/55` primitive (4.67:1; a semantic `color/border/control` token is still to be added).
- New `Appearance` axis (Default/Button), now 8 variants. The 4 Button variants were cloned from the approved
  brand blue Radio Button copy (`5703:34`, `5703:37`, `5703:40`, `5703:43`): selected = `color/bg/brand/default`
  fill, `color/text/button/on-fill` label (9.54:1), unselected border `gray/55`.
- New properties `Button Label` (TEXT, `Button Label#5703:0`) and `Focused` (BOOLEAN, `Focused#5703:5`), bound
  on the Button variants only. Default labels are still edited through the exposed nested Control Label, and
  the Default Focus Ring stays hidden and unbound as before.
- Radio Group (`4754:381`): its 12 button items, plus 1 instance-swap override in its Examples section, were
  swapped from Radio Button to Radio Appearance=Button. Labels, corner radii and visibility bindings were
  checked unchanged after the swap. Radio Button (`4754:176`) is no longer used anywhere in the file; it is
  marked deprecated (description and canvas heading) but **not deleted** until Steve confirms.
- Radio page doc text and section sizes updated. Switch is still orange.

### Checkbox component (page `441:270` "Checkbox (Story Written)", ComponentSet ID `447:306`)
Predates the "Steve" atomic-design pass (a "Story Written" page, not sourced via the WA-first
workflow) — no full write-up exists elsewhere in this brief, so only the 2026-09-08 update is
logged here.

**Updated 2026-09-08: Hover variant removed to match WebAwesome exactly.** Now 5 variants =
`Value` (Unchecked/Checked/Indeterminate) × `CheckboxState` (Default/Disabled) — down from 8
(`Indeterminate × Disabled` was already missing before this change, unrelated to Hover). Confirmed
via a fresh import of the real WA Checkbox (componentKey `3138840ee64036e9107e11fe5c466b7cbd7e2ac9`)
that it has no Hover variant either — only `Checked`/`Indeterminate` × `Disabled`, plus a `Focused`
boolean and Size/Hint axes this file doesn't model. No instances referenced the removed variants.

**Trade-off worth flagging, not silently dropped:** this component's Hover variant wasn't
arbitrary — its own documentation recorded that it was added specifically because "the real
deployed styleguide shows a subtle border darken on Unchecked+Hover that the canonical Figma
reference itself doesn't show," i.e. it was closing a real design-vs-implementation gap against
the live app. Removing it to match WA exactly reopens that gap: the live app may still visually
darken the checkbox border on hover, and this Figma component no longer represents that. Flagging
for design team confirmation — if that live hover behavior should be preserved, it likely belongs
as a dev-side CSS rule outside the design system rather than as a Figma variant, but that's a call
for whoever owns `boss-checkbox`, not something to assume here.

**Updated 2026-11-23 (Steve): brand blue, matching Radio and Switch.** Checked and Indeterminate box fill
(`447:283`, `447:295`) moved from `color/bg/warning/default` (the warning orange, 2.32:1 with the white check)
to `color/bg/brand/default` (9.54:1). Unchecked Default border (`447:274`) moved from `color/border/default`
`#d3d8e0` (1.43:1) to `gray/55` (4.67:1). Disabled variants unchanged (exempt from contrast). The two
`Checkbox/…/Focus` components on the Tabbing Focus State Guidelines page (`1100:2`, `1100:6`, no instances)
were updated to match. Doc text on the page updated. Pending Liz Cole's review.

### Dialog component (page `934:6` "Dialog", Component ID `934:423` — was ComponentSet
`934:427` before the 2026-09-08 rebuild below)
No full write-up existed elsewhere in this brief before this audit (see the page-list entry above
and the earlier Modal→Dialog rename note) — logged in full here.

**Audited 2026-09-08 against the real WA Dialog per the new variant-fidelity rule (see "Reference
libraries" section above).** Re-imported the real `wa-dialog` fresh (componentKey
`4cdf6da8c1b7462e4e3ee6a2ae2f9aa854deef70`) and found a structural mismatch, not just a missing
option: **the real WA Dialog is not a ComponentSet at all — it's a single Component** with
independent boolean properties (`With Header`, `With Header Actions`, `With Footer`) plus
INSTANCE_SWAP slots (`Header Actions`, `Footer`, `Body`, `Label`). This file's Dialog modeled the
same 2×2 Header/Footer space as a **4-variant ComponentSet** instead (pick one of 4 pre-built
layouts) — functionally equivalent coverage, but a different property model than what a real
`wa-dialog` instance actually exposes.

**Converted to match, per explicit user direction:** took the "Header=with-header,
Footer=with-footer" variant (the only one with all three sections present) as the base, deleted
the other 3 variants (confirmed zero instances referenced any of the 4 first), and added two real
`addComponentProperty` BOOLEAN properties — `With Header` and `With Footer` — bound to the Header
and Footer frames' `visible` via `componentPropertyReferences`. `Title`/`Message` TEXT properties
carried over unchanged. `With Header Actions` + the INSTANCE_SWAP slots remain unmodeled — that was
already a flagged, documented gap (page's own To-Do item 1) before this pass, not something newly
discovered, and converting Header/Footer to booleans was the specific, scoped change confirmed —
not a full parity rebuild.

**Found and fixed a real bug surfaced by the conversion, not just a structural change:** the
original 4-variant design had Header→Body spacing owned entirely by `Header`'s own bottom padding
(bound to `spacing/3`, 12px). Once Header could be hidden via a boolean on the *same* Body frame
(rather than a dedicated headerless variant with its own hand-tuned padding), hiding it left Body's
content flush against the top edge with zero spacing — confirmed via test instance + screenshot,
not assumed. Fixed by relocating that 12px to Body's own top padding (`paddingTop`, bound to the
same `spacing/3` variable) and zeroing Header's bottom padding — verified the "with everything"
total height is byte-for-byte unchanged (167px, matches the original spec) and all 4 boolean
combinations render correctly via test instances (removed after verifying) before considering this
done. See [FIGMA-WORKFLOW-NOTES.md §7](FIGMA-WORKFLOW-NOTES.md#7-checking-and-fixing-variant-model-drift-against-the-real-wa-kit)
for why this kind of "spacing owned by the sibling that goes away" bug is worth checking for
whenever a variant-driven show/hide is converted to a boolean-driven one.

**Also hit and fixed a page-documentation clipping bug while updating this component's own on-canvas
To-Do text** (unrelated to the Dialog structure itself, but found in the process): the To-Do frame
uses `layoutMode='NONE'` with `clipsContent=true`, not auto-layout — appending text grew the text
node but not its parent frame, silently clipping the new content at the old bottom edge.
`get_screenshot` reported the frame's stale (too-small) dimensions and looked fine without opening
the actual image. Fixed by resizing the frame explicitly to the text's new bottom edge + margin.
Documented as a new gotcha in `FIGMA-WORKFLOW-NOTES.md` §7.

### Switch component (page `741:4` "Switch", ComponentSet ID `775:666`)
**Added 2026-07-20, rebuilt from the real WebAwesome library same day (see below).** Sourced from
the real "Web-Awesome-3-Design-Kit-v2-0-0" org library (component key `02ffbeb3bc023ecbed752329cd
c9381c022a5860`) — imported the Size=Medium variants, detached, rebound colors. Track: 35×20px pill
(real WA size — the first draft guessed 36×20 and was close but not exact), 12px thumb at 4px
inset (first draft used 16px/2px). Off = white track + `gray/70` border/thumb. Focus Ring
preserved but hidden. Disabled = 0.5 opacity, from the kit's own Disabled variants. Maps to
`wa-switch` — flagged as "next up" before this pass. Real prop mapping unconfirmed — flag before
dev handoff.

**Updated 2026-09-08: Hover variant removed to match WebAwesome exactly.** Now 4 variants =
`Value` (Off/On) × `SwitchState` (Default/Disabled) — down from 6. Confirmed via a fresh import of
the real WA Switch (componentKey `02ffbeb3bc023ecbed752329cdc9381c022a5860`) that it has no Hover
variant either (only `Checked` × `Disabled`, plus a `Focused` boolean and Size/Hint/Required axes
already out of scope here). No instances referenced the removed variants.

**While fixing this, also corrected a factual error in the component's own documentation text**
(not the component itself): the description previously claimed "On = `blue/50` track," but the
On-state track is actually bound to `orange/50` — confirmed via `boundVariables` inspection.
**Resolved 2026-10-07: orange/50 is the intended On color** (user ruling; see Open Questions). The
track now binds `color/bg/control/checked`, which aliases `orange/50`.

**Updated 2026-11-23 (Steve): brand blue, matching Radio.** Supersedes the orange ruling. On: track fill
`color/bg/brand/default`, track stroke and thumb ring `color/border/brand` (and the hidden Focus Ring). Off: track
stroke and thumb `gray/55` (4.67:1), replacing `#dfe0e3` (~1.3:1, failed 1.4.11). Doc text on the page updated.
Pending Liz Cole's review.

**Orange audit, 2026-11-23** (live read of fills/strokes on all 61 non-divider pages incl. archive, main nodes only, not instance
sublayers; plus a variable scan). Orange variables: primitives `orange/30/40/50/70`; `color/bg/warning/default`
and `/hover`, `color/text/warning`, `color/border/warning`, `color/icon/warning`; `color/bg/control/checked` and
`color/border/control/checked`. No orange paint styles. Where orange is still used:
- **Checkbox (`447:306`) checked and indeterminate fill = `color/bg/warning/default`** (not even the control
  token), with a white check (2.32:1); unchecked border `#d3d8e0` (1.43:1). Fails 1.4.11 the same way Radio did.
  Same on `Checkbox/Checked/Focus` (`1100:6`, Tabbing Focus State Guidelines page). **Fixed same day** (see the Checkbox section).
- **Badge (`1528:4591`) Warning:** resolved 2026-12-09. Accent (white on `#fa9016`, 2.32:1) was removed; the only
  look left is Filled (`text/warning` `#a85800` on `#fff2df`, 4.68:1), which passes.
- Warning icons / borders at `#fa9016` on white (2.32:1, under 3:1): Callout (`1621:156`), Toast Item (`4384:162`,
  icon, accent bar, progress ring), Field Message (`5326:21185`, icon; its text uses `text/warning` and passes).
  The text carries the meaning in each, so the icon is supplementary, but a stronger `icon/warning` would remove doubt.
- Expected / no action: Foundations and Colour Roles swatches, Icons colour-roles frame, Tabs "Reference only"
  frame (raw `#fa9016`), the review-note border on `5689:2`, deprecated Radio Button (`4754:176`, unused),
  archived Alert (`925:16`).
- `color/bg/control/checked` and `color/border/control/checked` are now used only by the deprecated Radio Button
  and the Colour Roles swatches.
- The "Current vs proposed" panel on `5689:2` was built from library instances, so it turned blue when Radio
  changed; its Current side (`5690:100`) was detached and rebound to the orange tokens to keep the comparison.

**Control colour tokens, 2026-11-23 (Steve, [BOPD-3156](https://diningalliance.atlassian.net/browse/BOPD-3156)).**
Live read of Radio (`771:432`), Checkbox (`447:306`), Switch (`775:666`) and the Radio Group (`4754:162`) and
Radio Group Brand Blue (`5689:2`) pages, then token changes in Figma and `tokens.json`:
- Checked/selected is brand blue everywhere on the library components (`color/bg/brand/default`,
  `color/border/brand`), so no new checked token. Radio Group instances inherit it from Radio.
- **New `color/border/control`** (`VariableID:5711:553`, Color collection, stroke scope): Light `gray/55`
  `#737380` (4.67:1 on white), Dark `gray/60` `#8d8d90` (5.84:1 on the dark surface `#060d21`). WEB syntax
  `var(--boss-color-border-control)`. This is the token the Liz review note suggested.
- **Rebound from the `gray/55` primitive to `color/border/control`** (main components only, live read-back
  confirmed): Radio Control strokes on the 4 unselected variants (`771:39`, `771:62`, `5703:34`, `5703:37`),
  Checkbox Unchecked/Default box (`447:274`), Switch Off Track stroke (`775:499`, `775:543`).
- **Deprecated, not deleted:** `color/bg/control/checked` and `color/border/control/checked` (variable
  descriptions say DEPRECATED; they were not renamed or repointed, so the orange "Current" comparison on `5689:2`
  and the deprecated Radio Button keep working). Deleting them needs confirmation.
- `tokens.json`: added `boss-color-border-control` (FIGMA-ONLY); the two control-checked entries marked
  DEPRECATED. 82 colour tokens now.
- **Not changed:** the Switch Off Thumb is a fill still bound to the `gray/55` primitive (`775:500`, `775:544`);
  the Radio Group Brand Blue proposal page copies (`5689:3`, `5689:22`, `5689:35`) and the two Checkbox Focus
  components on the Tabbing Focus State Guidelines page (`1100:2`, `1100:6`) were not rebound (not read this
  session); the old Radio Button (`4754:176`, deprecated) keeps `color/border/default`. Focus ring stays below 3:1.
- Dev ask in BOPD-3156 (Tom Horn): add `--boss-color-border-control` to `_roles.scss`, and confirm the checked colour
  boss-switch and boss-checkbox render in code.

**Two more control variables, 2026-11-24 (code PR #10587, BOPD-3156).** Created only, nothing rebound (live read):
- `color/border/control-hover` (`VariableID:5725:2`, stroke scope): Light `gray/50` `#5f6272` (same as
  `color/text/secondary`), Dark `gray/70` `#9a9aa3`. WEB `var(--boss-color-border-control-hover)`. **No layer to
  rebind yet:** the Checkbox Hover variant was removed 2026-09-08, so design must add one first.
- `color/bg/control/thumb` (`VariableID:5725:3`, fill scope): Light `gray/55` `#737380`, Dark `gray/60` `#8d8d90`.
  WEB `var(--boss-color-bg-control-thumb)`. To rebind by Steve: Switch Off Thumb `775:500` (Default) and `775:544`
  (Disabled), still on the `gray/55` primitive.
- Dark values were chosen to match `color/border/control` and `color/text/secondary`; confirm against code.
- `color/border/brand` is `#23408f` (`blue/50`) in Figma, not the `#1F3A5F` in the PR brief; to confirm.
- Disabled and checked today (live read): Checkbox `447:290` grey `color/bg/input/disabled` `#dfe0e3`, label
  `color/text/disabled`, no node opacity; Radio `771:429`, Radio Button `5703:43` and Switch `775:663` are brand blue
  at 50% node opacity. Matches code; design to decide whether all three should match.
- **Decision 2026-11-30 (Steve): all three match Web Awesome's default.** Checkbox Unchecked/Disabled (`447:279`) and
  Checked/Disabled (`447:290`) now keep their normal colours (box `447:280` stroke `color/border/control`, box
  `447:291` fill `color/bg/brand/default`, labels `447:281`, `447:293` `color/text/primary`) and fade the whole variant to
  50% node opacity, like Radio and Switch. Checkbox set description updated. Read back live and screenshot checked.
  Code (local, uncommitted on the orderly PR branch `steve/BOPD-3156-control-colours-brand-blue`): removed the two
  disabled overrides in `checkbox.scss` and updated `components.md`.

**Re-audited 2026-09-08 against the real WA Switch, per the new variant-fidelity rule — found fully
compliant, no changes needed.** `Value` × `SwitchState` (Off/On × Default/Disabled) matches WA's
real `Checked` × `Disabled` axes exactly for the Medium size this file models (Small/Large are an
established, documented out-of-scope decision, not a gap). No further action taken.

### Tooltip component (page `741:5` "Tooltip", ComponentSet ID `3925:3223` — was `769:16`
before the 2026-09-08 rebuild below)
**Added 2026-07-20, rebuilt from the real WebAwesome library same day (see below).** Originally
ported from the old Design Library's own Tooltip component (page "Tooltip", `14108:1490`, 12
placements) but hand-rebuilt from CSS research first — wrong twice (triangle-polygon arrow, then
corrected-but-still-approximated padding/radius). Final version sourced from the real
"Web-Awesome-3-Design-Kit-v2-0-0" org library (component key
`7225dad6ddab3242ed9a0d8aaf53023f172d50f0`) — imported Top/Bottom/Left/Right variants, detached,
rebound colors to `gray/tooltip-bg`. Real structure: a "Body" frame (3px corner radius — the
CSS-research draft guessed 4px) plus a separate "Arrow Placement" frame containing an 8.48px
square rotated 45° (arrow-size 6px × 0.7071 × 2, overlapping the body edge so only the tip
shows). No interaction states apply (a tooltip has no persistent state, only shows/doesn't). Maps
to `wa-tooltip`.

**Updated 2026-09-08: expanded to all 12 real WA placements + `With Arrow`, per explicit
direction to match WebAwesome exactly** (this component had no Hover to remove — the ask shifted
to closing the previously-documented "simplified from 12 to 4" gap instead). Now `Placement` has
12 options (added `Top Start`/`Top End`/`Bottom Start`/`Bottom End`/`Left Start`/`Left
End`/`Right Start`/`Right End`) plus a `With Arrow` boolean (default true, toggles the Arrow
Placement frame's visibility — verified by test instance: hiding the arrow correctly collapses
component height from 35px to 29px).

Built the 8 new variants by **reading the real WA kit's actual layout properties instead of
reverse-engineering pixel offsets**: confirmed via a fresh import that "Arrow Placement" is a
real auto-layout frame (`HORIZONTAL` for Top/Bottom, `VERTICAL` for Left/Right, 6px padding) whose
`primaryAxisAlignItems` is `CENTER`/`MIN`/`MAX` for the base/Start/End variants respectively —
confirmed this file's own existing Top/Bottom/Left/Right variants already carried the same
auto-layout structure over from their original 2026-07-20 WA import. So each new variant is just a
`clone()` of the matching base direction with `primaryAxisAlignItems` changed to `MIN`/`MAX` — no
manual arrow-position math, and Figma's auto-layout guarantees pixel-correct results regardless of
this file's wider placeholder text vs WA's own. Verified both a Top Start and a Left Start clone
visually before combining everything.

**Hit two bugs while recombining the 4 originals with the 8 new variants into one ComponentSet:**
1. `combineAsVariants` produced the malformed-property-name bug already documented in
   `FIGMA-WORKFLOW-NOTES.md` §2 — the 4 *original* variants (which had been variants of the old
   set) came out named `=Tooltip, =Top` etc., while the 8 fresh clones stayed clean. Fixed by
   renaming the 4 malformed children back to `Placement=Top` etc. directly, per that doc's own
   prescribed fix.
2. Reading `componentPropertyDefinitions` in the *same* `use_figma` call as the `combineAsVariants`
   that produced the set threw `"Component set has existing errors"` and rolled back the entire
   script (transactional rollback, not a partial failure) — moving that read to a separate,
   subsequent call succeeded once the malformed names above were fixed. Worth flagging as a timing
   quirk: don't chain a property-definition read immediately after combining variants in one script.
3. The rebuild also left the new ComponentSet as a page-level sibling of the old "Tooltip" `SECTION`
   instead of re-parented into it (the original had been pulled out during the rebuild and never
   put back) — caught via a page-layout check, not a screenshot; fixed with `section.appendChild()`
   and a section resize before it could ship looking broken.

**Update 2026-10-13:** the remote Text Node is gone from Tooltip. All 12 variants now use a local `Tooltip Content` component (`5346:209` on the Tooltip page: Body/2, `color/text/on-filled`, hugs the text up to 240px then wraps) and its text is exposed on instances (`isExposedInstance`). Swapping the nested instance dropped every existing text override, so each Tooltip instance in the file had to be re-set; the 7 found were restored. **Radio and Switch, same day:** their 8 variants now use a local `Control Label` (`5350:235` on the Radio page: Roboto 16 / 120%, `color/text/primary`, label text exposed). The Switch label was bound to the remote WA variable `Form Control/Value/Color` (#1B1D26); it is now `color/text/primary` (#181920), a barely visible shift. 12 `Option N` labels in the Radio Group were restored. **Correction 2026-10-14:** the remote Text Node counts under Callout, Details, Tree Item, Checkbox and Tab are inside Web Awesome "Reference only" copies, not our live components (0 in every live variant; see page "Remote Text Node Audit (Steve)"). Only four hover components that are on no page (`Radio/Unselected/Hover`, `Radio/Selected/Hover`, `Switch/Off/Hover`, `Switch/On/Hover`).

**`Content` is not exposed as a component property** — attempted adding one, but Figma rejects
binding a TEXT property to a nested `INSTANCE`'s internal text node. Same constraint already
applies to Radio's `Label` and Switch's `Label` (neither expose a text property either, for the
same reason) — editing tooltip copy today means double-clicking into the instance directly.
Flagged as a real gap, not silently worked around: detaching the Content instance would enable a
proper `TEXT` property, but that trades away the "real WA instance, not hand-rebuilt" provenance
for an editing convenience — a call for design team, not assumed here.

**Fixed 2026-07-20 (post-build bugs, three rounds):**

1. All three ComponentSets (Radio, Switch, Tooltip) were initially clipping some variants.
   Root cause: (a) Radio/Switch variant components were built by setting `layoutMode` directly
   rather than via `figma.createAutoLayout()`, leaving `counterAxisSizingMode` stuck on `FIXED`
   at Figma's 100px component default instead of hugging content; (b) after
   `combineAsVariants()`, variants were manually repositioned into a grid but the ComponentSet
   frame itself was never resized to match, so it kept its combine-time bounding box and
   clipped anything positioned outside it. Fixed by setting `counterAxisSizingMode = 'AUTO'` on
   each variant and resizing each ComponentSet.
2. The first fix's section resize introduced a second bug: the containing Section's size was
   computed from the ComponentSet's own `width`/`height` only, forgetting the ComponentSet
   itself sits at an offset (x=60, y=70) inside the section — so the sections were resized
   *smaller* than the offset + content actually needed, making Radio/Switch worse and leaving
   Tooltip's height ~10px short. Fixed by computing section size as `set.x + set.width + margin`
   / `set.y + set.height + margin` for all three.
3. The Tooltip arrow itself was wrong from the original build — a hand-drawn 3-point polygon
   triangle with buggy positioning, not matching WebAwesome/Shoelace's real popup-arrow
   mechanism. Researched the actual Shoelace/WA source (`popup.styles.ts`,
   `tooltip.styles.ts`, `light.css` theme tokens) and rebuilt to match exactly: the arrow is a
   **6px square rotated 45°** (a diamond, not a triangle) — size = `arrow-size × 0.7071 × 2`,
   same fill as the body, inserted *behind* the body in child order (z-index equivalent) so only
   the near tip pokes out past the body edge. Also corrected padding and font-size to the real
   Shoelace token defaults.
4. **Root-cause fix, not just a patch:** all three components (Tooltip, Radio, Switch) were
   hand-rebuilt from CSS/web research instead of sourced from Figma directly — even after the
   CSS-accurate tooltip-arrow fix, this was still "building our own thing" rather than using the
   authoritative design asset. Checked `get_libraries` on this file and found a real
   **Web-Awesome-3-Design-Kit-v2-0-0** library already available in the org (not yet added to
   this file) with real Tooltip, Radio, and Switch component sets. Replaced all three hand-built
   components with real imports: `figma.importComponentSetByKeyAsync()` → picked the needed
   variants → `createInstance()` → `detachInstance()` → rebound colors from the kit's own
   variables to this file's tokens (gray/tooltip-bg, gray/border, blue/50, gray/70) → text
   swapped to this file's Roboto. This is real, more precise geometry than any hand-built
   version: Tooltip body corner radius 3 (was guessed as 4), Radio circle 20px (was built at
   14px to match Checkbox — now bigger, matching WA proper), Switch track 35×20px with a 12px
   thumb at 4px inset (was hand-built at 36×20/16px). A "Focus Ring" element exists in the real
   Radio/Switch components (hidden, kept for future focus-state work) that wasn't in the
   hand-built versions at all. Hover states still had to be synthesized (the real WA kit doesn't
   model Hover as a variant) by darkening border/fill colors, consistent with this file's
   Default/Hover/Disabled convention from Checkbox.

Verified visually — all three components fully contained in their sections, real geometry
throughout, no more hand-approximated shapes.

---

## Token-binding audit + fix pass (2026-10-06)

**Jira:** [BOPD-1043](https://diningalliance.atlassian.net/browse/BOPD-1043) (Done). It relates to BOPD-929, which compares variable values against code, and to BOPD-1041, which tracks the code roles for the new control/checked tokens.

Every component on 29 pages was walked for: raw (unbound) colors, direct Primitive bindings
instead of semantic Color tokens, variables bound from another library, unbound padding/gap/radius,
text with no style or a legacy style, and effects with no effect style. Nested instances were
skipped (their own component owns them), and so were doc frames.

**Scope (user decision):** core 0.1 components only. **Not edited:** Datepicker (Priscilla's WIP,
~440 findings), Reporting Table (Chance reviewing, ~24), `[Deprecated] Drawer` (`54:62`), and FAB
Iterations 1–3. Already clean before the pass: Accordion, Tabs, Popover, Card, Toast.

**Decisions (user, 2026-10-06):**
- **Legacy text styles → new token styles.** Body 2→Body/2, Body 1→Body/1, Subtitle 1→Subtitle/1,
  Link→Body/2, Small Button→Caption (same Regular 12). Letter-spacing is identical. Line-height goes
  from auto to the code values (Body/2 = 20px), so Select/Input/Textarea/Radio Group etc. grew a few px.
- **Off-scale values snap to the nearest token:** gaps 2→4 (Select, Input, Radio Group), Switch gaps
  7→8 and 1.6→4, Tooltip padding 3.5→4 and 7→8, Alert Banner padding 36→32 (`spacing/8`), Checkbox
  and Drawer Body scroll-thumb radius 2→3 (`radius/s`). Every affected component was screenshotted
  and none broke. *Gotcha:* a nearest-value snap sent Dialog's 999 pill radius to `radius/xl` (16),
  because 999 is numerically nearer 16 than 9999. It was corrected to `radius/full`. Treat any
  radius ≥ 100 as "full", not as a number to snap.
- **New semantic tokens `color/bg/control/checked` + `color/border/control/checked`.** Both alias
  `orange/50` in Light and Dark. Radio and Switch now bind to them instead of the primitive.
  **Code has no matching `--boss-color-*` role yet.** Tracked in BOPD-1041.

**Rules applied:** colors with an exact semantic hex match were bound by role (text→`color/text/*`,
strokes→`color/border/*`, fills→`color/bg|surface/*`, icons→`color/icon/*`). A component-name hint
broke ties (Split Button → `color/*/button/*`). Horizontal padding on a control whose height is
bound to `height/control/X` used `padding/control/X`; everything else used `spacing/*`. Button,
Dropdown, Split Button and Badge labels have no matching text style (Medium 12/16/20), so they bind
`font-family/body` + `font-weight/*` + `font-size/*` instead. Badge was set in **Inter** Semi Bold;
it is now Roboto Medium via those variables. Split Button's Disabled variants had picked
brand-default by hex (raw brand at 60% opacity), so they were moved to the `brand-disabled` tokens
to match Button and Dropdown Trigger.

**Approximate fix counts:** ~280 color, ~550 spacing, ~600 radius, ~200 text-style swaps,
~160 text-variable binds.

**Left as-is, no token exists (deliberate translucency or no local equivalent):**
- ~~Alert (compact, `910:77`/`925:16`): `#ffc061` warning fill on 2 layers. It came from the old
  library's `Color/Alert/warning`, and no local token has that value.~~ **Resolved 2026-10-08**: rebound to the
  warning roles (colour role review Q2: yellow folds into orange warning). `910:77` no longer exists.
- Badge "Pulse Glow" `#23408f` @ 35%. Drawer Body scroll thumb `#000000` @ 25%.

## Colour role review (2026-10-08)

**Source:** engineering's `designer-role-review.md` (RestaurantUI colours with no `--boss-color-*` role). It was
answered in `~/Downloads/designer-role-review-decisions.md` and `.csv` (190 rows: 155 fold, 15 new, 10 merge, 9 keep,
1 delete), with the original's Decision column filled in. The decision boards are in Figma file
`nUcfpYzFFnK5yM6P60J7TQ` ("designer-role-review-decisions"), one page per question.

**The 7 designer decisions:**
1. **Contrast: darken text role values** rather than adding `*-strong` roles. Danger text → red/30, warning text
   → orange/30 (#a85800), tertiary → gray/55 (#737380). Only the text roles change; bg, border and icon keep the
   vivid values.
2. **Warning yellow #ffc061 folds into the orange warning family.** No caution roles.
3. **#0071ce folds by purpose** (link / brand / focus). No info status family and no Info Callout variant.
4. **Payroll status:** colour only where action is needed. Finished → text-secondary, late (both) → danger, due
   today → warning, not due → tertiary.
5. **Divider:** brand-subtle retired, `border/secondary` = #9a9aa3.
6. **`$marketing-*` palette: KEEP everywhere** (designer chose this over the recommendation to fold it in
   product screens). The eight colours stay raw and outside the role system.
7. **`border/strong` = #18191d** (same primitive as `text/primary`), not #000000.

**Applied in this file:** Primitives and Color additions plus the two value changes listed in the Variables
section. Divider and Alert edits are below.

**Divider (`601:9`):** added a `Color` variant property: Default (`color/border/neutral`, matching code default
`BrandColors.DarkGreyBorderGrey` #d3d8e0; previously `color/border/select` #d7d8dc), Strong, Secondary and Inverse,
giving 8 variants. In code these are `colorInput` values, not variants. brand-subtle was never a Figma variant,
so nothing was deleted. The 9 existing instances map to Default. A locked dark backdrop rectangle sits behind the
Inverse row in the Divider section, for documentation only. The component description is updated.

**Open:**
- Add `orange/30` / `gray/55` to `_colors.scss` and the new `--boss-color-*` roles to `_roles.scss`
  (engineering).
- `color/shadow/*` have no effect styles yet. Offsets and blur for sm/md/lg still need defining.
- Dark values of the 13 new variables are best guesses (no dark theme in code).
- ~~File-wide scan for icons bound to `color/text/danger|warning`~~. **Done 2026-10-08** (52 pages): 39 icons, all
  in main components. The 6 Select/Combobox Error-state warning icons were rebound to `color/icon/danger`. Code
  has no icon there; `boss-select`/`boss-combobox` `.invalid` colours border, focus ring and hint with raw
  `$brand-warn` #fa1616. The 33 Badge (Warning/Danger Start/End icons) and Dropdown Item (Variant=Danger)
  icons first stayed on the text roles to match their inline labels. **Changed 2026-10-09** (colour review, decisions H2):
  all 33 glyphs (Badge 24, Dropdown Item Danger 9) now use `color/icon/danger` / `color/icon/warning` (plus the 12 Badge Success icons → `color/icon/success`, same value), so they stay bright
  while the labels take the darker text colour. In code these icons probably inherit `currentColor` from the label (not verified), so
  wiring needs an explicit icon colour for them to match. **Resolved 2026-10-08:** those 6 warning icons were
  then deleted (user-confirmed) so the Error states match the code: hint/error text only. The Combobox / Field `error-message` text
  (`731:34`, `3541:288`) was bound to `color/border/danger` and was rebound to `color/text/danger`, matching Select.
- Not yet published.

---

## Publish & Code Connect audit (2026-07-22)

**Trigger:** user asked to audit every `(Steve)`-labeled component — check that Code Connect
points at a real production component rather than defaulting to "generic WebAwesome," confirm
each component is published (a hard prerequisite for Code Connect), and confirm the component is
readable by developer AI agents via `get_design_context`.

**Scope found:** 6 `(Steve)` components, not the 5 this brief had previously logged — `Dropdown
(Steve)` / `Dropdown Trigger` (page `468:2`, ComponentSet `472:74`) was undocumented until
this pass (see Pages list above).

**Findings before any fix:**
- **None of the 6 had any Code Connect mapping at all** — `get_code_connect_map` returned `{}`
  for every one. The "generic WebAwesome" concern was directionally right but understated the
  actual risk: with no mapping, `get_design_context`'s fallback auto-generates raw React+Tailwind
  JSX straight from layer geometry — the wrong framework entirely for this codebase (Angular +
  WebAwesome custom elements/SCSS, not React+Tailwind).
- **Publish status was the real blocker.** Radio (`771:432`), Switch (`775:666`), and Tooltip
  (`769:16`) had **never been published** — confirmed via `getPublishStatusAsync()` returning
  `UNPUBLISHED`. Button (`455:92`, now `3941:32`) and Split Button (`540:7`) were published but `CHANGED` (local
  edits since last publish). Dropdown Trigger (`472:74`) was the only one `CURRENT`.
- Empirically confirmed `add_code_connect_map` hard-fails on unpublished components: `"Published
  component not found. Please make sure component/component set is published before mapping."`
  Code Connect cannot be wired up before publishing — there is no workaround.
- **No tool available (Plugin API or Figma MCP) can execute Figma's "Publish" action.** It is a
  manual step only available in the Figma app UI (Assets panel or toolbar Publish dialog,
  requires publish rights on the team library). The user published Button, Split Button,
  Dropdown Trigger, Radio, Switch, and Tooltip manually; confirmed all 6 as `CURRENT` afterward.

**Code Connect mappings applied (2026-07-22, via `add_code_connect_map`, label `Web Components`),
using documented tag names only — NOT verified against real RestaurantUI source files (user
explicitly chose to skip source verification since the repo isn't checked out in this workspace):**

| Component | Node ID | Mapped source |
|---|---|---|
| Button | `3941:32` | `orderly-button` |
| Split Button | `540:7` | `orderly-split-button` |
| Dropdown Trigger | `472:74` | `boss-dropdown + orderly-button (with-caret trigger)` |
| Radio | `771:432` | `bossRadioGroup (wa-radio)` |
| Switch | `775:666` | `wa-switch` |
| Tooltip | `769:16` | `wa-tooltip` |

**Verified post-fix:** `get_design_context` on all 6 now returns `import <Component> from
"<mapped source>"` wrapped in `<CodeConnectSnippet>`, confirming a developer AI agent reading
these nodes gets the real production reference instead of the raw-geometry fallback.

**Follow-up still open:** the mappings above trust the tag names already written into each
page's own documentation text. They have not been checked against actual `boss-*`/`orderly-*`
source files in the RestaurantUI repo. Do this before treating any of the 6 as fully dev-ready
(see Open questions below).

---

### Toast component (page `4381:162` "Toast (Steve)", ComponentSet `4384:162` "Toast Item")

**Added 2026-09-17.** First component in the build order built with no directly-named match in
either project library — `search_design_system` scoped to both found an old Back Office "toast"
component (4-value `Type`=Success/Warning/Info/Error, no Brand/Neutral, no accent-bar/progress-ring
anatomy) and the real WA kit's closest primitive is "Callout" (no toast-specific structure at all).
Per the "match WA's variant model, not just geometry" rule, went to the real `wa-toast-item` docs
(https://webawesome.com/docs/components/toast-item/) and screenshotted its live rendered examples
directly rather than building from either library match or from memory.

**5 variants** = `Variant` (Neutral **[default]**/Brand/Success/Warning/Danger) — order and default
both taken from the real component (WA defaults `variant="neutral"`), a deliberate departure from
this file's usual Brand-first convention (Alert Banner/Callout) in favor of matching the real
default state exactly.

**Structure per variant:** colored 4px accent bar (full height, left edge) + optional leading icon +
message text (fills remaining width) + always-visible close button. Icon and accent bar share the
same variant color token (`color/icon/{variant}`, falling back to `color/icon/default` for Neutral —
no `color/icon/neutral` token exists, same fallback Alert Banner uses). Close icon uses
`color/text/primary` (severity-independent), reusing Alert Banner's exact close-icon precedent
(Font Awesome 7 Pro Solid `"close"` glyph, `Med Solid Icon` text style).

**Icon glyph correction vs. Alert Banner:** the real WA rendered example shows `Warning` using a
*circle*-exclamation icon and `Danger` using a *triangle*-exclamation icon — the reverse of what
Alert Banner assigned to those two intents. Toast uses the confirmed-correct (real WA) assignment;
Alert Banner's swapped pair was not touched (out of scope for this pass, flagging only).

**Component properties:** `Icon` (BOOLEAN, default true), `Progress Ring` (BOOLEAN, default true —
a static ring drawn around the close button, proxying WA's real animated countdown ring; WA's own
default `duration` is 5000ms, i.e. ring-visible, so this default matches), `Message` (TEXT, default
"Your changes have been saved!"). No `Show`-prefixed names, per the boolean-naming rule in
`FIGMA-WORKFLOW-NOTES.md` §7. Wired via the established pattern: minted once via
`addComponentProperty` on the `ComponentSetNode`, referenced per-variant child — not re-minted per
variant. Verified with a test instance: toggled both booleans off and overrode `Message` text: all
three took effect correctly.

**Root frame:** fixed 360px width (toasts don't stretch full-width like Alert Banner does), height
hugs content so a wrapped multi-line `Message` grows the card. `radius/l` (8px, matching Dialog's
card radius), `color/surface/default` background, 1px `color/border/default` stroke, and the
existing `Elevation/Dropdown` effect style for its shadow (chosen over `Elevation/Overlay` —
Dialog's heavier modal-backdrop shadow — since a toast is a transient, non-blocking floating
element, closer in visual weight to a dropdown/tooltip popup).

**Layout technique worth reusing:** the accent bar achieves full-height-matching-content without
needing the root frame to be a fixed height — root stays `counterAxisSizingMode: 'AUTO'` (hug,
so it still grows with a multi-line message) while the accent bar child is set to
`layoutAlign = 'STRETCH'` instead of a `FILL` sizing mode. `FILL` would have required the root to
be non-hug first (the same "Hug + Fixed child" gotcha as the Input fix); `STRETCH` sidesteps that
entirely — the child matches whatever height the hug parent resolves to from its *other* children,
no fixed/two-step resize dance needed. Worth trying this first any time a full-height decorative
child (accent bars, dividers) needs to track a hug-sized sibling.

**Known limitations (see the page's own To-Do section for full detail):**
1. `Progress Ring` is a static proxy — cannot show WA's real animated countdown in a still frame.
2. No `Size` axis modeled (WA has xs/s/m/l/xl) — matches the Alert Banner precedent of skipping
   WA's size scale on non-form-control components; revisit if a dense/compact use case appears.
3. `wa-toast` itself (the stacking/positioning container — placement, default `top-end`, multi-toast
   stacking) is pure runtime behavior with no visual form of its own — intentionally not built as a
   Figma component; documented on-canvas so it isn't mistaken for a missed piece.
4. Not yet published or Code Connect–mapped.

**Actions option added 2026-10-07** ([OR-13630](https://diningalliance.atlassian.net/browse/OR-13630) "Action Toast", an edit to this component, not a new one).
- **Source decision (user):** `wa-toast-item` has no action attribute, slot or event; its docs example
  slots buttons into the default content, **below the message text**, with the close button staying on
  the right. That layout wins over the old Back Office library's inline link-style "Action" on the right
  (which also had a bold header line; **not modeled**, user decision). WA's own CSS centers the icon and
  close button vertically in a taller toast, which is what the Figma layout does.
- **Structure:** in all 5 variants the `Message` text moved into a new vertical `Body` frame
  (`spacing/2` gap) with an `Actions` row under it holding one exposed Button instance, `Action`.
- **One action only, Plain (tertiary) (decided 2026-12-16, [BOPD-861](https://diningalliance.atlassian.net/browse/BOPD-861)):**
  the `Action` button in all 5 variants is Button Brand / plain / Small. Never Accent (primary) or Outlined:
  brand colour is reserved for the single primary action on a screen, and a toast is never that. The
  second "Dismiss" button (nodes `5021:168/178/188/198/208`) and its `Secondary Action` boolean were
  deleted at Steve's request; the close button already dismisses, and a second choice belongs in a dialog.
  (Before this the toast had Primary Action Brand / accent and Secondary Action Brand / outlined.) Contrast, from a live read of the bound
  variables: `color/text/button/brand-default` #23408F on `color/surface/default` white is about 9.5:1,
  and on the hover fill `color/bg/button/brand-subtle-hover` #C8CFE3 about 6.1:1, both passing AA. Button
  has no Focus state, so the focus indicator is still open in BOPD-2126. Dev (BOPD-916): a toast takes at
  most one action, rendered as `appearance="plain"`.
- **New component properties:** `Actions` (BOOLEAN, default false, so every existing toast is unchanged
  at 360x58; 360x94 with the action on). (`Secondary Action` BOOLEAN removed 2026-12-16.) `Message` kept its property link.
- Three example toasts (Brand, Success, Danger, one Plain action each) sit under the variant row.

---

### Popover component (page `4692:164` "Popover (Steve)", ComponentSet `4692:219` "Popover")

**Added 2026-09-25.** Unlike Toast, the real WA kit *does* have a directly-named match —
`search_design_system` scoped to both libraries found "Popover" in Web-Awesome-3-Design-Kit-v2-0-0
(component set key `bf9c977b8aaa8f46625c913668fb0d8e26fdbebb`); nothing in the old Back Office
library. Built per the import → `createInstance()` → `detachInstance()` → rebind rule, not hand-drawn.

**Variant model matches the WA kit exactly:** `Placement` (Top **[default]**/Right/Bottom/Left),
`With Arrow` (BOOLEAN, default true → Arrow `visible`), `Content` (INSTANCE_SWAP → the Body's
content instance). Kept WA's own order (Top/Right/Bottom/Left). Only 4 placements, because the WA
*Figma kit* only models 4 — WA *code* supports -start/-end (12, as Tooltip models); flagged as a
known limitation, not silently dropped. Verified via test instance: `With Arrow` off drops height
94 → 88px and stays hidden across a Placement swap; Content defaults to the local placeholder.

**Structure (unchanged from WA):** root auto-layout (`VERTICAL` for Top/Bottom, `HORIZONTAL` for
Left/Right) with `itemSpacing = -6` so the 8.48px 45°-rotated square Arrow overlaps the Body edge;
Arrow strokes only its two outward sides (`[0,0,1,1]`, rotation varies per placement). Body is
fixed 372px wide, hugs height.

**Token rebinding (WA var → this file):** `Surface/Default` → `color/surface/default` (Body + Arrow
fill); `Surface/Border` → `color/border/default` (Body + Arrow stroke); `Space/L` (24) →
`spacing/6`; `Panel/Border Radius` (12) → `radius/l` (8 — deliberate deviation, matches Toast/Dialog;
no 12px token exists); `Panel/Border Width` → hardcoded 1; `Shadow/L` effect style →
`Elevation/Dropdown` (same choice as Toast); `Tooltip/Arrow Size Diagonal` → hardcoded 8.48; the
root's `itemSpacing` was also bound to a remote WA var → unbound, hardcoded -6. Audit after the
build: zero remaining remote variable bindings, zero remote instances.

**Content slot:** WA's default slot content is its remote "Text Node" component (SF Pro 16px).
Replaced with a new local component, `Popover Content` (`4692:165`, fixed 324px = 372 − 2×24
padding, Body/2 text, `color/text/primary`), which is the INSTANCE_SWAP default — avoids depending
on a remote component (see FIGMA-WORKFLOW-NOTES.md §1). The slot instance needed
`layoutSizingVertical = 'HUG'` after `swapComponent()` — it kept WA's fixed 52px height otherwise,
leaving dead space under the text.

**Known limitations (see the page's own To-Do section):**
1. Only 4 placements (see above).
2. `radius/l` 8px vs WA's 12px — confirm or add a token.
3. Fixed 372px width (WA kit default; `--max-width` in code); distance/skidding offsets not modeled.
4. Not yet published or Code Connect–mapped.

### Card component (page `4699:249` "Card (Steve)", ComponentSet `4699:883` "Card")

**Added 2026-09-25 (OR-13618).** Built from the real WA kit Card (component set key
`82956f923890fac149b2636aceaa8782791764d2`): import → `createInstance()` → `detachInstance()` →
rebind → `createComponentFromNode()` → `combineAsVariants()`. Not hand-drawn.

**Variant model matches the WA kit exactly:** `Appearance` (Outlined **[default]**/Filled-Outlined/
Filled/Accent/Plain) × `Orientation` (Vertical **[default]**/Horizontal) = 10 variants. WA's own
property names are kept: `With Header`/`With Media`/`With Footer`/`With Actions`/`With Footer Actions`
(BOOLEAN, all default true) and `Header`/`Body`/`Footer`/`Actions`/`Footer Actions` (INSTANCE_SWAP).
Horizontal has only Media + Body (+ Actions), as in the WA kit.

**Token rebinding (WA var → this file):** `Surface/Default` → `color/surface/default` (Outlined);
`Neutral/Fill/Quiet` → `color/bg/neutral/subtle` (Filled-Outlined, Filled); `Neutral/Fill/Loud` →
`color/bg/neutral/default` (Accent, slot text overridden to `color/text/on-filled`/`color/icon/on-filled`);
Plain has no fill. `Surface/Border` → `color/border/default` (root border on Outlined/Filled-Outlined,
plus header/footer dividers). `Border Radius/L` and `Panel/Border Radius` (12) → `radius/l` (8, same
deviation as Popover). `Space/L` → `spacing/6`, `Space/M` → `spacing/4`, header vertical padding
(`Font Size/XS`, 12) → `spacing/3`. `Border Width/S` → hardcoded 1. `Shadow/S` effect → **dropped**
(no small-shadow style in this file). Audit: zero remote variable bindings, zero remote instances.

**Slots:** new local components `Card Title` (`4699:250`, Subtitle/1), `Card Content` (`4699:252`,
Body/2), `Card Action` (`4699:254`, 40×40 Font Awesome glyph `ellipsis`, `Icon Glyph` TEXT prop) are
the INSTANCE_SWAP defaults. The Footer and action slots also list this file's `Button` as a preferred
value. There's no local Icon Button yet, so `Card Action` is a stand-in.

**Build gotchas hit (see FIGMA-WORKFLOW-NOTES.md §2):** `swapComponent()` renames the instance
to the new main component's name, so later name-based lookups missed the action instances. Binding
a `mainComponent` ref also *immediately swaps* the instance to that property's default, which turned
the actions into title instances until they were fixed. Paints built with a black base color and then bound via
`setBoundVariableForPaint` rendered black on the detached WA frames until they were rebuilt with the resolved color.
The `importComponentSetByKeyAsync` call also timed out repeatedly (`LiveGraph ... timed out`) for a
few minutes, then recovered with no change.

**Audit vs WA kit + shipped `wa-card` (2026-10-01).** Diffed all 10 variants against the WA kit
programmatically and against `@awesome.me/webawesome@3.14.0` `card.styles`. Variant axes, property
names/defaults, fills, layout, alignment and media radii all match. **Fixed:** header/footer dividers
on Filled-Outlined/Filled/Accent/Plain were full 4-side boxes (the hardcoded `Border Width/S` → 1 was
applied to every side); now bottom-only on Header and top-only on Footer on every appearance, as in
both the kit and the CSS (`border-block-end` / `border-block-start`). **Slot names confirmed** against
the WA docs: Figma `Actions` = `header-actions` on Vertical but `actions` on Horizontal (the kit shares
one property for both); `Footer Actions` = `footer-actions`. Horizontal's action is bound to `With
Actions` here (the kit leaves it unbound) — kept on purpose so it can be hidden. **Radius:** shipped CSS
uses `--wa-panel-border-radius`, and RestaurantUI pins `--wa-border-radius-l` to 8px (token doc §4c), so
`radius/l` (8) is likely what the app renders. The kit's 12 is WA's unpinned default. **Padding
stays at the kit's 24/12 on purpose (decided 2026-10-01).** Popover is the base component and uses
`Space/L` → 24, so Card follows it. Known gap: card `--spacing` is `var(--wa-space-l)`, which RestaurantUI
pins to 20px (token doc §4b), so the coded card renders 20/10. Card was briefly switched to 20/10, then
reverted for consistency with Popover.

**Known limitations (see the page's own To-Do section):** no shadow (`--wa-shadow-s` applies to every
appearance except Plain in code); placeholder slot defaults and no real Icon Button (kit's is 43×43, ours
40×40, which accounts for small height diffs); WA sample image still in Media; low-contrast dividers on
Accent (same `Surface/Border` as the kit/CSS, so this is faithful); relationship to the existing
Financial Reports Card undecided; not published or Code Connect–mapped.

---

## Figma file layout conventions

- Doc frames: Roboto Medium 32px title + Body/2 description, positioned above component sets
- Grid gap: 16px between variants, 40px padding inside ComponentSet
- Column order: `Default | Hover | Disabled` (per Size row); Appearance groups ordered `Filled | Outlined | Plain | Accent` (now accent | outlined | plain | link)
- Row order: `Brand | Danger` (was: `brand | neutral | danger | success | warning`)
- Page naming: `[Status] Page Name` per craft standards (e.g. `[WIP] Button`)

---

## Component build order (remaining)

Moved to [COMPONENT-STATUS.md](./COMPONENT-STATUS.md) — that file is now the living status
tracker across both Figma design and RestaurantUI dev work (Complete / In Progress — Dev /
In Progress — Designer / Not Started), kept current as part of the work that moves an item
between buckets. This brief stays the historical record: why each component looks the way it
does, node/page IDs, and the drift notes below on how the build-order list itself has changed
over time.

**Drift note (2026-09-08):** the build order previously had "Modal / Dialog" as item 1, but a live
Figma pull the same day confirmed the component was already built and published (page `934:6`,
ComponentSet `934:427`) — same drift pattern flagged elsewhere in this brief (Alert/Floating
Action Bar were similarly undocumented-but-built). Removed from the remaining list. Same day, the
page/component itself was renamed "Modal (Steve)"/"Modal" → "Dialog (Steve)"/"Dialog" to match
WebAwesome's own naming (`wa-dialog`) — see the page list entry above and the Dialog page's own
To-Do item 4.

Also added 2026-09-08 per a Figma-vs-WebAwesome component gap review: Tabs, Toast, and Popover were
flagged as high-value gaps (all three show up constantly in a back-office app). All three are now
done in Figma — Popover on 2026-09-25 (see Popover component section above; page `4692:164`, first
page in the new "--- Base Components ---" section). Dev status for all three is tracked in
COMPONENT-STATUS.md.

---

## Workflow rules

1. Always load `figma:figma-use` + `figma:figma-generate-library` skills before any `use_figma` call.
2. Check `sharedPluginData('dsb', 'key')` before creating — skip if already tagged with `bo-ds-2026-001`.
3. Call `resize()` before setting `layoutMode` on any frame.
4. `await figma.setCurrentPageAsync(page)` — never use sync setter.
5. Always `return` all created node IDs.
6. Screenshot + user checkpoint before moving to the next component.
7. Meet WCAG 2.1 AA on every new or changed component (see "Accessibility standard" below) and say in the checkpoint how each point was checked.

---

## Accessibility standard

**Target: WCAG 2.1 Level AA** ([spec](https://www.w3.org/TR/WCAG21/)), effective 2026-10-29. All new design and
build work must meet it, in Figma and in code. Components built before this date have not been audited
against it yet (see Open questions: Phase 4 QA + accessibility audit).

What this means when building a component or screen (success criterion in brackets):

- **Text contrast:** 4.5:1 against its background, 3:1 for large text (18pt, or 14pt bold) [1.4.3]. Check the
  semantic role pairs in both Light and Dark.
- **Non-text contrast:** 3:1 for control boundaries, state indicators (checked, selected, focus) and meaningful
  icons against what they sit on [1.4.11].
- **Colour is never the only signal:** errors, status, required and selected states also need text, an icon or a
  shape change [1.4.1].
- **Focus is visible** on every interactive element, and the focus indicator meets 3:1 [2.4.7, 1.4.11]. Design a
  focus state for every interactive component, not just inputs.
- **Keyboard:** every action works without a mouse, in a logical order, with no keyboard trap [2.1.1, 2.1.2, 2.4.3].
- **Names, roles and values:** controls have a visible label or an accessible name; state is exposed (expanded,
  checked, disabled, invalid) [1.3.1, 3.3.2, 4.1.2]. Annotate this on the component docs.
- **Errors and status messages:** say what is wrong and how to fix it, and announce updates without moving
  focus [3.3.1, 3.3.3, 4.1.3].
- **Hover and focus content** (tooltips, popovers) is dismissible, hoverable and persistent [1.4.13].
- **Resize and reflow:** text can scale to 200% and content reflows at 320px wide without losing function
  [1.4.4, 1.4.10]; text spacing overrides don't break layouts [1.4.12].

Known gaps against this standard (found in earlier work, not yet fixed):
- ~~`boss-color-border-focus` below 3:1 on white~~ Fixed 2026-12-03 (BOPD-1569 in code, BOPD-2252 in Figma): light
  mode focus is navy. The `Focus/Ring` halo (`#49a4da`, 0.3) is unchanged and is not the 3:1 indicator.
- ~~**Green text fails text contrast (found 2026-11-17, BOPD-42 Period close designs).**~~ **Fixed in Figma
  2026-12-07.** `color/text/success` (Light) was green/50 `#00a95d`: 3.07:1 on white, 2.52:1 on `E8E8EE` [1.4.3].
  Added primitive `green/30` `#00703e` and pointed Light `color/text/success` at it (Dark unchanged, green/90),
  the same approach as the darker danger and warning text roles. Measured on Badge (`1528:4591`, live read):
  Filled and Filled-Outlined labels 4.95:1 on green/90, Outlined 6.2:1 on white (5.08:1 on `E8E8EE`, computed).
  Applies to every use of `color/text/success` (callouts, field messages). `color/icon/success` and
  `color/border/success` stay green/50 (3.07:1 meets the 3:1 non-text rule [1.4.11]). **Still open:**
  (1) the library must be published before other files pick it up; (2) code is unchanged (`$brand-green` and
  `tokens.json` still `#00a95d`), as with danger and warning; (3) after publish, revert the interim
  `color/text/primary` labels on the "AP: Open" / "GL: Open" badges in the Period close file
  (`EqTRvuzLa6XppX82bd613h`) and recheck "Nothing blocking" and "Ended 03/31/2027".
- **Badge Accent contrast: resolved 2026-12-09 by removing Accent.** Accent put white on
  `color/bg/{intent}/default` and failed 1.4.3 (Success 3.07:1, Warning 2.32:1, Danger 4.05:1; 12px text, so no
  large-text allowance). Steve decided badges have **one look only: Filled + Pill**. The Badge set now has 5
  variants (`Intent` = Brand / Success / Warning / Danger / Neutral; the Appearance, Pill and start/end icon properties are gone; text only),
  all passing: Brand 8.99:1, Success 4.95:1, Warning 4.68:1, Danger 5.68:1, Neutral 14.39:1 (live read of bound
  variables). Screens in other files that use Accent, Outlined or Filled-Outlined badges (e.g. the Period close
  "Passing" badges and Period Status Badge) must be swapped to Filled after the library is published; a state told
  apart by appearance alone needs another cue (icon or label). Code follow-up: `BADGE-FILLED-PILL-CODE-PLAN.md`.

---

## Destructive actions and the Danger button (rule, 2026-12-10)

Where a screen has a confirmation or several actions side by side (dialog footer, drawer header, bulk-action
bar), **the primary action is always the non-destructive one**. The destructive action (Delete, Remove, Cancel
order) is never the primary button, so the solid red Danger button is not needed in normal designs. If a
destructive action needs its own button it is a secondary one, in the outlined style (an outlined Danger variant if
the team adds one; until then an outlined Brand Button). Example: Edit rule drawer, "Delete rule" is outlined and
Save is the primary.

Why: the DS 0.1 Danger button (Appearance=accent only) fails WCAG 2.1 AA in its Default and Loading states, white
on `#FA1616` (`color/bg/danger/default`) is 4.05:1 against the 4.5:1 needed for 12-20px regular text (live read and
calculation, 2026-12-10; Hover `#E60C0C` passes at 4.75:1). The rule keeps screens clear of that gap. The DS fix
only matters if someone later uses solid Danger; a ticket was not opened.

## Blocked actions explain on click (rule, 2026-12-15)

An action the user can't take right now is **never disabled and never hidden**. It stays visible and enabled,
and clicking it explains why it's blocked and what to do (a dialog, a toast or an inline message, whichever fits the
screen). Example: on a transfer whose ITR is blocked, the ITR button is still there, and clicking it says why.
This replaces the earlier split where actions blocked by permissions were hidden. Decided by Steve on the Transfers
redesign (Figma `YZHnMGcrZk9GfrxwYvzAgx`), set as the standard from now on.

Why: a disabled button can't say why it's disabled (poor for keyboard and screen-reader users, and low-contrast
disabled styles), and a hidden one leaves users looking for a feature they were told exists.

## Dialog, drawer or page (draft standard, 2026-11-19)

**Status: draft, not yet agreed.** Written from the Check Delivery (Self-Print) review (Figma file
`2wehH21hyWfRqvMM1E3HvY`, comment 2016251142: "Dialog or drawer for Confirm check payments, follow our
standards"). There was no written rule, so screens were picked case by case. Review and sign-off is tracked in
BOPD-3043.

**Dialog** (`boss-dialog`, DS 0.1 Dialog)
- For a short decision the user must answer before anything else happens: confirm, pick one option, give a reason.
- Fits without scrolling at 1084px tall. If it needs to scroll, it is a drawer or a page.
- Buttons sit in the footer, primary on the right. Cancel (not "Back") closes it and changes nothing.
- May open over a page or over a drawer (one level only: never a dialog over a dialog).
- Required for anything that moves money or can't be undone, even when started from a drawer, so the final
  click is never in a spot people press out of habit.

**Drawer** (`boss-drawer`, DS 0.1 Drawer)
- For viewing or editing one record, or a form with several fields, while the page stays in view.
- Can scroll. Buttons (Cancel, Save) sit in the drawer header (Back Office interaction rule).
- Never opens over another drawer; replace its content or open a dialog instead.

**Page**
- For long or multi-step work, anything people need to link to or bookmark, or a list they work through.

**Applied in Check Delivery (Self-Print):**

| Screen | Choice | Why |
|---|---|---|
| Confirm check payments (opened from Pay Invoices) | Dialog | Final payment confirmation, opened from a drawer |
| Print checks | Dialog | Short summary plus one action; the browser shows the pages (option 5A) |
| Did these print correctly? / Re-print | Dialog | Single decision |
| Shipping details, View Details, Pay Invoices | Drawer | One record, beside the table |

Open: Confirm check payments still needs rebuilding on the DS 0.1 Dialog (it is a hand-built frame), centred, with
"Back" renamed "Cancel". Known DS Dialog gaps: no footer label property and no scroll area, which is fine under this
rule because a dialog shouldn't scroll.

---

## Open questions / future work

- ~~Add `/85` tint primitives for red and green to enable distinct danger/success subtle-hover states~~ — moot: Neutral/Success/Warning variants dropped from Button 2026-07-13 (see Button component section)
- Add `focus` state to button (focus ring: `color/border/focus`, 2px offset)
- ~~Add `size` component property~~ — done 2026-07-13: Small/Medium/Large added (not xs/xl)
- Confirm recovery status of the original 30-variant Button ComponentSet (`13:2`), deleted in error 2026-07-13
- Add dedicated BOSS_PD.md tokens for Outlined/Plain/Accent hover states (currently reusing `$brand-secondary-hover-blue` / `$brand-hover-blue` as stand-ins)
- ~~Foundations page content (color swatches...) not yet populated~~ — Colors done 2026-07-17, Spacing done 2026-07-21/22 (see respective Foundations sections); type scale done 2026-10-05
- Phase 4 QA + accessibility audit pending
- ~~Radio/Switch/Tooltip unpublished, blocking Code Connect~~ — done 2026-07-22, all 6 `(Steve)` components published and Code Connect–mapped (see Publish & Code Connect audit section)
- Code Connect mappings for all 6 `(Steve)` components use documented tag names only — not verified against real `boss-*`/`orderly-*` source files in the RestaurantUI repo. Verify before dev handoff.
- ~~"Dropdown Item" (page `468:2`) is documented in text but was never built as an actual Figma component — only "Dropdown Trigger" exists~~ — done 2026-09-08, see Dropdown component section
- ~~**New 2026-09-08 — systemic orange/50-vs-blue/50 drift on selected/active states.**~~ **Resolved
  2026-10-07: orange/50 wins** (user ruling). Radio's selected dot/border and Switch's On track are
  intentionally `orange/50`; they bind the semantic `color/bg/control/checked` and
  `color/border/control/checked` tokens added in the 2026-10-06 token audit. Not drift, no fix needed in
  Figma. Remaining work: code has no matching `--boss-color-*` role yet (BOPD-1041). Tabs' active
  state stays blue (`color/border/brand`), confirmed by the user 2026-10-07. The old library's orange
  tab-active stroke was reviewed, not ported.
- ~~Radio Group's Button appearance uses brand blue while Default appearance uses orange checked.~~
  Aligned 2026-10-07: Button appearance now uses the checked tokens.
- **New 2026-10-08 — colour role review follow-ups:** shadow effect styles, the new primitives' SCSS names, and publishing. See "Colour role review (2026-10-08)".

---

### Radio Group component (page `4754:162` "Radio Group (Steve)", ComponentSet `4754:381`, Radio Button `4754:176`)
**Added 2026-09-29.** Sourced from the real WA kit's Radio Group (componentKey
`ee33186e423937f509900ff1240a92c9480c5ffc`) and Radio (`53761025...`) property models, re-read fresh.
- **Radio Group** — 8 variants: `Orientation` (Vertical/Horizontal) × `Appearance` (Default/Button) ×
  `Disabled` (False/True). Properties match WA: `Label`, `Hint` (TEXT; the kit uses INSTANCE_SWAP Text
  Nodes), `With Label` (true), `With Hint` (false), `Required` (false). Each of the 3 options is an exposed
  nested instance, so the selected option and per-option Disabled are set from the properties panel.
- **Radio Button** — new local building block for `wa-radio appearance="button"`: `Selected` × `Disabled`,
  plus `Label` (TEXT) and `Focused` (BOOLEAN, Focus/Ring effect style). The existing Radio (`771:432`)
  was deliberately **not** modified (user direction: new component, don't touch Radio). **Deprecated 2026-11-23:**
  Radio now has `Appearance=Button` and Radio Group uses it; Radio Button is unused and awaits a delete confirmation.
- **Default appearance instances the existing Radio**, so it inherits Radio's `orange/50` checked
  color (intended, see the Radio section). **Button appearance moved to the checked tokens
  2026-10-07** (user decision): Radio Button's two Selected variants (`4754:170`, `4754:173`, plus
  their hidden Focus Ring rects) now bind `color/bg/control/checked` fill + `color/border/control/checked`
  stroke, replacing `color/bg/brand/subtle` + `color/border/brand`. The selected button is therefore a
  solid orange fill with `color/text/primary` label (the Disabled variant renders the same at reduced
  opacity). Both appearances now agree. The page's on-canvas To-Do items 1, 3 and 4 were reworded to match.
- **Deliberate deviation:** `Size` (Small/Large) dropped, Medium only, confirmed with the user.
- Button groups use a -1 gap (collapsed borders) + `itemReverseZIndex`, with corner radii zeroed per
  position (outer corners only), matching the kit's joined-group rendering.
- An Examples section covers every section of the WA docs page (initial value, hint, radio buttons,
  disabled group / single option, orientation, required). Validation/custom validity has no visual
  state in WA (browser-native), so it isn't modeled. The on-canvas To-Do lists the open items.

---

### File Upload component (page `5012:162` "File Upload (Steve)", ComponentSet `5013:340`, File Upload Row `5013:185`)
**Added 2026-10-07.** Figma story [OR-13620](https://diningalliance.atlassian.net/browse/OR-13620). WA: `wa-file-input` (**Pro**).
- **No kit component to diff against.** `wa-file-input` is Pro and is not in the Web Awesome 3 Design
  Kit (`search_design_system` on both scoped libraries found no file input, and the standalone kit file
  has no matching page). The variant model comes from the `wa-file-input` docs page (label, hint,
  withLabel, withHint, required, disabled, dragging, size, `:state(blank)`); the geometry comes from the
  old Back Office library's File Upload (`wdwwm6VbBU89GFViEvcfkY`, page `4173:3451`: `.file upload
  container`, `.file upload summary`, restrictions text), rebuilt on this file's tokens rather than
  imported. Confirm the WA Pro license before dev starts.
- **File Upload** — 6 variants: `State` (Default / Dragging / Disabled) × `Files` (Blank / With
  Files). Properties: `Label`, `Hint` (TEXT), `With Label` (true), `With Hint` (false), `Required`
  (false), `Dropzone Text`, `Restrictions` (TEXT). The dropzone is a dashed `color/border/default`
  box (fill `color/surface/default`; Dragging uses `color/surface/secondary`; Disabled uses the
  `color/*/disabled` roles and the Disabled Button variant) holding a Font Awesome `file-invoice` glyph,
  the dropzone text, "or", a Button instance (Brand / Outlined / Medium, label "Browse Files" as a text
  override) and the restrictions caption. With Files adds a bordered list: a `color/surface/table-header`
  header plus **File Upload Row** instances.
- **File Upload Row** — new building block: `File Name` (TEXT) plus a Font Awesome `xmark` remove cell
  (`color/icon/brand`), separated by `color/border/default`.
- **Deliberate deviations from `wa-file-input`:** Medium only (`size` xs/s/l/xl dropped, per the
  Medium-only form-control decision). WA's two booleans `dragging` and `disabled` are collapsed into one
  `State` axis because they can never both be true. Per-file size and image thumbnail (WA `file-size`,
  `file-thumbnail` parts) are not modeled; the list follows the old library (name + remove).
- **Validation errors:** `wa-file-input` has `:state(user-invalid)` but no visual of its own, so errors
  use an Alert Banner (Danger, Outlined) under the dropzone, as in the old library (see Examples). The
  old library's separate `.file upload error alert` component was not ported.
- **Off-scale values snapped (token audit rule):** dropzone padding and gap 40 and 32 → `spacing/8`
  (32); the restrictions caption 10px → `Caption` (12, uppercase). The Dragging fill is
  `color/surface/secondary` (gray/95), a little darker than the old library's near-white hover.
- Not yet done: Code Connect mapping (RestaurantUI wrapper not yet identified), Jira story status.

---

### BOSS Table component (page `5027:162` "BOSS Table (Steve)", ComponentSet `5034:1377`)
**Started 2026-10-07.** Figma story [OR-13629](https://diningalliance.atlassian.net/browse/OR-13629). WA: `wa-data-grid` (**Pro**, marked Experimental). WebAwesome Pro
3.11 already ships in RestaurantUI (`dist/components/data-grid` copied by `angular.json`), but nothing
uses `wa-data-grid` yet.

**Goal (user decision):** one table for every use, switching between list screens and financial reports,
that can do everything the current tables do. Decisions 2026-10-07: build a new component from the
Reporting Table (Chance) components and edit those afterwards; design toward `wa-data-grid`; the switch is
`Size` = **Standard** / **Report**.

**What the code actually has (research 2026-10-07, `orderly` repo):**
- `boss-table` (`RestaurantUI/src/app/components/bossTable/`, about 93 files) is built on **TanStack
  Table**, not ag-Grid. ag-Grid (Community 34.3) survives only in the deprecated `orderly-table` wrapper
  (6 screens).
- Financial statements (P&L, Balance Sheet, Cash Flow, Budget, Custom) use a separate native-`<table>` kit in
  `pages/reports/financialReports/shared/`. The Reporting Table page is mapped to this kit.
- `boss-table` features in use: money/right-aligned columns, row selection (incl. disabled with tooltip),
  expand + detail panel, nested tables inside rows, tree sub-rows, footer totals (17 screens), pagination
  (default 100 rows, no page-size picker), column hiding and pinning, header sub-text / info tooltip /
  group header, global search, CSV export, row actions, kebab menus, and **inline editing** (Input, Select,
  Date, Checkbox, Switch, Combobox; about 17 finance entry screens). Column filter UI exists but no screen
  turns it on. No loading/empty/error states, no keyboard navigation, no column resize.

**`wa-data-grid` gaps for BOSS (need a dev conversation):** no inline editing; no headers spanning
columns (every report groups $ and % under a period); no subtotal or ghost rows mid-table (only group
aggregates and column footers).

**Built:**
- **BOSS Table** (`5034:1377`): `Size` (Standard / Report) × `State` (Default / Loading / Empty /
  No Results). Booleans `Toolbar` (false), `Footer` (true), `Pagination` (false). 918px wide. Standard is
  built from the new Table Row; Report is built from the Reporting Table's `Column Header Row` and
  `GL Row` instances (one period group, title cell FILL, same settings as Chance's P&L example). The
  Reporting Table components were **not edited**.
- Standard building blocks (section `5029:266`):
  - **Table Header Cell** (`5029:267`): Type Text (Align Left/Right/Center) / Checkbox / Expand / Empty.
    Properties Label, Sub Text Value (TEXT), Sub Text, Sort, Info, Filter, Column Menu (BOOLEAN). Sort is an
    exposed instance of the Reporting Table's `Sort`. Min height 33px.
  - **Table Cell** (`5029:268`): 17 types: Text (3 alignments), Text + Sub Text, Money, Percent, Link,
    No Value, Tag, Checkbox, Collapsed, Expanded, Actions, More, Input, Select, Switch. Form controls are
    exposed instances of the real Checkbox, Tag, Input, Single Select and Switch. Min height 43px.
  - **Table Row** (`5031:451`): Type Header / Default / Parent / Child / Footer / Detail × State Default /
    Hover / Selected. Cells overlap by -1px like the Reporting Table; the Supplier column fills.
  - **Table Toolbar** (`5033:354`): Search, Bulk Actions, Columns, Export booleans.
  - **Table Pager** (`5033:380`): row count, first/prev/"Page X of Y"/next/last, optional Page Size.
  - **Table State Panel** (`5033:408`): Loading / Empty / No Results (the grid's loading, empty and
    no-results slots).

**Second pass, same day (user decisions 2026-10-07):** "go with your choices, only use gray for the
header, allow inline editing and links to drawers or other pages, fix multi-period alignment, do
everything the Reporting Table asks for." Done:
- **Colors:** gray only in header rows. Hover = `color/surface/table-hover` (#edf6fb) in both sizes;
  Selected = `color/bg/brand/subtle-hover` (blue/90, #dee2ee). Not `color/bg/brand/subtle`: despite the
  name it resolves to blue/95 = #f8f8fa, which reads as gray. BOSS Table is 1145px wide (was 918) so three
  periods fit.
- **Table Cell:** new `Link` axis (No / Yes) on Text, Text + Sub Text, Money, Percent, with `Link Icon`
  + `Link Icon Glyph` properties (default `arrow-up-right-from-square`, for links to another page); the
  old `Type=Link` variant became `Type=Text, Link=Yes`. New editors `Type=Date` (Input with calendar icon)
  and `Type=Combobox` (Combobox / Field). `Focused` on checkbox / chevron cells. Now 24 variants.
- **Table Header Cell:** `Resize Handle` (2px `color/border/focus` bar) and `Focused` (2px focus ring).
- **Reporting Table components (Chance's, edited with authorization):**
  - GL Row Total / Subtotal rows used an **orphaned** `Combo Cell/Subtotal` instance (main no longer
    exists) that was 3px wider and not wired to Second / Third Group, so multi-period tables could not
    line up. Swapped to `Combo Cell State=Subtotal`, reordered, and wired like the other rows. Combo Cell
    Total Line / Subtotal states normalized from 190 to 187px.
  - Title cells: `minWidth` 439 / 80 / 103 → **300** everywhere (code's `max(20vw, 300px)`).
  - Header Cell Types: `Filter`, `Column Menu` (glyphs copied from Priscilla's Data Grid page),
    `Resize Handle`, `Focused`. Read Only Cell: `Type=Checkbox`, `Focused`. GL Row: `Selectable`,
    `Variance`, `Type=Collapsed Total`. Column Header Row: `Selectable`, `Variance`. All default off.
    Period groups 2 and 3 are wrapped in `group-2` / `group-3` frames; an empty hidden
    `group-1 (empty, unused)` frame remains in each (left rather than deleted).
  - Hover examples were bound to the old remote library's `Color/Table/row-active` (30 fills) and Editable
    Cell Active to `color/surface/row-active`: all rebound to `color/surface/table-hover`.
  - README updated with an "UPDATED 2026-10-07" section and the new hover token.
- **Examples section** (`5048:1621`): pinned columns + horizontal scroll (Report, every option on,
  half-checked parent), header interactions (focus, filter + column menu, tooltip, resize, both sizes),
  links to a drawer / page, inline editing (Standard editors + Report Combo Cell Input).

**Cells merged into one set (2026-10-07, user request).** `Table Cell` (`5029:268`, 39 variants) and
`Table Header Cell` (`5029:267`, 11 variants) now have a `Size` axis (Standard / Report).
- Method: the Reporting Table's Read Only Cell, Editable Cell and Header Cell Types variants were
  **cloned** into the BOSS sets as `Size=Report` (not moved: moving would empty and auto-delete Chance's
  sets). Every direct instance (177) was swapped to the clones and every instance on the archived page
  (757 incl. nested) had its settings re-applied; 0 errors. Chance's P&L example rendered pixel-identical
  before and after.
- Mapping: Text / Dollar→Money / Percent / Total each get Link = No / Yes (replacing the Static + Link
  boolean pair); Empty, No Value, Collapsed, Expanded, Checkbox; Editable and Editable (Active) with new
  `Value`, `Typed Value`, `Cursor` properties; new `Tag` boolean. Header: Title→Type=Text (label and date
  now drive the `Label` / `Sub Text Value` properties), Checkbox, Empty, Collapsed, Expanded; Date→`Sub
  Text`. Standard header `Type=Expand` was renamed `Type=Expanded` to match.
- Not merged yet: the Reporting Table's rows (GL Row, Combo Cell, GL Parent / Ghost / Child, Column Header
  Row) stay on the archived page, now built from the merged cells. The original cell sets stay too: 31
  instances still point at them (18 in Priscilla's archived examples, 13 inside orphaned components that
  are no longer in the document tree). Delete them only after those are dealt with.
- Gotcha: overrides on an instance nested inside a swapped cell (the checkbox inside the Selection Cell)
  are lost on swap; the pinned example's half-checked / checked rows had to be re-set.

**Rows merged too (2026-10-07, user request).** `Table Row` (`5031:451`) now has `Size` (Standard / Report)
and four shared booleans: `Second Group`, `Third Group`, `Selectable`, `Variance` (all default false; the old
Column Header Row defaulted Second/Third to true, so instances got their values re-applied).
- Report types: Header (was Column Header Row), Default (No Children), Parent (Children), Ghost, Child,
  Subtotal, Total, Collapsed Total. New: Hover (`color/surface/table-hover`) and Selected
  (`color/bg/brand/subtle-hover`, row checkbox checked) for Report Default / Parent / Child, matching Standard.
- Same clone-and-swap method: 140 direct instances (111 archived page, 29 BOSS page) swapped, 0 errors,
  0 instances of the old GL Row / Column Header Row left. Before/after screenshots of Chance's P&L and
  budget examples, the BOSS Report table, the pinned example and the header example are pixel-identical.
- One regression found and fixed: expanded parent rows in Chance's P&L / hover examples lost their "blank
  values" overrides (they lived on cells nested inside the row, from the cell merge). Hidden again on the 16
  affected rows.
- Still used from the archived page, inside the merged pieces: Combo Cell ($ + % pair), GL Parent / Ghost
  Row / GL Child (title indentation) and Sort.

**Last pieces moved (2026-10-07).** New sets in BOSS Table / Building Blocks: **Table Cell Pair**
(`5071:3268`, was Combo Cell, same 7 states), **Table Tree Cell** (`5071:3354`, GL Child's State × Depth plus
GL Ghost Row as `State=Ghost`, Depth 1-4) and **Table Sort** (`5071:3365`, was Sort). 382 instances switched
(218 archived page, 164 BOSS page), 0 errors, 0 overrides needed restoring; before/after screenshots of six
views (P&L, budget, hover examples, BOSS Report table, pinned and header examples) are pixel-identical.
Method worth reusing: snapshot each instance's full subtree by **instance sublayer IDs** (`I<instance>;<main
child>;...`, built from the main component tree, which reaches hidden layers that `instance.children`
omits), swap, then restore visibility / text / nested main / fill wherever they differ.
BOSS Table no longer depends on the archived page. The originals there are unused except by Priscilla's
archived Data Grid page (6) and orphaned components no longer in the document (9). GL Parent was not moved
(only Priscilla's page uses it).

**Still open:**
Detail panel background has no token matching code (#f8faff); dev conversation on `wa-data-grid` gaps
(inline editing, spanning headers, subtotal rows).

### Spinner component (page `5135:162` "Spinner (Steve)", ComponentSet `5135:179`)
Built 2026-10-08 for BOPD-878 (Done 2026-10-09) from the `boss-spinner` handoff (PR #9722, BOPD-836).
The WA 3 kit has no Spinner, so it was drawn by SVG import (track circle + 250° arc path, round caps,
stroke centered) instead of imported. Variants: `Size` Inline (16px, 2px track; `Color` Default →
`color/text/primary`, Brand → `color/text/brand`, On Filled → `color/text/on-filled`; track = same variable
at 25% paint opacity, standing in for code's `currentColor`) / Section (64px, 4px track, `color/icon/brand` arc
on primitive `gray/90`). Section has `Label` (boolean, off) + `Label Text` (Body/2, `color/text/secondary`,
12px gap; the ring sits in a `Ring` frame inside vertical auto-layout). Design decisions 2026-10-09 (posted
on the PR): remove the `indicatorColor`/`trackColor` overrides, no spinner-track token, keep 64/4, add the
label, skeleton rows for tables that load empty, bowl page loader deferred. The page has Documentation,
To-Do, the component section (On Filled sits on a dark swatch) and Examples (example Card detached: a swapped
instance in Card's Body slot can't be resized).

### Progress Bar component (page `5168:181` "Progress Bar (Steve)", ComponentSet `5168:222`)
Built 2026-10-09 for BOPD-855 (Done). It was imported from the WA 3 kit's Progress Bar (component set key
`060d9898a9c3c2bfd883926de0eff739da921849`) by instancing each variant, detaching, and turning it into a component, then rebinding:
track `color/bg/neutral/subtle`, fill `color/bg/brand/default`, `radius/full`, height bound to `font-size/m` (the kit
binds height to Font Size/M, i.e. `--track-height: 1rem`), and the label in Body/2 with `color/text/on-filled`. No remote WA
variables remain. Variants: `Value` 0/25/50/75/100/Indeterminate, the same as the kit. `Label` TEXT (default blank),
inside the fill. The Indicator uses Scale constraints, so resizing keeps the percentage. User decision 2026-10-09: WA
defaults over shipped code (brand blue only, 16px, label inside, Indeterminate included). The code drift is for
BOPD-842 (was OR-12018): `boss-progress-bar` wraps `sl-progress-bar` at 9px with `$alert-orange` #ffc061.
The overview Budget and AdminUi billing bars use raw `sl-progress-bar` with status colors that aren't modeled.

### Quantity Selector component (page `5171:162` "Quantity Selector (Steve)", ComponentSet `5171:332`)
Built 2026-10-09 for BOPD-870. Neither library has a Number Input, so it was built from Input's structure and tokens: field
`height/control/m`, `radius/m`, `color/bg/input/resting` / `disabled`, 1px `color/border/default` / `focus` / `danger`,
`Focus/Ring` / `Error/Ring`, Body/2 label/hint, Body/1 value. Per wa-number-input's CSS, the steppers sit inside the field
(− start, + end), are square 30px (control height minus border), use neutral icon ink (`color/icon/default`, FA
`minus`/`plus` in Sml Reg Icon) and dim to 50% at a limit. The value is centered. `State` Default/Focus/Error/Error
Focused/Disabled × `Limit` None/Min/Max (Disabled only with None, so 13 variants). Properties: Value, Steppers (true),
Label (false) + Label Text, Required (false), Hint (false) + Hint Text, Error Text. User decisions 2026-10-09: WA
neutral steppers inside the field (not the code's red/green circles outside), 120px default width, Limit modeled.
BOPD-870 Done 2026-10-09. Dev story BOPD-1168 (To Do). Today's `quantity-selector` has 2 usages (specItem, focusedSupplierCart).

### Organizational Tree component (page `5176:162` "Organizational Tree (Steve)", Tree Item set `5177:306`, Tree `5177:307`)
Started 2026-10-09 for BOPD-869. The code shipped first: BOPD-816 swapped the `boss-tree` wrapper from `sl-tree` to `wa-tree` (Done).
A side-by-side section on the page compares the shipped look with the WA 3 kit's Tree Item (real kit instances). The user chose **A, the
shipped look**: 40px rows, an FA icon (globe / shop / building) before Body/1 labels, a 1px `color/border/neutral` line between rows,
20px indent per level, and a bordered container (`radius/m`). This deliberately doesn't match WA (32px rows, no icons, no lines, 32px indent,
brand-blue selected bar); the To-Do says to raise it with devs. Tree Item: `Level` 1-5 × `Expanded`, properties Children
(chevron), Icon, Icon Glyph, Label. Code's raw colours aren't drift: the 2026-10-08 colour-role decisions (section D) fold them into `text/primary`,
`icon/default`, `surface/row-active` and `surface/table-hover`, and the Figma Tree already uses those (To-Do 3, corrected 2026-10-09). **Selection (decided 2026-10-09): the full WA model.** Tree Item gained `Selected` False/True/Indeterminate (clones of the
False variants, with property refs re-applied) and a `Checkbox` boolean (our Checkbox, label off, before the icon), for 30 variants on a 3-column grid.
Selected=True fills `color/surface/row-active` with no brand bar (look A). Indeterminate = a partly selected parent (checkbox only). Examples show
single / multiple / leaf. boss-tree has no selection input yet.

### Icon Button component + More Menu pattern (page `5182:198` "Icon Button (Steve)", ComponentSet `5182:343`)
Built 2026-10-09 for BOPD-859. The user's idea: the "3 Button More Menu" is just an icon-only button with a kebab glyph. Button had no
icon-only option (its label can't be hidden, and its padding isn't square), so a separate Icon Button was built, as the WA kit models it.
Each variant was cloned from the matching Button variant (fills, strokes, opacity, radius and height bindings come along for free), then the label and
trailing icon were removed, padding zeroed, and width bound to the same `height/control/*` variable to make it square. Variants: Neutral Plain (icon
`color/icon/default`, hover `color/bg/neutral/subtle`; added because a utility trigger shouldn't be brand blue) + Brand
Filled/Outlined/Plain, × Small/Medium/Large (32/32/50) × Default/Hover/Disabled = 36. `Icon Glyph` TEXT defaults to `ellipsis-vertical`
(user choice over the horizontal `ellipsis` that Card Action uses). The More Menu pattern section composes a Neutral Plain trigger with a
panel of Dropdown Items (`Elevation/Dropdown`, `radius/l`) + Divider + a Danger item, and lists legacy `MoreOptionsMenu` (13 usages) vs
`wa-dropdown` coverage. Dev ticket: BOPD-917.
**Card Action swap (2026-10-09):** Card's `Actions` / `Footer Actions` INSTANCE_SWAP defaults now point to Icon Button (Neutral / Plain /
Medium, `ellipsis-vertical`) via `editComponentProperty` (defaultValue + preferredValues; Card Action dropped from the preferred list).
All 15 slots in the Card set followed automatically; on Accent the glyph keeps its white override. The action slots shrink from 40px to 32px.
The 4 direct Card Action instances (Spinner page example cards, hidden slots) were swapped by hand. `Card Action` (`4699:254`) now
had 0 instances and was deleted 2026-10-09 (user-confirmed). It was a published component, so the next library publish will report it as removed. Card's docs, To-Do 3 and description were updated.

### Split Panel component (page `5192:162` "Split Panel (Steve)", ComponentSet `5192:217`)
Started 2026-10-09 for BOPD-857 ("Selectable Split View"). Neither library has a Split Panel, so it was built to `wa-split-panel`'s source CSS: a grid of
start / end panes with a 4px divider (`--divider-width: 0.25rem`, WA neutral-border-normal → `color/border/neutral`) and a 12px hit area.
Variants: Orientation H/V × Divider Plain (4px) / Handle (20px + `grip-vertical` / `grip`, from WA's "Customizing the Divider") × State
Default / Focus × Position 25/50/75. Focus is an absolute `Focus Ring` layer on top of both panes (`color/border/focus` + `Focus/Ring`). An
effect on the divider itself was hidden under the End pane. Position is a variant because Figma can't resize the Start pane inside an
instance. Start / End are INSTANCE_SWAP slots (placeholder `Split Panel Content` `5192:163`). The example swaps in Tree (Start) and Card (End).
**Direction settled:** the shipped `boss-selectable-split-view` is a custom Left / Both / Right toggle view (Bank Rec). Tom answered on BOPD-857
(2026-10-09): go with WA, show Selectable Split View as an example composed from the Split Panel, and file a code migration ticket (BOPD-1211).

**Selectable Split View** (set `5265:20092`, same page, section "Selectable Split View", added 2026-10-12). `View` = Left / Both / Right. Each variant
is a 600px column: `View toggle` (Toggle `4544:11706`, Options=3, labels Left / Both / Right with icons off, the chosen option Active) above a `Panes`
frame (360 tall, 1px `color/border/neutral`, `radius/panel`, clipped, stroke not included in layout). Both holds a Split Panel instance
(Horizontal / Plain / Default / 50, exactly 298 + 4 + 298); Left / Right hold one full-width `Split Panel Content` instance with no divider. Width is 600
because Figma can't resize the Start pane inside an instance, so the 50% variant is only exact at the base's own 600 (same limit as Split Panel To-Do 3).
Prototype: each toggle option has an On click Change to reaction to its variant (set on the nested option instances; self-targets are rejected, so
the active option has none). Pane content is placeholder. Split Panel To-Do 1 was rewritten as resolved. Open: whether Both → Left → Both returns to 50%
or to the dragged position.

### Skeleton component + BOSS Table skeleton loading (BOPD-1167, 2026-10-09)
`Skeleton` (`5197:167`, page "Skeleton (Steve)" `5197:162`): imported from the WA 3 kit Skeleton (key `0f2f9dfa…`), detached, and rebound
(fill `color/bg/neutral/subtle`, `radius/full`, 16px default, resizable). BOSS Table State=Loading now shows the live header + 5 `Table Row`
**Type=Skeleton** instances (new for Standard and Report). The State Panel instance is hidden, not deleted. The first attempt put absolute bars on the row,
which stayed at the component's natural column positions and bunched up when a row stretched to the table width. So each content cell became a
`Skeleton Cell` frame (copied cell chrome, same `layoutGrow` as the source cell) holding the bar. Report rows needed Second / Third Group on and
skeleton cells inside `group-2/3` at a fixed 32px height (FILL collapses inside the hug-height group frames). Table Cell gained
`Size=Standard, Type=Empty`. BOPD-1167 Done 2026-10-09; dev story BOPD-1177 (boss-table loading state with wa-skeleton).

### Documentation pages (2026-10-09): Icons, Toast Notifications, Animations
- **Icons (Steve)** `5201:166` (BOPD-876): no Icon component, per the standing decision; documents the Font Awesome 7 Pro glyph approach. Code uses
  `<fa-icon>` (500+ usages, aliases in `IconAliases.ts`), and Font Awesome stays as a locked epic decision. Size/weight table maps the Figma icon text styles to
  code classes (`.xsml/.sml/.med/.lg-*-icon`, where "thin" = weight 400, i.e. Regular). Also: colour roles (icon roles only, per colour review H2), 24 common glyphs,
  and editing via the `… Glyph` text properties.
- **Toast page, "Toast / Notifications (wa-toast)"** (BOPD-863): placement map, stacked example (12px `spacing/3` gap), duration guidance
  (5s confirmations; 0 for warning / danger / actions), code, and legacy `alert` service (sl-alert, title + message, refreshing spinner) notes. To-Do 6:
  Toast Item 360 vs WA stack 448px, and the optional title. Toast page sections were restacked (the To-Do already overlapped the Toast section by 3px).
- **Animations (Steve)** `5203:796` (BOPD-860): WA `--wa-transition-fast/normal/slow` 75/150/300ms ease, plus the app's Angular animation library
  (fades 0.3-0.5s, slides / size changes 200ms ease-out / ease-in, rotate 200ms linear, Tada). `wa-animation` is unused. A Smart Animate prototype (toast
  enter / exit, 150ms) uses frames placed directly in the section: NAVIGATE reactions reject frames nested in an auto-layout wrapper.

### Date Input component (page `5200:162` "Date Input (Steve)", sets `5203:632` / `5202:1686` / `5203:1129`)
Built 2026-10-09 to the WA spec (`wa-date-input` + `wa-date-picker`, Pro 3.8; source read from RestaurantUI node_modules — the WA 3 Figma kit has
no date components). The user asked for a rebuild that also covers every Financial Calendar Range option, with each option selectable by designers
and devs. Decisions (user, 2026-10-09): **both fiscal models** (Fiscal variants in the calendar and the select-based Fiscal Range); Presets and
Footer are booleans, **off** by default; the inline week stepper is a field Type. Priscilla's WIP page `4340:13854` was not edited.
- **Date Input** `5203:632` (15): Type Single / Range / Stepper × State Default / Focus / Filled / Disabled / Error / Error Focused (Stepper: Default /
  Focus / Disabled). Built like Input / Quantity Selector: `height/control/m`, `padding/control/m`, `color/bg/input/*`, Focus/Ring and Error/Ring,
  Body/1 value, Body/2 label/hint. The calendar expand-button sits at the end (WA), not the start (today's datepicker). Props: Label, Label Text,
  Required, Hint, Hint Text, Error Text, With Clear. Value text is a direct override. Widths: Single 200, Range / Stepper 288.
- **Date Calendar** `5202:1686` (10): Calendar Standard / Fiscal × Selection Day / Range / Week / Month / Year. Fiscal = Period titles, a P/W column
  ("P10 / W2"), P1–P12, FY years (sample: P10 = Sep 27–Oct 24 2026). Month and Year use WA's months / years views at the day grid's height.
  Booleans: Presets (BOSS addition), Footer (Cancel / Apply, WA footer slot), Calendar Toggle (Toggle instance), Week Numbers (ISO, Standard only).
  `color/surface/default`, 1px `color/border/neutral`, `radius/m`, `Elevation/Dropdown`, 12px padding / gap.
- ~~**Fiscal Range** `5203:1129`~~ (**removed 2026-10-09**, user decision, with its section, example and prototype flow; fiscal units are picked in Date Calendar Fiscal instead): Unit Year / Period / Week / Custom, from Toggle + Single Select instances. Option labels matched code
  (`Period 9: 08/30/2026`, `Period 10, Week 2: 10/04/2026`). Year disables Start/End. Custom uses a 4-option Toggle + two Date Inputs.
- Atoms: **Calendar Day** `5200:183` (Default / Hover / Focus / Today / Outside / Disabled / Selected / Range Start / Range Inner / Range End, 36×32) and
  **Calendar View Item** `5200:194` (Default / Hover / Today / Selected / Disabled). Range fills round at row edges via instance radius overrides.
- Open (page To-Do): outside days shown (WA default off); the fiscal P/W column needs custom rendering in code; week / period / year / stepper are
  BOPD-921 v2; preset list per context; review with Priscilla, then archive her page; Toggle is 34px vs 32px controls.

- **Prototype (2026-10-09)**, section `Date Input / Prototype` (`5206:1211`) on the same page, with 4 flow starting points: **1 Single date** (any
  October day works: each day sets the STRING variable `date-input/single-value` in a new local **Prototype** collection and navigates, and the
  Filled field's Value text is bound to it; clear × resets), **2 Fiscal report range** (guided: Oct 12 → Oct 21, This Period preset, Calendar/Fiscal
  toggle, Apply sets `date-input/range-value`, Cancel), **3 Weekly schedule** (‹ › steps 3 weeks, week rows pick a week), **4 Fiscal Range** (unit
  toggle; Year/Period/Week instances use a 4-option Toggle so Custom is reachable). Screens are top-level frames in the section (not auto-layout).
  Reactions live on nested instance sublayers, and an empty ON_CLICK on each calendar instance stops clicks on it from closing the popup (only
  outside clicks close it). Calendar Day and View Item Default variants got ON_HOVER → Hover (interactive components). Instance-level reactions replace component
  ones, so wired days repeat the hover reaction. Figma auto-adds flow starting points when the first reaction is set, so de-duplicate before setting `flowStartingPoints`.
- **Prototype revision (2026-10-09, later):** Fiscal Range and flow 4 removed. Flow 2's open screens (`5207:1363` Fiscal, `5207:1366` Calendar) now accept
  **any** start / end day. The calendar on those screens is detached (prototype copy only), and each clickable day is wrapped in a `cell` frame holding the base
  day + 4 overlay Calendar Day instances (Selected / Range Start / Range Inner / Range End) whose `visible` is bound to per-day BOOLEANs
  `range/day-{0..34}/{sel,start,inner,end}` (day 0 = Sep 27). Each click runs a CONDITIONAL (pick start vs end, using `range/S`, `range/E`, `range/P`)
  and then 140 SET_VARIABLE expressions that recompute every cell. The field text binds to `range/text` (built by string ADDITION). Presets set S/E directly. Apply copies to
  `date-input/range-value`. Cancel and outside click reset. Both views share the variables, so the toggle keeps the range. **Click-outside fix:** empty-action reactions
  are ignored by Figma, so clicks fell through to the screen's close action. Field and calendar now carry a real no-op (`proto/noop` = true). The API supports
  CONDITIONAL / EXPRESSION actions and `setBoundVariable('visible', bool)` (BOOLEAN variables reject custom scopes).
  The old guided frames (Range / 3 Start picked, 4 Range picked, 4b This Period) were deleted with user confirmation. Flow 2 is now R1 Closed, R2 Fiscal, R2b Calendar, R5 Applied.

### Empty State component (page `5206:19089` "Empty State (Steve)", ComponentSet `5206:19120`)
Built 2026-10-09 to match the shipped `<empty-state>` (`components/bossEmptyState`, 42 usages); there's no WA component. The old Back Office Design Library Empty
State has the same structure. `Layout` Standalone (1px `color/border/neutral`, `radius/m`) / Flush (no top border, square corners). Icon (FA `empty-set`, Lrg Reg
Icon, `color/icon/default`) · 8px · Heading (Heading/3) · 4px · Subheading (Body/1, `color/text/secondary`) · 24px · actions (Button Brand Outlined
primary + Brand Plain secondary, 8px gap), 12px padding, all bound to spacing tokens. Props: Icon, Icon Glyph, Heading, Subheading, Subheading Text,
Actions (off, as in code), Secondary Action. Examples: under a table header, setup guidance, no results with clear-filters, and with an action. Open: BOSS Table's
Table State Panel Empty / No Results was a smaller, different design (24px icon, 16px title), while screens render `<empty-state>`. **Aligned 2026-10-09 (user):** BOSS
Table State=Empty / No Results now show an Empty State (Flush) instance under the header (No Results: magnifying-glass + "Clear search and filters" link). The Table State Panel
is now unused in every BOSS Table state (hidden, not deleted). The set was resized to fit (the No Results variants overflowed it).

### Filter Drawer + Search Bar (page `5221:3845` "Filter Drawer (Steve)", sets `5221:19847` / `5221:3920`)
Built 2026-10-09 from the shipped `<filter-drawer>` (`components/filterDrawer`, 29 usages) and `<search-bar>` (`components/searchBar`, 48). Neither has a WA equivalent. The Filter Drawer is
not a Drawer overlay: it's an inline collapsible bar built on `boss-details` (wa-details) that opens a filter panel under a search row (status-file
entry corrected). **Search Bar** = Input instances (`isExposedInstance`) with the magnifier on, no label / help: State Default / Focus / Filled / Disabled × Width Fixed 240 /
Full. **Filter Drawer** = top row (Search Bar + 32px toggle + optional top-header slot) over a panel (1px `color/border/neutral` top / bottom, 12px padding,
Reset Filters link when Filters=Applied, a Filter Row slot of Selects). State Collapsed / Expanded × Filters None / Applied; booleans Top Header, Dark Panel (a
`color/bg/brand/subtle` overlay with a 19% inner shadow, since a boolean can't change a fill); swaps Top Header Content (Date Input range) and Filter Row; text Filter Count.
Toggle: collapsed = white + 1px brand border + Regular filter icon; expanded = `color/bg/brand/subtle-hover` + Solid icon. **Input fix:** the Focus variant's start icon was hidden
with no property binding (instances omit hidden children, so it can't be undone in an instance), so a focused Search Bar lost its magnifier. It was bound to Show Start Icon / Start Icon like the
other states. Open: naming (boss-filter-bar?), raw colours / `sl-input` in the SCSS, panel look rule, unlabeled filter controls.

### Colour Roles and Sizing pages (2026-10-09)
Two reference pages after Foundations. **Colour Roles (Steve)** `5225:162`: all 91 `color/*` variables in Text / Icon / Surface / Background (2) / Border / Shadow tables. Each row has a swatch bound to
the live variable (so it can't drift), the Figma path, the `--boss-color-*` code syntax (read from `codeSyntax.WEB`; `control/checked` has none), the Light value (alias chain resolved) and a use note, from `tokens.json` plus
the 2026-10-08 / 10-09 decisions. A rules block summarises them: status text darker than icons and fills, orange = warnings only, hover rules, border roles, raw marketing palette, flagged low-contrast roles. Dark values are
unused placeholders. **Sizing (Steve)** `5226:162`: spacing ladder (bars bound to `spacing/*`, Sass `friends` names, WA space mapping, 24 and 32 have no WA match), radius tiles (bound), control sizes
xs-xl (height / padding bound, live controls), the 5 effect styles read live (Focus/Ring, Error/Ring, Elevation/Card / Dropdown / Overlay), z-index scale and layout dimensions from the token doc §6. Foundations still owns the
raw palette, spacing use cases and typography.

**Table Cell and publishing (2026-10-14):** the Table Cell set (`5029:268`, key `c0f739b4...`) reports UNPUBLISHED and cannot be imported by key from another file, even though its siblings in the same "Building Blocks" section (Table Cell Pair, Table Tree Cell, Table Toolbar...) are CURRENT. It still works everywhere because it is nested in Table Row, and edits to it (truncation, the Actions icon properties, the new `Type=Content` variants) reach other files when Table Row is published. Cause of the missing standalone publish is not known; nothing was found wrong with the set (no duplicate variants, consistent property names, in the same section as published sets). It only matters if someone needs to instance a Table Cell directly.
