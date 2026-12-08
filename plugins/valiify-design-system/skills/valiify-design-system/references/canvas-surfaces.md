# Canvas surfaces: reports and dashboards

Most dashboard pages are **record pages**: one application, read top to bottom, with gutter titles, fixed sections and summary lines. A report or a dashboard is a different kind of page. The person composes it. What is on it, how big each thing is and where it sits are theirs to change, and the same page is something they come back to, run again and send to other people. This file covers that kind of page.

This is the full detail for the **report canvas** page type. `page-types.md` explains how page types work and lists the others.

Read this when the work is a report, a dashboard, an analytics or metrics page, a home or overview page, or anything described as widgets, tiles, charts, "customizable" or "resizable".

## Contents

1. Record page or canvas: how to tell
2. What changes on a canvas and what does not
3. The grid
4. Elements
5. The three modes: view, edit, run
6. Toolbar, schedule and export
7. States to cover
8. Building it in Figma
9. Where the Reports parts are
10. What went wrong the first time

## 1. Record page or canvas

Ask what the page is made of.

- **A record page** shows one thing that already has a shape (an application, an owner, a document set). The sections and their order are fixed by the product. Use the Layout system in `methodology.md`: gutter titles, a 960 content column, sections that collapse to summary lines.
- **A canvas** shows a set of elements the person chose. Nothing about it is fixed except the grid. Use this file.

If the request says create, customize, add a chart or a visualization, resize, rearrange, dashboard, or "different elements", it is a canvas. Do not fit a canvas into gutter sections so that it matches the Application page. Matching the other pages means sharing the shell, tokens, components, markers and words, not sharing the layout.

## 2. What changes and what does not

Stays the same as every dashboard page:

- The shell: 1920 frame, nav, the white sheet inset 6, the header bar with breadcrumbs on the left and actions on the right.
- Tokens, text styles, icons through Icon Container or Icon Button, the status shapes, dialogs, toasts and menus, and the wording rules.
- "Reduce before adding", real values, counts that agree with each other across the page.

Changes on a canvas:

- **No gutter titles and no 960 column.** The canvas uses the full width of the sheet with Spacing/24 at the sides.
- **No tab row** unless the report really has separate pages.
- **Elements are bordered tiles**, because they are separate objects the person can pick up. Tiles use Surface/Paper, a Stroke/Divider hairline and Radius/MD. This is the one place a grid of bordered boxes is correct.
- **Editing is a mode of the whole page**, not a section at a time.

## 3. The grid

- 12 columns, Spacing/16 gutters, Spacing/16 between rows. At 1920 with the nav open a column is about 121 wide.
- An element spans whole columns. A number is usually 3, a chart 5 to 8, a wide table or trend 12. The smallest span is 3.
- Elements in a row share the row's height. Height comes from the content, in whole rows.
- Elements snap to columns. When one grows, its neighbours move or wrap to make room; nothing overlaps.
- Below about 1100 wide the grid drops to 6 columns and spans halve (a 3 becomes a full-width row on the narrowest sizes).

## 4. Elements

One component, **Reports / Element**, with a Kind for what it shows: Number, Bar, Line, Donut, Table. Changing the visualization is switching Kind on the same element, so "add a different visualizer" and "change this one" are the same control.

- A chart or table element has a title and a one-line caption that says the measure and the range ("Sum of funded amount · Last 90 days").
- A Number element uses the library Snapshot Metric.
- Chart colour is Info/Main for a single series, then the Misc dots (Teal, Violet, Stone) for more. Never use Approved, Critical or Warning as chart colours: those mean status.
- Values use the Data text styles. Totals must reconcile across elements (the donut total, the table rows and the number tiles describe the same rows).
- Each element has its own Loading, No data and Failed state. One element failing never blanks the page.

## 5. The three modes

**View** is the default and is calm: tiles only, no handles, no visualization switch. Header actions: the ellipsis menu, Edit, and Export as the main button.

**Edit** turns the whole canvas into a layout surface:

