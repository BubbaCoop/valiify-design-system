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
- **Layout:** package layout components first. As of 0.9.0 there are none, so the backup is Tailwind layout classes, flagged with `// LAYOUT FALLBACK: <what was missing>` and listed in the agent's summary.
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

## Before sending

- Run every flow in a headless browser with no console errors.
- Read the file's top comment as the agent would: is it unmistakable that nothing here is code to copy, and what is in scope?
- Check the ticket, the file and Figma agree.
