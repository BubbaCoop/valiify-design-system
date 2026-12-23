# Dashboard design methodology

Nov 22, 2026 · @Nick · updated Dec 5, 2026 (reject and close flow, Notices, lists, product configuration, navigation, dialog layout) · updated Dec 22, 2026 (Payment Console, E-Sign list-first, loan review, in-branch, pledged share and loan editing, workflow editor, navigation and search, colour and container rules, where each pattern is already solved)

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
13. **Port before you invent.** Most controls a new page needs were already solved on another page (assigning, previewing, sending, adding money, grouping, editing a row). Find that design and port it, using "Where it's already solved" below. Reinventing a solved control is the most repeated correction across the CRM, E-Sign, Payment Console and loan review builds.
14. **Lines, not boxes.** Group with space, hairlines and label/value lines. A bordered container needs a reason (a set of people or items in a dialog, a card that stands alone in a collection, a connection card). Never a container inside a container, and never a grey fill behind expanded content.
15. **Calm, generous spacing.** Small consistent type, no oversized numbers or big charts for their own sake, and roomy padding: rows, panels and content are flagged as too tight far more often than too loose. Don't show everything at once, and don't tell the person what to do; arrange the page so the good decision is the obvious one. Generous spacing is the default rhythm, not a repair: a module that is structured wrong is still fixed by structure (principle 10).
16. **Invisible grids.** Every section sits on a grid, so columns line up across rows, sections and kinds of row. Tabs, segments and toolbars line up exactly with the content edge under them.

## Process

A change moves through the same steps every time, and nothing reaches Figma until it has been seen working.

1. **Explore on the canvas first.** Concepts go in the Claude Design canvas, one board per idea, placed beside related boards. Variants must differ in approach; rearranged copies of the same layout are not new concepts. Application concepts always show collapsed and expanded. Concepts being compared keep the same capabilities, so nothing is lost by choosing one (loan review, Dec 2026). Check a concept against the live build so working functionality isn't dropped, and bring back things that were already solved instead of repeating old mistakes.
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
- Header bar: a quiet sidebar toggle first, then the back arrow, breadcrumbs and product, then status actions on the right. On a record page the back arrow sits with the breadcrumbs, visually separated from the sidebar toggle.
- Header action buttons keep the same emphasis in every view of a page. Never swap which button is primary because of the tab or area the person is in.
- Tab row below with chip-style tabs (not underline) and a bottom hairline. A stroke separates the header from the tab row.
- Chip tabs belong to records: the Application page and the CRM record, where every tab is a part of one thing, and list queues. A managerial area (E-Sign, the Payment Console, configuration) is not one thing seen from different sides: its areas go in a section rail (E-Sign) or as section tabs on the header row itself (Payment Console), and choices like a date range are filters, not extra rows of tabs.
- Header, tabs and content share one left edge. The current breadcrumb is the same size as its parent.
- Header and tabs stay fixed; only the content scrolls.

**Navigation and panels**

- The left nav is the library Nav Sidebar only (the old Nav Rail was removed on Dec 3 2026). It is expanded, collapsed to icons, or hidden. Hidden peeks over a darker backdrop when you point at the left edge. The header toggle opens a menu to choose.
- The nav resizes by dragging its edge (library Resize Handle): 200 to 360 wide, 240 by default; narrower than about 150 snaps to the 60 rail; dragged to the edge it hides. Double-click the edge to toggle full and rail. It is not drag only: the edge takes focus, arrow keys resize and Enter toggles.
- Collapsed to icons, the nav has no stroke on its right edge. The package draws one by default; remove it every time (it kept coming back).
- The current page's nav item uses primary, never neutral.
- The institution menu at the top of the nav holds branch switching, Configuration and Institution settings (My Institution, Users and roles). The user menu is only about the user: Profile, a "Theme" header with Light and Dark rows and a check on the current one (the same pattern as the branch list), Log out. A flipping "Dark mode" label, a switch and a Light | Dark segment were all rejected. Configuration has its own rail (Nav Sidebar Mode = Configuration) with Back to Valiify at the top.
- Find sits in the same place in every rail, the Configuration rail included. A configuration item with sections (Questions: Product, Custom questions, Member and non-member, Employment, Residence) nests them under it with a guide line, and the parent stays active in primary while a section is open.
- Search opens a pop-up in the middle of the screen (Search / Dialog): type anything, choose what it searches with a scope chip row, results scroll inside the pop-up without shrinking its header. An application is found by every person on it. The ambitious find, answer and act version is a separate test, not the design.
- The New application split button's chevron flips up while its menu is open. The current nav item's icon is primary too, not only its label.
- Light mode and the nav collapsed to icons are the defaults in handoff prototypes.
- The Findings panel never fully hides; it collapses to a strip. Its minimum width is 280 and its default is 360.
- On a small window the nav collapses first, then the panel shrinks to its minimum, then it collapses.
- Any right panel that can be hidden follows the Application page: a panel-right Collapse panel button at the end of its tab row, and when closed a slim rail on the right edge with Expand panel and one icon per tab (unread counts stay visible). A single icon in the page header is not enough to show and hide it.

