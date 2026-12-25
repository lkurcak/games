[← Backlog](../BACKLOG.md)

# The hub, wizard and murmur are one app to a browser

Found in the review of 25 December 2026.

A browser tells installed apps apart by the manifest's `id`, and resolves it against the origin of
`start_url`, not against the manifest's own address as it does `start_url` and `scope`. So the hub's
`"../../"` and the games' `"."` all lose their path. Chromium's `Page.getAppId`, asked on the live
pages:

| Page | App id | Without an `id` it would be |
|---|---|---|
| `/games/` | `https://lkurcak.github.io/` | `/games/` |
| `/games/play/wizard/` | `https://lkurcak.github.io/` | `/games/play/wizard/` |
| `/games/play/murmur/` | `https://lkurcak.github.io/` | `/games/play/murmur/` |

With one id, a browser that goes by it takes the second one installed for the first. Installing two
of them side by side wasn't tried: that needs a browser with a screen.

## What to do

Delete the `id` line, so that it defaults to `start_url`:

- the hub: `assets/favicon/site.webmanifest`
- murmur: `web/manifest.webmanifest` in its own repo, as a deploy replaces the copy here
- wizard: `play/wizard/manifest.webmanifest`, or its own repo once
  [its offline files](wizard-offline.md) are there

Then ask `Page.getAppId` again on the three pages. An app installed under the old id counts as
another app from then on, and may have to be installed again.

Any app that isn't at the root of its domain can get this wrong, and `forge web` reads the manifest
already: it could fail an `id` that resolves to another path than `start_url`. Raise it in forge's
backlog with this.
