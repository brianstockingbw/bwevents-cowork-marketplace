---
name: swoogo-build-intake
description: >
  This skill should be used when the user wants to start a new Swoogo event site
  build, says "new Swoogo build", "set up a new event site", "intake for an event",
  "I have a Figma/PDF for a new site", "spec out an event build", or is handed
  design files and asked to configure a Swoogo event. Produces a structured,
  reviewable build spec. Use before swoogo-build-execute.
metadata:
  version: "0.1.0"
---

# Swoogo Build Intake

Collect everything needed for a Swoogo event site build and produce a written spec
the builder reviews before anything is changed in Swoogo.

**Interview style, but complete before any build work starts.** Work through the
sections below in order, asking about each conversationally. The full interview —
every section — must be finished and the spec written before `swoogo-build-execute`
touches anything. Execution never pauses mid-build to ask a question; if something
would need asking during the build, it belongs in this interview.

`references/intake-checklist.md` is the question guide — cover every section on it.
If the builder pastes a client email or brief up front, parse it, pre-fill whatever
sections it answers, and interview only the remaining gaps — but still walk each
section, confirming what was pre-filled.

Not every build needs every section. A section the builder declines is recorded
explicitly as "not required" so the spec is unambiguous — but it must still be asked.

## Step 1 — Identify or create the target event

**First ask whether the event already exists in Swoogo.** Do not assume it does.

### If the event exists

Resolve it:

- `swoogo_find_event(name)` for a name, or `swoogo_get_events(event_id)` for an ID.
- Confirm the resolved event name and ID back to the user before continuing.

**Check status.** This plugin writes to draft events only.

If the status is anything other than `draft`, stop. Tell the user the event is
live/closed/archived and that this plugin does not write to non-draft events. Offer to
produce the spec anyway so they can apply it manually.

### If the event does not exist

Collect the basics before creating anything, whichever route is chosen:

- **Event name**
- **URL slug** (offer to derive it from the name)
- **Start date**, and end date if the event is multi-day
- **Event description** (used on the site and in emails; record "none yet" if the
  user doesn't have copy, and list it under Open questions in the spec)

After creating the event by either route, set the description and dates on the new
event — Event Setup → Event Details (`/loggedin/event/update?id=<eventId>`) has the
Description rich-text editor; dates are on the same screen. A cloned event keeps the
template's placeholder date (Jan 1 2030), which must always be replaced.

**New events are always cloned from the template.** Event **379530 — "ZZ Automated
Build Template"** is a deliberately minimal draft event kept for this purpose. Cloning
it produces a clean starting point with nothing inherited from a real client build.

Go to the template's Manage screen → **Clone Event**, set the new event's name, URL,
and real dates on the clone form, and clone. Cloning is queued (typically under a
minute) — confirm the new event ID with `swoogo_find_event` before continuing, then
set the description on the new event.

Do not offer the Event Wizard as a creation route. A wizard-created event inherits
every account field marked "Active for Reg" (~190 fields on this account) onto its
registration form, and Swoogo has no bulk removal. If the template event is missing
or unusable, stop and raise it rather than falling back to the wizard.
(`references/ui-flows.md` documents the wizard's behavior for troubleshooting only.)

Never clone a real client event. Client builds carry themes, questions, email copy
and integrations that should not propagate.

### Session timeouts

Swoogo logs out idle sessions and redirects to a login page mid-task. If a screen
suddenly shows a login or authorization page, stop and ask the user to log back in
rather than interacting with it. Re-verify any in-progress form afterward — unsaved
input is lost.

## Step 2 — Read the current state

Call `swoogo_get_event_bundle(event_id)` once. This returns event details, sessions,
speakers, sponsors, registrant types, form questions, and packages.

Use it to avoid asking for information already configured. Summarize what already
exists before asking what should change.

## Step 3 — Collect design intent

Ask whether the build uses a new theme or an existing one.

**Existing theme** — record the theme name. No theme work needed.

**New theme** — themes are account-wide, so a new theme must be created rather than
editing an existing one. Record:

- New theme name (suggest `<Client> <Event> <Year>`)
- Which existing theme to copy from (the "Copy From" source)
- Brand colors and fonts, if provided

Ask what design input exists. Two supported paths, different fidelity:

**Figma (preferred).** Ask for the file link and use the Figma connector:
`get_variable_defs` for exact design tokens (colors, fonts, spacing),
`get_design_context` for structure, `get_screenshot` for visual reference. Values
extracted this way are exact — record them in the spec as authoritative. If the
Figma connector is not connected, suggest connecting it before falling back to
screenshots of the file.

**PDF (fallback — clients often send only this).** Read the pages visually and
extract colors, fonts, logo usage, and page structure. Be honest about fidelity:

- Colors sampled from a PDF are approximate. Record them as `~#hex (approx — confirm)`
  and ask the user to confirm or correct against brand guidelines.
- Font identification by eye is unreliable. Name a best guess, ask the user to
  confirm, and ask whether they have the brand's font files or names from the client.
- List every unconfirmed value under Open questions in the spec. Do not present
  sampled values as exact.

With either input, record which page *structures* the design implies (hero landing
page, standard pages, short-header registration pages) — these become theme layouts.
See `references/swoogo-themes.md` for how layouts and tags work.

**Mobile and tablet are required, not optional.** Ask whether the design includes
mobile/tablet frames:

- **Figma:** check for mobile and tablet frames and extract their type scales, spacing,
  and any structural differences (stacked columns, hidden elements, smaller heroes).
  Record them in the spec per breakpoint.
- **PDF or desktop-only design:** record that responsive treatment is a **best
  approximation** to be derived from the desktop design — scaled-down display type,
  stacked sections, full-width buttons — and flag it in the spec for client/builder
  review.

Either way the spec gets a **Responsive** subsection under Theme: what's specified,
what's approximated, and that verification happens at all three widths before the
theme is considered done.

**Structure goes in the theme; content goes in the builder.** Theme layout HTML
carries placeholder defaults only. The spec should say so explicitly: real copy and
images from the Figma are applied on the front-end canvas afterward, listed under
Manual steps.

## Step 4 — Registration questions

Ask what needs to be collected from registrants, beyond what the bundle already shows.

For each requested field, determine where it should live using this rule:

1. **An account-level field already exists for this** → reuse it. Restore it onto the
   form rather than creating anything new.
2. **No account field exists, and the field is needed across events or for reporting
   and integrations** → create it at the **account** level.
3. **No account field exists, and it is specific to this event** → create it at the
   **event** level, which isolates it to this event.

Prefer account-level fields wherever one already exists.

To check for an existing account field, search the account field list by name — see
`references/ui-flows.md` for the screen and its name filter. Search partial terms and
synonyms, not just the exact requested label. Present matches and let the user decide;
do not auto-match on name similarity alone.

Record for each field: label, type, page, visible, required, admin-only, and the
chosen scope (restore / account / event).

## Step 5 — Sessions, speakers, sponsors, registrant types

Ask about **sessions, speakers, and sponsors as separate questions** — they usually
come from different people and arrive in different formats. Each accepts **text or an
upload**: a pasted list, or an attached agenda, spreadsheet, speaker sheet, or sponsor
deck. When a file is provided, parse it into structured records and confirm the parse
back to the builder before writing it into the spec — a misread spreadsheet becomes
dozens of wrong API records at execution time.

For each included item, collect the details the corresponding API tool requires.
These are written through the connector, not the UI.

Record discount codes here too if the event is paid.

## Step 6 — Email copy

Ask which automated emails need copy changes. Common triggers: registration confirmed,
registration abandoned, reminders.

For each, record: which email, new subject, new body copy, and sender details if they
differ from the default.

Note in the spec that merge fields use Swoogo's `*/field-name/*` syntax and that the
build skill inserts them directly.

## Step 7 — Write the spec

Write the spec to a markdown file named `<event-id>-build-spec.md` in the working
folder. Use this structure:

```markdown
# Build Spec — <Event Name> (#<event id>)

Status at intake: draft
Prepared: <date>

## Theme
## Registration questions
## Sessions
## Speakers
## Sponsors
## Registrant types
## Email copy
## Manual steps (not automated)
## Open questions
```

Under **Manual steps**, list everything the build skill will not do — page layout,
image uploads, anything the user deferred. Being explicit here prevents the assumption
that the build is complete when it is not.

Under **Open questions**, list anything unresolved. Do not guess at missing details.

## Step 8 — Review

Present the spec file to the user and ask them to confirm or amend it.

Do not proceed to execution from within this skill. Tell the user the spec is ready and
that `swoogo-build-execute` applies it once they are satisfied.
