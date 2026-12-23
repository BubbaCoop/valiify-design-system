# Building a Valiify screen in Figma

Load the Figma plugin skills `figma-use` and `figma-generate-design` before the first `use_figma` call; they carry the Plugin API rules (fonts, auto layout, page switching, returning node ids). This file covers what is specific to Valiify.

## Contents

1. Helpers to paste at the top of a build script
2. The page shell
3. Composing a section
4. States, dialogs, toasts and menus
5. When a part is genuinely new
6. Things that went wrong before (eSign file, Nov 2026)
7. Things that went wrong before (Decline and Close dialogs, Dec 2026)
8. Organizing a page for handoff
9. Things that went wrong before (E-Sign, Dec 2026)
10. Things that went wrong before (in-branch, loan editing, nav, Dec 2026)

## 1. Helpers

Paste these at the top of each `use_figma` build call. Keys come from `dashboard-library.md` and `dashboard-tokens.md`.

```js
const sets = new Map(), comps = new Map(), vars = new Map(), styles = new Map();
async function inst(key, type = 'set', props = {}) {
  let main;
  if (type === 'set') {
    if (!sets.has(key)) sets.set(key, await figma.importComponentSetByKeyAsync(key));
    main = sets.get(key).defaultVariant;
  } else {
    if (!comps.has(key)) comps.set(key, await figma.importComponentByKeyAsync(key));
    main = comps.get(key);
  }
  const i = main.createInstance();
  if (Object.keys(props).length) setProps(i, props);
  return i;
}
// Accepts plain property names ('State', 'Label'); resolves the '#id' suffix for text/boolean props.
function setProps(instance, props) {
  const defs = instance.componentProperties, out = {};
  for (const [name, value] of Object.entries(props)) {
    const k = Object.keys(defs).find(d => d === name || d.split('#')[0] === name);
    if (!k) throw new Error(`No property "${name}" on ${instance.name}. Has: ${Object.keys(defs).map(d => d.split('#')[0]).join(', ')}`);
    out[k] = value;
  }
  instance.setProperties(out);
}
async function v(key) { if (!vars.has(key)) vars.set(key, await figma.variables.importVariableByKeyAsync(key)); return vars.get(key); }
async function fill(node, key) { node.fills = [figma.variables.setBoundVariableForPaint({ type: 'SOLID', color: { r: 0, g: 0, b: 0 } }, 'color', await v(key))]; }
async function stroke(node, colourKey, weightKey) {
  node.strokes = [figma.variables.setBoundVariableForPaint({ type: 'SOLID', color: { r: 0, g: 0, b: 0 } }, 'color', await v(colourKey))];
  if (weightKey) { const w = await v(weightKey); for (const side of ['strokeTopWeight','strokeBottomWeight','strokeLeftWeight','strokeRightWeight']) node.setBoundVariable(side, w); }
}
async function gap(node, key) { node.setBoundVariable('itemSpacing', await v(key)); }
async function pad(node, key, sides = ['paddingTop','paddingBottom','paddingLeft','paddingRight']) { const x = await v(key); for (const s of sides) node.setBoundVariable(s, x); }
async function textStyle(textNode, key) { if (!styles.has(key)) styles.set(key, await figma.importStyleByKeyAsync(key)); await textNode.setTextStyleIdAsync(styles.get(key).id); }
```

Text layers inside the most used library components (set them by name; most labels are not component properties):

| Component | Text layers |
|---|---|
| Button | `Label` (icons are the `Icon` children; turn on Left Icon / Right Icon first) |
| Tabs | `Tab text` |
| Nav Items | `Nav Item Text`, count `41` (turn on Count) |
| Checkbox | `Label`, inline subtitle `TYPE` |
| Radio | `Label` (turn off Content for a radio with no label) |
| Menu Item | `Title`, `Meta`, `Subtitle` |
| Dropdown Field | `Dropdown Value`, `Label Text` (turn on Label) |
| Input Field | `Text Input Value`, `Label Text` |
| Search Field | `Search Field Placeholder` |
| Chip | `Chip Label`; Type=badge uses `Badge Count` |
| Text Button | `Text` |
| Page Breadcrumbs | `Breadcrumb Text`, `Separator` ×2, `Company Name`, `Task ID`, frame `Product · …` |

