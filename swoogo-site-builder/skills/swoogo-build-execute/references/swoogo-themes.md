# Swoogo Themes — How They Work

Source: the in-editor Help dialog (Account Hub → Themes → edit → Help) plus direct
inspection of the "z - Template Base Theme" layout, 2026-08-12.

## Theme anatomy

A theme is edited at `/loggedin/theme/update?id=<themeId>` and consists of:

| Part | What it is |
|---|---|
| Bootstrap Version | Fixed at creation (existing BWEvents themes are Bootstrap 3) |
| CSS | `styles.css` (main stylesheet) and `colors.css`; Primary/Accent color pickers |
| Layouts | HTML templates defining page structure — the heart of the theme |
| Assets | Uploaded images/JS/CSS; each gets a URL to reference in HTML |
| Color & Font Settings | Named settings exposed to Design Options in the event builder |
| Version History | Rollback for theme edits — use it before big changes |

Simple per-event tweaks happen in the event's Design Options; full customization
happens here, account-wide.

## Layouts and how pages use them

A theme contains one HTML layout per "page structure" the builder can offer. When
someone creates a page on the event website, they pick which layout it uses.

| Layout | Default use |
|---|---|
| Landing Page | Home page (big hero image) — used by Home automatically if present |
| Standard Page | Every non-home page — smaller header |
| Short Header Page | Registration pages — minimal/no header, focus on content |
| Custom layouts | Any name; selectable per page like the built-ins |

Different look and feel per page = multiple layouts in the theme. A theme must
include an HTML layout for each header type it supports.

## The tag system (this is what makes drag-and-drop work)

Layouts are plain HTML plus Swoogo tags. Tags mark where the theme engine injects
site machinery and where event builders can add content on the canvas.

**Mandatory on every layout:**

| Tag | Inserts |
|---|---|
| `{logo}` | Event name or uploaded logo (user chooses) |
| `{mobile-logo}` | Mobile-only logo variant |
| `{menu}` | Site menu |
| `{content}` | The main content area |
| `{footer}` | Site footer |

**Optional:**

| Tag | Inserts |
|---|---|
| `{social}` | Social icons |
| `{title:header-title}` | Editable headline placeholder |
| `{text:header-paragraph}` | Editable paragraph placeholder |
| `{button:header-button}` | Header call-to-action button |

**Custom tags** — create as many as needed, each with a unique meaningful name:

| Tag | Creates |
|---|---|
| `{title:NAME}` / `{text:NAME}` | Editable text area |
| `{content:NAME}` | **An area users can drag content elements into** |
| `{image:NAME}` | Editable image slot |
| `{slideshow:NAME}` | Image slideshow |
| `{alert:NAME}` | Alert/banner text area |

**Attributes** (on `{title}`, `{text}`, `{button}`; `global` works on all):

- `global="true"` — content is set once and flows to all pages, instead of per page
- `default="..."` — placeholder text; supports merge fields, e.g.
  `{text:location global="true" default="*/event-location/*"}`

## The placeholder principle (house rule)

**Layout HTML carries structure and placeholder defaults only — never real content.**

When building a theme from a Figma or PDF: take the *structure* (regions, header
style, colors, fonts) into the layout and CSS, and mark every content region with a
custom tag and a generic `default`. The actual copy, images, and blocks are added by
the event builder on the front-end canvas, not hard-coded in the theme.

This is what keeps a theme reusable across events and keeps the drag-and-drop
canvas useful. A theme with baked-in content defeats the system.

## How tags render (style these, not h1/p)

Custom tags do not render as semantic HTML elements. Verified on a live site:

```html
{title:hero-title}  →  <div class="widget swoogo-title"><div class="title">…</div></div>
{text:hero-sub}     →  <div class="widget swoogo-text"><div class="paragraph">…</div></div>
{button:NAME}       →  .swoogo-button with an inner .btn
```

So CSS must target `.swoogo-title .title`, `.swoogo-text .paragraph`, etc. Selectors
like `#hero h1` match nothing.

Other rendering behavior, verified:

- A `default="*/merge-field/*"` renders the raw merge text in the designer canvas when
  the event has no value for that field (e.g. no location set). Prefer plain-text
  defaults unless the merge field is guaranteed to be populated.
- A tag with no content and no default shows "NO TEXT SPECIFIED" in the designer but
  renders nothing on the public site. Harmless, but give buttons a default label to
  keep the canvas readable.
- Before styling work, **check the active theme** via Design Options → Choose Theme
  (Active Theme banner) rather than assuming — another team member may have changed
  the selection outside this session.

## Other patterns