**Content column**

- The maximum width is 960, crunching to about 820. Below that the content scrolls sideways and the gutter titles stay visible.
- Gutter titles are left aligned, tracked and semibold, with a short secondary line under them.
- A full-width table can take over the gutter as its first column (the KYC owners table and the Rules parties table).

**Sections and rows**

- Sections are separated by a 0.5 hairline under the content column only, with 24 above and below their content.
- Rows have a hover state, so there are no dividers between rows. Every row keeps its hover even before it opens anything. Hover is the established grey background on the row or segment: no underline hovers and no second hover inside a component (such as the × in a filter chip).
- A section can collapse to a single summary line that shows all its information without truncating, and it expands in place. Clicking anywhere on the section line expands or collapses it, not only the chevron, on every page.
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
| Ready to decide (lists) | Ring with a dot | A check means complete, so ready is not a check. |

**Colour beyond markers**

- Green is only the thin status check. Filled, selected, added and completed states (a selected tile, an added pledged share, a chosen option, a finished step) use neutral or the info colour, never green.
- Selection is Primary/Soft; grey does not read as selected.
- Tags are never blue on blue; use the fainter tag colour.
- Amber stays the colour for fields and general alerts. Critical red is for critical markers and the critical button only, and the critical button is the fainter restyle with its own hover token.
- Icons are Neutral/Main, lighter than the text beside them. Inside buttons (outline, empty, white) icons use the neutral icon colour, never the label or primary colour.

**Avatars**

- Applicants, members and account holders are square avatars; staff users are round. Avatar is the single source for initials everywhere (nav session tiles included).

**Buttons and actions**

- Decline is a plain bordered button with no icon. A blocked Approve uses the disabled grey, with a compact count and a hover breakdown.
- **The blocked Approve hover** stays a hover (never a click). It is the library Tooltip, right aligned under the button, titled "Blocking approval", with a short list by group ("2 critical findings", "4 checklist groups to sign off"). Only critical findings block approval; review and info findings don't. A card listing every finding was rejected as too busy.
- Secondary actions live in the ellipsis menu, not as extra header buttons.
- Secondary actions inside a banner or a card use the white outlined button on a paper background: never a transparent fill, never a large primary or green button.
- A row's action (Override, Retry, Remove override) appears on hover in the row's right side, and stays while the row is open.
- **Assigning** always uses the header Assign menu: menu search, Unassigned first (a taller row), the current assignee with a check, then a Team header with each person and their role. No workload counts for now. The CRM, lists and records reuse this menu and the Application page assignee pill; it was reinvented twice.

**Optional actions and attached items**

- **An optional action the system can offer** (a hard pull when none is on file) is a one-line banner at the top of the page with the facts ("No hard pull on file · John Smith") and a white outlined button, plus an item in the ellipsis menu. Both open the existing dialog for it (Pull New Credit Report). Not a header button.
- **Consent already given in the flow** is confirmed with one short checkbox in that dialog ("I confirm John Smith authorized this hard pull"). Who ticked it and when is saved with the record, not shown on the form.
- **An optional item attached to a record** (a pledged share on a secured loan or card) is one line inside the section it belongs to (Card Details, Loan Details): a hairline, no fill, no container, the full value, and plain text Add and Edit buttons. Not a card, not a banner, not an ellipsis item. Once documents exist it locks, like Loan ID.

**Side panels for editing**

- One column. No fields side by side in a panel.
- Leave out what can't be edited and doesn't need to be seen (loan type and the selected loan in Adjust Loan Offer).
- Everything that belongs to the change is in the same panel (coverages and debt protection inside the loan edit).
- End with a plain breakdown of the result (total financed, payment) as label and value lines, no box.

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
- **Position:** slightly above centre, with a backdrop that darkens the whole page (the nav too). A dialog that fills in as the person chooses (sending, moving money) keeps one fixed size from the start and never resizes.
- **Fields** inside dialogs, panels and forms are the library default size or larger. The extra-small (24) field is for rare dense cases only, never the default for inputs, dropdowns or notes.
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

- Toasts use the library Toast. They show at the bottom right of the screen on every page (decided Dec 22 2026, replacing top of the screen and top centre), stay about 6 seconds and pause on hover. Reversible actions offer Undo.
- A toast carries its status colour so it shows what happened (success, info, warning, critical). No tinted tile behind its icon.
- A toast is a title plus at most one fact line, such as “Application declined” and “A Denied notice was added to Notices.” Title only when there is nothing else worth saying (“Application closed”).
- A toast has no actions except Undo for the thing just done. Never links to other places or follow-up tasks.
- Tooltips in Onyx are a dark raised surface, never white.

**Menus**

