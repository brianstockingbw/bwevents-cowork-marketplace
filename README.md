# BW Events Tech — Cowork Plugin Marketplace

Internal plugin marketplace for BW Events Tech. Team members add this repo once;
plugin updates propagate when the repo updates.

## Plugins

| Plugin | Version | Purpose |
|---|---|---|
| `swoogo-site-builder` | 0.6.5 | Standardized Swoogo event site intake and build |

## Team setup (one time)

1. Get access to this repo.
2. In Claude (Cowork or Claude Code), add the marketplace:
   - `/plugin marketplace add <repo-url-or-org/repo>`
3. Install the plugin: `/plugin install swoogo-site-builder@bwevents-cowork-marketplace`
4. Per-user connections (each person, once):
   - **Swoogo connector** — bundled with the plugin; authenticate as yourself.
   - **Figma connector** (recommended) — for exact design tokens from client Figma files.
   - **Claude for Chrome extension** — signed into Swoogo as yourself. Theme, question
     and email work happens through the browser.

## Updating the plugin

1. Edit files under `swoogo-site-builder/`.
2. Bump `version` in `swoogo-site-builder/.claude-plugin/plugin.json` (semver).
3. Update the version in the table above.
4. Commit and push. Team members pick up the new version on marketplace refresh.

## Ownership

The plugin encodes decisions learned from real builds (see the version history in
`swoogo-site-builder/README.md`). Two things need an owner:

- **UI drift** — Swoogo ships admin UI changes; when a screen no longer matches
  `references/ui-flows.md`, someone re-maps it and updates the reference.
- **The template event** — 379530 "ZZ Automated Build Template" in bwevents.swoogo.com
  is the clone source for all new builds. Keep it minimal; do not build in it.
