# Dashboard design methodology

Nov 22, 2026 · @Nick · updated Dec 5, 2026 (reject and close flow, Notices, lists, product configuration, navigation, dialog layout)

## Purpose

This is how the Valiify dashboard gets designed and kept consistent as it changes. It is drawn from what I approved, what I turned down, and what I kept correcting across the redesign of the Application, Findings panel, KYC, Documents, Rules and Activity pages.

Use it two ways. Before starting a change, read Principles and Process. Before showing a change, check it against the Status language, the Library discipline and the Anti-patterns. If a change breaks a rule here, either it is wrong or the rule needs updating, and the rule gets updated on purpose, not by drift.

## Principles

The dashboard should feel calm, organized and hand-made. Every change is judged against these.

1. **Swiss structure, Japanese ma, MUI softness.** Organized and natural, never brutalist. No heavy black rules, square corners or solid black controls. Space does the separating; hairlines only where needed.
2. **Reduce before adding.** The review pages are too busy by default. A change should remove something, merge two things or say something once. Documents is the reference for “reduced enough.”
3. **Evaluation and action, not data display.** The page exists so a reviewer can judge and act. Actions sit on the row or item they affect, as quick inline decisions, instead of in separate lists, modals or pages.
4. **One place for what blocks approval.** Findings, checklist items and limits all live in the Findings panel. No “Needs attention” list, no blocking modal, no separate review mode.
5. **Never hide data.** A workflow or step view can guide, but the full record is always reachable on the same surface.
6. **Consistency beats novelty.** If the system already shows something one way, use that way. A new container, row style, filter or marker needs a reason that applies to more than one page.
7. **Every line should read on its own.** A reviewer should know what is wrong from the collapsed line, without opening it.
8. **External inspiration only lightly.** Linear, Claude and others can inform a detail. Copies, or anything that looks AI-generated, get rejected.
9. **Facts, not sentences.** Text is labels and real values. No helper lines, descriptions, subtitles or toast messages that explain the interface or restate what is already on screen. If a line does not change what the reviewer does next, cut it.
10. **Structure fixes a module, not space.** Ma is deliberate grouping, not extra padding. When a module feels off, fix it with the established container, grouping and alignment from the library's own dialogs and rows; never by adding space between everything.
11. **Change only what was asked.** A change touches the parts in scope and nothing else. Context around it (a page behind a dialog, a stand-in header in a prototype) is never quietly redesigned or handed off as part of the work.
12. **The need sets the format.** Pages share the system (the shell, components, tokens, status shapes and wording), not one layout. A review page is laid out for review, a report for data displays, a form for filling in. Principle 6 is about using the same parts and the same language; it is not a reason to put every page in the Application page's layout. Page types are in `page-types.md`.

## Process

A change moves through the same steps every time, and nothing reaches Figma until it has been seen working.

