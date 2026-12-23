---
name: "valiify-design-system"
description: Designs, builds and reviews Valiify UI the way the team has established it, using the real Valiify Dashboard Component Library and Short App library in Figma (by component and variable key), the dashboard design methodology, approved reference frames, and an audit that proves the result uses the library. Use this whenever anyone at Valiify designs, mocks up, prototypes, builds in Figma, extends, reviews or audits any Valiify screen or flow, including the reviewer dashboard (Application, Findings panel, KYC, Documents, Rules, Activity, application list, reports and dashboards, forms and settings, eSign or document requests, CRM person and organization records, account and schedule pages, the Payment Console, workflow editors, in-branch apps, loan editing, marketing pages), applicant screens (short app, member portal, signing), dialogs, menus, states, handoff prototypes, or dev tickets for them, even if they only say "Valiify", "the dashboard", "a new page", "add a state" or share a Figma link.
---

# Valiify design system

Valiify screens are composed from two published Figma libraries and one written methodology. This skill exists because a previous attempt, given only the methodology, rebuilt look-alike copies of the library (486 local "Data Row", "Tabs", "Icon Button" copies, its own token collection, every screen turned into a component). It looked roughly right and was unusable: nothing was connected to the real components, so no fix or theme change would ever reach it. The single most important rule here is therefore: **use the real library by key; never recreate any part of it.**

## Files in this skill

- `references/methodology.md`: the dashboard design methodology (principles, process, layout, status language, wording, page patterns, approved and rejected decisions, anti-patterns). The source of truth for how dashboard screens should look and behave.
- `references/dashboard-library.md`: every dashboard library component and page-board component with its key, what it is for, its properties and its `@valiify/dashboard-ui` class. Also text styles, effect styles and icon keys.
- `references/dashboard-tokens.md`: every Valiify variable (Light and Onyx) with keys, and which to use for what.
- `references/reference-frames.md`: links to the approved frames for every page and state. Your visual ground truth.
- `references/short-app-library.md`: the applicant-side library (components, tokens, styles, reference flows).
- `references/page-types.md`: how the format of a page follows what it is for. What never varies across pages, the page types defined so far (data review, list, collection, timeline, report canvas, editor, record, detail, form), how to choose one, and how to define a new one. Read it before planning any page.
- `references/list-views.md`: lists of records. Queues and views, the toolbar, the Filter menu and chips, Quick filters, Display (grouping, ordering, columns), one-line rows with work state, tags and findings, scroll loading and popover placement. Read it before any list, queue or table of records.
- `references/canvas-surfaces.md`: reports and dashboards. Pages the person composes on a resizable grid, with view, edit and run modes. Read it before any report, dashboard, analytics or overview page.
- `references/figma-build.md`: how to build a screen in Figma from these parts, with code.
- `references/handoff.md`: how finished work goes to developers: the scoped reference prototype (context, never code), the inline ticket, package gaps, screenshots, and the checks before sending.
- `scripts/audit.js`: a read-only check you run in Figma before showing work.

## Two rules that shape every step

- **Change only what was asked.** Work on the parts in scope. The page around a dialog, the header around a menu, anything you were not asked to touch stays as it is, in designs, prototypes and handoffs. If an answer from the person seems to widen the scope, confirm before acting on it.
- **Labels and facts, not sentences.** No helper lines, descriptions, explanatory subtitles or chatty toasts, in designs or in your replies about them. The person has to correct this more than anything else.

## Workflow

Follow these steps in order. Do not skip ahead to building.

### 1. Decide the surface and whether it is covered

- **Dashboard** (staff and reviewers: anything in the logged-in Valiify app) uses the Valiify Dashboard Component Library and `references/methodology.md`.
- **Applicant** (short app, member portal, anything an applicant fills in, uploads or signs) uses the Short app library. The dashboard methodology does not govern these; ask for the Short App methodology if it is not attached. Never mix the two libraries in one frame.

Then decide the page type, because the need sets the format. Read `references/page-types.md` and answer its three questions in the plan: what the person is there to do, what the page is made of, and what changes. Pick the type that matches that need (data review, list, collection, timeline, report canvas, editor, record, detail, form) and use its format. If none matches, define a new type the way that file describes and say so.

