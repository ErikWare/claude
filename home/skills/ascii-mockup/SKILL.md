---
name: ascii-mockup
description: Present a UI design (new tab, page, panel, widget, dashboard) as a text mockup in the reply for user approval before any worker builds it. Use whenever the desk proposes new UI, the UX rules call for a user-approved mockup, or the user says "mockup", "show me what it looks like", "sketch it".
---

# ascii-mockup

## When
- Before briefing any worker on new UI (tab, page, panel, widget, chart layout). Adjustments to an approved design need no mockup.
- One mockup per design question; a second only if the user asks for options.

## Shape
- One fenced code block, no language tag, at most ~50 characters wide (phone-readable) and ~20 lines.
- Top line: the real navigation as it exists, with the new element in place (e.g. `[Trades] [Scalp3D] [Flyover] [Good Trades] [Admin]`).
- Sections as titled rules: `─ Title ─────────`, padded to the block width; a closing rule only when the section has no following one.
- Rows show realistic sample values taken from the project's own data, logs or reports (real job names, real symbols, measured numbers), never lorem or `xxx`.
- Columns aligned with spaces; numbers right-aligned with units (`3.1s`, `40ms`).
- Status glyphs: `●` running/ok, `○` idle/not running, `⚠` over threshold, `✕` failed. Mini bars with `█▒░▓` and a legend in the section title.
- Show one problem row on purpose (a ⚠ or an error line) so the user sees how bad states look.
- Controls (buttons, pickers) as `[Label]`; a page with no controls says so below the block.

## Reply around it
- Bold heading line: `**<Name> mockup** (needs your OK before it's built):`.
- Directly under the block: open choices as a numbered list, each with the desk default.
- Nothing else about the design unless asked.

## On approval
- Copy the block verbatim into the project's design doc (the page's DESIGN.md or the release file) under `Approved mockup <date>`.
- Mark the stakeholder row ANSWERED with the date; unblock the backlog item; the brief points to the recorded mockup.
- Workers build to it and report every deviation in their report.
- Later feedback adjusts the named property only; a new mockup only when the user asks for a redesign.
