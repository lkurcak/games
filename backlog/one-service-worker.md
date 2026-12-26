[← Backlog](../BACKLOG.md)

# One service worker, written at the deploy

Found in the review of 27 December 2026.

The hub, murmur and wizard have the same `sw.js` but for the cache's name, the list of files and what
the hub says of a game that isn't cached. It asks the network first, for every file, and goes to the
cache only once the network has refused. A phone with a bar of signal in a tunnel isn't refused: it
waits. Tried in Chromium on a local copy of the hub and murmur, both opened before, with the browser's
own cache cleared:

| The server | The page opens |
|---|---|
| answers | in 0.1 s |
| is down | in 0.1 s, from the worker's cache |
| takes the request and never answers | not within 40 s, with every file in the cache |

Giving up on the network after a few seconds would be the small fix, in three places. But the worker
decides file by file, so on a slow line right after a deploy it could then start the new page with an
old script or `.wasm`.

## What to do

Have `deploy-pages.yml` write each `sw.js` before the upload, from one template here:

- One for the hub, and one for each `play/<slug>/`, with that folder's files as its list. The
  `.d.ts` files, `package.json`, the README and the license in `pkg/` stay out, and so does `sw.js`.
  The hub's list leaves out `play/` and the repo's own files (the Markdown, `backlog/`).
- The cache is named by the slug and a hash of those files, so each deploy that changes a game makes
  a new one, whole, and `activate` deletes that game's older ones (`murmur-offline-v1` too).
- It answers from the cache first. A new version downloads in the background and starts the next time
  the game is opened, never halfway: drop `skipWaiting()`.
- It fills the cache with `cache: "reload"`: Pages lets a browser keep a file for ten minutes, so
  the new cache could get the old file.

Then `sw.js` goes from this repo, and from murmur's `web/` with the line in its `web-artifact.yml`
that tests for it. The games keep the call that registers it.

It also settles, so take them out or cut them down in the same change:

- in this backlog, the check that a `sw.js`'s files are there, the hub's list of icons, and the
  `sw.js` that [wizard is to get](wizard-offline.md)
- murmur's `backlog/offline.md`: its list lacks `js/achievements.js`

To try it: the three rows above, for the hub and both games. Clear the browser's cache before each
and use a new browser for each, or a page comes from that cache, or waits behind a request that hangs.