Every page shares the system: the shell, library components, tokens, status shapes and wording. Pages do not share one layout. Never give a page gutter sections, summary lines or a side panel because the Application page has them; a report is laid out for data displays, a form for filling in, a review page for review.

Then check `references/reference-frames.md` and the methodology's "Page by page" section. If the work extends a page that has approved frames, you will match them. If it is a **new surface** (a page, workspace or flow with no approved frames, such as a standalone documents workspace or template editor), say so plainly to the person and treat everything in step 4 as a concept for review, not a finished design.

### 2. Read the methodology

Read `references/methodology.md` in full the first time in a conversation. Before showing any work, re-check it against Status and feedback language (including Dialogs and forms, Lists of chosen items and Messages), Content and wording, Library discipline and Anti-patterns.

### 3. Confirm you can reach the real library

Before designing anything for Figma, run one search from the target file:

```
search_design_system(fileKey: <target file>, queries: [{entity:"component", query:"Severity Marker"}],
  includeLibraryKeys: ["lk-d426dd2eff01aa68f74922e6a44d317c6b6a375e22c905ec98279b61eb24e3adf78c7fe0ab7457cf46b82f2d9238ca7a79639a26772ee92a1a7dde531ec58038"])
```

(For applicant work, search "Modal" with the Short app library key from `references/short-app-library.md`.)

- A result from **Valiify Dashboard Component Library** means you are connected. Continue.
- No result: **stop**. Tell the person to enable the library in the file (Assets panel → Libraries → Valiify Dashboard Component Library) and wait. Do not rebuild components "for now"; that is exactly the failure this skill exists to prevent.
- Search also returns older libraries with the same token names (Daisy/Valiify Component Library, Valiify Components, Dashboard Style Sheet, DaisyUI Color Kit) and Material/MUI kits. Never use them. Only the library key above is correct.

### 4. Study the references, then plan from parts

Screenshot the two or three closest frames from `references/reference-frames.md` (use `get_screenshot` with file key `FdcEV83HPv44bzLPAQU1hR`). For structure and spacing, `get_metadata` on the same node. For any page, A0 · In review · collapsed is the shell reference.

Then write a short plan before building, in plain words: for each region of the screen, which library or page-board component fills it (by name, from `references/dashboard-library.md`), and which states you will produce. If a region has no matching component, say so in the plan; that is a decision for the person, not something to quietly draw. Show the plan if the scope is more than a small change.

Decide the interaction model in the plan too, from the methodology's established patterns, before drawing anything:

- Is each outcome its own action? Different decisions get separate actions and dialogs, not a switch inside one.
- Where does the person add, remove or order things? Use the chosen-items pattern (add field always on top, bordered list, handle and ×).
- What does the system already know? Show it as recorded lines, not inputs.
- What blocks the main action? Disable it until valid; no inline red errors.
- What is every piece of text for? Keep labels and facts; cut sentences.
- What confirms the result? A toast with a title and at most one fact, no unrelated actions.

If the work is new or interactive, explore it first as the methodology's Process describes (a Claude Design canvas or a clickable prototype using `@valiify/dashboard-ui` classes and tokens) and get it reviewed before Figma. If the person says the direction is approved, or it is a small change to an approved page, go straight to Figma.

