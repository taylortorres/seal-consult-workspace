# SEAL Consult Workspace · Design System

Version 1.0 · source of truth: Figma file `JZTKRuCrX9BQeAzepV0uaQ`, frame **Comparison · Cool-neutral foundation** (node `272:1553`).
Research prototype with synthetic data. Nothing here implies Stanford or Epic endorsement.

The system is deliberately quiet. The page stays neutral so that the only color a clinician sees means something: something is blocked, someone is waiting, or something is new. Every rule below follows from that.

---

## 1. Principles

1. **Color carries meaning, never decoration.** Neutral surfaces; color only for status, urgency, unread, and the primary action.
2. **Words in sans, data in mono.** Geist for language, Geist Mono for system-generated values.
3. **One primary action per surface,** shown as a dark capsule. Everything else is secondary or a link.
4. **States are truthful.** Labels name exactly what was recorded (see §9). No inferred progress.
5. **Calm density.** Familiar worklist structure, generous but consistent spacing, no ornament.

---

## 2. Color tokens

### Neutrals
| Token | Value | Use |
|---|---|---|
| `--ink` | `#1F2328` | Primary text, primary buttons, selected-tab underline, dark badges |
| `--ink-2` | `#5E6470` | Secondary text, labels, metadata. **Lowest allowed text color** (5.9:1 on white) |
| `--ink-3` | `#3F4450` | Strong secondary text on tinted fills, neutral tag text |
| `--canvas` | `#FFFFFF` | Page background, app header (white since palette v2, Figma `273:6380`) |
| `--surface` | `#FFFFFF` | Cards, table body, dialogs, side panel |
| `--sunken` | `#F2F4F7` | Incoming message bubbles, inset fields |
| `--table-head` | `#EEF1F5` | Table header row |
| `--line` | `#E3E6EB` | Dividers, table-header bottom border, input borders |
| `--line-subtle` | `#ECEEF1` | Row separators inside tables and lists |
| `--hair` | `rgba(16,24,40,.08)` | Outer edge of cards, table, search |
| `--line-control` | `#D5D9E0` | Secondary button and select borders |
| `--dashed` | `#A9B0BB` | Dashed border for automated system notes only |

Never use `#98A2B3` or lighter for text. Placeholder and "Not recorded" text use `--ink-2`.

### Status (tier = what the clinician must do; the label names the event)
| Tier | Meaning | Tag fill / text | Card band fill / text / dot |
|---|---|---|---|
| **Blocked** (red) | Care is stalled: page failed, order failed | `#FFE5E2` / `#B42318` (5.5:1) | `#FFE5E2` / `#B42318` / `#D92D20` |
| **Waiting on you** (amber) | Someone needs your response: redirection requested, information requested | `#FFF0C2` / `#8A4B08` (6.0:1) | `#FFF0C2` / `#8A4B08` / `#DC8A00` |
| **For review** (blue) | Something new for you to read; acting is optional: recommendations recorded | `#E1F2FF` / `#0859AC` (6.0:1) | — (never a card) |
| **Neutral** (gray) | Nothing for you right now (waiting on others, or closed): paged, page submitted, accepted, information updated, done, archived | `#EEEFF2` / `#3F4450` (8.5:1) | — (never a card) |

Four tiers only, all versions, no green. Each answers "what does this need from me?": red = fix it, amber = someone is waiting on you, blue = new for you to review, gray = nothing for you now. Waiting on others is gray, not blue; if it stalls, the amber follow-up note ("Paged over an hour ago. Follow up?") brings it back. Blue also matches the unread dot ("new for you"). Tag and card band use the same fill and text per tier.

Card color options (Prototype controls → Card colors; default **Soft** above). All pass 4.5:1:
| Option | Red fill / text / dot | Amber fill / text / dot |
|---|---|---|
| Bright | `#FFD6D1` / `#B42318` / `#E5372B` (4.9:1) | `#FFE38F` / `#7A4100` / `#E09B00` (6.4:1) |
| Vivid | `#FFC4BC` / `#A01B12` / `#E0281C` (5.2:1) | `#FFD866` / `#6B3800` / `#C98500` (7.0:1) |
| Solid band | `#D92D20` / `#FFFFFF` / white (4.8:1) | `#FFC53D` / `#3D2600` / `#3D2600` (9.0:1) |
Under Solid band, table tags use the Bright values.

