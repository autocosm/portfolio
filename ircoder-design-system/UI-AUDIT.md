# iRCoder redesign: round 3 changes and UI audit (December 2026)

This round updates the **After** (redesign) mode of `iRCoder-legacy-prototype.html` and the matching components in `iRCoder-design-system.html`. The **Before** mode still shows the 2021 legacy UI exactly as saved.

## Part 1: Requested changes

| # | Change | Where |
|---|---|---|
| 1 | Menu labels shortened and reordered: **Home** (was Latest Updates, now first), **Cases**, **Reports**, **Inventory** (was the PIIMS logo), then admin-only **Admin**, **Company**, **Global**. When the bar runs out of room, the admin groups collapse first into a "…" menu, from the right. **Help** is a question-mark icon button by the user menu. | Prototype nav builder; DS App header, Menu group |
| 2 | Helpful Videos side rail removed. | Prototype Home; DS Footer section (side rail retired), Gaps |
| 3 | Gold CTA button removed from the CSS and the system. Start coding is a primary button. | `.input-button-cta` / `.btn-cta` rule deleted; DS Buttons, Contrast, Brand swatches |
| 4 | Charts use `--dataviz-1…8` first, ranked by value (largest slice = series 1). | Prototype Home charts; DS Data visualization |
| 5 | Main window is fluid. Legacy shrink-to-fit tables and the 72rem output wrapper fill the 1500px frame, which stays centered. | Prototype layout CSS; DS Spacing & layout |
| 6a | Case header rebuilt as an aligned, sectioned form (Case, Patient, Physician, Sedation, Quick!) in two label/control columns. | Prototype Case header; DS Form layout |
| 6b | Enumerated steps use a vertical, numbered **step rail** with nested sub-steps, replacing the inline text breadcrumb. Case tools (change user/module, add a comment, reset case) sit apart below the steps. | All coding steps; DS Step rail, Coding step layout |
| 6c | Required fields are shaded pink with an asterisk and a key until filled; errors (2px red border + message) appear only after interaction. | Case header; DS Form layout |
| 6d | Borrowed from the After UI / Proposed UX audits: section heading bands instead of rules, Reset moved out of navigation into a secondary button, compact quick-add (+) buttons, switches for audit mode / sedation / Quick!, sedation questions disclosed only when needed, total sedation time calculated, patient age shown from date of birth. | Case header; DS Form layout |

## Part 2: Audit

Reviewed every After screen (Login, Home, Case header, Cardiac cath, Other coronary, Confirmation, Peripheral cath) against the design system rules and impeccable.style's audit lenses (hierarchy, clarity, craft; P0–P3), at 1440px and 760px.

### Findings

| Priority | Screen | Finding |
|---|---|---|
| P1 | All steps | Primary action sits at the very bottom of long panels (Other coronary, Peripheral) and in a different place on each step. |
| P1 | Cardiac cath, Other coronary | Checking a procedure did nothing: its follow-up questions never opened (bug). Every option sat on a solid blue band with no checked state. |
| P1 | Peripheral cath | Tier-colored vessel text as light as ~1.9:1 (Common Hepatic); dot-leader indentation ("........36246"); two identical "Mark selected" buttons; Find needed a click. |
| P2 | All steps | Case bar was a label/value table with colons, "--", and "No Treating Physician" repeated. |
| P2 | All screens | Panel and section headings in Title Case with trailing colons ("Select Cardiac Catheterization Procedures:"). |
| P2 | Confirmation | Heavy black table rules, codes in proportional type, stacked `<br>` gaps between tables, fixed 72rem wrapper overflowing the frame. |
| P2 | Home | No page title; the one primary action (Start coding) buried below alerts; a 600px change log led the page while charts sat to the side; empty future months plotted as zero; legend order didn't match the slices. |
| P2 | Cardiac cath, Home | Error red used for non-errors: "(Catheter must cross Aortic valve)" and the Add Update / Edit commands. |
| P3 | All steps | "Add a comment" floated outside the panel, apart from other case actions. |
| P3 | Home | Filters toggle looked like a disabled header bar; Print to PDF used a one-off jQuery UI button. |

