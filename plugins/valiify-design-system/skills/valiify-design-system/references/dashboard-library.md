# Valiify Dashboard Component Library: manifest

Generated from the live Figma library on 30 Nov 2026 and checked key-for-key against it. If an import by key fails, the library has changed: search for the component by name in this library (see SKILL.md) and tell the person the manifest needs regenerating.

## Contents

Library and import notes · Components by section: 01 Foundations (markers, tags, avatars, icons, loading), 02 Actions & controls (buttons, checkbox, radio, segments), 03 Inputs & forms (fields, section edit), 04 Navigation (nav sidebar, page breadcrumbs, tabs), 05 Menus & overlays (menus, modal, toast, tooltip), 06 Record & data display (Content Row, Data Row, ownership, snapshot), 07 Findings & review (Findings Panel and its parts, checklist, comments), 08 Funding, 99 Reference · Page-board components (Documents, Rules, KYC, Activity) · Text styles · Effect styles · Icons

## Library

- Figma file: https://www.figma.com/design/FdcEV83HPv44bzLPAQU1hR/Valiify-Dashboard-Component-Library (file key `FdcEV83HPv44bzLPAQU1hR`)
- Library name in search results: **Valiify Dashboard Component Library**
- Library key for `search_design_system` → `includeLibraryKeys`: `lk-d426dd2eff01aa68f74922e6a44d317c6b6a375e22c905ec98279b61eb24e3adf78c7fe0ab7457cf46b82f2d9238ca7a79639a26772ee92a1a7dde531ec58038`
- Code: `@valiify/dashboard-ui` on npm, classes prefixed `vd-` (column “npm” below). Rows marked NOT IN PACKAGE exist in Figma only.
- Wrong libraries that also show up in search and must never be used for dashboard work: Daisy/Valiify Component Library, Valiify Components, Dashboard Style Sheet, DaisyUI Color Kit, any MUI or Material kit, and the Short app library (applicant side only).

## Package

The code side is `@valiify/dashboard-ui` (class prefix `vd-`, theme attribute `data-theme="onyx"`). Version when this file was last checked: **0.10.0 (Dec 6 2026)**. Before prototyping or handing off, check the current version with `npm view @valiify/dashboard-ui version` and read the newest **Breaking** and **Deprecated** notes in its `CHANGELOG.md`. The authoritative list of classes is the package's `class-manifest.json` (exported as `@valiify/dashboard-ui/manifest`); if a class in this file is not in the manifest, the manifest wins. `dist/dashboard-ui.css` carries no preflight, so a standalone prototype also loads `src/reset.css`.

## Known library issues (Dec 2026)

Work around these and say so in the handoff; do not copy them into new components.