For a large build (a whole page and its states), keep the helpers in one script and reuse it across calls instead of pasting it every time: store it in a hidden text layer on a temporary frame outside the sections, and at the top of each call run it with `await new (Object.getPrototypeOf(async function(){}).constructor)(textNode.characters)()`, having the script assign its helpers to `globalThis`. Delete the temporary frame before handing over.

Frequently used keys:

```js
const K = {
  // components (type in brackets)
  NavSidebar: 'b0324f67664f27d3e6d4a6f0782d024754d7c65a',        // set
  PageBreadcrumbs: '3c1f313c528cf7954006909d82e2b7bc98b2fc45',   // c
  Tabs: '9810caeee37cab221a3272757ecd2415e74c75d3',              // set, Type=chip for the page tab row
  Button: '3b0c666545dec92fa87a07e1c90c7bd770ebba55',            // set
  IconButton: '788f7d0bad5d443a596625982a429581ecec1d94',        // set
  ContentRow: 'e6bac3852e5680a3391a4743508ce11614905499',        // set, section summary line
  DataRow: '8346e40904b3ec30b2a0afc6632508f514886e8c',           // set, label/value row
  SeverityMarker: '67459863032efcfc8d1a80c62d096d9856c043fd',    // set
  SeverityCount: 'cf75a02f1693bf8f1070f6ae7a806aa2cf551262',     // set
  FindingsPanel: '85a8a53b43092a5847449373b50bdab9fdf5e3c2',     // set, pick State
  Modal: '08d3fcee25e8b3e4b37b2a4f1b91c77148efcf07',             // set
  Toast: '71db4267721b393f05907ea82aec073cb2554ddf',             // set
  DropdownMenu: '92c75f24ab6640c8e2bed63f9f0cff81df67ff35',      // c
  MenuItem: '3b13aebcfdd800198af217a53edcf4c088f9ef41',          // set
  DocumentCard: '146bc08edca107c2ee55e87b34e31c7b29108fa7',      // set (Documents board)
  OwnerRow: 'a317fc81514dfc504932670671c0ea7a89568ad2',          // set (KYC board)
  // variables
  SurfaceFrame: 'a4a8b310b3a8ac7254e17cc9862bfbe2acb4bb10',
  SurfacePaper: '508ff222d7d0f7e36303326019ed059a58ced38d',
  StrokeDivider: '5f2ae70e247aa6c0f06d277333c70402f37761ee',
  StrokeThin: '31d3ded95b842531ff63fbb1c61fa9ab4b227018',
  ContentPrimary: 'a48d2f347df8a5f126ddea024e212b7a583748a0',
  ContentSecondary: '59f9089d94cdf6cd7464919a8c99ae66249461b0',
  Sp6: '4084b724ecfe701df6403d98232f68db06aaec43', Sp12: '4bb415d9fbcdb0bdbc65f89e06e926bcd198f0e5',
  Sp16: 'fd49f9df270abae70bbb51ee00793bbeaaf69dba', Sp24: 'd7f540c5c4ba02e3b467abeb5417092eb0a2b2bd',
  RadiusMD: 'f6478d1ec70e272d483edbac3139462bfa0dcb94',
  // text styles
  LabelCompact: 'eedc53249582889c5abcb4de6791dd8ef433dbfe',     // gutter titles
  CaptionStyle: '477905197803f760389447ac4dfe15409250c7a1',     // gutter secondary line
};
```

## 2. The page shell

The shell is the same for every page. What goes inside the sheet depends on the page type (`page-types.md`): the gutter, content column and Findings panel described here are the data review format. A report canvas, a form or a list keeps the frame, nav, sheet and header bar and lays out the content its own way.

Do not guess the shell. Read it from the reference first:

1. `get_metadata` on **A0 · In review · collapsed** (`1857:94810` in file `FdcEV83HPv44bzLPAQU1hR`) and note the nesting, sizes and gaps of: the grey shell, the nav, the white sheet (inset 6), the header row, the chip tab row, the gutter and content column, and the Findings panel.
2. Rebuild that structure with auto layout frames whose fills, strokes, gaps and padding are bound to tokens, holding these instances:
   - left: **Nav Sidebar** (State Expanded, Rail or Peek)
   - header: **Page Breadcrumbs** first (it already contains the quiet sidebar toggle and back arrow), then status actions on the right as **Button** instances (Decline = Display outline, no icon; Approve = primary, or disabled with Count when blocked) and an **Icon Button** with `ellipsis` for secondary actions
   - tab row: **Tabs** instances with Type=chip, one Active
   - content: gutter titles as text with the **Label/Compact** style and a secondary line with **Supporting/Caption**, beside a content column (max 960) of rows
   - right: a **Findings Panel** instance in the right State (default width 360; never a second panel colour)
3. Screenshot your frame next to the reference and compare before adding content.

**Page Breadcrumbs for a page that is not a record.** The component holds a whole record path. For a top-level page ("E-Sign"), set `Breadcrumb Text` and hide the back icon (`Breadcrumb Icon`), both separators, `Company Name`, `Task ID` and the `Product · …` frame. For a page under another ("Templates / Membership application"), keep the back icon and the first separator and put the second crumb in `Company Name`.

