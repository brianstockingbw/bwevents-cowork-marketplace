# Swoogo Admin UI Reference

Mapped 2026-08-11 against account `bwevents.swoogo.com`. Verify screens still match
before relying on coordinates or labels — Swoogo ships UI changes.

Base: `https://www.swoogo.com`

The app appends a `uid=` query param. It is not required on inbound navigation.

---

## URL patterns

### Event-scoped

| Screen | URL |
|---|---|
| Event dashboard | `/loggedin/event/view?id=<eventId>` |
| Event setup / details | `/loggedin/event/update?id=<eventId>` |
| Registration form (questions) | `/loggedin/question/index?eventId=<eventId>` |
| Registration form — Inactive tab | `/loggedin/question/index?eventId=<eventId>&deleted=1` |
| Website designer | `/loggedin/website/index?id=<eventId>` |
| Automated emails | `/loggedin/email/automated?eventId=<eventId>` |
| Edit single email | `/loggedin/email/update?eventId=<eventId>&id=<emailId>&type=automated&module=main` |
| Invitation lists | `/loggedin/invitation-list/index?eventId=<eventId>&module=main` |
| Manage (utilities) | `/loggedin/event/manage?eventId=<eventId>` |

### Account-scoped

| Screen | URL |
|---|---|
| Themes list | `/loggedin/theme/index` |
| Create theme | `/loggedin/theme/create` |
| Contact/Registrant fields | `/loggedin/account-question/index` |

Account nav: left sidebar → **Customize Fields** (Contact/Registrant, Events, Sessions,
Hotels, Sponsors, Meetings), **Themes & Assets** (Themes, Images, Files, Fonts,
JavaScript Snippets, Twig Templates, Chat Theme), **API & Integrations** (Integrations,
Virtual Integrations, Webhooks, API Keys).

---

## Creating events

The connector cannot create events. Both routes below are browser-only.

### Template event

**379530 — "ZZ Automated Build Template"** (`zz-automated-build-template`, draft,
folder Events > Brian Stocking, free, start date Jan 1 2030).

Deliberately minimal: name, URL and start date only. No registrant types, sessions,
form customization or theme. Cloning it gives a clean start with nothing inherited from
a real client build.

The Jan 1 2030 start date is an intentional placeholder — a clone that still shows 2030
has not been configured yet.

**Do not build directly in the template.** Clone it.

### Clone Event

Event → **Manage** (`/loggedin/event/manage?eventId=<eventId>`) → **Clone Event**
(`/loggedin/event/clone?id=<sourceId>`).

The clone form accepts, in one screen: **Event Name, Folder, Custom Domain, Event
Website URL, Start/End Date and Time, Timezone, go-live scheduling, close date,
redirect**, plus custom event fields (Event Type, Zoom ID, HopinCode, CE Credits,
Crowd Compass ID...), registration invite/cancellation email templates, and event
thumbnail.

**Not on the clone form: Description.** (Verified 2026-08-12.) Collect the description
during intake and set it immediately after cloning at Event Setup → Event Details
(`/loggedin/event/update?id=<newId>`), as part of the same creation step.

Set the real event dates on the clone form itself — this replaces the template's
Jan 1 2030 placeholder at creation time.

**Cloning is asynchronous.** Submitting shows a "Waiting to Clone" queue page
(`/loggedin/event/clone-progress?eventId=<newId>`) with the new event ID; typical wait
is under a minute. Verify with `swoogo_get_events(event_id)` before doing anything to
the new event.

Never clone a real client event as a starting point — client builds carry themes,
questions, email copy and integrations that should not propagate.

### Event Wizard (create from scratch)

`/loggedin/wizard/details` — reachable via top nav Events → Create Event.

Five steps, each with its own URL:

| Step | URL |
|---|---|
| Event Details | `/loggedin/wizard/details?eventId=<eventId>` |
| Registrant Types | `/loggedin/wizard/reg-types?eventId=<eventId>` |
| Sessions | `/loggedin/wizard/sessions?eventId=<eventId>` |
| Registration Form | `/loggedin/wizard/questions?eventId=<eventId>` |
| Theme | `/loggedin/wizard/theme?eventId=<eventId>` |

**All five steps must be completed.** Saving step 1 creates the event but leaves it
inaccessible — `/loggedin/event/view?id=<eventId>` redirects back into the wizard until
a theme is chosen on the final step. Choosing the theme completes setup and drops into
the website designer.

To resume an incomplete event, use `eventId=` (not `id=`). Passing `id=` opens a blank
wizard for a *new* event instead.

Required fields on step 1: **Event Name**, **Event Website URL** (slug), **Start Date**.
Also there: Free/Paid toggle, Folder, Custom Domain, timezone, go-live scheduling.

Steps 2–4 can be passed through with **Next** without adding anything. A default
"Attendee" registrant type is created automatically.

Two known traps:

- **Start Date format.** Typing `MM/DD/YYYY` fails validation with "The format of Start
  Date is invalid." The datepicker reformats to `Mon D, YYYY` on blur. Type the date,
  click away, then save.
- **Silent save failure.** On validation error the page scrolls to top with no visible
  message; the error text sits inline further down. Always confirm creation with
  `swoogo_find_event` rather than trusting the screen.

---

## Session timeouts

Swoogo expires idle sessions and redirects to `id.swoogo.com` for re-login. This can
happen mid-form and will discard unsaved input.

If a login or OAuth authorization screen appears, stop and ask the user to log in
themselves. Do not interact with authorization or consent screens. Re-verify any
in-progress work afterward.

---

## Themes

Themes are **account-wide**. The event picker only selects; it does not create.

Event → Website designer → paintbrush icon → **Design Options**:
Choose Theme, Colors & Fonts, Favicon, Edit System Alerts, Navigation.

The Choose Theme dialog confirms: new themes are added at Account Hub → Themes.

### Create Theme form (`/loggedin/theme/create`)

| Field | Notes |
|---|---|
| **Name** | Required |
| **Bootstrap Version** | Defaults to "Default"; most existing themes are Bootstrap 3 |
| **Copy From** | Defaults to "Basic Template" — set this to the source theme |

Save returns to the themes list.

**Never edit a theme in place.** The list is shared across every event in the account.

---

## Registration questions

Screen: `/loggedin/question/index?eventId=<eventId>`

Table grouped by page.

- Columns: Field Name, Type, Visible, Required, Admin Only
- Row actions: automation, edit, clone, delete (`/loggedin/question/delete`)
- Page actions: **Edit Page**, **Add Field To Page**
- Top-level: **+ Create Page**, **Automations**
- Tabs: **Active** / **Inactive**

### No native bulk removal

Swoogo provides **no bulk field removal**. Deletion is one row at a time.

If a "Bulk Remove Fields" button appears in this account, it is a locally-injected
customization belonging to an individual user — not a Swoogo feature. Do not rely on it
and do not instruct users to use it; most will not have it.

Do not attempt to script mass deletion by calling the delete endpoint in a loop. It was
tried and did not work — the requests do not delete, and a long loop freezes the page.
When many fields need removing, tell the user it is a manual task and let them decide
how to handle it.

### New events inherit account fields

A newly created event does **not** start with an empty form. Every account field marked
**Active for Reg** is added automatically. On this account that was **189 fields** on a
brand-new event, including client-specific ones (SF Mailing State, Adobe Speakers,
Google Cloud Next fields, flight and speaker fields).

This is the strongest reason to **clone rather than create from scratch**. A clone
inherits the source event's form; a new event inherits everything.

Fixing this at the source would mean unchecking "Active for Reg" on account fields. It
is not known whether that is retroactive — i.e. whether it strips fields from events
already using them. Do not change it without confirming with Swoogo first.

### Field types — Add Field To Page (event level, 18)

