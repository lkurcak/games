[← Backlog](../BACKLOG.md)

# The next deploy of wizard takes away its offline play

Found in the review of 25 December 2026.

`616546d` (31 May, "pwa") added these to `play/wizard/` by hand, after wizard's last deploy
(`e745930`, 22 May):

- `sw.js`, `manifest.webmanifest`, `favicon.svg`, `icon-192.png` and `icon-512.png`
- in `index.html`, the theme color and the links to the icon and the manifest
- in `main.js`, `registerServiceWorker()` and the call to it

wizard's repo has none of it, on any branch. Its `web-artifact.yml` runs
`rm -rf "games-hub/play/wizard"` and copies its own build in, so the next deploy deletes the five
files and undoes the two edits: no icon, no installing, and no offline play for a new visitor.
murmur's are in its own repo, under `web/`, so its deploys keep them.

It hasn't happened only because wizard hasn't deployed since. Its main fails its build for now, so
the deploy that does this may be the one that fixes that.

## What to do

In wizard's repo, before that fix or with it:

- Copy the five files from `play/wizard/` into `web/`, and make the two edits in `web/index.html`
  and `web/main.js`. `git diff e745930 616546d -- play/wizard` here shows all of it.
- `scripts/build-web.mjs` copies `web/`'s files by name: add the five.
- Add `sw.js` and `manifest.webmanifest` to "Verify web artifact" in `web-artifact.yml`.
- Leave the `id` out of the manifest: see [the app ids](app-ids.md), if that's still open.

If a deploy came first, the files are in this repo's history, at `616546d`.