When feedback comes back, change what was criticised and keep what was approved. A module that feels off is fixed by structure (the library's established dialog and row patterns), never by adding space. Do not drop a working control while iterating on something else. If you are not sure what is wrong, ask one question instead of producing another variant.

### 5. Build in Figma

Load the Figma plugin skills `figma-use` and `figma-generate-design` first; they cover the Plugin API. Then follow `references/figma-build.md`. The non-negotiables:

- **Every component comes from the library by key** (`importComponentSetByKeyAsync` / `importComponentByKeyAsync` with the keys in the manifest). Never create a local component with a library component's name, and never redraw one.
- **Screens are plain frames containing instances.** Never turn a screen into a component.
- **Every colour, stroke, radius and spacing value is bound to a Valiify variable** imported by key. Never create a local variable collection.
- **Every text layer outside an instance uses a library text style** imported by key. In practice almost all text should be inside instances (rows, buttons, tabs). The audit fails loose text, so any composed piece that carries text and has no library part (a list head, panel head, section title, fact line) is a page-board component from the start, and label/value facts in a panel are library Data Rows.
- **Every icon is a library Lucide icon inside Icon Container or Icon Button.** To change an icon, swap the icon that is already inside the container. Never pass a Lucide icon to an instance-swap property (Menu Item's Leading Slot, for example) and never place one on its own: the Lucide masters are 2px and plain black, and only the container gives them the library weight and colour. See `references/figma-build.md` section 4.
- **Every dialog follows the methodology's Dialog layout**: a Modal instance for a plain confirmation, or, when it holds its own sections and lists, a token-bound frame built the way the Decline and Close dialogs are (`references/figma-build.md` section 4). Every toast comes from Toast and every menu from Dropdown Menu + Menu Item. On review pages the right panel is a Findings Panel instance set to the right state.
- Edit existing frames in place and put extra states beside them, never rebuilt copies.
- Organize the page for handoff: one Figma Section per build slice (one ticket each), the default screen first with its states to its right, and the page's components board in its own section to the right (`references/figma-build.md` section 5).
- If something genuinely has no library part, build it from library instances and tokens, make it a component on a "<Page> Components" board named "<Page> / <Name>", and list it for the person as needing review. Do not use it on other pages until approved.

### 6. Cover the states

Default, hover, open, selected, empty, loading or running, error or failed, confirmation, success message, and Onyx. Use component variants for states wherever they exist rather than drawing them.

The states people forget, and that were asked for after the fact on E-Sign: a list that is loading, empty, filtered to nothing, or couldn't load (with Retry); a save or send that failed (nothing lost, Retry or Try again); a confirmation before anything consequential (archive, send, a change that affects work already out); the panel when nothing is selected; and a brand-new, blank version of whatever the page edits.

### 7. Audit before showing anything

Run `scripts/audit.js` with `use_figma` on the target file. Edit the two settings at the top (`SCOPE_IDS` to the frames or page you built, `SURFACE` to 'dashboard' or 'applicant'); the rest of the file is the key lists, so send it unchanged. It is read-only.

- **FAIL** means the work is not ready. Fix the causes (swap local copies for library instances, bind colours, apply text styles, unwrap screen components) and run it again.
- **PASS WITH WARNINGS**: resolve or explain each warning to the person.
- Then do the methodology's Anti-patterns checklist by eye on a screenshot, since the script cannot judge spacing, wording, column alignment or whether a control repeats something already on screen.
- For prototypes, measure instead of eyeballing: the x positions of each column across rows and sections, the left and right edges of everything in a panel, the heights of controls side by side, font sizes (nothing under 13px for reading text), and the space above and below each section. Do it with the side panels open as well as closed, since that is the width most people see.
- Then walk the flow as the person would, state by state: can they tell what to do from the labels alone, can they add, remove and reorder without hunting, is the main action blocked until it should work, are the left and right edges balanced, and does every line earn its place? Fix what fails before showing it.

### 8. Present

Show screenshots of the frames, the audit verdict and its library share line, any new components that need approval, any library faults you worked around, and anything you were unsure about phrased as one question. Keep the reply short.

### 9. Hand off

When the person asks for a handoff, a ticket or "the usual", use the valiify-handoff skill if it is available, and `references/handoff.md` either way: a reference prototype scoped to the change only, the ticket inline in chat in the person's plain format, and the optional review artifact. The prototype is context, never code: the dev agent must not copy its CSS, scripts or comments, and it cannot read Figma, so the file carries no Figma links. The build uses the package's styles for everything: no component `<style>` blocks or `:global` rules in the app. Test the prototype's flows before sending, and keep the file, the ticket and Figma in agreement. The handoff prototype is light mode only: remove the theme switch from it.

## When the library seems to be missing something

Look harder first: check the page-board components, the variants and properties of the closest component (most "missing" parts are a variant: Funding Transaction State=Refunded, Rules / Rule Row Result=Running, Document Card Kind=Signing), and the reference frames for how a similar need was solved. If it is truly missing, say what is missing and propose either a new variant of an existing component or a page-board component, and let the person decide. A new container, row style, filter or marker needs a reason that applies to more than one page (methodology principle 6).

## Prototypes and code

For Claude Design canvases and HTML prototypes, use the `@valiify/dashboard-ui` classes (`.vd-` prefix) and the token values in `references/dashboard-tokens.md`, so the prototype shows real system patterns. Applicant prototypes use `@valiify/shortapp-ui` (`.va-` prefix). Do not invent CSS for parts that exist in the package.

- Use the current package version (`npm view @valiify/dashboard-ui version`), and check a class against its `class-manifest.json` before writing CSS for it. `npm pack @valiify/dashboard-ui` gives the whole package locally, including `COMPONENTS.md` with markup for each component.
- Dialogs are `dialog.vd-modal` opened with `showModal()`, with `.vd-modal-header`, `.vd-modal-subtitle` and `.vd-modal-footer`. Rules between groups are `.vd-divider`.
- The bundle has no preflight: a standalone prototype loads `src/reset.css` too.
- New CSS is only the layout the package leaves to the page. Prototypes target current browsers: no fallbacks, polyfills or feature checks.
- Where the design needs something the package doesn't have (an open state, a popover reset), don't hide a patch in the prototype's CSS. Name it as a package gap in the plan and the ticket so it is fixed in the package, not copied into the app.
- Test every flow in a headless browser before showing it, and fix console errors.
- Before building a control, find where the system already does it and port it. The methodology's "Where it's already solved" table lists them (the Assign menu, the Documents preview and CRM message viewer, the Payment Console bands and Move money builder, the Daisy row edit, the hard pull banner, the E-Sign "N to fix" dropdown). Reinventing one was the most repeated correction on the CRM build.
- When fixing one thing, change only that thing. Hover states, spacing and components that were approved stay as they are.
- Give prototype controls their own data attributes; reusing one an existing handler listens for (a rail button with the chat rows' attribute) breaks both.
- Include the light and dark theme switch in review prototypes; the handoff prototype is light only, with the nav collapsed to icons.
- Default to generous spacing, the library default field size (never the extra-small field), toasts at the bottom right, and no right-edge stroke on the collapsed nav. Measure that tabs and toolbars line up with the content edge.

## Growing this skill

The product keeps adding kinds of pages, and this skill is meant to keep up. When a new page type or a change to one is approved, record it using `references/page-types.md` section 6: the type entry, its reference frames, its components once published, and anything that went wrong. If you had to define a new type during a piece of work, end by telling the person what should be added to the skill, in words they can paste in.

## Keeping this skill current

The Dec 22 2026 update folded in the recent non-portal work (Payment Console, E-Sign list-first, loan review, in-branch, pledged share and loan editing, the workflow editor, navigation and search): the Detail page type, the node canvas Editor variant, the list's section rail and section tabs variants, principles 13 to 16 (port before inventing, lines not boxes, calm generous spacing, invisible grids), colour, avatar, banner, side-panel and assign rules, the "Where it's already solved" table, toasts moved to the bottom right, E-Sign lists by default, group headers as filled bands, and new anti-patterns. The CRM build (Dec 15 to 21 2026) added the Record page type, lists inside a record, the CRM rules in the methodology and a batch of anti-patterns. The manifest was generated from the live libraries on 30 Nov 2026 and verified key-for-key, then updated by hand on 4 Dec 2026 (Nav Rail removed, Nav Sidebar Mode added, package 0.9.0, known library issues, the General Dashboard Update page-board components, the reject and close flow, Notices, lists and product configuration rules), and on 7 Dec 2026 (list views: queues and views, filters, display, rows; `list-views.md`; package 0.10.0; the E-Sign build: Editor page type, E-Sign page-board components and frames, dialog build recipe, handoff sections, and the start-to-end lessons in the methodology). If an import by key fails or a component's properties don't match, the library has changed: find the component by name with `search_design_system` scoped to the library key, carry on, and tell the person the manifest needs regenerating.

Keep the UI side current at the start of any build or handoff:

- Check the package version and read the newest Breaking and Deprecated notes in its changelog. Deprecated classes (such as `.vd-nav-rail-sidebar` and `.vd-nav-item-active` in 0.9.0) do not go into new work.
- When the person approves something new (a page-board component, a page type, a pattern), say what should be added to this skill and where, in words they can paste in: the methodology for rules and approved or rejected decisions, `dashboard-library.md` for components, `reference-frames.md` for frames.
- When the person corrects the same thing twice, it belongs in the methodology's Anti-patterns.