Single Line of Text, Multiple Lines of Text, Radio Buttons, Dropdown List, Rating,
Checkboxes, Email Address, Number, URL, Date, Time, Phone Number, Quantity,
Session Picker, Header/Text, File Upload, Captcha, Masked Input.

This control only creates new fields. It does not offer reuse.

### Inactive tab — the reuse mechanism

In-app help text:

> "These are fields that have been deleted from this event. New fields created for your
> whole account also appear here initially. Click 'restore' next to a question to add it
> back to your form."

Each row has a **Restore** button. Restore attaches an existing field to the form.

**Important:** this list mixes account-level fields with fields previously deleted from
this specific event. They are not the same. Confirm which before restoring.

---

## Account-level fields

Screen: `/loggedin/account-question/index`
Nav: Customize Fields → Contact/Registrant → **Fields**

In-app help text:

> "These fields apply to all contacts and registrants across your entire account. They
> are for collecting information that you want to be able to report on and share across
> multiple events.
> Fields that are specific to a single event — for example, 'Would you like to attend the
> awards dinner on Thursday evening?' — should be created within the relevant event."

### Structure

- Columns: Field Name, Field Type, Active on Contacts, Active for Reg,
  Active for CFS Speakers, Active for CFS Sign-up
- Row actions: edit, delete
- Top-level: **+ Add Field**, filter row (name text search + per-column dropdowns)
- Paginated: 50 rows/page. Additional pages at `?page=N`.

### Searching for an existing field

Use the **name filter** on this screen — it does partial matching. This is much faster
and less brittle than paging through the full list. Search synonyms and partial terms,
not only the exact requested label.

### Field types — Add Field (account level, 14)

Single Line of Text, Multiple Lines of Text, Radio Buttons, Dropdown List, Rating,
Checkboxes, Email Address, Number, URL, Date, Time, Phone Number, File Upload,
Masked Input.

Account level omits Quantity, Session Picker, Header/Text, and Captcha — those are
form-layout constructs and exist only at event level.

### Inventory as of 2026-08-11

370 account fields, 344 distinct names, 13 duplicate names, 13 unnamed fields.

There is a setting on this screen: *"Show a popup on forms in Event Setup when new
questions are added to the account?"* — currently off.

---

## Emails

Screen: `/loggedin/email/automated?eventId=<eventId>`

Grouped by trigger, e.g. "Registration is confirmed (Registration Confirmation)",
"Registration is abandoned (Incomplete Registration)".

Per row: Name, Subject, Sender, Built With, Send To Everyone?, and actions
(edit, clone, **send test — do not use**, delete).

### Edit screen sections

- **General Details** — Triggered When (read-only), Name, Notes, Enable Dark Mode,
  Send Test Email (do not use), **Show History**
- **Sender, CC & BCC** — From Name, From Email, Reply To, CC Email To
- **Subject** and **Body** — rich text editor with merge-field dropdowns
  (Event / Registrant / Email / Transaction)
- **Send Under The Following Conditions**

### Merge field syntax

Type these directly into the body rather than using the dropdowns:

```
*/event-name/*
*/registrant-fullName/*
*/registrant-id/*
*/link:registrant-confirmationUrl:Click here to review or update your registration/*
```

### Draft-mode safety property

While an event is in draft, automated emails only send to email addresses of users in
the account. This restriction lifts when the event goes live. This is a safeguard, not a
substitute for care.

---

## Website designer — do not automate

Event → Website designer is a visual drag-and-drop canvas with positioned, resizable
blocks. Reproducing a Figma or PDF layout through it is not reliable.

Use it only to open Design Options (theme, colors and fonts, favicon, navigation).
Report layout work as a manual step.

---

## Capability boundary

The Swoogo connector has **no** write tools for:

- creating events
- themes
- email copy
- registration questions / custom fields

Those are browser-only. The connector does write sessions, sponsors, speakers,
registrant types, discount codes, registrants, and contacts — and `get_event_bundle`
is the verification source for all of them.
