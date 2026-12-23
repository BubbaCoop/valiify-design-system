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
| Build a reusable thing by placing parts on it | Pages and the parts placed on them | Editor |
| See and act on everything about one member or organization | One person or business and all their relationships | Record |
| Follow and manage one object over its life | One schedule, account or loan and its history | Detail |
| Enter or configure something | Fields to fill | Form |

A page can borrow a small piece from another type (a table inside a review page, a short form inside a dialog). The type is about the page as a whole.

## 3. The types so far

Each entry says the need, the format that follows from it, and how settled it is. "Approved" means there are approved frames in `reference-frames.md`. "Concept" means it has been built once and is waiting for review. "Starting point" means nothing has been approved yet: use it to begin, say so, and treat the result as a concept.

### Data review · approved

- **Need:** a reviewer judges one record and acts on what is wrong.
- **Pages:** Application, KYC, Rules.
- **Format:** the methodology's Content column and Sections and rows rules. Gutter titles, a 960 column, sections that collapse to summary lines, one fixed status column, edits a section at a time with a reason, the Findings panel on the right as the one place for what blocks approval.
- **Unit:** a row that reads on its own.
- **Not for loan underwriting:** the gutter-section format was rejected for the loan Underwriting tab (Dec 11 2026). Loan review emphasizes what to evaluate (terms, policy against limits, income, debts, collateral) shown visually, with everything editable; see Loan review in the methodology's Page by page. Treat it as a concept until a direction is chosen.

### Collection · approved

- **Need:** browse and manage a set of things that each stand alone.
- **Pages:** the Documents tab of an application.
- **Format:** a grid of cards grouped in sections, one collapsed line for what is archived, add and request through one dialog.
- **Unit:** a card.
- **Not E-Sign any more:** E-Sign was a collection variant until Dec 17 2026; it is now a List with a section rail (see List). Its card view remains as a switch, and cards there stay one size.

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

### List · approved in prototype · Dec 7 2026

- **Need:** find the records that need work among many, see how much is left on each, and open one.
- **Pages:** the application list and its queues; follow it for the reports, product, notices, payments, E-Sign, CRM People and Organizations, and marketing lists, taking only what each list needs.
- **Section rail variant (E-Sign, Dec 17 2026):** when an area holds two kinds of thing with saved views and a product filter, a left section rail sits beside the list: a segment switching the areas (Documents | Templates), views with counts, Products as a filter, Archived pinned to the bottom. The toolbar is search and Filter on the left and Display on the right, with no title or count above it. A list is the default with cards as a switch. Selecting an item opens a viewer (content left, details right), not a side panel.
- **Section tabs variant (Payment Console):** a managerial area with a few distinct lists puts them as section tabs on the header row, not as chip tabs under it.
- **Format:** queues as chip tabs on the left of the header and a Views dropdown on the right beside the main action; a toolbar with search, Filter and filter chips on the left and Display and Quick filters on the right; one-line rows with no dividers (work state, ID, product, name; tags, findings, assignee, date on the right); grouping and columns as Display settings; scroll to load. Full detail in `list-views.md`.
- **Unit:** a row that opens a record.
- **Different from Data review because:** the person scans many records for work, not one record for detail.
- **Parts:** library Tabs (chip), Filter Segments, Dropdown Menu and Menu Item, menu search, Tag (label with group dots), Severity Marker, Avatar, Switch, Dropdown Field, Toast. Package gaps listed in `list-views.md`.
- **Reference:** the prototype https://claude.ai/artifact/1d676LrpSCRegkEXZsaAvj. The library's Application List frame ([693:22560](https://www.figma.com/design/FdcEV83HPv44bzLPAQU1hR/Valiify-Dashboard-Component-Library?node-id=693-22560)) is the older starting point: its summary cards and pagination were replaced.

### Editor · concept · Dec 2026

- **Need:** build something reusable (a template) by placing parts on it, then check it is ready before it is used.
- **Pages:** the E-Sign template builder. Likely also the Notices packet builder, CMS builder and any document or layout editor.
- **Format:** the nav as the icon rail. A mode rail at the far left (Template | Build | Review), with a badge counting what blocks use. One left panel per mode: Template holds the settings of the whole thing (name, where it is used, its documents, order), Build holds who and what gets placed (signers first, then the parts for the selected signer, then fill from data), Review lists what blocks use and every placed part by page. The canvas in the middle with a bar for Edit / Preview / Try it, page and zoom. A right inspector for the selection, laid out like Figma's: grouped sections, short prefix labels, two-column grids, a help icon where a setting is not obvious. With nothing selected the inspector shows what blocks use and quick actions, never an empty panel. The top bar: back and breadcrumbs on the left; what blocks use, save state, undo, more and Save on the right.
- **Unit:** a placed part (a field).
- **Different from Form because:** the person arranges parts on a page they can see, not fields in a column; the same settings are reached by selecting a part.
- **Parts:** E-Sign / Builder Rail, Section Title, Signer Row, Placed Field, Document Page, Stage Bar, Builder Actions, Panel Head (board `380:576`, pending approval).
- **Reference frames:** section 5 of the Ledgersign page in `reference-frames.md`.
- **Node canvas variant (workflow editor, concept, Dec 2026):** when what is being built is a set of connected things (statuses and the moves between them), the canvas holds cards joined by lines on a dot grid, with zoom, Fit and Tidy. Drag cards to arrange, drag from a card's edge to connect, double-click to add. Selecting a card fades what isn't connected to it. The inspector edits the selected card or line; with nothing selected it shows what needs fixing and unpublished changes. A Table view of the same thing is one switch away and opens the same inspector. Test (a sandbox) and Publish sit top right. Prototype: https://claude.ai/artifact/ad77ad44-4824-45c2-ac7a-91fbc1cb8d22.

