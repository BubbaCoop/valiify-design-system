# Handing off to developers

How finished design work goes to development. The valiify-handoff skill holds the full procedure; this is the summary the design work needs to respect.

Valiify's developers and the AI dev agent are experienced in the system, read attachments on a ticket, and build from `@valiify/dashboard-ui` in the dashboard app (SvelteKit). The agent cannot open Figma links; it gets Figma as screenshots attached to the ticket.

## The rule that matters most

**The prototype is a reference, never code.** It exists so people can review and sign off, and so the agent understands what changes, what it looks like and how it behaves. Its CSS, scripts, comments and structure are written to be quick and self-contained, not to ship. When a handoff file presents "the only new CSS and JS", the agent ports it, including browser fallbacks, global overrides, animations and pixel values (applications-list row menu, Dec 2026). So:

- No `<style>` or `<script>` block in a handoff file is ever marked as the change. All of it is PROTOTYPE ONLY.
- What is in scope is marked on the UI itself (`data-change`), labelled with its package part (`data-vd`).
- Behavior lives in the ticket's acceptance criteria, in plain words, not in code comments meant for porting.
- No Figma links, node ids or "Figma: 220"-style values in the file. Figma links stay in the ticket, for people.
- No browser fallbacks, polyfills, feature checks or vendor workarounds. Prototypes target current browsers.
- No animation unless it was designed.

## How the agent builds (decided Dec 4, 2026)

The valiify-handoff skill has the full rules and the agent rules block that goes in each ticket. In short:

- **No hand-written CSS in the app.** The package styles the components. No `<style>` blocks, component CSS, `:global` rules or inline styles, except a position the script computes.
- **Layout:** package layout components first. As of 0.10.0 there are none, so the backup is Tailwind layout classes, flagged with `// LAYOUT FALLBACK: <what was missing>` and listed in the agent's summary.
- **Tailwind:** layout, spacing and sizing only, on the theme scale. No color of any kind (so Light and Onyx keep working), no arbitrary values, no overrides on package components.
- **No DaisyUI.** Each ticket names one or two clean reference pages built on the package. Long term, the DaisyUI plugin goes once old pages are migrated.
- **Universal vs one-off:** only universal components go in the package; one-offs stay page parts until a second page needs them. Missing universal components are caught during handoff and the package update ships first. If one slips through, the agent builds a flagged one-off.
- **Package version:** every ticket names the version it was built against.
- **Behavior:** a full checklist in every ticket. Small polish the package already supports is fine; anything that changes the flow, adds a step or touches data must be in the checklist or flagged.
- **Visual reference:** the agent follows the prototype, with Figma screenshots as backup. Check the prototype against Figma before the ticket goes out. QA treats Figma as the source of truth.

## Package gaps

When the design needs something the package doesn't have (an Icon Button open state, a popover reset for `.vd-dropdown-menu`), the prototype may need a little CSS to demo it, but that CSS is not the fix. Name the gap in the ticket with a decision: add it to the package first, add it to the package in this ticket, or leave it out. Never let a page-level patch stand in for a package change; a global override in one component changes every instance in the app.

## What to deliver

1. **A reference prototype file per ticket**, scoped to the change, everything around it marked as an irrelevant stand-in.
2. **The ticket, inline in chat**, in Nick's plain format, with a line saying the attachment is reference only and its code must not be copied.
3. **Optionally, a review artifact** of the same page with a "Show components" switch, for people.
4. **A clean single-file download** of the prototype (fonts and package CSS inlined, light only) when the person asks for one, marked with change and existing scope.

Keep one current prototype per piece of work. Two live copies of the same prototype led to an older one being reviewed as if the work had rolled back; name versions with a bar ("Loan review | Workflow").

## Figma for the ticket

The Figma page is organized by build slice (`figma-build.md` section 8): each ticket links only the frames in its section. The handoff prototype is light mode only, with no theme switch, and opens with the nav collapsed to icons; Onyx is checked separately. Ticket screenshots come from `get_screenshot` with base64 output, attached to the work item; Figma's asset URLs can't be fetched.

## Before sending

- Run every flow in a headless browser with no console errors.
- Read the file's top comment as the agent would: is it unmistakable that nothing here is code to copy, and what is in scope?
- Check the ticket, the file and Figma agree.
- Keep ticket sets manageable: roughly one ticket per repo, since each one has to be reviewed and moved forward by a person. A 28-ticket set was too many.
- A change to document keys (prefill or labels) also needs the same change in CustomerDashboard for the Adobe Sign integration; say so in the ticket.