- Built from library Menu Items. A second-level menu starts with a back row, except the Filter menu, whose fields open a side flyout on hover, level with their row (`list-views.md`).
- Checkboxes in menus stay hidden until the row is hovered, focused or ticked. Panels keep them visible.
- A menu opens at the control that opened it and stays inside the window.
- A menu with search uses the established pattern: the library search field at the top of the menu (Decline reasons picker, header Assign menu). Never a different search treatment.
- A menu item whose action is implicit has no trailing chevron, and one or two actions are inline icon buttons rather than a menu.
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
- **Counts must reconcile.** Filter counts, gutter counts, party counts and the Approve count agree after every action. Numbers on a page add up (obligations include housing, DTI says what it includes).
- **Short labels.** Long labels and clever names get rejected ("Where the money is" became "Funding status"). Plain nouns the institution already uses.
- **Name new things yourself.** New tables, columns, settings and statuses get names consistent with the existing names in the Valiify MCP and the DevOps repos; pick them and say what you chose rather than asking.
- **Only real data and real UI.** No invented fields or values (a garaging ZIP, a made-up co-applicant, consent records) and no invented UI pieces (a circled ellipsis button). If Valiify doesn't have it, it doesn't go in the design.
- **Readable for the people using it.** Reviewers are often in their late 40s to 60s: 13px minimum, nothing tiny, nothing that only reads on a big monitor.

**Product constraints that shape wording and features**

- Communication with the applicant is limited to requests and reminders. Don’t design broader contact.
- There is no document review: documents are requested, received or signed, never approved or rejected.
- KYC returns only a confirmation for the selfie and ID match. There is no face comparison view and no highlighting on document images.
- An application can have up to 5 owners, so anything listing people has to scale to 5.
- Valiify does not offer counteroffers. Leave them out of decision and notice flows.
- Incomplete applications are called closed applications. Closed applications are not part of the adverse action workflow: closing creates no notice, and closed applications do not appear in Notices or its export.
- For joint applications, a decline creates one notice per applicant, each with the same content.
- Institutions differ. Adverse action and notice features are designed to fit any institution, not one institution's form.
- Calls can't be placed from Valiify, and texts are one-way notices. Conversations with an applicant happen in Chat.
- Kelley Blue Book is called only by an action the person takes, and the KBB logo shows wherever its value does.
- Membership is not a product. Membership documents go with every product for new members.
- Terms: co-signer on loans, joint owner on deposits; co-applicants don't go on loan products.
- A member with open accounts isn't re-checked for identity, credit or income on a new application; only Rules runs.
- Skipping a loan payment is permission based. Funding methods are managed through rules, not product configuration.

## Library discipline

The Figma library and @valiify/dashboard-ui are the source of truth; pages compose them instead of inventing parts.

- **Check the library first.** Use an existing component, or extend one with a new variant or property, before making anything new.
- **Every object is a component.** No loose frames, text or shapes on a page. Anything new becomes a named component on the right board before it is used.
- **Reuse the established pattern for the job.** Dialogs come from Modal. Rows come from Content Row and Data Row. Chips and filters come from Tabs, Chip and Filter Segment. Owner and party tables come from the KYC owner row. Toasts come from Toast, menus from Menu Item, and icons from Icon Button.
- **Use tokens, never raw values.** Colours come from the Valiify variables, with Stroke/Divider for most borders. Text is a soft grey, not near-black. The accent is the muted blue. Only existing colour tokens: ask before adding one.
- **Match the file you are in.** A Figma build uses the sizes, text styles and button styles already used on that file's screens. No new size or a button style used nowhere else.
- **Containers that do exist match each other.** All-white (paper) fill, a 1px Stroke/Line border, and the same width and corner radius as their neighbours. Hairlines (0.5) are for dividers and sections; fields keep their 1px border.
- **Cards keep one reasonable size** and the existing Document Card anatomy (footer pinned to the bottom, title up to two lines). Wider rather than narrow and tall, no extra neutral fills, no extra lines of information piled on.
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

**Activity.** A timeline on the page grid: lane names in the gutter, a status lane, and a hairline at both edges. Fit, Day and Hour zoom, sideways scrolling, and a subtle scrollbar. Clicking a name focuses that person. Selecting an event and its row are linked. Every event is its own dot. The Fit axis scales with how long the application has run (hours, days, weeks or months; Activity / Fit Axis has a Span variant for each): the first label pins to the left edge, labels never collide or clip, day labels are bold with lighter labels between.

**Decline and Close application.** Two header actions, two dialogs that share one Reasons module (see Lists of chosen items). Decline replaces the old Reject Reason pop-up: reasons per product type (up to 4, printed in order), Service declined for deposit products, Information used (the consumer report as a recorded line, plus an outside source checkbox with Source name), and a Comment. Close application uses close reasons (Applicant withdrew, Duplicate application, Created in error, Test application, Expired, Other), no Information used, and a Comment. Toasts: “Application declined” with “A Denied notice was added to Notices.”; “Application closed” alone.

