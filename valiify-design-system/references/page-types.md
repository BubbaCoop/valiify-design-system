# Page types: the need sets the format

Valiify pages do not all share one layout. They share one **system**: the shell, the components, the tokens, the status shapes, the wording and the way actions sit beside what they affect. Inside that system, the **format** of a page follows what the page is for. A page for reviewing a record looks like a review. A page for reports looks like a set of data displays. A page for filling something in looks like a form.

The product keeps growing, so this file is meant to grow with it. It holds the types defined so far, how to choose one, and how to add the next.

## Contents

1. Two layers: what never varies and what follows the need
2. Choosing a format
3. The types so far
4. When no type fits: defining a new one
5. Signs a format is being forced
6. Adding to this file

## 1. Two layers

**The system. Never varies, on any page.**

- The shell: 1920 frame, nav, the white sheet inset 6 with a hairline edge, the header bar with breadcrumbs on the left and actions on the right. Header stays fixed; content scrolls.
- Every part is a library component by key. Every colour, radius and space is a Valiify token. Every icon sits inside Icon Container or Icon Button.
- The status shapes and what they mean. The muted blue accent only for selection and primary actions.
- Wording: say what is wrong, say who and where and what happens, name the result on the main button, spell correctly, real values that reconcile.
- Dialogs, toasts and menus from the library patterns. Nobody pre-selected. Reversible actions offer Undo.
- The principles: calm, reduce before adding, actions beside what they affect, never hide data.
- Hover instead of dividers on rows of data; chevrons down when closed, up when open.

**The format. Follows the need.**

- Whether there is a gutter, a tab row or a side panel.
- The width of the content and whether it is one column, a grid, a table or a canvas.
- What a "unit" on the page is: a row, a card, a tile, a field, an event.
- Whether the page has modes (view and edit, draft and published, idle and running).
- What the main action is and where editing happens.

Consistency means a reviewer recognizes the parts and the language on every page. It does not mean every page has gutter titles and summary lines.

## 2. Choosing a format

Before any layout, answer three questions in a sentence each and put them at the top of the plan:

1. **What is the person here to do?** Judge and decide, find one among many, compose and share, enter or configure, watch something over time.
2. **What is the page made of?** One record with a known shape, many records of the same kind, elements the person chose, fields to fill, events in order.
3. **What changes, and who changes it?** Nothing (read only), single values with a reason, the whole arrangement, the content itself.

Then pick the type whose need matches. Match on the need, not on which page was built most recently.

| The person needs to | The page is made of | Type |
| --- | --- | --- |
| Judge a record and act on it | One record with a fixed shape | Data review |
| Find and open one of many | Many records of one kind | List |
| Browse and manage a set of things | Objects that stand on their own | Collection |
| See what happened and when | Events in order | Timeline |
| Compose, compare and share data | Elements they chose | Report canvas |
| Enter or configure something | Fields to fill | Form |

A page can borrow a small piece from another type (a table inside a review page, a short form inside a dialog). The type is about the page as a whole.

## 3. The types so far

Each entry says the need, the format that follows from it, and how settled it is. "Approved" means there are approved frames in `reference-frames.md`. "Concept" means it has been built once and is waiting for review. "Starting point" means nothing has been approved yet: use it to begin, say so, and treat the result as a concept.

### Data review · approved

- **Need:** a reviewer judges one record and acts on what is wrong.
- **Pages:** Application, KYC, Rules.
- **Format:** the methodology's Content column and Sections and rows rules. Gutter titles, a 960 column, sections that collapse to summary lines, one fixed status column, edits a section at a time with a reason, the Findings panel on the right as the one place for what blocks approval.
- **Unit:** a row that reads on its own.

### Collection · approved

- **Need:** browse and manage a set of things that each stand alone.
- **Pages:** Documents.
- **Format:** a grid of cards grouped in sections, one collapsed line for what is archived, add and request through one dialog.
- **Unit:** a card.

### Timeline · approved

- **Need:** see what happened, in order, and who did it.
- **Pages:** Activity.
- **Format:** lanes with names in the gutter, zoom and sideways scroll, a list of the same events below, selection linked between the two.
- **Unit:** an event.

### Report canvas · concept

- **Need:** compose several data displays, compare them, run them again and send them.
- **Pages:** Reports, and any dashboard, analytics or overview page.
- **Format:** a 12-column grid of resizable elements across the full sheet, with view, edit and run modes. No gutter, no 960 column. Full detail in `canvas-surfaces.md`.
- **Unit:** an element (number, bar, line, donut, table).

### List · starting point