1. **Explore on the canvas first.** Concepts go in the Claude Design canvas, one board per idea, placed beside related boards. Variants must differ in approach; rearranged copies of the same layout are not new concepts. Application concepts always show collapsed and expanded.
2. **Prototype what needs to be felt.** Anything with interaction (zoom, scrolling, selection, menus, dialogs, timing) gets a clickable prototype using real system patterns before it is approved.
3. **Review and narrow.** I approve, adjust or reject. When something seems off, ask one question rather than producing more variants.
4. **Update Figma in place.** Edit the existing frames, then place each additional state beside them. Never rebuild pages as copies.
5. **Cover every state.** Default, hover, open, selected, empty, loading or running, error or failed, confirmation, success message, and Onyx. A page is not ready for dev until its states exist as frames.
6. **Hand off.** A reference prototype that shows what changes and how it behaves, scoped to the change only, plus the ticket written inline in chat: simple scope and plain bullet acceptance criteria for experienced developers, no pixel sizes, and Figma links only to the frames in scope (for people; the dev agent can't read Figma). The prototype is context for review, never code to copy. The format is in `handoff.md` and the valiify-handoff skill.
7. **Audit after every sweep.** Changes to shared components ripple. Check every page that uses the component, because items often get missed.

## Layout system

Every page uses the same shell and the same navigation and panel rules. Inside the shell, the layout follows what the page is for (`page-types.md`). The Content column and Sections and rows rules below are the **data review** format, used by Application, KYC and Rules; other page types have their own.

**Shell**

- Pages are designed at 1920 wide. The white sheet sits inset 6 from the grey shell with a light hairline edge.
- Header bar: a quiet sidebar toggle first, then the back arrow, breadcrumbs and product, then status actions on the right.
- Tab row below with chip-style tabs (not underline) and a bottom hairline. A stroke separates the header from the tab row.
- Header, tabs and content share one left edge. The current breadcrumb is the same size as its parent.
- Header and tabs stay fixed; only the content scrolls.

**Navigation and panels**

- The left nav is the library Nav Sidebar only (the old Nav Rail was removed on Dec 3 2026). It is expanded, collapsed to icons, or hidden. Hidden peeks over a darker backdrop when you point at the left edge. The header toggle opens a menu to choose.
- The nav resizes by dragging its edge (library Resize Handle): 200 to 360 wide, 240 by default; narrower than about 150 snaps to the 60 rail; dragged to the edge it hides. Double-click the edge to toggle full and rail. It is not drag only: the edge takes focus, arrow keys resize and Enter toggles.
- The current page's nav item uses primary, never neutral.
- The institution menu at the top of the nav holds branch switching, Configuration and Institution settings (My Institution, Users and roles). The user menu is only about the user: Profile, the theme row (its title says what it switches to), Log out. Configuration has its own rail (Nav Sidebar Mode = Configuration) with Back to Valiify at the top.
- The Findings panel never fully hides; it collapses to a strip. Its minimum width is 280 and its default is 360.
- On a small window the nav collapses first, then the panel shrinks to its minimum, then it collapses.

**Content column**

- The maximum width is 960, crunching to about 820. Below that the content scrolls sideways and the gutter titles stay visible.
- Gutter titles are left aligned, tracked and semibold, with a short secondary line under them.
- A full-width table can take over the gutter as its first column (the KYC owners table and the Rules parties table).

**Sections and rows**

- Sections are separated by a 0.5 hairline under the content column only, with 24 above and below their content.
- Rows have a hover state, so there are no dividers between rows.
- A section can collapse to a single summary line that shows all its information without truncating, and it expands in place.
- Chevrons point down when closed and up when open, everywhere. Use the library Icon Button chevron.
- Statuses sit in one fixed column that lines up across every row, section and table on the page, open or closed.
- A row linked from a finding gets a thin 2px left stroke with no fill.
- Expanding something never resizes the page drastically or animates roughly.

## Status and feedback language

A status is a small marker in its column, the same marker everywhere, with no words beside it.

| State | Marker | Notes |
| --- | --- | --- |
| Passed, confirmed, funded | Thin green check | The only green check. No grey checks. |
| Critical, failed | Red diamond | The shape carries meaning for colour-blind users. |
| Review, pending | Amber dot |  |
| Info, no data, waiting | Hollow grey ring |  |
| Overridden, not applicable | Faint dash |  |
| Refunded | Return arrow, neutral grey | Its own icon, never the dash. |
| Running | Library loading spinner |  |
| Count of issues | Marker plus a number | Used on section lines; no words. |

**Buttons and actions**

- Decline is a plain bordered button with no icon. A blocked Approve uses the disabled grey, with a compact count and a hover breakdown.
- Secondary actions live in the ellipsis menu, not as extra header buttons.
- A row's action (Override, Retry, Remove override) appears on hover in the row's right side, and stays while the row is open.

**Confirmations**

- Anything with a side effect asks first: re-pull, remind, override, re-run, remove.
- The dialog says exactly what will happen: who it runs for, the email address it goes to, and that it shows in the applicant portal.
- With several people to choose from, nobody is ticked to start and the main button stays disabled. With one person, show them with no checkbox.
- The main button names the result: “Re-pull for 2”, “Send 2 emails”, “Send request”.
- Dialogs are built from the library Modal.

**Dialogs and forms**

- **One decision, one dialog.** When two outcomes are different decisions with different data (Decline and Close application), they are separate actions with separate dialogs. Never put a switch inside one dialog to change which decision it records. A segment control is for variants of the same task (a new document versus answering a request).
- **Header in two layers, close together:** the title, then one subline of facts only, such as “Kendra Moss · Auto Loan · $31,000 requested · #0000385”. No description under it.
- **Sections are a short label, then the controls.** Hairline dividers between groups, the Modal's own spacing, nothing added between parts to make it “breathe”.
- **Show what the system already knows as a recorded line**, a green check with its source, not as an input to fill in.
- **Ask for a field only when it is needed.** “Other” adds its text field inside its own row; ticking “outside source” shows the Source name field under it.
- **No inline red errors.** The main button stays disabled until the dialog has what it needs. Required means it blocks the button, not that it shows a warning.
- **The main button names the result,** and a destructive or adverse outcome uses critical: “Decline”, “Close application”.
- **Optional notes are a comment area** whose placeholder says where it goes (“Not printed on the notice”).
- **Cancel, the ×, Escape and a backdrop click close without saving.** Escape closes an open picker or menu first.

**Dialog layout** (taken from the approved Close application dialog, General Dashboard Update `298:1984`; the package's `.vd-modal` defaults are wrong until it is fixed, so use these values)

- **Width by job:** 480 for a confirmation, 520 to 560 when it holds a list, 640 for a form.
- **Padding:** 32 left and right, 24 top and bottom.
- **The ×** is a small (28) Icon Button in the top-right corner, 24 in from the top and right, top-aligned with the title with at least 16 between them. Focus never lands on it when the dialog opens.
- **Title:** 18 on 24, semibold, one line. Not the page title size. It names the action and the object in a few words (“Void Membership application?”, “Remind John Smith?”); who and which record go in the subline.
- **Four parts, in this order: title, subtitle, content, actions.** Each part has its own job and weight, so nothing reads as a second subtitle.
- **Subtitle:** one line, 13 on 18, secondary, 4 under the title. The record only (“Maria Smith · #853190”, “Auto Loan · was before funding”).
- **Content:** what happens, in primary text, 13 on 20, 20 under the subtitle: one fact per line (“Signing links stop working”, “1 of 2 signed so far”), or labelled sections for a form. Never claim a side effect the product may not do (emails sent, notifications) unless it is confirmed.
- **Body** starts 24 under the header. Each section is a 13 on 20 semibold label, 10 above its control. Sections are split by a hairline with 24 above and below.
- **People, files and other items in a dialog sit in one bordered list** (the chosen-items container): 48 rows, a medium avatar or icon, the name with one meta line, a right-aligned fact, hairlines between rows, a maximum height that scrolls inside the border. Never loose rows floating in the body.
- **When a dialog acts on several people or items, each row has a checkbox**, ticked for the ones the person already chose before opening it, and the main button counts what is ticked (“Send 1 reminder”). It disables at none.
- **Footer:** right-aligned, default-size (28) buttons, Cancel as the empty button, 12 between them. When there is a body, a hairline sits above the footer with 20 under it; a confirmation with no body has no rule.
- **Focus on open** goes to the main button, or to Cancel when the action is destructive.
- **Icons inside outline and empty buttons are Neutral/Main**, not the label colour (a package gap in 0.10.0).
- **Never:** the grey context box, an icon badge beside the title, a description paragraph, large (lg) buttons, a title that wraps.
- **One sheet for every dialog.** Confirmations, reminders, sends, fixes and forms share these values, so they read as one family.

**Lists of chosen items**

Anything the person adds to and orders (reasons, products, checklist or document items) uses one pattern.

- **The add control is always there, at the top**: a Dropdown Field with a plus, “Add a reason”, opening a searchable picker grouped by category with a checkbox per item. Ticking adds, unticking removes. It never disappears once items exist and never moves to the bottom.
- **Chosen items sit in one bordered list under it.** Each row is a faint drag handle on the left, the label, and a × on the right. No row numbers, no count, no up and down arrows, no ellipsis menu per row.
- **Reordering is never drag only.** Drag the row, or focus the handle and use the arrow keys. Say when order matters (“printed order”) in the list's label for assistive tech, not as a visible sentence.
- **The list has a maximum height and scrolls inside its border** once many items are added.
- **At a limit, the add field disables and says the limit** (“Up to 4 reasons”).
- **Empty is one quiet line** inside the list: “No reasons added”.
- **Balanced edges.** The handle sits close to the left edge, the × close to the right, with equal padding on both sides.

**Messages**

- Toasts use the library Toast. They show at the top of the screen, stay about 6 seconds and pause on hover. Reversible actions offer Undo.
- A toast is a title plus at most one fact line, such as “Application declined” and “A Denied notice was added to Notices.” Title only when there is nothing else worth saying (“Application closed”).
- A toast has no actions except Undo for the thing just done. Never links to other places or follow-up tasks.
- Tooltips in Onyx are a dark raised surface, never white.

**Menus**

- Built from library Menu Items. A second-level menu starts with a back row.
- Single choices are radios; multiple choices are checkboxes. Never checkboxes for a single choice.
- When a choice changes the meaning of a form (new document versus answering a request), it is a segment control at the top.

## Content and wording

Words should tell the reviewer what is actually happening, with the real values, in plain terms.

- **Say exactly what was flagged.** A rule line names the rule, then what was found: “IRS has no record of TIN 82-4471902 under Northgate Logistics, INC”, not “TIN mismatch”. Opening it shows expected against found.
- **Say what an action will do.** “Emails john.smith@northgate.com and adds the request to John’s applicant portal”, not “Send reminder”.
- **Only link what is related.** A rule links a finding only when the finding is about that rule.
- **Use the reviewer’s words.** Waive or Override, never Accept. Request is a general action with its own follow-up steps.
- **Spell correctly.** Copy errors in frames are mistakes, never intent.
- **Show time where it matters.** Document previews show the date and time added or pulled. Signing shows the exact time each person signed.
- **No filler.** No running sentences, helper text, descriptions or subtitles that explain the interface. Labels and facts are easier to scan. This applies to dialogs, panels, empty states and toasts alike.
- **Counts must reconcile.** Filter counts, gutter counts, party counts and the Approve count agree after every action.

**Product constraints that shape wording and features**

- Communication with the applicant is limited to requests and reminders. Don’t design broader contact.
- There is no document review: documents are requested, received or signed, never approved or rejected.
- KYC returns only a confirmation for the selfie and ID match. There is no face comparison view and no highlighting on document images.
- An application can have up to 5 owners, so anything listing people has to scale to 5.
- Valiify does not offer counteroffers. Leave them out of decision and notice flows.
- Incomplete applications are called closed applications. Closed applications are not part of the adverse action workflow: closing creates no notice, and closed applications do not appear in Notices or its export.
- For joint applications, a decline creates one notice per applicant, each with the same content.
- Institutions differ. Adverse action and notice features are designed to fit any institution, not one institution's form.

## Library discipline

The Figma library and @valiify/dashboard-ui are the source of truth; pages compose them instead of inventing parts.

- **Check the library first.** Use an existing component, or extend one with a new variant or property, before making anything new.
- **Every object is a component.** No loose frames, text or shapes on a page. Anything new becomes a named component on the right board before it is used.
- **Reuse the established pattern for the job.** Dialogs come from Modal. Rows come from Content Row and Data Row. Chips and filters come from Tabs, Chip and Filter Segment. Owner and party tables come from the KYC owner row. Toasts come from Toast, menus from Menu Item, and icons from Icon Button.
- **Use tokens, never raw values.** Colours come from the Valiify variables, with Stroke/Divider for most borders. Text is a soft grey, not near-black. The accent is the muted blue.
- **Design for both themes.** Every colour has a Light and an Onyx value. Onyx is near-black and neutral, with soft grey text and a muted blue only for selection and primary actions.
- **Component changes ripple.** A change to a shared component is checked on every page that uses it, and instance overrides are cleared when they would hide the change.
- **Don’t bloat the package.** New one-off components stay on their page’s board until they are approved for the library.
- **Keep the Components page organized.** Numbered sections in one column (Tokens, Foundations, Actions, Inputs, Navigation, Menus, Record, Findings, Funding, Reference), with nothing loose.

## Page by page

Each page has a settled pattern; changes extend it rather than replace it.

**Application.** Snapshot, Business, Funding, BSA, Contact, Ownership, in that order. Sections collapse to summary lines that tally their rows. Editing happens a whole section at a time, using the applicant field types and a required reason. A changed value shows the old one struck through on its right. Funding sits under Business, with Add funds kept quiet and Refund confirmed inline. Ownership is a table with Identity, Application and Documents columns, and the business owner row uses the same columns.

**Findings panel.** Status first, then Findings, Checklist and Resolved, each collapsible. Findings is one flat list. A finding opens in place without changing its title row, and resolution choices are radios. Checklist groups look like finding rows, with no chevrons. Items can be skipped, and Undo is never the primary colour. Resolved is pinned to the bottom and collapsed. A jump arrow on hover takes you to the row.

**KYC.** The owners table spans the gutter: a radio, the owner, and six check columns, with the selected row filled and barred. The owner line has “1 of 3”, previous and next, and Re-run KYC. The license front and back sit beside the selfie and watchlist cards. The comparison and license checks use the same comparison row.

**Documents.** A grid of cards grouped in sections, with pulled reports filed alongside uploads. Signing cards show progress, the signed count and who is waiting. Archived is one collapsed section line at the bottom. Upload and Request share one dialog.

**Rules.** The parties table works like the KYC owners table, and selecting a party filters the rules. Rules are grouped Needs a decision, No data, Overridden, then Passed collapsed. Each line says what was flagged, with Override on hover.

**Activity.** A timeline on the page grid: lane names in the gutter, a status lane, and a hairline at both edges. Fit, Day and Hour zoom, sideways scrolling, and a subtle scrollbar. Clicking a name focuses that person. Selecting an event and its row are linked. Every event is its own dot.

**Decline and Close application.** Two header actions, two dialogs that share one Reasons module (see Lists of chosen items). Decline replaces the old Reject Reason pop-up: reasons per product type (up to 4, printed in order), Service declined for deposit products, Information used (the consumer report as a recorded line, plus an outside source checkbox with Source name), and a Comment. Close application uses close reasons (Applicant withdrew, Duplicate application, Created in error, Test application, Expired, Other), no Information used, and a Comment. Toasts: “Application declined” with “A Denied notice was added to Notices.”; “Application closed” alone.

**Notices.** Notices (formerly Adverse Actions) are gathered into packets for a mail merge or letter vendor: a Packets tab, Not in a packet, All notices and Templates, and a step-by-step packet builder (product types, then columns, with a way to exclude notices already in an earlier packet). Notices are a grid, so detail opens in a panel to the right instead of expanding rows inside the grid. People choose which columns show, saved to their account, with horizontal scroll when there are many. Closed applications are not included.

**Lists.** Lists of records (applications, products) follow the library's Application List frame: summary cards, search and filter, full-width rows, pagination, sort. Status is a chip; a secondary state such as unpublished changes is an amber dot with the words on hover. Row actions live in the row's ellipsis menu.

**Product configuration.** One product page per product type (auto, personal, HELOC, deposit, certificate). Scoring, reviewer checklist, documents and incentive lists are organized and reviewable, with each item editable and marked required or optional. Visibility changes go into the product's draft and take effect when published.

**Reports and dashboards.** These are not data review pages. A report is a canvas the person composes: elements (numbers, bars, lines, donuts, tables) on a 12-column grid that can be added, moved and resized, with a calm view mode, an edit mode that shows the grid and handles, and a run state that says when the data was last refreshed. The gutter and the 960 column do not apply. The full pattern is in `canvas-surfaces.md`. It is a concept awaiting approval.

## Approved and rejected

The same question tends to come back, so this records what won and why the alternatives lost.

| Topic | Approved | Rejected | Why |
| --- | --- | --- | --- |
| What blocks approval | One Findings panel with findings, checklist and limits | Needs attention list, blocking modal, split Approve, Approve opening a list | One surface; no extra layers |
| Opening items | Expand in place, aligned with closed rows | Drill-in, lift or drop shadow, heavy animation | Keeps context and calm |
| Open finding emphasis | Soft colour change, 2px linked stroke on the row | Left accent bar, ring on the count, fill on the row | The others felt “way too AI” |
| Finding to row | Jump arrow on hover | “View on page” link, crosshair icons | Quieter, same weight as other icons |
| Markers | Shapes in one column, no words | Words beside markers, inline alerts, grey checks, a Funded label | One language for status |
| Tags | Flat grey chips with a group dot | Tags in the tab row, a plain text line, tinted state tags | Readable without competing |
| Record organization | Fixed sections with summary lines | Organizing by work state, Swiss oversizing, Discord or Linear copies | Universally worse or off-brand |
| Documents | Card grid in sections; reports filed with uploads | A list layout for reports, filter tabs per type, Show or Hide archived buttons | Sections already separate |
| Signing | Segmented progress, count and who is waiting | A row of signer avatars | Doesn’t scale to 5 owners |
| Rule details | Rows on the rule’s own columns, Expected against Found | A bordered box, an inline alert, a source column | Matches the Application rows |
| KYC owners | Radio rows in a table spanning the gutter | Row chevrons, per-owner switch in the gutter | Simple selection, aligned columns |
| Activity events | Every event its own dot | Numbered stacks of grouped events | Not needed yet |
| Dialogs | Library Modal; say who and where | Hand-built dialogs; generic “Are you sure” | Consistency and clarity |
| Toasts | Top of the screen, 6 seconds, pause on hover | Bottom of the screen; 5 seconds | Easy to miss |
| Sidebar control | A small faint toggle with a menu | A large icon with a divider | Too distracting |
| Upload and Request | One dialog with two tabs; segment for new versus answering | Separate dialogs; keyboard hints; checkboxes for single choices | Simpler, honest controls |
| Two decisions | Separate Decline and Close application dialogs | One dialog with a Deny / Closed switch | Different decisions record different data |
| Chosen items | Always-present add field on top, a bordered list, handle and × per row | Numbered rows, up arrows, an ellipsis per row, a count, an add field that disappears once items exist | Clear to add and remove; no clutter |
| Dialog header | Title with one facts-only subline, close together | Title and subtitle far apart; an explanatory description | Scannable; one header block |
| Closed details | Close reasons in the shared Reasons module | A “What was missing” section with its own fields | Looked confusing; one module for both |
| Toast actions | None, or Undo for what just happened | Actions that lead somewhere unrelated | They made no sense in context |
| Fixing a module | The established library container and grouping | More space between everything | Space alone just looks wrong |
| Validation | Main button disabled until valid | Red inline errors under fields | A terrible error display |
| Grid detail | A detail panel to the right | Expanding rows inside a grid | Keeps the grid stable |
| Reordering | Drag plus keyboard on the handle | Drag only | Not accessible |
| Reports | A grid canvas of resizable elements with view, edit and run modes | Gutter sections with charts stacked in the 960 column | A report is composed by the person; the record layout cannot be resized, rearranged or turned into a dashboard |

## Anti-patterns

These mistakes came up repeatedly; check for them before showing any work.

- [ ] **A new container or row style where one already exists.** Bordered boxes, new list layouts, new chips.
- [ ] **Dialogs off the Dialog layout.** Page-size titles, lg buttons, the × crowding or touching the title, a grey context box, sentences under the title, items listed loose instead of in one bordered list, focus ring on the × when it opens.
- [ ] **Extra controls that repeat something already on screen.** Filter tabs over sections, a party chip next to a selected row, “Show archived” buttons.
- [ ] **Inline alerts or words next to markers.** The marker is the message; detail goes in the row text.
- [ ] **Markers out of their column.** Every status lines up with the column above it.
- [ ] **Columns too narrow for their labels.** Headers running together, or columns not centered over their markers.
- [ ] **Inconsistent spacing between pages.** Tab rows, top padding, section padding and dividers must match the Application page.
- [ ] **Raw icons, loose text or shapes in Figma.** Icons go through Icon Container or Icon Button and everything is a component. An icon that looks heavier and blacker than its neighbours was put into a swap slot or placed on its own.
- [ ] **A format forced onto the wrong need.** Gutter sections, summary lines or a side panel on a page that is not a review; charts squeezed into the 960 column; Data Rows standing in for form fields. Choose the page type from the need first (`page-types.md`).
- [ ] **Hand-built versions of library components.** Dialogs, toasts, menus and rows.
- [ ] **Vague copy.** Lines that don’t say what is wrong, and confirmations that don’t say who, where or what happens.
- [ ] **Defaults that act for the user.** Pre-ticked people in a multi-select, or a checkbox where one person is implied.
- [ ] **Distracting chrome.** Large icons, dividers, keyboard hints and loud colours on secondary actions.
- [ ] **Rearranged copies presented as new concepts,** or concepts that skip the expanded state.
- [ ] **Filler text.** Helper sentences, descriptions, explanatory subtitles, chatty empty states or toasts. Keep labels and facts.
- [ ] **Space used as the fix.** A module that feels off made roomier instead of restructured to match the library's dialogs and rows.
- [ ] **Dropping a control that was working while iterating on something else.** Removing the always-present add field while changing the list was rejected; keep what was approved unless asked.
- [ ] **Clutter on chosen-item rows.** Numbers, counts, arrows or per-row ellipsis menus. Handle and × only.
- [ ] **Unbalanced edges.** A lead element pushed far from the left edge, or left and right padding that don't match.
- [ ] **A mode switch inside one dialog for different decisions.** Separate actions, separate dialogs.
- [ ] **Toast actions unrelated to what just happened.**
- [ ] **Inline red errors under fields.** Disable the main button instead.
- [ ] **Drag-only reordering.**
- [ ] **Work outside the request.** Redesigning or handing off the page around a dialog, or changing anything not asked for.
- [ ] **Fixing the symptom only.** Clipped text, a wrapped label or an overridden instance should be fixed in the component so every page benefits.

## Open questions

- Should the header’s Run KYC menu open the same Re-run KYC dialog as the KYC page?
- Does the Onyx value of the inverse surface change, so tooltips and toasts are dark in dark mode everywhere?
- Which page-specific components (Activity, Documents, Rules, KYC, the record sections) join the library and the npm package, and which stay on their boards?
- Clean-up in the library: the duplicate badge and Badge, the unused Funding Status, and the older Small nav and Navigation.
- Who decides when an application can be approved: decision gating is deferred to a larger workflow change.
- Should the Summary tab stay in the panel at all?
- Later ideas parked on purpose: what changed since you last looked, handoff notes between analyst and approver, and session replay on the Activity timeline.