**A page the Nav Sidebar does not list** (E-Sign, Dec 2026): place a Nav Items instance (Active=yes, the page's name and icon) absolutely over the Pinned list and record it as a library gap. With the Rail state, place the matching rail item the same way.

The shell frame itself is a plain frame (not a component). Name it like the reference frames: `<Page> / <State>`.

## 3. Composing a section

A record section is: gutter title + secondary line on the left; on the right, a **Content Row** for the collapsed summary line, and when open, **Data Row** instances (label/value; Linked=yes for the 2px stroke; Previous=yes for a changed value). Statuses are **Severity Marker** or **Severity Count** instances in the fixed status column. Sections are separated by a 0.5 hairline under the content column only (stroke Stroke/Divider bound with Stroke/Thin), with Spacing/24 above and below. No dividers between rows: rows have hover states.

Page-specific parts already exist for Documents (Document Card in every Kind, including Signing and Report), Rules (Rule Row, Party Row, Rule Detail), KYC (Owner Row, Owner Line, Check Card, Comparison Row) and Activity (Timeline, Event Row). Use them, and reuse their patterns elsewhere: any table of people or parties follows KYC / Owner Row.

## 4. States, dialogs, toasts and menus

- States: switch the variant (`setProps(i, {State: 'Open'})`), never draw a state by hand. Put each state frame beside the default.
- Dialogs that hold their own sections and lists cannot go inside a Modal instance. Build them as the Decline and Close dialogs are: a frame with Surface/Paper fill, Stroke/Divider border, corner radius 12, the General Drop Shadow effect style, and the methodology's Dialog layout values; then a head (title in Heading/Section, Close Icon Button, subline in Body/Dense, Content/Secondary), sections with a Body/Dense Strong label and a hairline above, and a footer with a hairline, Cancel as the empty Button and the main Button naming the result. Make the head, section label and fact lines page-board components so no text is loose. Put the dialog over an **Overlay Scrim** sized to the screen, centred. A dialog with a live preview (E-Sign send) is one fixed size with the form column on the left and the preview filling the rest.
- Dialogs that are a plain confirmation: a **Modal** instance (Action destructive|positive|neutral) placed over an **Overlay Scrim**, filled with library content (Radio, Checkbox, Input Field, Avatar). The copy says exactly who it runs for, the email address it goes to, and that it shows in the applicant portal; the main button names the result ("Send 2 emails"). Multi-person choices start with nobody ticked and the main button disabled; one person shows no checkbox. KYC / Re-run Dialog and Documents / Confirm Remind are good references. For decision dialogs and lists of chosen items, the Applicant Details / Decline Dialog and Close Dialog in General Dashboard Update are the reference (`reference-frames.md`).
- Toasts: **Toast** at the bottom right of the screen, carrying its status colour; a title plus at most one fact line, no actions except Undo for what just happened.
- Menus: **Dropdown Menu** containing **Menu Item** rows; a second-level menu starts with a back row. Single choices are radios, multiple are checkboxes.
- Row actions (Override, Retry, Remove override) appear on hover on the row's right side, using Text Button or Button instances.

### Icons: swap the one inside the container

Every library component that shows an icon already holds one inside an **Icon Container** (or an Icon Button, which contains one). The container sets the size, a stroke of 1 to 1.5 and a token colour. The Lucide masters themselves are 24px, 2px stroke, unbound black.

So there is one safe way to set an icon: find the Lucide instance that is already inside the component and `swapComponent` it.

```js
// Swap the icon that already sits inside Icon Container / Icon Button.
async function setIcon(root, iconKey) {
  const icon = await figma.importComponentByKeyAsync(iconKey);
  for (const n of root.findAll(x => x.type === 'INSTANCE')) {
    const mc = await n.getMainComponentAsync();
    if (mc && !(mc.parent && mc.parent.type === 'COMPONENT_SET') && /^[a-z0-9]+(-[a-z0-9]+)*$/.test(mc.name)) { n.swapComponent(icon); return true; }
  }
  return false;
}
```

Do not set an icon through an instance-swap property. **Menu Item's Leading Slot swaps the whole `_Menu Leading` wrapper**, so giving it an icon throws the Icon Container away and leaves the raw master: heavy and black. For a menu row, turn `Leading` on, leave `Leading Slot` at its default, then call `setIcon(item, key)`. The same goes for any other slot whose default is a wrapper and not an icon.

After building, the audit's icon check must report 0 raw icons.

## 5. When a part is genuinely new

1. Check variants and page boards first (see SKILL.md).
2. Build it from library instances and token-bound frames only.
3. Make it a component on a board frame named `<Page> Components`, named `<Page> / <Name>`, with variants for its states and a description saying what it is for.
4. Tell the person it is new and needs approval. Do not use it on other pages yet.

Never make a component whose name matches a library component, and never make a screen into a component.

## 6. Things that went wrong before (eSign file, Nov 2026)

- No library attached, so Claude rebuilt "Icon Button", "Data Row", "Tabs", "Header", "Toast" and "Menu Item" as local components. Fix: step 3 of the workflow; stop if the library is not reachable.
- A 12-variable local collection imitating the tokens. Fix: import the real variables by key.
- "Every object is a component" read as "wrap every screen in a component". The rule means every object is an **instance** of a library or approved component.
- Each dialog built as its own one-off component instead of a Modal instance. (A dialog with its own sections and lists is built as a frame on the Dialog layout, section 4; a plain confirmation is a Modal instance.)
- One placeholder icon used for every nav item. Fix: the Lucide icons by key.
- Menu icons came out heavy and black (Reports build, Nov 2026): the icon was passed to Menu Item's Leading Slot, which replaced the Icon Container wrapper with the raw 2px black Lucide master. The library's own Menu / Document actions has the same fault and should not be copied for its icons. Fix: section 4, Icons.
- A report was built as gutter sections in the 960 column because that is how the Application page is laid out (Reports build, Nov 2026). The format has to come from the need. Fix: choose the page type first, `page-types.md`; for reports, `canvas-surfaces.md`.
- Content Row could not be imported by key because it was unpublished in the library. If a manifest key fails, check the component's publish status before substituting, and tell the person.
- Layout frames named "Header" and "Owner" failed the audit as detached copies. Do not name a hand-made frame after a library component.
- A page H1 with subtitle, a filter chip over sections, permanent blue text links instead of hover actions, and sentences in the Findings panel instead of markers. Fix: match reference frames, then run the methodology's Anti-patterns checklist.

## 7. Things that went wrong before (Decline and Close dialogs, Dec 2026)

- A library Checkbox placed in a 16px lead slot disappeared. Set the instance's `layoutSizingHorizontal = 'HUG'` after appending it.
- Rows lost their hug height after `resize()`, which resets sizing to fixed. Call `resize()` first, then set `counterAxisSizingMode = 'AUTO'` (or `layoutSizingVertical = 'HUG'`) again.
- A picker menu inside the dialog's auto-layout was drawn under the sections that followed it. Put popovers (pickers, menus) on the dialog's root frame with `layoutPositioning = 'ABSOLUTE'`, positioned under their trigger.
- A cloned component variant shrank to 109 wide. Set the clone's width back with `resize()` and `layoutSizingHorizontal = 'FIXED'` before filling it.
- A `findAll` callback that read properties on VECTOR nodes threw. Narrow by `type` (or use `findAllWithCriteria`) before reading type-specific properties.
- The audit failed on frames named "Header" and on an unbound board fill. Name hand-made frames for their job ("Dialog head"), and bind board and frame fills to Surface/Paper.
- The person had added a duplicate frame and deleted another. Leave frames the person made; place new frames after them and ask before deleting anything.
- Known library faults (critical Button icons, disabled critical Button, Toast Simple, private _Menu Header) are listed in `dashboard-library.md`, Known library issues, with workarounds.

## 8. Organizing a page for handoff

A page goes to development one slice at a time, so its Figma page is laid out that way.

- One Figma **Section** per build slice, named in order and by what it delivers ("1 · Documents list", "5 · Template builder"). A slice is what one ticket builds.
- Inside a section, the default screen comes first and its states sit to its right, in the order a person meets them (default, selected, confirm, failure).
- The page's components board sits in its own section to the right of all the screens.
- Screens keep their full names ("E-Sign / Send for signature · Couldn't send") so a ticket can link exactly the frames in scope.
- When the person says the old designs are saved elsewhere, clear them before building; otherwise build next to them and ask before deleting.

## 9. Things that went wrong before (E-Sign, Dec 2026)

- About 220 loose text layers failed the audit: list heads, panel heads, section titles, fact rows and dialog parts had been built as frames with text. They all had to become page-board components afterwards. Make any composed piece with text a component from the start, and use the library Data Row for label and value facts.
- Merging look-alike variants with `swapComponent` dropped the text and state overrides on the swapped instances (repeated names, wrong markers, a disabled choice that turned enabled). After any swap, set the texts and nested variant props again, then screenshot.
- Grouping instances by structure split one component into many variants because the root layers had different names. Ignore the root layer's name when comparing structure.
- Empty auto-layout frames used as spacers come out 100 tall and push layouts apart. `resize(1, 1)` them before setting FILL.
- The last row of a bordered list kept its bottom hairline and doubled the border. Set the last row's bottom stroke to 0.
- An Icon Container at 24x24 showed the raw 2px stroke. Use 20x20 or smaller.
- Frames named "Divider" and "Alert" failed the audit as copies of library parts. Name hand-made frames for their job ("Rule", "Send error").
- Dialogs were first built with the page title style and 28 padding from an older component; the methodology's Dialog layout (18 title, 24 top and bottom) wins.

## 10. Things that went wrong before (in-branch, loan editing, nav, Dec 2026)

- Icons came out heavy and dark again and again. Keep every icon inside its container; where a custom icon is unavoidable, scale the Lucide stroke to the icon size (not the 2px master) and use a grey icon token.
- New frames used sizes, text styles and button styles no other screen in the file used. Before building, read the sizes and styles of the file's existing screens and match them.
- Large single `use_figma` calls failed partway and left half-built nodes. Build in smaller calls, make each call check for what already exists (idempotent), and check a node's children after a call before retrying.
- Removing a template's body children before cloning it collapsed its inputs. Clone the template onto the page first, then edit; set Text input vertical sizing back to HUG afterwards.
- The Tooltip has no Subtext toggle; hide the Subtext text and its divider on the instance. Make it hug its text when it is a short list.
- Frames repurposed from another product (auto frames reused for credit card) kept the old content in places. Read every text layer in a repurposed frame before calling it done.
- Containers built side by side had different widths, radii and fills. Matching containers use paper fill, a 1px Stroke/Line border, and the same width and radius.
- A requested edit to a library component was claimed but not visible ("did you actually add a hover state?"). Screenshot the changed component and its instances after every edit, and publish the library before expecting other files to pick it up.
- To screenshot part of a frame, append a temporary slice to it, call `screenshot({scale})` and remove the slice.