**Editable background image:** define `.site-background` in CSS with a default
`background-image`, and include `<div class="site-background"></div>` in the layout.
The builder then exposes a Choose Image control in Design Options.

**Assets:** upload via the Assets panel, click the file to get its URL, reference it
normally (`<script src="ASSET_URL"></script>`, `url('ASSET_URL')`, etc.).

## Reference skeleton (BWEvents "z - Template Base Theme", Standard Page)

```html
<!DOCTYPE html>
<html lang="en-US">
<head>
</head>
<body>
<div id="nav-wrap">
  <div class="header"><div class="container">{logo}</div></div>
  <nav class="navbar navbar-default navbar-static-top">
   <div class="container">
    <div class="navbar-header">
      <button aria-controls="navbar" aria-expanded="false" data-target="#navbar"
              data-toggle="collapse" class="navbar-toggle collapsed" type="button">
        <span class="sr-only">Toggle navigation</span>
        <span class="icon-bar"></span><span class="icon-bar"></span><span class="icon-bar"></span>
      </button>
      {mobile-logo}
    </div>
    <div class="collapse navbar-collapse" id="navbar">{menu}</div>
   </div>
  </nav>
</div>
<div id="main-wrap"><div class="container">{content}</div></div>
<div id="footer-wrap"><div class="container">{footer}</div></div>
</body>
</html>
```

Note the shape: semantic wrappers (`nav-wrap`, `main-wrap`, `footer-wrap`), Bootstrap 3
navbar, all five mandatory tags, zero hard-coded content.

## Build workflow for a new theme

1. Create at `/loggedin/theme/create` — name it `<Client> <Event> <Year>`, **Copy From**
   the base theme (BWEvents standard: "z - Template Base Theme"). Never edit a theme
   another event uses.
2. Edit CSS for brand colors/fonts; add or modify layouts using the tag system; upload
   assets as needed. Custom `{content:NAME}` regions wherever the design needs
   drag-and-drop areas.
3. **Save Theme** (editor does not autosave).
4. Assign to the draft event: event → Website designer → Design Options → Choose Theme.
5. Preview on the draft event site and iterate. Version History is the rollback.

Theme styling (colors, fonts, buttons, headers) is a code task and automates well.
Page *content* on the canvas remains a human task — see the placeholder principle.

## Responsive (mobile + tablet are part of every theme)

BWEvents themes are Bootstrap 3, so the grid breakpoints are:

| Range | Bootstrap tier | Treat as |
|---|---|---|
| < 768px | `xs` | Mobile — navbar collapses to hamburger here |
| 768–991px | `sm` | Tablet |
| 992–1199px | `md` | Small desktop |
| ≥ 1200px | `lg` | Desktop |

**Source of truth:** Figma mobile/tablet frames when the spec has them. Otherwise
derive a best approximation from the desktop design and flag it as such.

Standard approximation when no frames exist:

- Display type scales down roughly 40–50% on mobile (e.g. 64px hero → 32–36px),
  20–25% on tablet. Keep line-height ≥ 1.1 on large type.
- Multi-column sections stack to single column on mobile.
- Flex header rows revert to stacked blocks below 768px; the Bootstrap hamburger
  handles the menu — do not break `.navbar-toggle` behavior.
- Buttons go full-width or near it on mobile; tap targets ≥ 44px tall.
- Hero `min-height` drops on mobile (e.g. 62vh → 40–48vh) so content isn't pushed
  below the fold.
- Generous section padding shrinks (e.g. 70px → 40px vertical).

Write these as `@media (max-width: 767px)` and `@media (min-width: 768px) and
(max-width: 991px)` blocks in styles.css.

**Verification is mandatory at all three widths.** The website designer toolbar has
desktop/tablet/mobile preview toggles (top right); the public draft URL can also be
loaded at narrow viewport widths. A theme isn't done until desktop, tablet, and
mobile all render correctly — check the hamburger opens, the hero type fits, and
nothing overflows horizontally.

## Canvas drag-and-drop: tested, not automatable

Adding content elements to a page was tested directly (2026-08-12): a native drag
gesture, a stepped JavaScript mouse-event simulation, and a repeat trusted drag all
failed to complete the drop. The element palette lives in the parent document while
the page canvas is an iframe; jQuery UI's cross-frame drop never fires for synthetic
input. The drag *appears* to start (the panel hides) but nothing lands.

Do not attempt to automate the canvas. If a page needs content elements placed,
report it as a manual step. What the theme CAN pre-place: editable placeholder
regions via `{title:}`/`{text:}`/`{content:}`/`{image:}` tags in the layout, which
render immediately without any dragging.