**Notices.** Notices (formerly Adverse Actions) are gathered into packets for a mail merge or letter vendor: a Packets tab, Not in a packet, All notices and Templates, and a step-by-step packet builder (product types, then columns, with a way to exclude notices already in an earlier packet). Notices are a grid, so detail opens in a panel to the right instead of expanding rows inside the grid. People choose which columns show, saved to their account, with horizontal scroll when there are many. Closed applications are not included.

**Lists.** The application list (approved in prototype Dec 7 2026) sets the pattern; the full detail is in `list-views.md`. Queues are chip tabs on the left of the header and Views a dropdown on the right; a view keeps filters, Quick filters and Display settings and applies in any queue. Rows are one line: a work-state marker, ID, product and name, then tags, one findings marker with its total, the assignee avatar and the date on the right. Tags are always shown and overflow into a "+N" chip at the end. Grouping and columns are Display settings. Group headers are the filled band on the neutral surface (from the Payment Console), never a hairline header and never a band the colour of the page frame. Long lists load as you scroll. Smaller lists (products) can still follow the library's Application List frame, without summary cards or pagination.

**E-Sign.** Two areas, Documents and Templates, switched by a segment at the top of one left section rail, with Products as a filter in the rail and Archived pinned to its bottom. Both header actions (New template, Send a document) are always in the top right and Send a document is the primary in every view. **Lists are the default** (decided Dec 17 2026, replacing cards); cards are a switch, and prototypes never default back to cards. The toolbar is search and Filter on the left and Display on the right, with no title or count above it, and group headers are the filled band. A sent document opens in a viewer like the CRM message viewer: the document on the left, its details on the right, and each signer as a CRM-style connection card carrying that signer's actions (remind, remove). Templates open in the same viewer. A send can go to an application or to people (several signers allowed); every signer signs through the portal (an email, then signing after logging in, never a bare email link) or in branch, and an in-branch application defaults to in branch. Signing order defaults to all at once and can be changed on any send. A template says how it sends (Auto or On demand, or Needs setup) and how many are out; in a product view its panel holds the Sending choice with Save. New template takes files first, then "Save as": One template or One template per file, each with a fact line, the second disabled until there are two files. The builder is the Editor page type (`page-types.md`). Sending is a fixed-size dialog over the current page, modelled on the Payment Console Move money builder: application (masked) or people, document, the packet with conditional documents marked as applying or not, signers in order, signing window, and a live preview of the filled pages beside the form; a Review step inside the same dialog confirms the signers in order before Send. Archive asks for confirmation. Lists have loading, couldn't load and empty states; save and send failures keep everything and offer Retry.

**Product configuration.** One product page per product type (auto, personal, HELOC, deposit, certificate). Scoring, reviewer checklist, documents and incentive lists are organized and reviewable, with each item editable and marked required or optional; in a table the person builds, "+ Add item" is the table's last row. Visibility changes go into the product's draft and take effect when published. What blocks publishing uses the E-Sign "N to fix" dropdown. The product list is one-line rows: status as a chip (Listed, Link only, Not published), unpublished changes only as an amber dot with "Unpublished changes" on hover, Copy application link in the row menu (no Duplicate, and no link until published), and sort options.

**Payment Console (prototype, Dec 2026).** Section tabs on the header row: Payments (the landing page), Recurring and Reconciliation, with Move money as the header action (a menu: fund an account or schedule loan payments) and a Needs action menu. Payments is a grouped list of past and upcoming payments on one timeline, with date bands and plain status words; search with the date filter to its right, is / is not filter chips, an Export dialog. A payment opens a side panel with a folded timeline. Recurring is a list with filters, display and grouping; each schedule opens its own page (the Detail page type in `page-types.md`): breadcrumbs, the loan breakdown, a collapsed "Life of the loan" chart with a "Try a change" calculator, then its runs. Reconciliation starts with Funding status. Move money is the builder every money or sending dialog ports: a member search, To and From, a summary that fills in as choices are made, input masks on bank and card entry, payment choices Amount due, Other amount, Payoff. Rejected: totals and day tiles on the landing page, oversized numbers and big charts, a schedule count, a plus on Move money.

**Loan review (prototypes, Dec 2026).** Prompted by FedFinancial feedback. Concepts Hybrid, Review panel and Workflow (and Workflow calm, a subtraction pass) on the real nav rail, covering auto, unsecured, secured and credit card with an optional co-signer, all with the same capabilities. Everything the applicant submitted is editable (income, debts, collateral, employment, residence, product and custom questions); identity is read only. A gutter-section underwriting tab was "completely unnavigable": underwriting emphasizes what to evaluate (terms and policy against limits, shown visually), not record rows. In Workflow, findings sit inside the step they belong to (step marker and count, findings first in the open step), KYC keeps its confirmed checks, and the step container shows its progress beside Confirm. Too many equally loud columns, a mark on every row, repeated facts and big numbers are what make these pages feel overwhelming.

