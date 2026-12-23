# List views

The list page type in full: how a long list of records is filtered, viewed, saved and scanned. Worked out on the Applications list (Dec 6 and 7 2026) and approved in its prototype: https://claude.ai/artifact/1d676LrpSCRegkEXZsaAvj. It is not in Figma yet, so treat the prototype as the reference for behaviour and the library components below as the parts.

Use this file for any list of records: applications, queues, products, notices, reports. Take what the list needs; a short list does not need saved views or grouping.

## Contents

1. Header: queues and views
2. Toolbar: search, filters, display
3. Filter menu and filter chips
4. Quick filters panel
5. Display: grouping, ordering, columns
6. Rows
7. Long lists
8. Popovers and hover cards
9. Package gaps
10. Lists inside a record
11. Parked

## 1. Header: queues and views

Queues and views are two different things, managed separately.

- **Queues on the left,** after the page title and a vertical rule, as chip tabs with counts: All applications, then each queue the person works. A queue is a set of records auto-assigned to them. Use the More tab only when queues overflow.
- **Views on the right,** as a dropdown button next to the main action (New application, or Open next inside a queue). The button shows "Views", or the name of the applied view.
- **A view is filters, Quick filters and Display settings together.** It applies in any queue. Switching queues keeps the applied view and its unsaved edits. With no view applied, each queue loads its own defaults (queues open grouped by work state, ordered Closest to decision).
- **The Views menu:** the menu search field at the top, then No view and the saved views as radio rows with a check, a divider, Save as new view…, and, when a view is applied, Save changes to <view>, Rename view, and Delete view (critical, with Undo in the toast).
- **Unsaved changes:** a small primary dot on the Views button. Reset, and Save view (or Save as new and Save changes when a view is applied) appear in the toolbar next to Display.
- **The save popover** has a name field and a short list of what the view keeps: Filters, Grouping, Ordering, Closed, Columns, as labels and facts.
- **Inside a queue,** the header right side shows facts ("17 assigned to you · 215 open in queue") before the Views button and Open next.

Rejected: saved views mixed into the queue tabs; one switcher for both.

## 2. Toolbar: search, filters, display

One row under the header hairline.

- **Left:** search (library search field), a date filter to its right when the list is about dates (payments), Filter (empty button with a count badge when fields are active), then the filter chips, which flow after Filter.
- **Right:** the view actions when there are unsaved changes, then Display, then Quick filters (a toggle button that opens the panel, with a count badge).
- No title or count above the toolbar when the header already names the list. Controls in the toolbar share one height.
- Clicking in the list never jumps the scroll back to the top, and a scrollbar appearing never shifts the columns.

## 3. Filter menu and filter chips

**Filter menu**

- A list of fields (Work state, Status, Product, Assigned to, Channel, Applicant, Tags, Created, Last activity), each a Menu Item with an icon, a count of chosen values and a chevron. Clear filters sits at the bottom.
- **Each field opens a side flyout on hover,** with a short intent delay so moving across to the flyout does not switch fields. Click also works. The flyout opens level with the row that opened it and shifts up only to stay inside the window. Right arrow opens it from the keyboard, left arrow returns. This is the approved exception to the back-row rule for second-level menus.
- **Fields with many values have search** at the top using the established menu-search pattern (Product, Assigned to, Tags). Select all and Clear per group are hidden while searching. No results is one quiet line: "No matches".
- **Date fields** (Created, Last activity) have presets, then a Custom range row. Custom range opens From and To date fields with a month calendar below them: click once for the start, again for the end; clicking before the start moves the start; hovering previews the range; today is outlined; future days are off; typing a date jumps the calendar. Apply stays disabled until there is at least one date and From is not after To. One empty side means "Since Nov 1" or "Before Nov 30". The range shows as a ticked item in the flyout and in Quick filters, and as a chip like "Nov 1 to Nov 30".
- **Checkboxes in menus stay hidden** until the row is hovered or focused, or it is ticked. The labels keep their indent.

**Filter chips**

- One Filter Segments chip per active field: label, operator ("is" for one value, "is any of" for several, and "is not" when the person excludes, as in the Payment Console), value, ×.
- The value shows small leads (status marks, avatars, tag dots) and turns into "3 statuses" or "3 people" past two values.
- **Clicking any part of a chip opens that field's menu under the chip,** not the Filter menu. Search at the top, the selected values pinned at the top with no heading, a divider, then the rest in their groups. Values do not move while the menu is open. Date chips include the custom range.
- Unticking every value keeps the chip as "None" while its menu is open; it goes when the menu closes.

## 4. Quick filters panel

- A panel on the right of the list, opened from the Quick filters button. It shares state with the Filter menu: the same filters, two ways in.
- Sections for each field, with the field's checkboxes and marks, counts in tertiary text, a per-section Clear and a Clear all.
- **Sections open and close independently.** Opening one never closes another.
- Checkboxes stay visible here; it is a panel, not a menu.