### Record · concept · Dec 2026

- **Need:** see everything about one person or organization (identity, relationships, accounts, applications, credit, finances, messages) and act on it: open an application, send an offer, reach out.
- **Pages:** the CRM person and organization records (People, Organizations). Likely also account pages reached from a record.
- **Format:** the shell, then three columns.
  - **Left identity panel:** avatar and name with the status tag on the same line, member number, the Core sync line, a field search, Connections as cards, then field sections (Personal, Contact, Residence, Identification, Employment) as label and value lines. Every element sits on the same left and right edges as the search field. Sections share one rhythm: about 10 from the header to the content and about 16 from the content to the divider.
  - **Centre:** chip tabs Overview, Credit, Finances, Messages, Documents, Activity. History lives in Activity, never a tab of its own. Offers are rows on Overview with the accounts and applications, not a tab.
  - **Right panel:** Chat, Notes and Lists tabs. It collapses with the panel-right button at the end of its tab row (the Application page pattern) to a slim rail on the right edge holding Expand panel and one icon per tab, with the unread count on Chat. It never disappears completely.
- **Unit:** a one-line row on a grid shared by every row on the tab (applications, accounts, offers and closed items use the same column positions).
- **Different from Data review because:** the person looks across many things one member has, not down one application to judge it. There is no gutter and no Findings panel.
- **Parts:** library Tabs (chip), Tag, Avatar, Icon Button, Dropdown Menu, Toast, the Application page assignee pill and Assign menu, the Payment Console grouped bands, the Documents preview dialog. Prototype only, not in Figma yet.
- **Reference:** the CRM prototype https://claude.ai/artifact/Fguy2MToPrXDPUaXKLjs5H. Tab-by-tab rules are under CRM record in the methodology's Page by page.

### Detail · concept · Dec 2026

- **Need:** follow one object that lives over time (a recurring payment schedule, a loan or deposit account) and act on it: change the payment method, skip a payment, fund it, adjust it within limits.
- **Pages:** the Payment Console recurring schedule page; the CRM account page (loans and deposits). The CRM Credit tab borrows its order.
- **Format:** a full page reached from a list or a record, with breadcrumbs back to it and the object's name and status in the header; the link to the original application sits near the top with the name. Everything high level comes first: the summary and breakdown of the object (balance, payment, frequency taken from the loan itself), then a collapsible chart of its life over time (balance over time, the effect of a missed payment, a "Try a change" calculator), collapsed by default. Then its full history as one long list that just keeps going (runs, payments, tradelines), grouped by band. Actions are in the header and on the rows; consequential ones open dialogs ported from Move money.
- **Unit:** the object's own summary, then a one-line history row.
- **Different from Record because:** it is one thing the member has, not the member; there is no identity panel or Chat.
- **Parts:** library Page Breadcrumbs, Tabs, Data Row, Severity Marker, Dropdown Menu, Toast; the Payment Console bands. Prototype only.
- **Reference:** Payment Console prototype (Recurring, a schedule). Every account always has activity and documents from its opening, so those never show empty.

### Form · starting point

- **Need:** enter or configure something correctly, without missing a step.
- **Pages:** settings and institution configuration, product setup, the in-branch application, any full-page create or edit flow.
- **Format to start from:** fields, not rows. One column sized for reading and typing, labels above the fields, fields grouped by what the person is deciding, with a short heading per group. Use the field components (Input Field, Dropdown Field, Radio, Checkbox, Switch, Text Area, Recipient Input). Single choices are radios, multiple are checkboxes, a choice that changes the form is a segment. Required fields block the main action until they are filled, instead of showing errors; a red inline error under a field was rejected (product page, Dec 2026). A field that only applies to one choice appears when that choice is made. Lists the person builds (scoring, checklist, documents) use the chosen-items pattern in `methodology.md`, with required or optional set per item and reordering that does not rely on drag alone. The actions sit at the end and the main one names the result. A long form gets steps or an index of its groups, so the person always knows where they are and what is left.
- **Not part of a form:** summary lines, a status column, the Findings panel, Data Rows standing in for fields.
- **Most recent example:** the product configuration prototype (approved Dec 3 2026, https://claude.ai/artifact/6iFH1iREycPhFN6NMuj6Mi): one page per product type; header, tabs and content on one left edge.
- **In-branch application (Dec 2026):** one single form for the whole application, typed in full with the applicant present, the primary applicant included automatically and a co-signer (loans) or joint owner (deposits) added with one action; then review, offers and signing. It doesn't copy the review page's UI to match. Product pop-ups ask only what changes the form (purchase or refinance, the reason for an unsecured loan). Frames: the In Branch pages of General Dashboard Update.
- **Known rule that already exists:** when a reviewer edits applicant data inside a review page, the section becomes a form using the applicant field types and asks for a reason.
- **Unit:** a field.

### Not defined yet

Settings and user management, the business profile, the CMS builder and anything else without an entry here. Use section 4. The marketing pages (offers, campaigns, automations, content, audiences) are concepts built as Lists with one small visual per row and Detail-like pages with a Results section; treat them as concepts until approved.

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