**In-branch application (Dec 2026).** Staff fill one single form with the applicant (no splitting into pages, full SSN and address). Loans go enter info, review, background pulls, select offer, confirmation, then the application page where an authorized officer approves and signing follows. Product selection lists each loan type once; Auto opens a purchase or refinance pop-up, Unsecured a reason pop-up. Each product type has its own In Branch page (Auto, Unsecured, Secured, CC) holding only the sections that differ. KYC is one teller checkbox ("ID checked in person") plus an ID type selector (Driver's license, State ID, Passport) whose field labels follow the type. The hard pull is offered, not required: a card on Application submitted and the optional-action banner on the application page. Pledged share account and amount are entered on Sign documents, under Loan ID.

**Loan editing (Dec 2026).** The Dashboard page of the Credit Card App Figma is the one place for loan editing across loan types: accepted coverages on a Coverage line, Adjust Loan Offer and Adjust Card Offer side panels (see Side panels for editing), and the pledged share as a line in Card or Loan Details.

**Workflow editor (concept, Dec 2026).** Institution-defined statuses with tasks and moves. A node canvas: statuses as cards, moves as connecting lines (automatic solid with the trigger, staff dashed with the header action), an inspector on the right for the selection and, with nothing selected, what needs fixing and unpublished changes. A Table view of the same workflow is one switch away and opens the same inspector. Test in a sandbox, then Publish. A status list with a form per status was rejected as not showing how the workflow connects.

**Marketing (concept, Dec 2026).** Offers, Campaigns, Automations, Content and Audiences (formerly segments) under a Marketing section of the nav. Lists follow the People list and Payment Console (full width, banded groups, one-line rows), and each row carries one small visual (a funnel, a share bar or a trend line) instead of stacked numbers. Detail pages put the figures row above a Results section with one or two charts.

**CRM record (concept, Dec 2026).** The Record page type in `page-types.md`. Settled along the way:
- *Overview:* applications, accounts and offers are one-line rows on the same column grid; closed applications fold into one "Closed · N" line. An open application expands in place without a grey container and with padding from every edge: next step and Remind, the assignee (the Application page assignee pill and Assign menu with search, never a new control), Open application, the selected offer only when one is selected, vehicle details for auto loans, checks on one line.
- *Credit:* a one-line pull header (bureau and pull type, date and age, an amber tag and Pull again only when older than 30 days, a pulls menu when there are several, Credit report) so the score and summary come first. Tradelines are the Payment Console schedule: a sticky column header with collapse-all, grouped bands with totals (Revolving, Installment, Mortgage, Collections, Closed, Removed), one-line rows with edit and delete always visible, editing inline in the row like the Daisy tradeline row, a search field beside an Add menu at the same height.
- *Finances:* the summary (gross income, obligations, disposable, DTI) and the split bar, then one container each for Income, Housing, Debts and Collateral. Each container has its own header with its total and one action (Add income, Edit, Edit in Credit), column labels, and rows on columns shared by all four. Collateral lists what the member owns that could back a loan (vehicle equity, deposits, home equity) with value, what is available and the offer it opens (Send offer or Start application). Numbers must add up: obligations include housing, and DTI says what it includes.
- *Messages:* a row opens the message in the Documents-style preview dialog: the message itself on the left (the rendered email with replies, the text that was sent, the banner and where it showed) and its details on the right (status, channel, to, type, campaign and offer links, then a delivery timeline). Texts are one-way notices with no thread and no Reply. Conversations happen in Chat.
- *Lists (right panel):* the marketing audiences the person is in, as plain rows with member counts that open the audience; what a list is sits behind an info icon; a collapsed Not in group gives a one-line reason per list. No "why they're in it" detail.

**Where it's already solved.** Before building any of these, open the design that already does it and port it (principle 13):

| Need | Port from |
| --- | --- |
| Assign a person | Header Assign menu and the Application page assignee pill |
| Search inside a menu | Decline reasons picker, Assign menu (search field at the top) |
| Find among many, filter, save views | Application list (`list-views.md`) |
| Group a list | Payment Console banded groups, on the neutral surface |
| A list inside a record, edited in the row | Payment Console schedule plus the Daisy tradeline row |
| Preview a file or message | Documents preview dialog; CRM message viewer (content left, details right) |
| People with actions (signers, connections) | CRM Connections cards |
| Send something or move money, choices that build a summary | Payment Console Move money builder |
| Add, remove and order items | Lists of chosen items (Decline reasons) |
| Things that block a publish or a send | E-Sign "N to fix" dropdown |
| Something that happened, in order | Activity timeline; delivery steps like Claude's progress steps |
| A file or document set | Documents page cards and sections |
| An optional system action | In-branch hard pull banner, menu item and Pull New Credit Report dialog |
| Edit a loan offer | Adjust Loan Offer side panel |
| A full page for one object over time | Payment Console schedule page (Detail type) |
| Decide or close with reasons | Decline and Close application dialogs |
| Search everything | Search / Dialog pop-up |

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
| Record organization | Fixed sections with summary lines | Organizing the record page by work state, Swiss oversizing, Discord or Linear copies | Universally worse or off-brand (grouping a list by work state is fine) |
| Documents | Card grid in sections; reports filed with uploads | A list layout for reports, filter tabs per type, Show or Hide archived buttons | Sections already separate |
| Signing | Segmented progress, count and who is waiting | A row of signer avatars | Doesn’t scale to 5 owners |
| Rule details | Rows on the rule’s own columns, Expected against Found | A bordered box, an inline alert, a source column | Matches the Application rows |
| KYC owners | Radio rows in a table spanning the gutter | Row chevrons, per-owner switch in the gutter | Simple selection, aligned columns |
| Activity events | Every event its own dot | Numbered stacks of grouped events | Not needed yet |
| Dialogs | Library Modal; say who and where | Hand-built dialogs; generic “Are you sure” | Consistency and clarity |
| Toasts | Bottom right on every page, about 6 seconds, pause on hover, status colour | Top of the screen; top centre; staying until dismissed; a tinted icon tile | One place on every page (decided Dec 22 2026) |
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
| Queues and views | Queues as chip tabs on the left; a Views dropdown on the right next to the main action; a view applies in any queue | Saved views mixed into the queue tabs | Two different things, managed separately |
| List rows | One line: work state, ID, product, name; tags, findings, avatar, date on the right | Summary or status cards, a subtitle per row, the product floating mid-row | Scannable; facts grouped |
| List tags | Always shown, right aligned, as many as fit, "+N" last with only the hidden tags on hover | Tags hidden until hover; dropping tags for findings; "+N" before the tags | Tags are useful and nothing jumps |
| Findings in a list | Worst-severity marker and total by the avatar, list on hover | Three fixed severity slots | Gaps made them hard to read |
| List grouping | A Display setting, default off for All, by work state in queues | Grouping forced on the list | The person chooses |
| Display columns | A Columns flyout using the chosen-items pattern | A cloud of pills | Looked copied from Linear |
| Filter submenus | Side flyout on hover, level with its row; search on long fields; custom date range with a calendar | Click to open; a flyout pinned to the menu top; presets only | Faster and in context |
| Filter chips | The chip opens its own field menu, selected values pinned on top | Reopening the whole Filter menu | Edits stay where the person is |
| Quick filters sections | Each opens and closes on its own | An accordion that closes the others | Don't undo what the person opened |
| Long lists | Scroll to load; "Show 50 more" with its count per group | Pagination; an end-of-list count row | Calm and continuous |
| Linked applications | Parked for the CRM work | A link count in each row | Not understood in a list |
| Template builder layout | A mode rail (Template, Build, Review) with one left panel per mode, the canvas, an inspector on the right | A separate Signers step; a Pages section in the left panel; Template settings on a page of their own | Steps that depend on each other live together, and fewer places to look |
| Side panel settings | Figma-style: grouped sections, prefix labels, two-column grids, a help icon where unclear | Full-width stacked fields with helper sentences | Fits a narrow panel and scans fast |
| Adding in a panel | A full-width add button or field | A small "+" icon | Too hard to see and find |
| Implicit menu items | No trailing chevron | A chevron on every item | The action is implicit |
| One or two actions | Inline icon buttons | A menu holding one or two items | One home per action |
| Selected tile or item | Primary/Soft fill | Grey fill | Grey does not read as selected |
| Empty side panel | What blocks use, plus quick actions | A blank panel, a shortcuts section | A panel with nothing in it does nothing |
| Sending a document | A fixed-size dialog over the current page, live preview beside the form, confirmation before send | A separate page; a preview that redirects; a dialog that changes size | Feels like the rest of the app and keeps the person in place |
| Choices in a dialog | Radios or a list that stays put, filtering in place | Menus that jump, inner scroll areas | Felt jumpy |
| How a template sends | Auto or On demand | Triggers (on approval, on submit, before funding), "Manual", "By staff" | Any template can be sent by hand; triggers vary and are not the point |
| E-Sign layout | A list by default, cards as a switch | Cards by default | Decided Dec 17 2026; the Documents tab of an application keeps its card grid |
| Area actions | Both main actions always in the top right, the current area's one primary | Actions that change with the area | The person never hunts for them |
| Right panel show/hide | Collapse button at the end of the panel's tab row; a slim rail with one icon per tab when closed | A chat icon in the page header | Not findable, and the panel disappeared completely |
| Assigning a reviewer | The Application page assignee pill and Assign menu with search | A new assign control for the CRM | Consistency across surfaces; it was reinvented twice |
| Lists inside a record (tradelines) | The Payment Console schedule: grouped bands, sticky header with collapse-all, one-line rows, visible edit icons, inline row edit | Boxed groups, a contained table with lines everywhere, details hidden until a row opens, containers inside containers | Every other version blurred together, overwhelmed or hid the edit |
| Finances breakdown | One container per kind (Income, Housing, Debts, Collateral) on shared columns | The tradeline-style grouped table; facts lines with no numbers | Income and debts are different things, not a list of like items |
| Offers on a record | Rows on Overview beside accounts and applications | An "Offers and history" tab | History belongs in Activity; offers are part of the relationship |
| Message preview | The message itself in the Documents preview dialog, details and a delivery timeline beside it | Phone or portal screenshot frames; consent and quiet hours fields; SMS threads | Frames look like uploaded screenshots; the fields were invented |
| Delivery steps | A vertical timeline like Claude's progress steps: check circles, step and time, latest filled | Dots with a coloured last dot | Clearer progress |
| Explaining a module | A second layer (info icon, tooltip, menu) | A description paragraph at the top of a panel | Labels and facts first |
| Credit pull header | One line: bureau and type, date and age, actions on the right | A labelled grid of pull facts above the summary | Low-importance information at the top of the page |
| Status tag on a record | On the name line, right aligned | On its own line under the name | Saves height |
| Small text | 13px minimum for any reading text | 12px meta and section labels in panels | Too small to read |
| One-word values | One line, trimmed with … and the full value on hover | Breaking an email mid-word | Looked broken |
| Reports | A grid canvas of resizable elements with view, edit and run modes | Gutter sections with charts stacked in the 960 column | A report is composed by the person; the record layout cannot be resized, rearranged or turned into a dashboard |
| Group headers | The filled band on the neutral surface | A hairline or stroke header; a band the colour of the page frame | Corrected twice; the frame colour throws the eye off |
| Theme control | "Theme" header with Light and Dark rows and a check | A flipping label, a switch, a Light \| Dark segment | Same pattern as the branch list |
| Search | A pop-up in the middle of the screen, scope chips, results scroll inside | A find, answer and act assistant | Kept simple; the ambitious version stays a test |
| Blocked Approve hover | Library Tooltip, right aligned, a short list by group | A card listing every finding and checklist group | Too busy |
| Assign menu | Unassigned, current with a check, Team with roles | Workload counts | Not for now |
| Hard pull offer | A one-line banner with a white outlined button, a menu item, the existing modal | A header button; a large green button | Optional, not a primary action |
| Pledged share | A hairline line in Card or Loan Details, text Add and Edit | A container, a banner, a menu item, green, an outlined Edit, a lock and label restyle | Small optional data stays in the section it belongs to |
| Editing side panel | One column, a plain breakdown at the end | Side-by-side fields, boxed groups, uneditable fields shown | Scannable in a narrow panel |
| Workflow editor | Node canvas with an inspector and a Table view | A status list with a form per status | Shows how the statuses connect |
| Underwriting on loans | What to evaluate, terms and limits shown visually | Record-style gutter sections and summary lines | "Completely unnavigable" |
| Chip tabs | Records and list queues | Managerial areas (E-Sign) | They imply one object seen from different sides |
| Payment Console landing | Payments list, upcoming and past on one timeline | Totals and day tiles, an Overview tab | Staff open it to clear problems |
| Data on marketing rows | One small visual per row (funnel, share, trend) | Stacked numbers; big charts and oversized figures | Reads at a glance without shouting |
| Optional attached data | Locks once documents exist, like Loan ID | Editable after documents | Documents must match |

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
- [ ] **Hiding information until hover.** Tags or chips that only appear on hover were rejected; show them and fold the overflow into "+N".
- [ ] **Copying an outside product's look.** Linear's pill clouds and similar; use the Valiify pattern that already does the job (chosen items, menus, filter segments).
- [ ] **Fixed slots that leave gaps.** Markers spread across empty slots are hard to read; summarize into one marker and a number.
- [ ] **Popovers in the wrong place.** Not at the control that opened it, running off the window, covering content when the other side has room, or measured while hidden.
- [ ] **Counts touching their action,** and prototype notes ("512 sample applications") left in the UI.
- [ ] **Accordions that close what the person opened.**
- [ ] **A panel or section with nothing in it.** Show what blocks the main action and quick actions instead.
- [ ] **Small icon-only add controls.** A "+" the person has to hunt for; use the full-width add button or field.
- [ ] **Chevrons on menu items whose action is implicit,** and menus that hold only one or two actions.
- [ ] **Containers that change size or jump while the person works.** Dialogs resizing as content loads, menus that jump, selection that scrolls the list back to the top.
- [ ] **Sending the person away to see something.** Previews load in place; no redirects mid-task.
- [ ] **Consequential actions without a confirmation.** Archive, send, and changes that affect work already out confirm with the facts.
- [ ] **Labels that describe system mechanics** (send triggers, internal states) where a simple state the person controls says it (Auto, On demand).
- [ ] **Missing states.** Loading, empty, filtered to nothing, couldn't load, failed save or send, nothing selected, and a brand-new blank item.
- [ ] **No breathing room at the end of a scrolling panel.** Leave comfortable padding under the last section.
- [ ] **Reinventing a control that exists on another page.** Assigning, previewing, adding and editing already have patterns (Application page assignee, Documents preview, Daisy row edit, Payment Console bands). Find them before building.
- [ ] **Underline hovers, or changing a hover that was approved.** Hover is the grey background. Never swap it for an underline while fixing something else.
- [ ] **Columns that don't line up.** Every section uses an invisible grid; rows of different kinds on one tab share column positions. Measure the x positions in the browser rather than trusting the eye.
- [ ] **Edges that don't line up.** In a panel, the avatar, search field, cards, section titles and labels share one left edge and one right edge; hover backgrounds may reach past them, content may not.
- [ ] **Controls of different heights side by side.** A search field and the button next to it are the same height.
- [ ] **Reading text under 13px,** and section spacing that differs from one section to the next.
- [ ] **Icon pairs spread apart.** Two icon buttons in one header sit 4 apart and read as a pair.
- [ ] **Containers inside containers, grey fills behind expanded content, or text close to an edge.** One level of container, generous padding.
- [ ] **Facts without numbers.** A line like "Debts from the soft pull" tells the person nothing; show the value or leave it out.
- [ ] **Low-importance information at the top of a page.** What the person acts on comes first; provenance and metadata go in a tooltip or menu.
- [ ] **Device or screenshot frames around content.** Show the email, text or banner itself.
- [ ] **Invented data points or compliance fields** (consent records, quiet hours, message IDs) that Valiify doesn't have.
- [ ] **A layout that only works wide.** Check every tab with the side panels open; at narrow widths drop secondary columns rather than crushing names.
- [ ] **A missing icon in the sprite,** such as the expand-all chevron disappearing when everything is collapsed. Check every state of a toggle.
- [ ] **A stroke on the right edge of the collapsed nav.**
- [ ] **Fixing the symptom only.** Clipped text, a wrapped label or an overridden instance should be fixed in the component so every page benefits.
- [ ] **Green for anything but the status check.** Selected, filled, added or completed states are neutral or info.
- [ ] **Header buttons that change emphasis between views,** or a header button for an optional action that belongs in a banner and the menu.
- [ ] **Chip tabs on a managerial area,** or tabs and segments that don't line up with the content edge.
- [ ] **Forced containers.** Bordered boxes around groups of fields or breakdowns where hairlines and label/value lines would do.
- [ ] **Tight spacing.** Rows, panels and content close to edges; default to generous padding.
- [ ] **Extra-small fields** used as the default size in dialogs, panels or forms.
- [ ] **Heavy or dark icons.** Icons inside buttons in the label or primary colour, or Lucide strokes left at the 2px master weight.
- [ ] **Card hovers that change the fill.** A card hover darkens its stroke; buttons are what change colour.
- [ ] **Group headers drawn as a hairline,** or a band in the page frame colour.
- [ ] **Toasts anywhere but bottom right,** toasts that stay until dismissed, or toasts without their status colour.
- [ ] **Defaulting E-Sign to cards.** It is list first.
- [ ] **Concepts that lose capabilities** the live build or another concept already has.
- [ ] **A click that jumps the scroll position to the top,** or a scrollbar appearing that shifts the layout (reserve its gutter).
- [ ] **Totals, tiles and oversized numbers on a landing page** whose job is clearing problems.
- [ ] **New sizes, text styles or button styles in a Figma file** that its existing screens don't use.
- [ ] **Telling the person what to do** in copy, instead of arranging the page so the right choice is obvious.

## Open questions

- Should the header’s Run KYC menu open the same Re-run KYC dialog as the KYC page?
- Does the Onyx value of the inverse surface change, so tooltips and toasts are dark in dark mode everywhere?
- Which page-specific components (Activity, Documents, Rules, KYC, the record sections) join the library and the npm package, and which stay on their boards?
- Clean-up in the library: the duplicate badge and Badge, the unused Funding Status, and the older Small nav and Navigation.
- Who decides when an application can be approved: decision gating is deferred to a larger workflow change.
- Should the Summary tab stay in the panel at all?
- Application status names are confusing and need a cleanup; deferred on purpose (Dec 6 2026). Work state carries the job in lists meanwhile. A Stage field with six values was proposed (Dec 11) and is unanswered; custom statuses from the workflow editor may replace it.
- The Payment Console's date bands use the frame colour; lists now use the neutral surface. Align the console when it is next touched.
- The added state for a pledged share (lock or label change) is undecided.
- Can each product type have its own workflow, or does one loan workflow cover every loan product?
- E-Sign: signer identity verification, and combined envelopes for auto-sending.
- Later ideas parked on purpose: what changed since you last looked, handoff notes between analyst and approver, and session replay on the Activity timeline.