Other semantic colors:
| Token | Value | Use |
|---|---|---|
| `--urgency` | `#9E2C2C` | Emergent / Urgent flag + word beside the patient name |
| `--unread` | `#2563EB` | 8px unread dot only |
| `--warning-text` | `#8A4B08` | Follow-up note above the tag: "Paged over an hour ago. Follow up?" (600). Opens consult details. The 1-hour threshold is illustrative. |
| `--outgoing` | `#EAF1FD` | Your own message bubbles |

Rules: no gradients, glass, blue or lavender washes. A status color appears only on a tag, a card band, a flag, or a one-line note. Blue is never used for buttons.

---

## 3. Typography

Families: **Geist** (`--sans`) for all language. **Geist Mono** (`--mono`) for system data. Load weights 400 / 500 / 600 only.

### Type scale (Geist)
| Role | Size / line | Weight | Tracking | Use |
|---|---|---|---|---|
| `display` | 24 / 32 | 600 | −0.3 | Page title ("My consults") |
| `title-1` | 20 / 28 | 600 | −0.3 | Dialog titles, side-panel patient name |
| `title-2` | 18 / 24 | 600 | −0.35 | Patient name on attention cards |
| `lead` | 16 / 24 | 500 | −0.1 | Consult question when it leads a panel or dialog |
| `heading` | 15 / 20 | 600 | 0 | Section headings (Needs your attention, Files, Activity) |
| `body` | 14 / 20 (21 for paragraphs) | 400 | 0 | Default text, table cells, messages |
| `body-strong` | 14 / 20 | 600 | 0 | Names, event titles, emphasis |
| `label` | 13 / 18 | 500 | 0 | Field labels (MRN, Room, Urgency), tab labels secondary |
| `caption` | 12.5 / 18 | 400 | 0 | Metadata lines, sources, table header labels (500) |
| `tag` | 12 / 16 | 600 | 0 | Status tags, "Latest" badge |

### Data (Geist Mono)
| Role | Size / line | Weight | Use |
|---|---|---|---|
| `data` | 14 / 20 | 500 | Standalone values in panels and dialogs: MRN, room, callback number, times |
| `data-sm` | 12.5 / 18 | 500 | Table timestamps, room · MRN lines, pagination range |
| `data-band` | 13.5 / 20 | 600 | Card band status label (UPPERCASE) and time |
| `count` | 11.5 / 16 | 600 | Count badges (tabular numerals) |

### Mono rules
- Use mono for **standalone system values**: times, dates, room/bed, MRN, phone numbers, counts.
- Do not show file type or size metadata ("PDF · 84 KB"). File rows show only the file name and "Shared by [name]": no time, no delivery note (delivery status lives in Activity).
- **Never** use mono inside a sentence, message bubble, consult question, or button label.
- Mono values always use tabular numerals.

### Casing rules
- Sentence case everywhere ("Redirection requested", "Add info", "Automated").
- The only uppercase text is the card band status label in Geist Mono.

---

## 4. Spacing, radius, elevation

**Spacing scale (px):** 4 · 8 · 12 · 16 · 20 · 24 · 32 · 40 · 64. No other values.
- Card body padding 18 × 20 × 20, gap 14 (band 11 × 20). Compact density: 16 × 20, gap 12. Panel column padding 24. Dialog padding 32.
- Page gutter: see §6 Layout.

**Radius:**
| Value | Use |
|---|---|
| 16 | Cards, table, dialogs |
| 14 / 4 | Message bubbles (4 on the corner nearest the sender) |
| 12 | Inset containers: system notes, file rows, contextual action boxes |
| 10 | Card body top corners inside the band (inner = outer − band inset) |
| 6 | Status tags, "Latest" badge |
| 999 | Buttons, search, selects, count badges, avatars |

**Elevation:**
| Level | Value | Use |
|---|---|---|
| e0 | none | Table rows, inset containers |
| e1 | `0 1px 2px rgba(16,24,40,.05), 0 6px 16px -4px rgba(16,24,40,.05)` | Cards, table |
| e2 | `0 1px 2px rgba(16,24,40,.06), 0 8px 20px -4px rgba(16,24,40,.12)` | Card hover and selected |
| e3 | `0 2px 4px rgba(16,24,40,.06), 0 24px 48px -12px rgba(16,24,40,.24)` | Dialogs |
| scrim | `rgba(16,24,40,.32)` | Behind dialogs. Never a white wash. |