## 5. Display: grouping, ordering, columns

The Display button opens a panel of settings that belong to the view.

- **Grouping** (Dropdown Field): Work state, Status, Product type, Product, Assigned to, Channel, No grouping. Grouping is a setting, never forced on the list.
- **Ordering:** Closest to decision, Most open findings, Oldest first, Newest first, Last activity.
- **Closed applications:** All, Past 7 days, Hide. Hide yields to an explicit closed status filter.
- **Show empty groups:** a switch, shown only when grouping is on.
- **Columns:** a menu row with the count, opening a side flyout that uses the chosen-items pattern: an "Add a column" field on top (checklist of columns), a bordered list of shown columns in order with a handle and ×, drag or arrow keys on the handle to reorder, "No columns added" when empty. The row follows the list's order. Rejected: a cloud of pills (looked copied from Linear).

Group headers are sticky filled bands on the neutral surface (the Payment Console band, approved Dec 10 2026), with the group's mark, label and count and a chevron on the right. Never a hairline or stroke header, and never a band in the page frame colour (corrected twice, on the list and on E-Sign).

## 6. Rows

One line per record, no dividers, hover only. The record opens from the row; secondary actions sit in the row's ellipsis (on hover or right click).

**Order:** work state, ID, product, name on the left, with the name taking the free space; tags, findings, assignee and date grouped on the right.

- **Work state is the first column,** drawn from the same data as the Findings panel: a ring with a dot for Ready to decide (a check means complete), amber dot for Needs review (red diamond when a critical finding is open), clock for Waiting on applicant, hollow ring for Not started, dash for Closed. Hovering gives the state, what is being waited on and the underlying status. It replaces the status mark in that column; Status is an optional column and a grouping.
- **ID** in tertiary mono, then **product** in a fixed column sized to the longest product name.
- **Tags** use the label tag with group dots and are always shown. They are right aligned and the column fits as many as its width allows. OFAC Failed and Manual Review are always labelled. Whatever does not fit goes into one "+N" chip, which is the last item on the right; hovering or focusing it shows only the tags that are not already in the row. On business rows the owner count is a tag ("2 owners") with the entity dot. Never hide tags until hover.
- **Findings** is one marker and one number: the worst open severity and the total ("◆ 4"). Nothing when none are open. It sits next to the assignee. Hovering lists the findings by name with their markers. Rejected: three fixed severity slots, which left gaps and were hard to read.
- **Assignee** is an avatar only. Unassigned is a dashed ghost circle with a person icon, solid on hover. The assign menu is the header Assign menu: menu search, Unassigned (a taller row), the current assignee with a check, then Team with "(you)" first and each person's role. No workload counts for now (Dec 7 2026). Assigning shows a toast with Undo.
- **Date** is last activity ("2d ago") in tertiary text.
- **Optional columns:** Status, Checklist (the panel's progress ring and "4/7", a filled check when complete), Created. Checklist is off by default.

## 7. Long lists

- **Ungrouped:** the next 50 rows load as the person scrolls near the bottom. No pagination, no button.
- **Grouped:** each group shows 25, then a quiet text button "Show 50 more" with "25 of 163" beside it in tertiary text, lined up with the ID column, with space between the two.
- No end-of-list count row.

## 8. Popovers and hover cards

- Every menu opens at the control that opened it and stays inside the window; when there is no room, it lines up with the control's other edge.
- Hover cards (findings, "+N") open under their element toward the side with more room, size to their content, and also open on keyboard focus.

## 9. Package gaps

Named here so they are fixed in `@valiify/dashboard-ui`, not copied from the prototype:

- A date picker and a month calendar.
- The chosen-items bordered list (handle, label, ×).
- Padding on the search slot at the top of a menu.
- Popover and hover-card positioning.
- The collapsed Nav Sidebar draws a stroke on its right edge; it should have none.

## 10. Lists inside a record (Dec 2026)

Lists that live on a record tab (tradelines, collections, a schedule of payments) follow the Payment Console schedule rather than the application list:

- A section header with the title, count, a search field and the Add action on the right, all the same height. Add with more than one kind opens a menu aligned to the button's right edge.
- A sticky column header with a collapse-all icon on the left. The icon swaps between collapse and expand and must exist in both states.
- Grouped bands (the neutral surface, rounded, at least 40 tall) with the group's count and total on the right. Search opens any collapsed group that has matches and shows "No ... match" with Clear search when nothing does.
- One-line rows on hover, with edit and delete icons always visible. Editing happens inline in the row (Daisy tradeline row): type as a select, $ or % as a segment, a foot line with the calculation and options. Enter saves, Escape cancels.
- At narrow widths drop the column the band already explains (Type) and secondary columns, never the name.

## 11. Parked

- **Linked applications** (a person shared across applications, a business and its owners' personal applications): handled in the CRM record (concept, Dec 2026), not in the list.
- **Status names:** confusing, deliberately not tackled yet. Work state carries the "how much is left" job meanwhile.