- The 12 columns show behind the tiles (Reports / Grid Guide).
- Each tile shows its drag handle, the visualization switch and its menu (Edit controls on).
- The selected tile gets an outline with corner handles (Reports / Element Selection, State=Selected). While it is being resized it shows a soft fill at the size it will snap to and a readout of the new span (State=Resizing).
- Open space shows a dashed slot with "Add element" (Reports / Empty Slot).
- Header actions become Add element, Discard and Done. Add element opens Menu / Add element.
- Nothing is saved until Done. Discard asks first only if something changed.

**Run** is what makes it a report and not a picture:

- The toolbar always says when it last ran (Reports / Run Status, State=Fresh) with Run now.
- While running, tiles that are waiting show Skeletons and the status counts how many elements are ready, with Stop.
- If an element fails, the status says how many did not load, with Run again, and that element shows Failed with its own Retry.
- A scheduled report runs with fresh data first and then sends.

## 6. Toolbar, schedule and export

One quiet row above the canvas:

- Left: what the report covers, as Pills with a dropdown (date range, products, branch), then the schedule as a Tag with a calendar icon ("Mondays 8:00 AM · 3 people"). Filters apply to every element.
- Right: Run Status.

Schedule opens Reports / Schedule Dialog. Export opens Reports / Export Dialog with a segment for Download or Send for review. Both follow the dialog rules in `methodology.md`: nobody pre-selected, the main button names the result ("Send to 2 people"), and a line says exactly which addresses get what and when. A failed send is an error toast that names who did not get it and why, with Send again.

## 7. States to cover

View; edit with an element selected; resizing; add element menu open; running; one element failed; no data in range; schedule dialog; schedule saved; export download; export send with nobody added; export send ready; sent; last send failed; the list of reports (default, row menu, none yet); Onyx once the light frames are approved.

## 8. Building it in Figma

- The canvas is a vertical auto layout of rows. Each row is a horizontal auto layout with Spacing/16. Give all but one element in a row a fixed width for its span and let the last one grow, and set every element to stretch to the row height.
- Name the canvas frame with its grid ("Canvas · 12 columns") and each element instance with what it shows ("Element · Funded amount by product").
- Elements must stretch. Inside the component, bars sit in a non-auto-layout track with the bar's horizontal constraint set to Scale, and a line chart's gridlines, lines and labels are set to Scale inside the plot frame. Check an element at its narrowest and widest span before using it.
- Edit-mode parts are instances laid over the canvas: the Grid Guide as an absolutely positioned first child of the canvas, the Element Selection positioned over the selected element and resized to it.
- Do not use layout grids for the visible guide; they do not export.
- Chart lines and donut segments are vectors inside the Element component, bound to tokens. The audit lists them as loose shapes; say so when you present.

## 9. Where the Reports parts are

These are **concepts awaiting approval**, on the Reports Components board in the file "Skill-test" (`N9Tw7Dn3zqWE3CmldMlyxe`, section `1:2`). They are not in the published library yet, so they cannot be imported by key from another file. Until they are approved and published, build Reports work in that file, or ask before copying them.

| Component | What it is |
| --- | --- |
| Reports / Element | A tile on the grid. Kind: Number, Bar, Line, Donut, Table. State: Default, Loading, No data, Failed. Edit controls on or off. |
| Reports / Element Selection | Outline and handles over an element. State: Selected, Resizing. |
| Reports / Grid Guide | The 12 columns shown while editing. |
| Reports / Empty Slot | Open space with Add element. |
| Reports / Run Status | Fresh, Running, Failed. |
| Reports / Report Row | A report in the list: schedule, last sent, status marker, owner, row menu. |
| Reports / Schedule Form, Reports / Schedule Dialog | How often, day, time, file, recipients. |
| Reports / Export Dialog | Download, Send empty, Send ready. |
| Menu / Add element, Menu / Report actions | Menu recipes built from library Menu Item rows. |

Reference frames in the same section: "Reports / List · default", "Reports / Report · default", "Reports / Report · editing layout", "Reports / Report · resizing an element", "Reports / Report · running".

## 10. What went wrong the first time (Nov 2026)

The first Reports build put the report in the Application page layout: Data, Charts and Schedule as gutter sections in a 960 column, with charts stacked one under another. It was consistent with the other pages and wrong for the job: nothing could be resized or rearranged, there was no edit mode, no way to run it, and a dashboard could not be made from it. The fix was to treat the page as a canvas (this file). When a page is something the person composes, start from the grid, not from the record layout.
