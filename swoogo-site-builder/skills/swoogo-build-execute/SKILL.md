---
name: swoogo-build-execute
description: >
  This skill should be used when the user wants to apply an approved Swoogo build
  spec to an event — "run the build", "execute the spec", "apply the build spec",
  "build out the event in Swoogo", "create the theme and questions". Writes to
  draft events only, via the Swoogo API and admin UI, verifying each change.
  Run swoogo-build-intake first to produce the spec.
metadata:
  version: "0.1.0"
---

# Swoogo Build Execute

Apply an approved build spec to a Swoogo event. Work in a fixed order, verify after
each phase, and stop on the first thing that does not match expectations.

Read `references/ui-flows.md` for URL patterns, screen structure, and form fields
before doing any browser work.

## Hard constraints

**Verify the account first.** Before any write, confirm the Swoogo account being
worked in is the one the spec names: check the account name in the admin header and
the event's `domain` from `swoogo_get_events(event_id)` against the spec. Agencies
run multiple Swoogo accounts — building in the wrong one wastes the work at best and
touches another client's account at worst. If the account doesn't match, stop.

**Draft events only.** Before any write, call `swoogo_get_events(event_id)` and confirm
`status` is `draft`. If it is anything else, stop and tell the user. Do not offer to
proceed. Live events carry public registration pages and real email sends.

**Never edit an existing theme.** Themes are shared across every event in the account.
Always create a new theme and copy from a source. Editing a theme in place can change
other clients' live sites.

**Never automate the website designer canvas.** Page layout is a human task. Report it
as a manual step.

**Never send email.** Do not click "Send Test Email" or any send control. Copy edits
only.

## Order of operations

Work in this order. Earlier phases are prerequisites for later ones.

1. Theme
2. Registration questions
3. Sessions, speakers, sponsors, registrant types
4. Email copy
5. Final verification

Report progress after each phase. If a phase fails, stop and report — do not continue
to the next phase with a broken prerequisite.

**Execution asks no intake questions.** All requirements were gathered in the intake
interview and live in the spec. If the spec turns out to be ambiguous or missing
something mid-build, stop, report the gap, and have it resolved in the spec before
resuming — do not improvise an answer or quiz the builder ad hoc between build steps.

## Phase 1 — Theme

Skip if the spec uses an existing theme; just confirm it is selected on the event.

For a new theme, read `references/swoogo-themes.md` first — it covers the layout/tag
system, the placeholder principle, and the full build workflow. In short:

1. Create at the account theme screen: name from the spec, **Copy From** the source
   theme named in the spec (BWEvents standard base: "z - Template Base Theme").
2. Edit CSS for the spec's colors and fonts; adjust layouts using the Swoogo tag
   system. Every layout must include `{logo}`, `{mobile-logo}`, `{menu}`, `{content}`,
   `{footer}`. Add custom `{content:NAME}` regions where the design calls for
   drag-and-drop areas.
3. **Layout HTML gets placeholder defaults only — never real content from the Figma.**
   Actual copy and images are added on the event's front-end builder canvas by a human.
4. Save Theme, then select it on the event: Website designer → Design Options →
   Choose Theme. Verify it shows as active.
5. **Build the responsive treatment — always.** If the spec has Figma-derived mobile/
   tablet values, implement those. If not, derive a best approximation from the
   desktop design. See the Responsive section of `references/swoogo-themes.md` for
   breakpoints and the standard adjustments.
6. **Validate the header and footer against the design — always.** Compare the
   rendered draft site to the design file side by side: header is one bar or stacked?
   logo position? nav alignment, casing, spacing? active-state treatment? footer
   background, content, and logo placement? These are the most commonly missed
   elements because attention goes to the hero and content sections. Do not sign off
   on the theme until header and footer visibly match the design (or the spec records
   an agreed deviation).
7. Preview the draft site and iterate. Verify at desktop, tablet, and mobile widths —
   the website designer has device preview toggles, and the public draft URL can be
   checked at narrow widths. A theme is not done until all three look right.
8. Use the theme editor's Version History if a change needs rolling back.

## Phase 2 — Registration questions

For each field in the spec, follow its recorded scope.

**Restore an existing account field:** open the registration form's Inactive tab, find
the field by name, click Restore. Then set visible / required / admin-only and move it
to the correct page.

**Create an account-level field:** use the account field screen's Add Field control,
pick the type, name it, and set which contexts it is active for. It then appears in the
event's Inactive tab, where it must be restored onto the form.

**Create an event-level field:** use Add Field To Page on the target page of the event's
registration form.

The Inactive list mixes account-level fields with fields previously deleted from this
specific event. Confirm which one a match actually is before restoring it.

Verify with `swoogo_get_event_bundle(event_id)` and compare the returned form questions
against the spec.

## Phase 3 — Sessions, speakers, sponsors, registrant types

Use the connector, not the UI:

- `swoogo_create_session`, `swoogo_update_session`
- `swoogo_create_sponsor`, `swoogo_update_sponsor`
- `swoogo_update_speaker`
- `swoogo_create_registrant_type`
- `swoogo_create_discount_code`, `swoogo_update_discount_code`

Create records one at a time and check each response. Do not batch blindly.

If a tool returns an error, stop and report it rather than retrying with altered values.

## Phase 4 — Email copy

For each email in the spec:

1. Open the event's automated emails screen.
2. Open the target email for editing.
3. Update subject and body per the spec. Insert merge fields directly using Swoogo's
   `*/field-name/*` syntax rather than driving the merge-field dropdowns.
4. Save.
5. Reopen the email and confirm the saved copy matches the spec.

The email edit screen has a **Show History** control. Note it in the report so the user
has a rollback path.

Do not use any send or test-send control.

## Phase 5 — Final verification

Call `swoogo_get_event_bundle(event_id)` once more and compare the full result against
the spec. Report as a table:

| Item | Spec | Actual | Status |
|---|---|---|---|

Mark anything that does not match as a discrepancy. Do not silently fix mismatches —
report them.

Then report separately:

- **Completed** — what was changed
- **Discrepancies** — what does not match the spec
- **Manual steps remaining** — page layout, image uploads, anything the spec deferred
- **Not verifiable via API** — theme, colors/fonts, and email copy are not returned by
  `get_event_bundle` and were confirmed by re-reading the UI

Be explicit that the event is still in draft and that going live is a human decision.