| Issue | Workaround |
| --- | --- |
| Button Display=critical shows its icons even when the icon properties are off | Hide the "Icon" children on the instance |
| Button Display=critical State=disabled renders full red, so a disabled Decline looks active in exports | Flag it in the ticket and screenshot labels; the prototype shows the correct pale disabled state |
| Toast Style=Simple exists only for Type=info | Use Type=success Style=Full with the footer hidden for a title-only success toast |
| _Menu Header is private and cannot be imported by key | Use a label with the library text style for menu group labels in Figma; in code use `.vd-dropdown-menu-header` |
| The package greys a checked checkbox's label (`.vd-checkbox`) | Do not override it on a page; raise it as a package fix if Figma shows normal text |
| Menu / Document actions passes icons through the Leading Slot (heavy black icons) | See figma-build.md section 4; do not copy its icons |
| Nav Sidebar has no item for E-Sign (or any page added since) | Place a Nav Items instance (Active=yes, the page's icon and name) absolutely over the Pinned list, as the Ledgersign frames do, and list it as a library gap |
| Icon Container 24x24 leaves the Lucide master's 2px black stroke (the audit flags it as a raw icon) | Use 20x20 or smaller |
| Checkbox Subtitle is an inline mono tag beside the label, not a second line; the label wraps letter by letter at the default width | Set the instance to HUG and its Label to WIDTH_AND_HEIGHT; for a two-line row use a page-board row (E-Sign / Packet Row) |
| Chip Type=badge names its text layer "Badge Count"; the other types use "Chip Label" | Set text by the right layer name |
| Button labels are not component properties | Set the "Label" text layer |
| Tooltip has no Subtext toggle | Hide the Subtext text and its divider layers on the instance |
| Lucide icons placed outside a container keep the 2px black master stroke | Keep them inside Icon Container or Icon Button; if a size forces a custom icon, scale the stroke to the icon size and use a grey icon token, never primary or black |
| Document Card footers misaligned across a row (fixed Dec 9 2026 in the set: the Push spacer fills, titles cap at two lines, result text truncates to one) | Reset fixed heights on older instances to hug so they pick up the fix |
| The package's collapsed Nav Sidebar draws a right-edge stroke | Remove it in every prototype and frame |

### Added since the manifest (Dec 2026)

Library components and nodes made after the key manifest. Find them by name with `search_design_system` scoped to the library key, then import by the key it returns.

| Component | Where | Use |
| --- | --- | --- |
| Menu / Assign | `2038:33853` | The header Assign menu: Unassigned, current assignee with a check, Team with roles |
| Search / Dialog | `2627:132648` | The universal search pop-up |
| Menu / Account | `2411:115468` | The user menu with the Theme rows |
| Activity / Fit Axis | near `1857:119856` | The Fit zoom axis, Span variants for hours, days, weeks, months |
| Nav Sidebar states | section `2609:122327` (Dashboard page) | Every rail state, built from Nav Sidebar |
| In-branch / Hard Pull Card | General Dashboard Update, In Branch pages | Ready, Authorized, Complete |
| In Branch - CC components | General Dashboard Update board `646:25471` | Card Offer, Card Design, Balance Transfer, Card Custom Offer, No Offer, Card Confirmation (pending approval) |
| Loan editing components | Credit Card App board `877:5678` (file `Z6uDZPyhjVefc1wkgQl6cw`) | Coverage line, Adjust Loan Offer and Adjust Card Offer panels, pledged share line (pending approval) |

## How to import

`type` tells you which call to use inside `use_figma`:

```js
// set  → a component set (has variants)
const set = await figma.importComponentSetByKeyAsync('KEY');
const inst = set.defaultVariant.createInstance();
inst.setProperties({ 'State': 'hover' }); // variant names exactly as listed
// c    → a single component
const comp = await figma.importComponentByKeyAsync('KEY');
const inst2 = comp.createInstance();
```

Text and boolean properties have a `#id` suffix on the instance (`Label#1234:5`). Read `inst.componentProperties` to get the exact keys before calling `setProperties`.

## Components (Components page)


### 01 · Foundations

| Component | type | key | Use | Properties | npm |
|---|---|---|---|---|---|
| [Divider](https://www.figma.com/design/FdcEV83HPv44bzLPAQU1hR/Valiify-Dashboard-Component-Library?node-id=880-31270) | set | `8b16ffdbbc9650a0d0031050e1e9ec8c48b79cd3` | Content separator. Sections use the hairline under the content column, not a Divider between rows. | Type: labeled|simple|metadata | .vd-divider |
| [Icon Container](https://www.figma.com/design/FdcEV83HPv44bzLPAQU1hR/Valiify-Dashboard-Component-Library?node-id=69-6944) | set | `6b9ce591b006ac152ef7f0f495f09d47fcb9fc4b` | Wraps a library icon at a standard size. Every icon goes inside this (or Icon Button), never placed raw. | Icon (swap); Size: 10x10…24x24 | .vd-icon |
| [Avatar](https://www.figma.com/design/FdcEV83HPv44bzLPAQU1hR/Valiify-Dashboard-Component-Library?node-id=79-230) | set | `09bc2f158fc583ed2956bc42873c6aed0310dcfb` | Circle for staff users, Square for applicants and owners. | Size: XL|LG|M|S|XS; Shape: Circle|Square; Disabled | .vd-avatar |
| [Badge](https://www.figma.com/design/FdcEV83HPv44bzLPAQU1hR/Valiify-Dashboard-Component-Library?node-id=153-908) | c | `91b723aa83c8f30c939be29e4bd4324f660fb5bd` | Small notification dot. Not in the package (nearest .vd-badge via Chip). Duplicate of badge, slated for clean-up: avoid in new work. |  | NOT IN PACKAGE |
| [badge](https://www.figma.com/design/FdcEV83HPv44bzLPAQU1hR/Valiify-Dashboard-Component-Library?node-id=724-18701) | set | `7eb58c444fb879a1945b224521f00886182416f5` | Numeric badge for nav counts. | Size: md|micro | .vd-nav-badge |
| [Chip](https://www.figma.com/design/FdcEV83HPv44bzLPAQU1hR/Valiify-Dashboard-Component-Library?node-id=79-275) | set | `0a4af7fb926c7244faa281d5921a0a3a0b38cc7c` | Semantic chip/dot/badge. Not a status marker: row statuses use Severity Marker. | Type: badge|chip|dot; Color: critical|neutral|primary|success|warning; BG; Size: SM|MD|XS | .vd-chip |
| [Pill](https://www.figma.com/design/FdcEV83HPv44bzLPAQU1hR/Valiify-Dashboard-Component-Library?node-id=91-505) | set | `24dfbe946c0bb7e1ea817840a77025561a9517b7` | Rounded toggle for segmented selections. | State: rest|active|hover; Dropdown | .vd-pill |
| [Tag](https://www.figma.com/design/FdcEV83HPv44bzLPAQU1hR/Valiify-Dashboard-Component-Library?node-id=79-251) | set | `04ff22d228cd0f0fc372c1f2bf3f7a77d0516af5` | Flat grey chip with a group dot. Kind=label for file tags. Dot colour per group: Channel=Info/Main, Entity=misc/Purple, Source=Secondary/Main, Status=Neutral/Main. | Kind: default|recipient|empty|label; Size; Status Dot; Count; Avatar | .vd-tag |
| [Severity Marker](https://www.figma.com/design/FdcEV83HPv44bzLPAQU1hR/Valiify-Dashboard-Component-Library?node-id=2016-43156) | set | `67459863032efcfc8d1a80c62d096d9856c043fd` | THE status marker. Critical=diamond, Review=solid dot, Info=hollow ring. Goes in the fixed status column, no words beside it. | Severity: Critical|Review|Info | .vd-severity-marker |
| [Loading Indicator](https://www.figma.com/design/FdcEV83HPv44bzLPAQU1hR/Valiify-Dashboard-Component-Library?node-id=1028-1992) | set | `ee91fb9c848b5bab4cfbb76541d490b71eca7a5f` | Spinner for Running states. | Type: Circle|Dots; Size: XS|SM|MD|LG | .vd-loading-indicator |
| [Loading Inline](https://www.figma.com/design/FdcEV83HPv44bzLPAQU1hR/Valiify-Dashboard-Component-Library?node-id=1028-2013) | set | `a22749ab8e2498c4062953d88a5376d52e238009` | Spinner plus label inline. | Indicator (swap); Label; Size | .vd-loading-inline |
| [Skeleton](https://www.figma.com/design/FdcEV83HPv44bzLPAQU1hR/Valiify-Dashboard-Component-Library?node-id=1063-24034) | set | `9ac7edb2f0b01ab904a076d6549c6f9c66c30e35` | Loading placeholders. | Shape: Line|Heading|Circle|Rectangle|Button; Size: SM|MD|LG | .vd-skeleton |
| [Progress Bar](https://www.figma.com/design/FdcEV83HPv44bzLPAQU1hR/Valiify-Dashboard-Component-Library?node-id=1032-1991) | set | `0725e7972a36c19de0ef4763daab0f7abac44c18` | Progress bar with optional legend. | Title; Value; Has Legend | .vd-progress-bar |
| [Progress Circle](https://www.figma.com/design/FdcEV83HPv44bzLPAQU1hR/Valiify-Dashboard-Component-Library?node-id=1628-17711) | set | `8e5a0fb348e630698cff0de5d33aeca2ec848e70` | Determinate circular progress. | Size: XS|SM|MD|LG; Progress: 0%…100% | .vd-progress-circle |
| [Empty State](https://www.figma.com/design/FdcEV83HPv44bzLPAQU1hR/Valiify-Dashboard-Component-Library?node-id=1937-44293) | c | `fad21e967b8403813ae9f8c341b2b5428df1eec5` | Empty states. Figma only, not in the package. | Title; Description; Show action | NOT IN PACKAGE |

### 02 · Actions & controls

| Component | type | key | Use | Properties | npm |
|---|---|---|---|---|---|
| [Button](https://www.figma.com/design/FdcEV83HPv44bzLPAQU1hR/Valiify-Dashboard-Component-Library?node-id=73-180) | set | `3b0c666545dec92fa87a07e1c90c7bd770ebba55` | All labelled buttons. Decline = outline, no icon. Blocked Approve = disabled with Count. critical = destructive confirm (Refund, Delete). | Display: primary|outline|empty|critical; Size: xs…xl; State: rest|hover|active|selected|disabled; Left/Right Icon; Count | .vd-btn |
| [Icon Button](https://www.figma.com/design/FdcEV83HPv44bzLPAQU1hR/Valiify-Dashboard-Component-Library?node-id=78-210) | set | `788f7d0bad5d443a596625982a429581ecec1d94` | Every icon-only action, including section chevrons (down closed, up open), ellipsis menus, close, jump arrow. | State: rest|hover|active|disabled; Size: xs|inline|sm|md|lg|xl | .vd-icon-button |
| [Text Button](https://www.figma.com/design/FdcEV83HPv44bzLPAQU1hR/Valiify-Dashboard-Component-Library?node-id=679-21601) | set | `d52c0faa2b11366ed78e3ad42e9ffd98c99cc4ac` | Quiet text actions (Add funds, row actions that appear on hover). | Type: cell|text|Primary; Icon; Hover; Pressed; Active | .vd-text-button |
| [Link](https://www.figma.com/design/FdcEV83HPv44bzLPAQU1hR/Valiify-Dashboard-Component-Library?node-id=880-31368) | set | `9229e5db19245f308be93ea458fefb44721fb052` | Inline links. | Style: strong|quiet|monospace|critical|inline; State | .vd-link |
| [Switch](https://www.figma.com/design/FdcEV83HPv44bzLPAQU1hR/Valiify-Dashboard-Component-Library?node-id=108-563) | set | `4f09ff39e21df963f85e011804c9cb5043c3bf57` | On/off settings. | Active; Hover; Disabled | .vd-switch |
| [Checkbox](https://www.figma.com/design/FdcEV83HPv44bzLPAQU1hR/Valiify-Dashboard-Component-Library?node-id=108-607) | set | `74a92338cf0821e19fc45eb34509fcef74e4ec76` | Multiple choice only. Never for a single choice. Never pre-ticked when choosing people. | Label; Subtitle; Icon; Active; Hover; Disabled | .vd-checkbox |
| [Checkbox container](https://www.figma.com/design/FdcEV83HPv44bzLPAQU1hR/Valiify-Dashboard-Component-Library?node-id=397-10721) | set | `bfea7e1494cf03d5bd2d41466a4ff5457e426117` | Multi-select list row. Not in the package (nearest .vd-checkbox). | Title; Data type; Hover; Active | NOT IN PACKAGE |
| [Radio](https://www.figma.com/design/FdcEV83HPv44bzLPAQU1hR/Valiify-Dashboard-Component-Library?node-id=139-1049) | set | `44298017dce9870cad660e83a981cbc870fd018a` | Single choice (finding resolutions, owner selection). | Content; Hover; Active; Disabled | .vd-radio-select |
| [Filter Segment](https://www.figma.com/design/FdcEV83HPv44bzLPAQU1hR/Valiify-Dashboard-Component-Library?node-id=678-21020) | set | `41e793aea545db10d066ac83548a23345aed29cd` | Segment control. Use when a choice changes the meaning of a form (new document vs answering a request). | First|Middle|Last; Selected; Hover; Size: md|sm; Icon; Text | .vd-filter-segment |
| [Selectable row](https://www.figma.com/design/FdcEV83HPv44bzLPAQU1hR/Valiify-Dashboard-Component-Library?node-id=397-10661) | set | `4c80fa0359e8060d119ef74e70f36c4247f393e5` | Selectable list row. Not in the package. | Subtitle; Hover; Selected | NOT IN PACKAGE |
| [Cell](https://www.figma.com/design/FdcEV83HPv44bzLPAQU1hR/Valiify-Dashboard-Component-Library?node-id=693-22377) | set | `edd5f04ebc8724a1105ac91bd4a7e6d62de65f23` | Table cell for list tables (Application List). Figma board component, not in the package. | Type: content|metric|action|avatar|button|checkbox|product|status|tags|title; Size: lg|md|sm|micro | NOT IN PACKAGE |

### 03 · Inputs & forms

| Component | type | key | Use | Properties | npm |
|---|---|---|---|---|---|
| [Input Field](https://www.figma.com/design/FdcEV83HPv44bzLPAQU1hR/Valiify-Dashboard-Component-Library?node-id=854-24665) | set | `dd10dfbcdc59bc4887c6d6980ecd41bcaef9669c` | Single-line text. 1px border. Never invent field components. | Size: xs…xl; State; Filled; Error; Label; Help; Left/Right Icon; BG: White|Neutral | .vd-input-field |
| [Text Area](https://www.figma.com/design/FdcEV83HPv44bzLPAQU1hR/Valiify-Dashboard-Component-Library?node-id=854-24876) | set | `a705c67e5de92621cbd449416fb86d92de2551fe` | Multi-line text (reasons, notes). | Size; State; Filled; Error; Label; Help; BG | .vd-textarea-field |
| [Search Field](https://www.figma.com/design/FdcEV83HPv44bzLPAQU1hR/Valiify-Dashboard-Component-Library?node-id=854-24901) | set | `1ca065b82f561ec2a9520b199df21ee51d816994` | Search input. | Size; State; Filled; Error; Label; BG | .vd-input-field.vd-input-search |
| [Dropdown Field](https://www.figma.com/design/FdcEV83HPv44bzLPAQU1hR/Valiify-Dashboard-Component-Library?node-id=854-24966) | set | `d166a778393310238dbed29f715e0192a6d831a1` | Select field. | Size; State; Filled; Error; Label; Avatar; Left Icon; BG | .vd-dropdown-field |
| [Recipient Input](https://www.figma.com/design/FdcEV83HPv44bzLPAQU1hR/Valiify-Dashboard-Component-Library?node-id=1290-4812) | set | `fad0a6f0467a0c367e75fbbb988c14bf574bdf90` | Email recipients entry. | Size: lg|xl; State; Error; Filled; Helper | .vd-recipient-input |
| [Comment Composer](https://www.figma.com/design/FdcEV83HPv44bzLPAQU1hR/Valiify-Dashboard-Component-Library?node-id=1289-3690) | set | `0bd907c40151e656524da9c460a2afd6035cae66` | Comment entry in the panel. | Rows: 1|3|5; State; Error; Tags; Mention; Attach | .vd-composer |
| [Sensitive Data](https://www.figma.com/design/FdcEV83HPv44bzLPAQU1hR/Valiify-Dashboard-Component-Library?node-id=296-5303) | set | `2ab377b3aa058e8d7b94ef557a4a8ebbb712aa76` | Masked value with reveal. | Obscured/Unobscured data; Checked | .vd-sensitive-data |
| [Section Edit / Business](https://www.figma.com/design/FdcEV83HPv44bzLPAQU1hR/Valiify-Dashboard-Component-Library?node-id=2038-34369) | c | `a220323f784e7c9fc7eb1ae02d30a35b3c772a2c` | A record section in edit mode: applicant field types, required reason, note, Cancel, Save changes. The pattern for whole-section editing. |  | .vd-section-edit |

### 04 · Navigation

| Component | type | key | Use | Properties | npm |
|---|---|---|---|---|---|
| [Resize Handle](https://www.figma.com/design/FdcEV83HPv44bzLPAQU1hR/Valiify-Dashboard-Component-Library?node-id=2053-96322) | set | `6e047a6f150311de14b4b2e35d8720f8f3701fbc` | Seam between nav or panel and page. | State: Rest|Hover|Dragging; Readout | .vd-resize-handle |
| [Navigation](https://www.figma.com/design/FdcEV83HPv44bzLPAQU1hR/Valiify-Dashboard-Component-Library?node-id=994-31364) | set | `56437e64e3216f07ed6b0de9c638cd20919a1e20` | Container for a row of Tabs. Older component, slated for clean-up; prefer composing Tabs directly in the shell. | Property 1: Segment|Tab|chip | .vd-tabs |
| [Nav Sidebar](https://www.figma.com/design/FdcEV83HPv44bzLPAQU1hR/Valiify-Dashboard-Component-Library?node-id=2045-39747) | set | `b0324f67664f27d3e6d4a6f0782d024754d7c65a` | THE only left navigation (the old Nav Rail set 728:20677 was deleted Dec 3 2026). Expanded 200 to 360 (240 default, resized with Resize Handle), Rail 60, Peek over a scrim. Hidden = not rendered. Mode=Configuration is the Configuration rail with Back to Valiify. Current page item is primary. | State: Expanded|Rail|Peek; Mode: Main|Configuration | .vd-nav-rail (.vd-nav-rail-sidebar is a deprecated no-op from 0.9.0; aria-current="page" for the current item) |
| [Small nav](https://www.figma.com/design/FdcEV83HPv44bzLPAQU1hR/Valiify-Dashboard-Component-Library?node-id=1588-97836) | set | `6e87a3857bef3d5b7aa8ac120c9811a21620fe4a` | Older nav. Not in the package, slated for clean-up. Do not use. |  | NOT IN PACKAGE |
| [Nav Title](https://www.figma.com/design/FdcEV83HPv44bzLPAQU1hR/Valiify-Dashboard-Component-Library?node-id=727-18963) | set | `3e57fb9292f54119257cb4929d161d5cab84c7fd` | Nav group title. | Hover; Expanded | .vd-nav-title |
| [Nav Items](https://www.figma.com/design/FdcEV83HPv44bzLPAQU1hR/Valiify-Dashboard-Component-Library?node-id=723-18649) | set | `ab4d7cfc783f75a6b0e789dbe3b787b0d610c1b6` | One nav item. | Active; Hover; Pressed; Expanded; Count; Badge; Status | .vd-nav-item |
| [Nav Group Container](https://www.figma.com/design/FdcEV83HPv44bzLPAQU1hR/Valiify-Dashboard-Component-Library?node-id=726-18779) | set | `5c1c95ca3e1fea0d8d2b11727ec540e0172b75d4` | Collapsible nav group. | Hover; Collapsed; Expanded | .vd-nav-group |
| [Nav Section Header](https://www.figma.com/design/FdcEV83HPv44bzLPAQU1hR/Valiify-Dashboard-Component-Library?node-id=2042-36234) | c | `0fb730ea910b7e934cba36b3ce3affdffcdd09be` | Nav group label (Pinned, Browse, Continue). |  | .vd-nav-section-header |
| [Nav / New Split](https://www.figma.com/design/FdcEV83HPv44bzLPAQU1hR/Valiify-Dashboard-Component-Library?node-id=1663-43012) | c | `c578af3ad5244bd801eba697fc961e22e1c800d8` | Split button at the top of the rail. |  | .vd-nav-split |
| [Nav / Jump To](https://www.figma.com/design/FdcEV83HPv44bzLPAQU1hR/Valiify-Dashboard-Component-Library?node-id=1663-43022) | c | `1170b34957c9ea6ae566f6842465e97aef7a854e` | Filter row in the rail. |  | .vd-nav-jump |
| [Nav / Session Row](https://www.figma.com/design/FdcEV83HPv44bzLPAQU1hR/Valiify-Dashboard-Component-Library?node-id=1663-43038) | c | `44d9648cb66b3d1318522e8c1b4f91855d748805` | One session in Continue. |  | .vd-nav-session |
| [Nav / Session Tile (collapsed)](https://www.figma.com/design/FdcEV83HPv44bzLPAQU1hR/Valiify-Dashboard-Component-Library?node-id=1663-43061) | c | `f0e1a3c2fb7c70d51457d49d6ddcd2ebb1b8fc05` | Rail version of Session Row. |  | .vd-nav-session-collapsed |
| [Nav / User Row](https://www.figma.com/design/FdcEV83HPv44bzLPAQU1hR/Valiify-Dashboard-Component-Library?node-id=1663-43051) | c | `303f59361faf439d55cafff13b1e20cd243c0963` | Account row at the bottom of the rail. |  | .vd-nav-user |
| [Nav / Keycap](https://www.figma.com/design/FdcEV83HPv44bzLPAQU1hR/Valiify-Dashboard-Component-Library?node-id=1663-43064) | c | `4e84836feaad47c27201f69f3c03526146008840` | Keyboard hint. Only inside Jump To and menus; never as page chrome. |  | .vd-keycap |
| [Tabs](https://www.figma.com/design/FdcEV83HPv44bzLPAQU1hR/Valiify-Dashboard-Component-Library?node-id=108-653) | set | `9810caeee37cab221a3272757ecd2415e74c75d3` | Page tab row uses Type=chip. Never underline tabs in the page header. | Type: chip|underline|segment; Size: lg|sm; Active; Hover; Badge; Subtitle | .vd-tab |
| [Page Breadcrumbs](https://www.figma.com/design/FdcEV83HPv44bzLPAQU1hR/Valiify-Dashboard-Component-Library?node-id=2042-35242) | c | `3c1f313c528cf7954006909d82e2b7bc98b2fc45` | THE page header start: sidebar toggle, back, breadcrumbs. Not in the package yet (nearest .vd-breadcrumbs). |  | NOT IN PACKAGE |
| [Breadcrumbs](https://www.figma.com/design/FdcEV83HPv44bzLPAQU1hR/Valiify-Dashboard-Component-Library?node-id=880-31218) | set | `9775b2b54a57e45b73c02cf022aec5e21a0cdb33` | Breadcrumb path. | Separator: chevron|slash | .vd-breadcrumbs |
| [Breadcrumb Item](https://www.figma.com/design/FdcEV83HPv44bzLPAQU1hR/Valiify-Dashboard-Component-Library?node-id=1046-22649) | set | `c45d6a484e740bc1d8d2d604359f1d8082f8d932` | Part of Breadcrumbs. | Label; State; isCurrent | .vd-breadcrumb |
| [Breadcrumb Separator](https://www.figma.com/design/FdcEV83HPv44bzLPAQU1hR/Valiify-Dashboard-Component-Library?node-id=1046-22654) | set | `0954e610533cf940bbf6af63e07cb9844ddbc0cd` | Part of Breadcrumbs. | Type: chevron|slash | .vd-breadcrumb-separator |
| [Pagination](https://www.figma.com/design/FdcEV83HPv44bzLPAQU1hR/Valiify-Dashboard-Component-Library?node-id=880-31248) | set | `ec040d0f4d1c1663bb7cfae4dd2f1905985161a3` | Pagination for lists. | Type: numbered|simple | .vd-pagination |
| [Pagination Item](https://www.figma.com/design/FdcEV83HPv44bzLPAQU1hR/Valiify-Dashboard-Component-Library?node-id=894-1495) | set | `21ab392d4b0d826feaf86e5f643fc39213baaba9` | Part of Pagination. | State | .vd-pagination-item |
| [Stepper](https://www.figma.com/design/FdcEV83HPv44bzLPAQU1hR/Valiify-Dashboard-Component-Library?node-id=1032-2013) | c | `c1c63d979ee8f0673372349193af99f4647825c5` | Step progress. | Stepper Title | .vd-stepper |
| [Step](https://www.figma.com/design/FdcEV83HPv44bzLPAQU1hR/Valiify-Dashboard-Component-Library?node-id=1032-2012) | set | `acce1efadaa21325e8835860331045b68852f078` | Part of Stepper. | State: Completed|Active|Upcoming | .vd-step |
| [Section Marker](https://www.figma.com/design/FdcEV83HPv44bzLPAQU1hR/Valiify-Dashboard-Component-Library?node-id=141-1071) | set | `51a7bb2feaaf814100fdae6122ad634002ce96f1` | Verification marker used inside KYC check cards. | Status: approve|na|mismatch|unverified|warning|failed | .vd-section-marker |

### 05 · Menus & overlays

| Component | type | key | Use | Properties | npm |
|---|---|---|---|---|---|
| [Dropdown Menu](https://www.figma.com/design/FdcEV83HPv44bzLPAQU1hR/Valiify-Dashboard-Component-Library?node-id=139-798) | c | `92c75f24ab6640c8e2bed63f9f0cff81df67ff35` | Menu panel. Fill with Menu Item rows. | Search; Header; Footer | .vd-dropdown-menu |
| [Menu Item](https://www.figma.com/design/FdcEV83HPv44bzLPAQU1hR/Valiify-Dashboard-Component-Library?node-id=1304-35667) | set | `3b13aebcfdd800198af217a53edcf4c088f9ef41` | Every menu row. Second-level menus start with a back row (Trailing/Leading Chevron left). | State; Size: sm|md|lg; Tone: default|critical; Leading/Trailing (swap); Subtitle; Meta | .vd-menu-item |
| [_Menu Leading](https://www.figma.com/design/FdcEV83HPv44bzLPAQU1hR/Valiify-Dashboard-Component-Library?node-id=1304-4764) | set | `1031189a528923f3073f904d4cb29bb494097163` | Slot for Menu Item. | Kind: Icon|Tile|Avatar|Checkbox; Size | .vd-menu-item-icon |
| [_Menu Trailing](https://www.figma.com/design/FdcEV83HPv44bzLPAQU1hR/Valiify-Dashboard-Component-Library?node-id=1304-4844) | set | `15e95834bd3d8691250c53bc1cb0137be66009e8` | Slot for Menu Item. | Kind: Right Text|Check|Chevron right|Chevron left|Shortcut|Action|Switch; Size | .vd-menu-item-check |
| [_Menu Header](https://www.figma.com/design/FdcEV83HPv44bzLPAQU1hR/Valiify-Dashboard-Component-Library?node-id=1306-34968) | c | `d1a2f61ba94907a26563309965826c079e8036cd` | Menu group label. | Label | .vd-dropdown-menu-header |
| [_Menu Divider](https://www.figma.com/design/FdcEV83HPv44bzLPAQU1hR/Valiify-Dashboard-Component-Library?node-id=1306-34966) | c | `2f8a53f0d0b70f4f6fbfc13a2292b747bfb9fb3c` | Menu divider. |  | .vd-dropdown-menu-divider |
| [Menu / Application actions](https://www.figma.com/design/FdcEV83HPv44bzLPAQU1hR/Valiify-Dashboard-Component-Library?node-id=2038-33106) | set | `1218fc3f4be235021af55ad3c34cb963b4d987fb` | Header ellipsis menu (recipe of Dropdown Menu + Menu Item). | State: Default|Run KYC open | NOT IN PACKAGE (recipe) |
| [Menu / Run KYC](https://www.figma.com/design/FdcEV83HPv44bzLPAQU1hR/Valiify-Dashboard-Component-Library?node-id=2038-34112) | c | `e486b612fcbff1691ae1bb9490164cb7ad025d05` | Run KYC submenu (recipe). |  | NOT IN PACKAGE (recipe) |
| [Menu / Assign](https://www.figma.com/design/FdcEV83HPv44bzLPAQU1hR/Valiify-Dashboard-Component-Library?node-id=2038-33853) | set | `8d9598ded3b914537c68ff2d9e897024fb5cb3d5` | Assignee picker with search (recipe). | State: Default|Filtered | NOT IN PACKAGE (recipe) |
| [Menu / Account](https://www.figma.com/design/FdcEV83HPv44bzLPAQU1hR/Valiify-Dashboard-Component-Library?node-id=2038-34225) | c | `5ecb58a254276f5e76b1a4d572b4a51dfbec4381` | Account menu (recipe). |  | NOT IN PACKAGE (recipe) |
| [Tooltip](https://www.figma.com/design/FdcEV83HPv44bzLPAQU1hR/Valiify-Dashboard-Component-Library?node-id=880-31125) | c | `429fa5a483ae48ad35e436aeea4778a083764c55` | Dark tooltip (dark in Onyx too). | Title; Content; Subtext | .vd-tooltip |
| [Toast](https://www.figma.com/design/FdcEV83HPv44bzLPAQU1hR/Valiify-Dashboard-Component-Library?node-id=880-31121) | set | `71db4267721b393f05907ea82aec073cb2554ddf` | All toasts. Bottom right, ~6 s, pause on hover, Undo when reversible. | Type: success|error|info; Style: Full|Simple | .vd-toast |
| [Alert](https://www.figma.com/design/FdcEV83HPv44bzLPAQU1hR/Valiify-Dashboard-Component-Library?node-id=880-31080) | set | `ed95cde7aab3671901769997664e118add4ce1f6` | Banner. Rarely right on review pages: the methodology rejects inline alerts next to markers. | Type: critical|warning|success|info|neutral; Title; Content; Dismiss; Action Button | .vd-alert |
| [Modal](https://www.figma.com/design/FdcEV83HPv44bzLPAQU1hR/Valiify-Dashboard-Component-Library?node-id=908-1580) | set | `08d3fcee25e8b3e4b37b2a4f1b91c77148efcf07` | EVERY dialog starts from this. Say who, where and what happens; main button names the result. Lay it out by the methodology's Dialog layout: the package's title size, padding, gaps and lg buttons are a known gap. | Action: destructive|positive|neutral; Leading Icon; Context window | .vd-modal |
| [Overlay Scrim](https://www.figma.com/design/FdcEV83HPv44bzLPAQU1hR/Valiify-Dashboard-Component-Library?node-id=2038-33062) | c | `e9e901dfb454afd03c4d36a8fce9c4aa710fbd94` | Backdrop behind a modal or peeking nav. |  | .vd-overlay-scrim |
| [Scrollbar](https://www.figma.com/design/FdcEV83HPv44bzLPAQU1hR/Valiify-Dashboard-Component-Library?node-id=2038-33066) | c | `d736a9f7518b033bdb5fe146911fe6b886caea96` | Subtle overlay scrollbar. |  | .vd-scrollbar |

### 06 · Record & data display

| Component | type | key | Use | Properties | npm |
|---|---|---|---|---|---|
| [Card](https://www.figma.com/design/FdcEV83HPv44bzLPAQU1hR/Valiify-Dashboard-Component-Library?node-id=880-31190) | c | `b3ac212317e184cd9415140864df08cb5219ba99` | Generic card. Figma only, not the package's .vd-card. Prefer page-specific cards (Document Card) or rows. |  | NOT IN PACKAGE |
| [Summary](https://www.figma.com/design/FdcEV83HPv44bzLPAQU1hR/Valiify-Dashboard-Component-Library?node-id=1606-98568) | set | `0a48e7acf3086730a9ee6854087d1ec57744eba0` | Summary rail panel. |  | .vd-summary-panel |
| [Summary Preview](https://www.figma.com/design/FdcEV83HPv44bzLPAQU1hR/Valiify-Dashboard-Component-Library?node-id=548-22173) | set | `e87f75897d828974ad3a7ac0a2c1870f13cd6293` | Compact preview card. | Pill Selector; Comment Preview; Subtitle; Icon Label | .vd-summary-preview |
| [Summary Assignee Row](https://www.figma.com/design/FdcEV83HPv44bzLPAQU1hR/Valiify-Dashboard-Component-Library?node-id=1774-53470) | set | `55d8b570f9551196f958c9a86801cc569972502d` | Assignee row in the summary rail. | State: rest|hover|open | .vd-summary-panel-row-button |
| [Data Row](https://www.figma.com/design/FdcEV83HPv44bzLPAQU1hR/Valiify-Dashboard-Component-Library?node-id=165-678) | set | `8346e40904b3ec30b2a0afc6632508f514886e8c` | THE label/value row in record sections. Linked = 2px left stroke, no fill. Previous = old value struck through. | Data Field; Data; Hover; Linked; Previous + Previous value; Icon; Comment; Help | .vd-data-row |
| [Content Row](https://www.figma.com/design/FdcEV83HPv44bzLPAQU1hR/Valiify-Dashboard-Component-Library?node-id=168-845) | set | `e6bac3852e5680a3391a4743508ce11614905499` | THE section summary line that expands in place. | Expanded; Hover; Pill Selector; Comment Preview | .vd-content-row |
| [Field Verification](https://www.figma.com/design/FdcEV83HPv44bzLPAQU1hR/Valiify-Dashboard-Component-Library?node-id=142-350) | set | `3ad4bbdeac8dc3311a7832fbd9d420d2fe95fde9` | Field-level verification indicator. | State (13); Display: Inline|Compact; Interaction; Action | .vd-field-verification |
| [Scoring details](https://www.figma.com/design/FdcEV83HPv44bzLPAQU1hR/Valiify-Dashboard-Component-Library?node-id=1627-102932) | set | `0d856e601c6257796dafdca41818da19720a4e7f` | Scoring breakdown. | Expanded | .vd-scoring-details |
| [Snapshot Metric](https://www.figma.com/design/FdcEV83HPv44bzLPAQU1hR/Valiify-Dashboard-Component-Library?node-id=2042-34359) | set | `c6f3a4a84a0f61b26d13d492427203aa8e718403` | One Snapshot figure. | Type: Value + detail|Value + download|Count + dots|Count + unit | .vd-snapshot-metric |
| [Entity Header](https://www.figma.com/design/FdcEV83HPv44bzLPAQU1hR/Valiify-Dashboard-Component-Library?node-id=2042-35637) | c | `480a5d9c3d07b5a6c54e4f5f9d3ce7758d3c5c82` | Business identity block. |  | .vd-entity-header |
| [Ownership Summary](https://www.figma.com/design/FdcEV83HPv44bzLPAQU1hR/Valiify-Dashboard-Component-Library?node-id=2045-35230) | c | `a493265367a63e0ecbc779605f49c5dba1ed84c7` | Ownership line. |  | .vd-ownership-summary |
| [Ownership Bar](https://www.figma.com/design/FdcEV83HPv44bzLPAQU1hR/Valiify-Dashboard-Component-Library?node-id=2042-36155) | c | `2e9b4798d9bce770a68590503153a664f2e76656` | Declared vs unaccounted bar. |  | .vd-progress-bar.vd-ownership |
| [Ownership Breakdown](https://www.figma.com/design/FdcEV83HPv44bzLPAQU1hR/Valiify-Dashboard-Component-Library?node-id=2045-35359) | c | `7adfe2831fac728e1783994783adba19d486520b` | Legend container. |  | .vd-progress-bar-legend-item |
| [Ownership Unaccounted](https://www.figma.com/design/FdcEV83HPv44bzLPAQU1hR/Valiify-Dashboard-Component-Library?node-id=2045-35715) | c | `c85b87c1f4fdc339b2399396bbbce8aee710e632` | Legend item. |  | .vd-progress-bar-legend-swatch-neutral |
| [Owner Table Header](https://www.figma.com/design/FdcEV83HPv44bzLPAQU1hR/Valiify-Dashboard-Component-Library?node-id=2042-35106) | c | `4f43719b6f2d29d58746d370c216291c2ea60b9d` | Owners table column labels: Owner, Identity, Application, Documents. |  | .vd-owner-table-header |

### 07 · Findings & review

| Component | type | key | Use | Properties | npm |
|---|---|---|---|---|---|
| [Findings Panel](https://www.figma.com/design/FdcEV83HPv44bzLPAQU1hR/Valiify-Dashboard-Component-Library?node-id=1839-60150) | set | `85a8a53b43092a5847449373b50bdab9fdf5e3c2` | THE right panel. Use an instance and pick the state; never rebuild it. Composition, not in the package. | State (17): Default, Finding open, After acting, Group open, Signed off, All clear, Collapsed, Comments… | NOT IN PACKAGE (composition) |
| [Panel Status](https://www.figma.com/design/FdcEV83HPv44bzLPAQU1hR/Valiify-Dashboard-Component-Library?node-id=2038-39256) | c | `e3e308feb73a852ff951a39d961fd9138793daa9` | Status line at the top of the panel. | Status | .vd-panel-status |
| [Panel Section Header](https://www.figma.com/design/FdcEV83HPv44bzLPAQU1hR/Valiify-Dashboard-Component-Library?node-id=2038-38947) | c | `d5518fe5a7d42ce3e2476c677f0bb349bbab8382` | Findings / Checklist / Resolved headers. | Title; Count; Chevron | .vd-panel-section-header |
| [Panel Strip Button](https://www.figma.com/design/FdcEV83HPv44bzLPAQU1hR/Valiify-Dashboard-Component-Library?node-id=2038-39320) | c | `5694e830529d4caacfad00da643887512d84c087` | Collapsed panel strip button. |  | .vd-panel-strip-button |
| [Finding Row](https://www.figma.com/design/FdcEV83HPv44bzLPAQU1hR/Valiify-Dashboard-Component-Library?node-id=2038-36911) | c | `04f22ba7356217cbc62c4d8f1698aca31260ba3c` | Closed finding: severity marker + title that says exactly what is wrong. No chevron. | Label | .vd-finding-row |
| [Finding Card](https://www.figma.com/design/FdcEV83HPv44bzLPAQU1hR/Valiify-Dashboard-Component-Library?node-id=2038-37176) | set | `d0bfe800549e81c4e3147bbe84b7dc225594e38e` | Open finding with Request/Waive radios. | State: Choosing|Requesting|Requested | .vd-finding-card |
| [Finding Option](https://www.figma.com/design/FdcEV83HPv44bzLPAQU1hR/Valiify-Dashboard-Component-Library?node-id=2038-36876) | set | `0bcbd459e91012d13c00899caeeb2513f9e23590` | Request / Waive choice. | Label; Selected | .vd-finding-option |
| [Severity Count](https://www.figma.com/design/FdcEV83HPv44bzLPAQU1hR/Valiify-Dashboard-Component-Library?node-id=2016-43181) | set | `cf75a02f1693bf8f1070f6ae7a806aa2cf551262` | Marker plus number on section lines. No words. | Severity: Critical|Review|Neutral; Count; State | .vd-severity-count |
| [Resolved Row](https://www.figma.com/design/FdcEV83HPv44bzLPAQU1hR/Valiify-Dashboard-Component-Library?node-id=2038-35880) | c | `1011a438ff8612575bc79500dd317b2460b315c6` | Resolved finding. | Title; Outcome | .vd-resolved-row |
| [Checklist](https://www.figma.com/design/FdcEV83HPv44bzLPAQU1hR/Valiify-Dashboard-Component-Library?node-id=1608-100311) | set | `aacc099aadc329fbf356b15139809853e46bcf20` | Old checklist. Not shipped by decision: use Checklist Group + Checklist Task. |  | NOT IN PACKAGE (do not use) |
| [Checklist Item](https://www.figma.com/design/FdcEV83HPv44bzLPAQU1hR/Valiify-Dashboard-Component-Library?node-id=1630-103872) | set | `33156b3744f1837638d588d633f9992fa2aa714b` | Old item. Not shipped by decision: use Checklist Task. |  | NOT IN PACKAGE (do not use) |
| [Checklist Group](https://www.figma.com/design/FdcEV83HPv44bzLPAQU1hR/Valiify-Dashboard-Component-Library?node-id=1848-59498) | set | `2811da71e688c7795eb6a4ae123d55b6c618dcd4` | Checklist group (looks like a finding row, no chevron). | State: Closed|Open|Item skipped|Ready to sign off|Signed off | .vd-checklist-group |
| [Checklist Task](https://www.figma.com/design/FdcEV83HPv44bzLPAQU1hR/Valiify-Dashboard-Component-Library?node-id=1848-59085) | set | `235aad7b29a26e5932698cfb91516166e71e3833` | One checklist item. | State: Unchecked|Unchecked hover|Checked|Held|Skipped | .vd-checklist-task |
| [Comment / Item](https://www.figma.com/design/FdcEV83HPv44bzLPAQU1hR/Valiify-Dashboard-Component-Library?node-id=2038-34772) | c | `52f5335238b91edf4dbcb17a0ce1f4d204e055e1` | One comment. | Author; Time; Body; Show tag | .vd-comment-item |
| [Comment / Date divider](https://www.figma.com/design/FdcEV83HPv44bzLPAQU1hR/Valiify-Dashboard-Component-Library?node-id=2038-34763) | c | `1d5d3387e67e2ad72f944cac8115ef696ae76660` | Day separator in comments. | Date | .vd-comment-date |

### 08 · Funding

| Component | type | key | Use | Properties | npm |
|---|---|---|---|---|---|
| [Funding Total](https://www.figma.com/design/FdcEV83HPv44bzLPAQU1hR/Valiify-Dashboard-Component-Library?node-id=2038-32814) | c | `929bf7192ae09b4b52166726eb2d1e60efb17947` | Funding section header. | Amount | .vd-funding-total |
| [Funding Transaction](https://www.figma.com/design/FdcEV83HPv44bzLPAQU1hR/Valiify-Dashboard-Component-Library?node-id=2016-48814) | set | `1b0463dcfbb4dbb40280bf7b7a9696670c6a798d` | One funding transaction; Refund on hover. | State: Pending|Funded|Refunded|Failed; Hover; Amount; Method; Meta | .vd-funding-transaction |
| [Funding Status](https://www.figma.com/design/FdcEV83HPv44bzLPAQU1hR/Valiify-Dashboard-Component-Library?node-id=2016-43198) | set | `740a5f70199e1c43085ea6bb85add53f0d56a9f6` | Funding marker. Flagged as possibly unused in the open questions. | Status: Pending|Funded|Refunded|Failed | .vd-funding-status |
| [Add Funds Form](https://www.figma.com/design/FdcEV83HPv44bzLPAQU1hR/Valiify-Dashboard-Component-Library?node-id=2038-32986) | c | `972618047029f84d1861280f3180515e2f61a79d` | Inline add-funds form. |  | .vd-add-funds-form |
| [Inline Confirm](https://www.figma.com/design/FdcEV83HPv44bzLPAQU1hR/Valiify-Dashboard-Component-Library?node-id=2038-32951) | c | `7bae009743285fef9ddd877e670cf5b552097e3f` | Inline confirmation bar under a row (e.g. Refund). Use instead of a dialog when the action is confirmed in place. |  | .vd-inline-confirm |

### 99 · Reference & explorations

| Component | type | key | Use | Properties | npm |
|---|---|---|---|---|---|
| [Cursor](https://www.figma.com/design/FdcEV83HPv44bzLPAQU1hR/Valiify-Dashboard-Component-Library?node-id=1033-34134) | set | `337a404bd66ffa24640c90cdf29fcc0e29f1a3e6` | Concept only. Do not use. |  | NOT IN PACKAGE (do not use) |

## Page-board components (Dashboard page)

Approved one-offs that live on each page's Components board, not in the npm package. Reuse them for work on that page, and use them as the pattern when a new page needs something similar (for example a people table reuses KYC / Owner Row; a confirmation reuses the Documents confirm dialogs' wording rules).

- Board: [Documents Components](https://www.figma.com/design/FdcEV83HPv44bzLPAQU1hR/Valiify-Dashboard-Component-Library?node-id=1922-12564)
- Board: [Rules Components](https://www.figma.com/design/FdcEV83HPv44bzLPAQU1hR/Valiify-Dashboard-Component-Library?node-id=1920-43105)
- Board: [KYC Components](https://www.figma.com/design/FdcEV83HPv44bzLPAQU1hR/Valiify-Dashboard-Component-Library?node-id=1925-12994)
- Board: [Activity Components](https://www.figma.com/design/FdcEV83HPv44bzLPAQU1hR/Valiify-Dashboard-Component-Library?node-id=1917-12011)

### Documents

| Component | type | key | Use | Properties |
|---|---|---|---|---|
| [Document Card](https://www.figma.com/design/FdcEV83HPv44bzLPAQU1hR/Valiify-Dashboard-Component-Library?node-id=1922-12822) | set | `146bc08edca107c2ee55e87b34e31c7b29108fa7` | The card for every document, including signing progress (segmented, count, who is waiting) and pulled reports. | Kind: Received|ID|Missing|Signing|Report|Report pulling|Report failed|Archived; Signed count; Waiting; Result marker (swap) |
| [Menu / Document actions](https://www.figma.com/design/FdcEV83HPv44bzLPAQU1hR/Valiify-Dashboard-Component-Library?node-id=2139-70280) | c | `641bf40e7d2950473d12d0351f9006530af92f7e` | Card ellipsis menu. Archive moves it to Archived. |  |
| [Menu / Move to section](https://www.figma.com/design/FdcEV83HPv44bzLPAQU1hR/Valiify-Dashboard-Component-Library?node-id=2161-56909) | c | `0c22f7e178342380b24c0aadaa4e9c78f1f5e87d` | Second-level card menu, starts with a back row. |  |
| [Documents / Confirm Re-pull](https://www.figma.com/design/FdcEV83HPv44bzLPAQU1hR/Valiify-Dashboard-Component-Library?node-id=2159-56405) | set | `f0648803b9c8e63987a8579746f6e2fdc6568fbe` | Re-pull confirmation: who it runs for, nobody ticked to start. | Subjects: One|Several; Ticked: None|Some |
| [Documents / Confirm Remind](https://www.figma.com/design/FdcEV83HPv44bzLPAQU1hR/Valiify-Dashboard-Component-Library?node-id=2159-56527) | set | `e65c0b4bcfb7ea403e09a2e5d48e2068777f9495` | Reminder confirmation: shows the email address; one recipient has no checkbox. | Recipients: One|Several |
| [Documents / Add Document Dialog](https://www.figma.com/design/FdcEV83HPv44bzLPAQU1hR/Valiify-Dashboard-Component-Library?node-id=2161-56852) | set | `be60aaa97f67fb55f922533e59a12c5a0f5f92dc` | One dialog for Upload and Request with tabs; segment for new vs answering a request. | View: Request|Upload; Files: None|Chosen; Mode: New|Answers request|Other |
| [Documents / Preview Drawer](https://www.figma.com/design/FdcEV83HPv44bzLPAQU1hR/Valiify-Dashboard-Component-Library?node-id=2162-56712) | set | `68e0666978e406a79a88f47bd5d37e5adf80ba32` | Preview with date and time added or pulled. | Kind: Uploaded|Report |
| [Menu / Sidebar](https://www.figma.com/design/FdcEV83HPv44bzLPAQU1hR/Valiify-Dashboard-Component-Library?node-id=2215-84830) | c | `8addd6c6301dfcc5d194f7837eb6d87dd24837dd` | Sidebar toggle menu: expanded, icons, hidden. |  |

### Rules

| Component | type | key | Use | Properties |
|---|---|---|---|---|
| [Rules / Rule Row](https://www.figma.com/design/FdcEV83HPv44bzLPAQU1hR/Valiify-Dashboard-Component-Library?node-id=2168-71831) | set | `95df081ab4d63937ab5d4ced569117a4833c9a8c` | A rule line that says exactly what was flagged; Override on hover. | Result: Failed|Review|No data|Overridden|Passed|Running|Queued; State: Rest|Hover|Open; Linked finding |
| [Rules / Party Row](https://www.figma.com/design/FdcEV83HPv44bzLPAQU1hR/Valiify-Dashboard-Component-Library?node-id=2168-72019) | set | `060c6d15087fe55c8b6e26331a71ca44b27cee54` | Party table row (same pattern as KYC owner row). | State: Header|Default|Selected|Hover |
| [Rules / Rule Detail](https://www.figma.com/design/FdcEV83HPv44bzLPAQU1hR/Valiify-Dashboard-Component-Library?node-id=2168-73050) | set | `d07aae00208fdc596e26a0c72372d16ed4eb3500` | Expected against Found rows under an open rule. | Kind: Flagged|Overridden|Passed|Flagged without finding |
| [Rules / Run Progress](https://www.figma.com/design/FdcEV83HPv44bzLPAQU1hR/Valiify-Dashboard-Component-Library?node-id=2168-73051) | c | `613bacf00c3b631a8aefb2592ec5c6986b8724ae` | Re-run progress in the filter row. | Label |
| [Rules / Confirm Dialog](https://www.figma.com/design/FdcEV83HPv44bzLPAQU1hR/Valiify-Dashboard-Component-Library?node-id=2168-73390) | set | `f7ced54ebc6d8a9ccb52c69f77c3d8986f0066dd` | Override (reason required), remove override, re-run. | Action: Override|Remove override|Re-run; Reason: Empty|Entered |
| [Rule Row (replaced by Rules / Rule Row)](https://www.figma.com/design/FdcEV83HPv44bzLPAQU1hR/Valiify-Dashboard-Component-Library?node-id=1920-43306) | set | `61ad36bcf0ed2962598848e0444edd65beea3eaf` | Replaced. Do not use. |  |

### KYC

| Component | type | key | Use | Properties |
|---|---|---|---|---|
| [KYC / Owner Row](https://www.figma.com/design/FdcEV83HPv44bzLPAQU1hR/Valiify-Dashboard-Component-Library?node-id=1925-13119) | set | `a317fc81514dfc504932670671c0ea7a89568ad2` | Owners table row spanning the gutter. Reuse for any people/party table. | State: Header|Default|Selected|Hover |
| [KYC / Owner Line](https://www.figma.com/design/FdcEV83HPv44bzLPAQU1hR/Valiify-Dashboard-Component-Library?node-id=2130-35592) | c | `8086922343482d0bce2eca6bcd58744e18e115fa` | Selected owner line with 1 of 3, previous/next, Re-run KYC. |  |
| [KYC / Check Card](https://www.figma.com/design/FdcEV83HPv44bzLPAQU1hR/Valiify-Dashboard-Component-Library?node-id=1925-13272) | c | `411652c23832b7016c6cb7b57ded36944ef0b25f` | Selfie / watchlist check card. | Title; Row 1/2 label+value |
| [KYC / Comparison Row](https://www.figma.com/design/FdcEV83HPv44bzLPAQU1hR/Valiify-Dashboard-Component-Library?node-id=1925-14006) | set | `4dd02d2c357ddec343c1c04f3e7039b039b9bb7e` | Application vs license comparison row. | Status: Header|Match|Mismatch|Review|None |
| [KYC / Waiting Note](https://www.figma.com/design/FdcEV83HPv44bzLPAQU1hR/Valiify-Dashboard-Component-Library?node-id=2212-79943) | c | `4548bc1f0349ccb0c05bd68c7cad8499f0b8bbda` | Waiting on a new ID and selfie. | Note |
| [KYC / Re-run Dialog](https://www.figma.com/design/FdcEV83HPv44bzLPAQU1hR/Valiify-Dashboard-Component-Library?node-id=2212-80297) | set | `abce01525bbb6b3edb1a5c3f643a02433257a93b` | Built from the library Modal. Reference for how a page dialog should be built. | Selection: None|One; How: Re-check|New ID |

### Activity

| Component | type | key | Use | Properties |
|---|---|---|---|---|
| [Activity / Timeline](https://www.figma.com/design/FdcEV83HPv44bzLPAQU1hR/Valiify-Dashboard-Component-Library?node-id=2138-35951) | set | `e5f4ab3c75a6ab9cc7bfd5df183f3bba8c088ab4` | The Activity timeline. | View: Everyone|Owners; Zoom: Fit|Day|Hour; State |
| [Activity / Event Row](https://www.figma.com/design/FdcEV83HPv44bzLPAQU1hR/Valiify-Dashboard-Component-Library?node-id=1917-12121) | set | `360805306b9af69cc1f7abdc32d1d5737d9a5fce` | Event list row. | State: Default|Hover|Selected |
| [Activity / Event Marker](https://www.figma.com/design/FdcEV83HPv44bzLPAQU1hR/Valiify-Dashboard-Component-Library?node-id=1917-12063) | set | `2166ce7263d16247f867f3d62b98229cdd0e02dd` | Event dot. | Type: Owner action|Decision|Finding|Document|Check|Status; State |
| [Activity / Status Segment](https://www.figma.com/design/FdcEV83HPv44bzLPAQU1hR/Valiify-Dashboard-Component-Library?node-id=2153-82322) | set | `41cfa46dee58e025e2952bef8ca0cf5cf297429e` | Status lane span. | Status: Started|Checks|Manual review|Approved|Booked |
| [Activity / Scroll Thumb](https://www.figma.com/design/FdcEV83HPv44bzLPAQU1hR/Valiify-Dashboard-Component-Library?node-id=2153-82327) | set | `b8828a2e253700c4b55cbb8a5ff3255f181096f1` | Timeline scrollbar. | State: Rest|Hover |
| [Activity / Event Tooltip](https://www.figma.com/design/FdcEV83HPv44bzLPAQU1hR/Valiify-Dashboard-Component-Library?node-id=2153-82328) | c | `0a26b59cb0960fa84161082fc32a630afe52b5a9` | Hovered event label. | Event; Detail |
| [Activity / Focus Chip](https://www.figma.com/design/FdcEV83HPv44bzLPAQU1hR/Valiify-Dashboard-Component-Library?node-id=2154-54240) | c | `17d87efde7349e3466450cdebf598a657849580d` | Shows who the timeline is focused on. |  |


## Page-board components in General Dashboard Update (pending approval)

Newer pages are designed in the General Dashboard Update file (`yx8suDgWtwEHFLEt0gWix6`), not the library file. Its page-board components are local to that file and not published, so use them there by node id (`figma.getNodeByIdAsync`), not by key. They are built from library instances and tokens. They wait on approval before joining the library or the package; until then, reuse them only for the same flow.

### Applicant Details (board [297:2](https://www.figma.com/design/yx8suDgWtwEHFLEt0gWix6/General-Dashboard-Update?node-id=297-2))

| Component | type | node | Use | Properties | Code |
|---|---|---|---|---|---|
| [Applicant Details / Decline Dialog](https://www.figma.com/design/yx8suDgWtwEHFLEt0gWix6/General-Dashboard-Update?node-id=298-1049) | set | `298:1049` | The Decline dialog. Replaces the old Reject Reason pop-up. Library Modal, Reasons module, Information used, Comment, critical Decline. | State: Filled, Empty, Picker open, Other needs text, Outside source, Deposit | `dialog.vd-modal` |
| [Applicant Details / Close Dialog](https://www.figma.com/design/yx8suDgWtwEHFLEt0gWix6/General-Dashboard-Update?node-id=298-1249) | set | `298:1249` | The Close application dialog. Same Reasons module with close reasons, Comment, primary Close application. No Information used. | State: Filled, Empty, Picker open, Other needs text | `dialog.vd-modal` |
| [Applicant Details / Reason Picker](https://www.figma.com/design/yx8suDgWtwEHFLEt0gWix6/General-Dashboard-Update?node-id=309-1947) | set | `309:1947` | Searchable grouped checkbox menu under "Add a reason". | Type: Decline, Close | `.vd-dropdown-menu` with `.vd-dropdown-menu-search`, `.vd-dropdown-menu-header`, `.vd-menu-item` (menuitemcheckbox) |
| [Applicant Details / Reason Row](https://www.figma.com/design/yx8suDgWtwEHFLEt0gWix6/General-Dashboard-Update?node-id=297-176) | set | `297:176` | One chosen item in the bordered list: faint drag handle, label, ×. The pattern for any list of chosen items. | Kind: Reason, Other (adds a text field); State: rest, hover; Divider | page CSS, `.vd-icon-button-inline`, `.vd-input-field` |
| [Applicant Details / Information Row](https://www.figma.com/design/yx8suDgWtwEHFLEt0gWix6/General-Dashboard-Update?node-id=297-221) | set | `297:221` | A recorded fact (green check and source) or a checkbox row with a detail line. | Kind: Recorded, Unchecked, Checked | `.vd-checkbox` |

### Ledgersign / E-Sign (board [380:576](https://www.figma.com/design/yx8suDgWtwEHFLEt0gWix6/General-Dashboard-Update?node-id=380-576), page `356:33887`) · pending approval, Dec 2026

Built from library instances and tokens for the E-Sign area (documents out for signature, templates, the template builder, sending). None are in the package; the prototype's classes are reference only. Reuse them for E-Sign work only until approved.

| Component | type | node | Use | Variants |
|---|---|---|---|---|
| E-Sign / Area Nav | set | `380:952` | Left list for the area: Documents and Templates switch, saved views with counts, Products filter, Archived at the bottom | View: Waiting on signers, All templates, Personal Loan |
| E-Sign / Packet Card | set | `381:858` | A packet out for signature: document, signer and date, one segment per signer, who signs next, Remind | Progress |
| E-Sign / Template Card | set | `381:1169` | A template: name, products, how it sends, how many are out | Sending: Auto, On demand, Needs setup; Out; Selected |
| E-Sign / Add Template Card | c | `381:1170` | Last card in a product view | |
| E-Sign / List Head | c | `390:11302` | Title, count, search, Filter, Cards/Table switch above a list | |
| E-Sign / Load Error | c | `390:11905` | A list that couldn't load, with Retry | |
| E-Sign / Panel Head | set | `391:13424` | Top of a right panel: name, facts, actions | Template, Template in product, Field, Builder |
| E-Sign / Activity Row | set | `391:13819` | A packet sent from a template: marker, who, application number, where it stands | Out, Completed |
| E-Sign / Product Row | set | `391:13892` | A product the template goes out with and how it sends | Summary, Editable |
| E-Sign / Builder Rail | set | `383:991` | Template / Build / Review mode switch; badge counts what blocks sending | Active |
| E-Sign / Builder Actions | c | `391:13087` | Builder top right: what blocks sending, save state, undo, more, Save template | |
| E-Sign / Section Title | set | `391:13256` | Builder panel section title | Help and meta, Signer, Help, Plain, Meta, With action |
| E-Sign / Signer Row | set | `383:1058` | Signer in the builder list: handle, order, role, Optional | Signer 1 to 3; State |
| E-Sign / Placed Field | set | `383:1108` | A field on a page, coloured by signer | Signer; State; Value: Empty, Filled |
| E-Sign / Document Page | set | `384:1258` | A page of a template document | Build, Filled, Blank |
| E-Sign / Document Label | set | `390:12278` | Name and page count above a document on the canvas | Builder, Preview |
| E-Sign / Document Row | c | `391:14049` | A document in the template, with its condition | |
| E-Sign / Page Group Head | c | `391:14175` | A page in Review with its field count | |
| E-Sign / Stage Bar | c | `390:12055` | Canvas bar: Edit / Preview / Try it, page, zoom | |
| E-Sign / Send Signer | set | `383:1077` | A signer in the send dialog: order, name, role, email | Signer 1 to 3 |
| E-Sign / Packet Row | set | `383:1151` | A document in the packet being sent | Included, Applies, Doesn't apply |
| E-Sign / Preview Bar | c | `390:11953` | Top of the live preview: source, pages, zoom, Fit width | |
| E-Sign / Empty Preview | c | `390:11935` | Preview before an application and document are chosen | |
| E-Sign / Waiting Note | c | `390:11927` | A send dialog section waiting on an earlier choice | |
| E-Sign / File Row | c | `383:1152` | A PDF chosen in New template | |
| E-Sign / Drop Zone | set | `383:1189` | Where PDFs are added | Rest, Drag |
| E-Sign / Choice Row | set | `391:13964` | A radio choice with a fact line, in a bordered list | Selected, Unselected, Disabled |
| E-Sign / Dialog Head | set | `391:13617` | Dialog title, close, and the record it is for | With subtitle, Title only, Wide |
| E-Sign / Dialog Section Head | set | `391:13720` | Section label inside a dialog, optional fact on the right | With meta, Plain |
| E-Sign / Text Line | set | `391:14700` | One fact line in a dialog or panel | Body, Caption |

Likely universal (raise for the library and package if a second page needs them): List Head, Load Error, Panel Head, Dialog Head, Dialog Section Head, Text Line, Choice Row, Drop Zone, File Row.

## Text styles

Import with `await figma.importStyleByKeyAsync('KEY')`, then `await text.setTextStyleIdAsync(style.id)`. Every text node outside an instance uses one of these.

| Style | key | Font |
|---|---|---|
| Heading/Page | `0d00a3755deea9d6cfe871581f086bee3844c9e3` | Inter Semi Bold 19 |
| Heading/Section | `981729a5a98d31983351d7bf87ccab5c067de9a8` | Inter Semi Bold 18 |
| Heading/Compact | `e4f715b998f599002716a32c9b6ebe91e8e31972` | Inter Semi Bold 14 |
| Body/Default | `cdc2da52a9af88203294490777a2af73659237d3` | Inter Regular 14 |
| Body/Default Strong | `51e77b8d89a5808f161a72e8866f4abdfe378b9b` | Inter Medium 14 |
| Body/Dense | `66dd1392985fddab24435ee3316a68eff8f6a767` | Inter Regular 13 |
| Body/Dense Strong | `e4939821b725d68b97cd789cc36d8ad4ea9d8d05` | Inter Medium 13 |
| Supporting/Caption | `477905197803f760389447ac4dfe15409250c7a1` | Inter Regular 12 |
| Supporting/Caption Strong | `48e76db7a8a1187eabd1ad341b2b969cc3610225` | Inter Medium 12 |
| Action/Default | `f8dd118c831d69ef2a08d3c629f9d0079b466d49` | Inter Medium 13 |
| Action/Default Active | `d71e98ed40e2a053c60312a129c20a1500e913f5` | Inter Semi Bold 13 |
| Action/Compact | `39eef96a9a9cc8990d05f702686d357f4a711613` | Inter Medium 12 |
| Action/Compact Active | `3adb9811c7af37fd0d581f8d31912bb2eac6d473` | Inter Semi Bold 12 |
| Label/Compact | `eedc53249582889c5abcb4de6791dd8ef433dbfe` | Inter Semi Bold 12 (gutter titles) |
| Data/Compact | `76ff930c190238d8e4581d75874219a2929e3ccd` | JetBrains Mono Regular 12 |
| Data/Dense | `e19fab3c6f5d3eed7efa7c05c5f808b7ad2a4f28` | JetBrains Mono Regular 13 |
| Data/Emphasis | `a436c7e6258db61128a173c83056edc7addaeca1` | JetBrains Mono Medium 14 |
| Data/Large | `8f36aaf47b390338bad13c24859a834b40d79d9f` | JetBrains Mono Medium 18 |
| Display/Metric | `410b81b8700f583185d332e87edeadf47cebfef3` | Inter Light 46 |
| Utility/Avatar Initials | `26adf6180ac67d0b8a5d9e51680fd8e0d3ae45eb` | Inter Semi Bold 8 |
| Utility/Badge Count | `4dedccba1d5b37fd1c1eeccc9864fcb03c1b267b` | JetBrains Mono Medium 10 |

## Effect styles

| Style | key |
|---|---|
| General Drop Shadow | `893daf6aac5a16acab8b9aad82e80d577f6fff6a` |
| Ring | `4b06436c893825fc0f17d09efb9e18f3ee8f5bf3` |

## Icons

The library's Icon page holds the full Lucide set (1,694 icons, Lucide names). Place icons inside an Icon Container or Icon Button instance, never loose. Keys for the icons dashboard pages use most:

| Icon | key |
|---|---|
| activity | `202744cfd402a189c6fd6f402586e821e4a19c27` |
| archive | `f2ff8764d753a59417bcfd506e77cd43ff20d386` |
| archive-restore | `d37f527e394317e9bbccc559c198bd8b5aab1f33` |
| arrow-left | `2d7eb76e2feecc0eeafdf6496652888d1429af0e` |
| arrow-up-right | `2240549c0a8271cc699a9f75149c6201854ad2b9` |
| badge-check | `8a17830fac711bc0ea74399221d0382052e24d3a` |
| bell | `0ebe4d2288673c31076a7a2ef37432315db2df7c` |
| building-2 | `8c31c70cb21fb6bae4c7bb597f9a8a347492e429` |
| calendar | `dd8975aca647bfac96f98275d1f774f4df035368` |
| check | `3a3ad3ee1d965572fca5a256679e7682480c5158` |
| chevron-down | `bd0d121e9ac23fac7c2b78f6321455227d984287` |
| chevron-left | `b78a40059e2f40a69a3ee93eb0b06df34279e0f0` |
| chevron-right | `829844e761d4ebe35843074f72b7500e21eb8801` |
| chevron-up | `bb7ddd2803d790e88fc023d088ea3c146d15bc47` |
| circle | `53866a06fa924094bfdaa26054e716ee6a80a0a1` |
| circle-alert | `2c7485fdeee0d0910c2fba93b854ac2120cb0128` |
| circle-check | `7b57b6fcd2e862146dd84cdacbb70263b78348c0` |
| circle-dot | `1049652e340ed536e8da8b3b8b3a5ab745dde7ab` |
| clock | `4d29b94eba747471b1c18d8e20f4bd5c5c8a2bbc` |
| copy | `8a3bff8e90e431a2c6b546eccb16a26f669a0d38` |
| corner-up-left | `829cc04d042d8bf6c4805ad926c7a0e681347c22` |
| diamond | `62575e6ee803797e1c43c6ca8cca44861d982b4e` |
| download | `1235dcdc182b0a0d74adfec85f61b2b7b8868e28` |
| ellipsis | `c6bcf52e12a003772b08e5a2c974ebc41413ec8a` |
| external-link | `2723332ee770474c43dc639fb5e6f458c5fdff2d` |
| eye | `3687b09eeddd61d30c1cabb5685892657e74f00a` |
| file | `3ddea5b1ec7148ace252cabdd639da49ef72b164` |
| file-text | `bcda6f46c010c5874fd049e4275c2da82826978b` |
| files | `e160ae591566f5665ecd7ff7ea42f3525de4ae38` |
| folder | `8405bd69ff41384e005487981719aadb1796807a` |
| folder-open | `a6b5d410745fea4a09e75bff185d6d4e3ed93678` |
| gavel | `626c0aeb919fa268174fd62ca9411909c7e86985` |
| grip-vertical | `b0cc3ed8530d872f49cd6c86352683887a490b1c` |
| house | `01bceaa5e5ef23a9cfc4487096143628dfd1aae6` |
| id-card | `22d028706381d7c2238ac2ac9cc68cd6e945108e` |
| info | `28767e8ea89a92f05eb1ff0d0f2a562690cb1583` |
| landmark | `e9383d369c442cee683cd28162aef8a406f72652` |
| layout-dashboard | `7c101b28ef008bdcf4c5795a58e59b5a3e422178` |
| link | `cd4c42398efb33fd2d6793b0da083b259083d1d5` |
| list-checks | `76cd1a5418da9d06f3d1bd196b40d0fd162ae7c7` |
| loader-circle | `1a665547a2a2a263613bdd3ca885528eed7a1b2b` |
| lock | `a81f095491dbaed0cd65bdec8b184b687ee00664` |
| log-out | `c673f0b96115854ac7bc73ef585fe8a427246267` |
| mail | `049f1879024281762ab21556edd20876fa5d57f7` |
| message-square | `32fb30eec05d34c7bbb44cfd469b843e1eb58fad` |
| minus | `ceb8fdf90e1b541320d52d854424a12c7e92471b` |
| moon | `6c0673e91ab1d6e1d6aa84dce490bef815f5746b` |
| move-right | `95c071d48185492715b60720d5549aa796f835c0` |
| panel-left | `5866d765cc3e93748a04f64ec717cbb1973751d4` |
| paperclip | `cc9770d347fe092a51a21f238fd3ac2022528206` |
| pen-line | `9ca7486d30454215d7eaa399352daf04ffbcbf97` |
| pen-tool | `51eaf6b71289bca7a3a5864f5937a61ddacaf560` |
| pencil | `23c5c5a8e6aad77dfdb9f085ad96e68c5edcebf5` |
| plus | `8b2439c69f70cb2b32cde3993984e8d2f9efcd08` |
| refresh-cw | `2a35de30d53e51a9cc9bfe7b47ca2584439f8647` |
| rotate-ccw | `49f47783a0aa874c7a8a41ca5c8edb6f29f5da45` |
| scale | `e785961c0a95eb88e242db02f5b9770b413b0f3a` |
| scan-face | `33d2756f1b65c0fed166099a05c99d2e5db61332` |
| scroll-text | `309e2084b401ed870a4d5ab63854644535d650d8` |
| search | `70bcade70c01b96e9750eae1d2608cd530afb43b` |
| send | `28109d15be118cab1c849a58df8d4d6a30b4ea16` |
| settings | `e0417afbb98a824fab5a75104a7a7da289db39ff` |
| shield-check | `e74628c2754a91923f64a119cf5c147284d0eee7` |
| signature | `7760668c130ceff4ffda83d70d35d69bfe545383` |
| sliders-horizontal | `9a0d9a40591eec1b9c9c4fab98142d6e2848a145` |
| sun | `334c97bd671d1649ed80bb83e5083513df4ca34c` |
| trash-2 | `0b59a77e4986b21c5ad2f11db453296c68ea27db` |
| triangle-alert | `06f1da190a829f09aa9f7bcc6fd18bac1cb523eb` |
| undo-2 | `1409662a00c57eec4c83dfa2dc02e0f8fa0efc08` |
| upload | `388855857c4594404b2e9f1e059abc50a5e611e3` |
| user | `9c5f5fbc9de75f0b2f150994457ab46618bee6fd` |
| user-round | `175c39e620ccfa5daabbd6482d438c8e8d268958` |
| users | `9bc1ebefde4e298b5341261e7cd327766382de55` |
| x | `0ef3e44927326847d3cb8b65d67c623b3ca94eb9` |
| zoom-in | `5b71ddcf9ba912d754c4f1810df1c6b5a948f11a` |
| zoom-out | `5f14b6f1ab1b03645b7d6c95e0135045e4e6a2ce` |

For any other icon, search the library by its Lucide name: `search_design_system` with `{entity:'component', query:'<lucide-name>'}` and `includeLibraryKeys:['lk-d426dd2eff01aa68f74922e6a44d317c6b6a375e22c905ec98279b61eb24e3adf78c7fe0ab7457cf46b82f2d9238ca7a79639a26772ee92a1a7dde531ec58038']`.

Typical choices: section chevrons `chevron-down` (closed) / `chevron-up` (open); row menus `ellipsis`; sidebar toggle `panel-left`; back `arrow-left`; jump to row `arrow-up-right`; refunded `corner-up-left`; undo `undo-2`; re-run `refresh-cw`.