---

## 5. Components

### Buttons
| Variant | Spec | Use |
|---|---|---|
| Primary L | 40px, `--ink`, white 15/600, padding 0 20 0 18, radius 999, icon allowed | **New consult** only (plus icon) |
| Primary M | 36px, `--ink`, white 14/600, padding 0 17, radius 999, **text only** | Card and dialog primary actions |
| Secondary M | 36px, white, 1px `--line-control`, `--ink` 14/500, radius 999 | Cancel, secondary dialog actions |
| Control S | 32px, white, 1px `--line-control`, 13/400 + value 600 | Filter, Group by, Sort |
| Link | `--ink` 14/500, underline on hover | Tertiary navigation |

One primary per surface. Hover `#363B43`. Disabled `#9AA0A8`, no shadow. Focus: 2px `--ink` outline, 2px offset.

### Status tag
22px tall, padding 0 8, radius 6, `tag` type, tier colors from §2. Label is the recorded event, sentence case. One tag per row.

### Count badge
Height 18, min-width 21, padding 0 7, radius 999, `count` mono. Dark (`--ink` / white) for "Needs your attention" and the selected tab; neutral (`#E9EAEC` / `#4B5160`) otherwise. Always equals the number of underlying records.

### Attention card
1px `#E3E6EB` outline, no resting shadow (e2 on hover/selected). Actions: Page failed → **Retry page** (opens the failure dialog; nothing retries automatically). Redirection requested → secondary **Review** (opens the redirection review) + primary **Redirect page** (one explicit click sends the suggested page with the original request's attachments; the card shows "Sending…", then the completion toast; a failure opens the review dialog with the error and nothing is sent). Information requested → **Add info**. Band (tier fill, 8px square dot, `data-band` status + time) → white body (radius 10 top) → patient (`title-2` + room in `data` + urgency flag) → service (`body`, `--ink-2`) → context (message or system note) → right-aligned Primary M. No divider. Equal heights per row; buttons share a baseline.

### Messages
- Incoming: 36px avatar left, name `body-strong`, bubble `--sunken`, radius 4/14/14/14, padding 12.
- Outgoing (you): right-aligned, bubble `--outgoing`, radius 14/4/14/14.
- Automated system note: dashed 1px `--dashed`, radius 12, padding 12, header "Paging system" + "Automated" (`caption` 500). No avatar.

### Table
Header `--table-head`, labels `caption` 500 `#4B5160`, bottom border `--line`. Rows `body`, separators `--line-subtle`, padding 16 × 20, unread dot in a 14px gutter. Columns: Patient (name + urgency flag, room · MRN in `data-sm`) · Latest update (tag, then time in `data-sm`, then optional warning note) · Service (32px avatar + service + consultant) · Consult reason.

### Side panel and dialogs
Same tokens. Field label `label` + value `body` (or `data` when it is a system value). Patient name `title-1`. Consult question `lead`. Section headings `heading`. Timeline "Latest" uses the information tag style. Nothing below `--ink-2`.

### Urgency
Routine shows nothing. Urgent: outline flag + "Urgent" (500). Emergent: filled flag + "Emergent" (600). Both in `--urgency` (icon and word, one color), `caption` size after the patient name; `body` size when it is a field value in the panel or dialogs. Same component everywhere. Never a pill, never mono, never orange.

### Iconography
Icons only when they carry meaning or are the established control: plus (New consult), search, close, chevrons, urgency flags, file type. No decorative icons (no room pins, no clocks beside times). 16px, 1.5–1.8 stroke, `currentColor`.

---

### Table sorting
- Sortable headers: **Patient** (first click A–Z), **Latest update** (first click newest first; the default), **Service** (A–Z). Consult reason is not sortable. Clicking the active header flips direction; there is no "unsorted" third state.
- Only the label + arrow is a button (`aria-sort` on the column header, 28px+ target, 6px radius, hover `rgba(16,24,40,.05)`). Active header: ink, 600, solid arrow. Inactive: arrow appears at 45% on hover/focus. No color.
- Sorting lives only in the headers, spreadsheet-style; there is no Sort menu (the toolbar is Filter + Group by). Urgency: in the Figma and Hybrid versions the Patient header reads **Patient | ⚑ Urgency**: a second, labeled sort button after a 1px `#D5D9E0` divider (flag outline `#6B7180` at rest; filled `--urgency`, bold label and direction arrow when active). The two primary sorts are therefore both visible header labels, Latest update (default) and Urgency. Urgency sorts most urgent first (Emergent → Urgent → Routine), then flips. Where an Urgency column exists (previous prototype), its header does the same. Action items are already prioritized by the Needs your attention cards above the table.
- Ties fall back to most recent update. With Group by on, sorting applies within each group. Changes are announced ("Sorted by service, A to Z").

### Search
Search covers the whole page. Matches are highlighted in attention cards and table rows with a neutral mark (`#E4E7EC`, radius 3, inherits text color and weight; never a status color). Attention cards without a match fade to 45% (full opacity on hover or focus) instead of disappearing, so pagination stays stable; the table filters to matching rows.

### Field focus
Text fields and the search pill show one ink ring on focus: 1px `--ink` border + 1px `--ink` ring. No blue, no double outline, no outline on the input inside the search pill.

## 6. Layout

- App header 72px on `--canvas`: profile (36px avatar, name `body-strong`, role `caption`) · search (40px pill, max 480) centered · New consult right.
- Page gutter: `max(72px, (viewport − 1260px) / 2)`; 1260px content at 1440. Floating prototype controls live in the right gutter.
- Page title, then Needs your attention (3 cards per page, arrow pagination, newest first), then tabs + controls, then table.
- Urgency has no column; it is a flag on the patient and a Sort option (Sort → Urgency puts Emergent, then Urgent, first).
- Side panel opens as the established two-column drawer; dialogs are centered over the scrim.
- Readable at 1440 × 900 and 1280 × 800 with no horizontal scroll.

### Optional refinements (off by default; Prototype controls → Design version)
- **Navigation rail:** 80px on `--canvas`, full height, 1px `--line` right edge. SEAL mark (60px wide) in the top 72px, then 64 × 56 nav items (20px icon over 12/16 500 label). Active: white fill, `--hair` ring, `--ink` 600; inactive `--ink-2`. Placeholder destinations are labeled as such. Prototype controls move to the foot of the rail, and the page gutter tightens to `max(40px, (column − 1280px) / 2)`.
- **Hybrid design version** (Design version → Hybrid): the *previous prototype* (Inter type, original header with SEAL logo, original left nav, original table and tags, panel and dialogs) with only three pieces from this system: the attention cards (Soft palette, Geist Mono band, outline), the 40px pill search, and the pill Filter / Group by / Sort controls. Buttons: every primary action (New consult 40px; cards, panel and dialogs 36px) is a near-black capsule `--ink` `#1F2328`, 600 weight (hover `#363B43`), matching the Figma version; focus rings use the same ink. The selected table row has a 3px ink inset accent on a neutral `#F4F5F7` tint. Selected menu options (Filter, Group by, Sort) and the active nav item are ink, 600 weight (nav on `#EEF0F3`). Blue remains only for unread dots and information tags. Every secondary action (Cancel and similar) is a 36px white pill like the filter controls: 1px `#D5D9E0`, 500 weight, no shadow, hover `#F7F8FA`. Header is always bordered (1px `#E4E7EC`), since the left nav needs an edge to meet; the Figma version keeps the scroll-linked edge. Urgency is a flag beside the patient name (filled Emergent, outline Urgent, `--urgency`) in the table and panel, with no Urgency column. Mono is a toggle (Prototype controls → Hybrid mono): **Cards only** (default; band, band time, card room), **Times + IDs everywhere** (the §3 mono rule applied to times, room, MRN and callback in the table, cards, panel and dialogs, at 0.92em beside Inter), or **None** (Inter everywhere). Card edge (toggle Hybrid card edge): default is the original prototype's treatment, a subtle 1px `#EDF0F5` stroke plus shadow `0 1px 2px rgba(16,24,40,.025), 0 3px 12px -4px rgba(16,24,40,.035)`, a 1px lift with shadow `0 1px 2px rgba(16,24,40,.03), 0 4px 14px -4px rgba(16,24,40,.07)` on hover and when selected (no lift under reduced motion); "1px outline (Figma)" restores the `#E3E6EB` stroke. Card band typography is a toggle (Hybrid card band): Geist Mono caps (default), Inter sentence case (600 14px, time 500 13px; same wording and casing as the table tag), Inter small caps (600 12px, +0.06em), or Inter + status icon (16px alert / redirect arrow / message icon in the band text color replacing the dot). The Inter options also set the band time and card room in Inter with tabular numerals. Pager arrows are 32px circles (toggle Hybrid arrows: Outline circle default, Soft filled circle, Chevrons only, Joined pill, Blue outline circle); disabled arrows keep the shape with `#E4E7EC` / `#C4C9D2`. Count badges are 20px round pills, a circle for one digit (toggle Hybrid counts: dark when active default, all neutral, blue when active); "active" means Needs your attention and the selected tab. Latest update cells show the tag first, then the time; the follow-up cell ("Paged over an hour ago. Follow up?" above the Paged tag) keeps its own order. Table tags: "Page failed" uses the red tier (`#FFE5E2` / `#B42318`) and waiting-on-you tags ("Redirection requested", "Information requested") the amber tier (`#FFF0C2` / `#8A4B08`), matching their card bands exactly; all other tags keep the original colors.
- **Compact density:** card body padding 16 × 20, gap 12; table rows 10px vertical padding; page top padding and title margin 16.

---

## 7. Accessibility

- Text contrast ≥ 4.5:1 (all token pairs above are verified). Non-text UI ≥ 3:1 where it conveys state.
- Color never stands alone: every status has a text label; urgency has an icon and a word.
- Visible focus on every interactive element; Escape closes dialogs; focus returns to the trigger.
- Targets ≥ 32px (24px minimum).
- Respect `prefers-reduced-motion`.

---

## 8. Motion

Motion only answers an action: dialog rise in / drop out, side panel slide, card exit after a completed task, header edge fading in with scroll. No ambient animation.

### Completing a card task
1. The dialog closes on Send; the card exits immediately (160ms: fade + 6px drop + 0.985 scale; opacity only under reduced motion). Once the dialog has fully closed, siblings slide into the gap at once with a decelerating curve (380ms, `cubic-bezier(.2,.8,.2,1)`), so the vacated slot never sits visibly empty (never an ease-in for this). Count and range update together. No in-card check or hold.
2. A **toast** confirms at bottom center: dark ink pill (`#1F2328`, radius 999, e3 shadow), white check disc, **recorded event** in 600 + "· patient" in `#C9CDD3`, a **View** button (opens that consult) and ×. 
3. 3s, paused only while it has keyboard focus (not on hover, so a resting pointer never strands it); Escape or × dismisses; one toast at a time (a new completion replaces it). It is the live announcement (`role="status"`).
4. Copy names the recorded event only ("Reply sent", "Page submitted to Cutaneous Oncology"), never delivery or acknowledgement. No Undo: a sent page cannot be truthfully recalled.
5. The previous in-card check remains as Prototype controls → Completion feedback → "In-card check, then fade".

---

## 9. Truthful-state vocabulary

| Label | Means | Does not mean |
|---|---|---|
| Order created | Consult order exists | Anyone was paged |
| Paged / Page submitted | Page sent to the paging system | Delivered or read |
| Page failed | Paging system returned an error | — |
| Accepted | Consultant explicitly accepted | Active review, messages, or recommendations |
| Redirection requested | Consultant suggested another service | A new page was sent (stays until you submit one) |
| Information requested / updated | Message requested / your reply sent | The consultant has read it |
| Recommendations recorded | Recommendations entered | A signed note exists |
| Awaiting acknowledgement | No receipt, acceptance or decline after the illustrative threshold | Failure |

Do not invent events to fill timeline stages. Unrecorded stages read "Not recorded". All actions are simulated with synthetic data.

---

## 10. Applying the system

- Implementation lives in the prototype under `:root[data-ds="figma"]` (default). The previous prototype remains selectable in Prototype controls → Design version.
- New UI must use tokens, not raw values. If a value is missing, add a token here first.
- Fields, hours, urgency definitions, thresholds and contact data not validated by SEAL are labeled illustrative.
