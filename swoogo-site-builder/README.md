# Swoogo Site Builder

Standardizes how event sites get configured and built in Swoogo. Intake produces a
written spec; execution applies it and verifies the result.

## What it does

**Intake** — walks through what a build needs (theme, registration questions, sessions,
speakers, sponsors, registrant types, email copy) and writes a reviewable build spec.
Not every build needs every section; skipped sections are recorded explicitly.

**Execute** — applies an approved spec. Sessions, sponsors, speakers, registrant types
and discount codes go through the Swoogo API. Theme creation, registration questions and
email copy go through the Swoogo admin UI in Chrome. Every phase is verified afterward.

## Skills

| Skill | Use it when |
|---|---|
| `swoogo-build-intake` | Starting a new build, or you've been handed design files |
| `swoogo-build-execute` | A spec is approved and ready to apply |

Run intake first. Execute reads the spec it produces.

## Setup

Each person needs three things:

1. **The plugin** — installed from the `.plugin` file or the team marketplace.
2. **The Swoogo connector** (`https://mcp.swoogo.com`) — bundled with the plugin. Each
   person connects and authenticates as themselves, so Swoogo permissions and audit
   trails follow the individual. There is no shared key to distribute.
3. **The Figma connector** (optional but recommended) — lets intake pull exact colors,
   fonts and structure from client Figma files. Without it, PDF designs are read
   visually and extracted values must be confirmed by hand.
4. **The Claude for Chrome extension**, signed into Swoogo as themselves. Theme,
   question and email work happens through the browser, because the Swoogo API has no
   write access to those areas.

## Safety rules built in

These are enforced in the skills, not left to judgment:

- **Draft events only.** Both skills check event status and refuse to write to live,
  closed or archived events. Live events have public registration pages and send real
  email.
- **Themes are never edited in place.** Themes are shared account-wide across every
  event. A new theme is always created with "Copy From" pointing at a source, so other
  clients' sites are unaffected.
- **No email is ever sent.** Copy edits only. Send and test-send controls are off limits.
- **Page layout is not automated.** The Swoogo website designer is a visual canvas;
  reproducing a Figma or PDF layout through it is not reliable. Layout is reported as a
  manual step.

## Registration field scope

Fields go in one of three places, in this order of preference:

1. An account-level field already exists → restore it onto the form.
2. No account field exists, and it's needed across events or for reporting and
   integrations → create at account level.
3. No account field exists, and it's specific to this event → create at event level,
   isolated to that event.

The account currently has ~370 fields. The account field screen has a partial-match name
filter — use it to check before creating anything.

## Known limits

- The Swoogo API cannot create events. Intake creates them through the browser instead —
  by cloning the template event, or via the Event Wizard.
- Theme, colors/fonts and email copy are not returned by `get_event_bundle`, so they are
  verified by re-reading the admin UI rather than through the API.
- The UI reference in each skill was mapped on 2026-08-11. Swoogo ships UI changes; if a
  screen no longer matches, update `references/ui-flows.md`.

## Template event

**379530 — "ZZ Automated Build Template"** is a deliberately minimal draft event kept as a
clone source. Name, URL and a placeholder start date of Jan 1 2030; nothing else.

Intake asks whether the event already exists. If it doesn't, it offers to clone this
template or create one from scratch.

Do not build directly in the template, and do not use a real client event as a clone
source — client builds carry themes, questions, email copy and integrations that should
not propagate.

## Why cloning is the default

A newly created event inherits every account field marked "Active for Reg" onto its
registration form — roughly 190 fields on this account, including client-specific ones
from past builds. Swoogo has no bulk field removal, so trimming them is manual and
one-at-a-time.

Cloning inherits only the source event's form. Use it unless there's a reason not to.

Whether this can be fixed at the source by unchecking "Active for Reg" is unresolved —
it isn't known if that change is retroactive and would strip fields from live events.
Confirm with Swoogo before changing it.

## Version

0.3.0 — documents the full five-step wizard requirement, the account-field inheritance
problem, and the absence of bulk field removal.

0.2.0 — adds event creation: intake now asks whether the event exists and can clone the
template or drive the Event Wizard.

0.1.0 — first release. Covers theme creation, registration questions, sessions/sponsors/
speakers/registrant types, and email copy.