### Ten priority fixes (implemented)

1. **Pinned action bar** (`.action-bar`): every step's actions in one bar at the end of the panel, sticky to the bottom of the window, back → secondary → primary, destructive pushed right.
2. **Case summary** (`dl.case-summary`): uppercase terms over values, IDs in mono, missing values read "Not set".
3. **Headings in sentence case without colons** across panels, sections, table headers and chart titles.
4. **Option rows**: white rows with hover and a checked tint; checking a row now reveals its follow-up questions.
5. **Output tables**: light rules, mono codes, right-aligned units, no colon headers, no stacked line breaks, fluid width.
6. **Vessel picker**: indentation instead of dot leaders, tier text at grade 60 (4.5:1), filter as you type, one Mark button.
7. **Home layout**: page title with Start coding as the page's primary action, alerts next, charts in the main column, updates in a scrollable side column; Filters as a toggle button; Export PDF as a secondary button.
8. **Charts**: future months omitted, donut ranked by value so color order follows size, legend in the same order.
9. **Color meaning**: caution ink for requirement notes, link blue for admin text commands; red is reserved for errors and destructive actions.
10. **Case tools together**: "Add a comment" joins Change user, Change module and Reset case in the step rail.

### Still open (next round)

- Session panel: always-visible "1 hour, 59 minutes" box overlaps the header; replace with a quiet header chip plus a 5-minute warning dialog.
- Login: unchanged this round.
- The legacy option labels are Title Case clinical names; converting them is content work for the coding team.
- Figma UI kit not yet updated to match (nav, step rail, form layout, action bar, case summary).

---

## Round 4 (December 9, 2026): prototype polish

| # | Request | What changed |
|---|---------|--------------|
| 1 | Prototype controls overlap and cover the screen | One bar docked to the bottom edge. Style sits on the left and Page on the right. The page reserves the bar's height so nothing hides behind it, and sticky action bars stop above it. Under 1180px the Before/After captions drop; when the page buttons no longer fit, they become a menu; under 600px the "Style" and "Page" labels drop. P still hides the bar. |
| 2 | Body text one weight heavier | Body text moves from 400 to 500. Headings, labels and buttons keep their weights. |
| 3 | Radio labels match checkbox and switch labels | Radio, checkbox and switch labels share `--choice-label-size` (0.875rem). |
| 4 | Add buttons | 2rem green-60b circle with a white plus, in a non-wrapping `.input-action` row with its select. |
| 5 | Menus | Reports and Admin follow the specified two-column groups, split by rules with no sub-headings. Inventory loses its duplicate Inventory reports column. Help is one vertical list. |
| 6 | Page surface | `--color-surface-page` is now blue-05p, a chromatic light blue, instead of cool-20. |
| 7 | Home | Charts move into a panel of cards that sit side by side or stack, are drawn at the card's width, and redraw on resize. Legends are HTML and wrap. The bar chart's scale starts at zero. Both alerts stack at the top of Latest updates, and each has a close button. Under 960px, Latest updates stacks above the charts and scrolls. |
| 8 | Session panel | The timer sits in the logo band of the header instead of floating over the page. |
| 9 | Footer | Footer padding is tighter. The only space below the footer is the docked bar's own height. |

Notes: Admin no longer lists Diagnosis Loader, because the requested arrangement leaves it out. The chart series were already on `--dataviz-1` and `--dataviz-2`; the bar legend now matches the module legend.

## Round 5 (December 9, 2026): asset sync

- `--color-surface-page` is blue-05p (Mike's correction to round 4).
- `.form-grid` columns go side by side from 24rem each (was 26rem), so the case header keeps two columns at a 1280px window.
- Design system: screen thumbnails re-shot from the current prototype; specimen stages and template wireframes sit on `--color-surface-page`.
- Case study slider After images re-rendered at 1920x1200 (1280x800 window at 1.5x), matching the Before framing.
