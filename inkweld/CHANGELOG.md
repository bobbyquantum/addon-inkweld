# Changelog

## 1.0.0-beta.13

- Runs [Inkweld 1.0.0-beta.13](https://github.com/bobbyquantum/inkweld/releases/tag/v1.0.0-beta.13).

## 1.0.0-beta.12

- Runs [Inkweld 1.0.0-beta.12](https://github.com/bobbyquantum/inkweld/releases/tag/v1.0.0-beta.12),
  and with it the changes from
  [1.0.0-beta.10](https://github.com/bobbyquantum/inkweld/releases/tag/v1.0.0-beta.10) and
  [1.0.0-beta.11](https://github.com/bobbyquantum/inkweld/releases/tag/v1.0.0-beta.11),
  which this app skipped.
- The Docker warning at the top of Inkweld's release notes doesn't apply here.
  This app has always kept texts, pictures and accounts in its data folder,
  which stays in place across updates and is part of its backups.
- After updating, reload Inkweld wherever it is still open, so that no window
  keeps running the old version.
- Security fixes for projects shared with a public link: visitors no longer
  get published files that aren't shared with Anyone, hidden comments, or
  activity about collaborators and published files.
- Fixes several ways to lose writing: blank character sheets replacing
  filled-in ones, edits made at the same time duplicating the project tree,
  and canvas layers disappearing when a canvas is reopened or changed on two
  devices.
- Deleted items go to a Trash you can restore them from.
- Projects can have a home page you lay out yourself, element templates can
  have prose and canvas tabs, and timelines are redesigned with date pickers.
- Four animated backgrounds, with Highlands as the new default. Pick another
  in your settings if you prefer a still one.
- MCP clients on the direct port can read, reply to and resolve comments, and
  no longer cut a document short when its text contains a "<".

## 1.0.0-beta.9

- Runs [Inkweld 1.0.0-beta.9](https://github.com/bobbyquantum/inkweld/releases/tag/v1.0.0-beta.9),
  and with it the change from
  [1.0.0-beta.8](https://github.com/bobbyquantum/inkweld/releases/tag/v1.0.0-beta.8),
  which this app skipped.

## 1.0.0-beta.7

- Runs [Inkweld 1.0.0-beta.7](https://github.com/bobbyquantum/inkweld/releases/tag/v1.0.0-beta.7).
- The sidebar no longer tries to install Inkweld's offline service worker,
  which Home Assistant ingress can't serve. That stops the 404 for
  `/index.html` logged on the first visit and the failed install retried on
  every load. The direct port keeps the service worker.
- Public project links now have an on/off switch in Project Settings →
  Collaboration, and the owner chooses whether visitors see comments and
  activity. Read-only viewers can scroll documents, and visitors see media
  thumbnails. As before, visitors outside Home Assistant need the direct
  port.
- MCP clients on the direct port can read, edit and roll time systems and
  random generators.

## 1.0.0-beta.6

- Runs [Inkweld 1.0.0-beta.6](https://github.com/bobbyquantum/inkweld/releases/tag/v1.0.0-beta.6),
  and with it the security fixes from
  [1.0.0-beta.5](https://github.com/bobbyquantum/inkweld/releases/tag/v1.0.0-beta.5),
  which this app skipped. They fix several high-severity issues in sync,
  sign-in and accounts, so update soon.
- Project owners can share a live, read-only view of a project with a public
  link (Project Settings → Collaboration). Visitors outside Home Assistant can
  only open it through the direct port: the address the sidebar shows asks
  them to sign in to Home Assistant.
- The No AI / Allow AI choice is kept on your account, and dragging in the
  project tree no longer collapses folders.

## 1.0.0-beta.4

- Runs [Inkweld 1.0.0-beta.4](https://github.com/bobbyquantum/inkweld/releases/tag/v1.0.0-beta.4).
- Disabling or rejecting an account, resetting its password or recovering its
  passkey now disconnects any apps linked to it over MCP. Worth updating for
  if you use MCP clients on the direct port.
- Canvases have new text and effect options, and MCP clients can read and draw
  on them. PDF export works offline.
- Inkweld's new OpenID Connect sign-in isn't offered here: Home Assistant signs
  people in.

## 1.0.0-beta.3

- Runs [Inkweld 1.0.0-beta.3](https://github.com/bobbyquantum/inkweld/releases/tag/v1.0.0-beta.3).
- Fixes the Inkweld server silently dropping document edits. After updating,
  documents it lost come back when a device that still has them opens them or
  runs Sync All.

## 1.0.0-beta.1

- Runs [Inkweld 1.0.0-beta.1](https://github.com/bobbyquantum/inkweld/releases/tag/v1.0.0-beta.1),
  the first beta of Inkweld 1.0. The image is now pinned to that release
  instead of following Inkweld's development builds.
- The direct port is described for what it's for now: opening Inkweld outside
  the sidebar and MCP clients (Inkweld's desktop and Android apps are gone).

## 0.1.0-dev.2

- Removed config keys the app linter flags (boot, startup, watchdog);
  health checks come from the image's Docker HEALTHCHECK.

## 0.1.0-dev.1

- Prototype: Home Assistant ingress with automatic sign-in for HA users,
  admin list option, optional direct port.