- **Need:** find one record among many and open it.
- **Pages:** the application list, the reports list, queues.
- **Format to start from:** a full-width table or list of rows with hover and a row menu, columns that line up, status as shapes in their own column, search and filters above only if the list is long enough to need them, and a single main action in the header. Follow the library's Application List frame ([693:22560](https://www.figma.com/design/FdcEV83HPv44bzLPAQU1hR/Valiify-Dashboard-Component-Library?node-id=693-22560)): summary cards, search and filter, full-width rows, pagination, sort. Status is a chip; a secondary state (unpublished changes) is an amber dot with its words on hover. Row actions sit in the row's ellipsis menu. When people need different columns, let them choose and save the set to their account, with horizontal scroll when there are many. When a row needs more detail, open a panel to the right; do not expand rows inside a grid. The product list and the Notices lists (Dec 2026) are the most recent examples.
- **Unit:** a row that opens something.

### Form · starting point

- **Need:** enter or configure something correctly, without missing a step.
- **Pages:** settings and institution configuration, product setup, the in-branch application, any full-page create or edit flow.
- **Format to start from:** fields, not rows. One column sized for reading and typing, labels above the fields, fields grouped by what the person is deciding, with a short heading per group. Use the field components (Input Field, Dropdown Field, Radio, Checkbox, Switch, Text Area, Recipient Input). Single choices are radios, multiple are checkboxes, a choice that changes the form is a segment. Required fields block the main action until they are filled, instead of showing errors; a red inline error under a field was rejected (product page, Dec 2026). A field that only applies to one choice appears when that choice is made. Lists the person builds (scoring, checklist, documents) use the chosen-items pattern in `methodology.md`, with required or optional set per item and reordering that does not rely on drag alone. The actions sit at the end and the main one names the result. A long form gets steps or an index of its groups, so the person always knows where they are and what is left.
- **Not part of a form:** summary lines, a status column, the Findings panel, Data Rows standing in for fields.
- **Most recent example:** the product configuration prototype (approved Dec 3 2026, https://claude.ai/artifact/6iFH1iREycPhFN6NMuj6Mi): one page per product type; header, tabs and content on one left edge.
- **Known rule that already exists:** when a reviewer edits applicant data inside a review page, the section becomes a form using the applicant field types and asks for a reason.
- **Unit:** a field.

### Not defined yet

Settings and user management, the business profile, the CMS builder and anything else without an entry here. Use section 4.

## 4. When no type fits

New kinds of page will keep arriving. Do not pick the nearest type and bend the page to it.

1. **Write the need** using the three questions in section 2.
2. **Check for a real match.** If an existing type covers the need with small changes, use it and note the changes. If you find yourself removing most of what defines the type, it is not a match.
3. **Start from the system, not from a layout.** Take the shell and everything in "never varies". Then let the need decide the unit, the width, the columns, the modes and where the main action sits.
4. **Reuse parts before inventing them.** Look through the manifest for components that already do the job, including ones built for other pages.
5. **Say it plainly.** Tell the person this is a new page type, what need it answers and how it differs from the closest existing one. Build it as a concept and show it for review before it goes further.
6. **Record it once approved** (section 6).

## 5. Signs a format is being forced

Stop and go back to section 2 if you see any of these in your own work:

- Gutter titles that are only there because other pages have them.
- Summary lines for things that are not records.
- A status column on a page with nothing to verify.
- A side panel with nothing that blocks anything.
- Charts or tables squeezed into a 960 column, or stacked when they should sit side by side.
- Data Rows used as form fields, or fields used to display data nobody will edit.
- Everything in one tall column when the person needs to compare things.
- A page that cannot do the one thing it was asked for (resize, rearrange, run, fill in) because the layout has no place for it.
- "It matches the Application page" as the reason for a layout decision.

## 6. Adding to this file

When a new or changed type is approved:

1. Add or update its entry in section 3 using the template below, with its status and the date.
2. Add its frames to `reference-frames.md`.
3. If it needed its own parts, list them and where they live. Once they are published in the library, add them to `dashboard-library.md` with their keys.
4. If it is large, give it its own reference file (as `canvas-surfaces.md` does for reports) and link it from the entry.
5. Add anything that went wrong along the way to `figma-build.md` section 6 and the methodology's Anti-patterns.
6. Add a row to the table in section 2 if the need is new.

```
### <Type name> · <approved | concept | starting point> · <date>

- **Need:** what the person is there to do, in one line.
- **Pages:** where it is used.
- **Format:** width and columns, the unit, modes, panels, where editing and the main action live.
- **Unit:** the thing the page repeats.
- **Different from <closest type> because:** one line.
- **Parts:** new components, and whether they are published.
- **Reference frames:** names or links.
```
