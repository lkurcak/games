# Backlog

## Now

## Later

- [The next deploy of wizard takes away its offline play](backlog/wizard-offline.md): its service
  worker, app manifest and icons were added here by hand, and a deploy replaces the folder with
  what wizard's repo builds, which has none of them. Move them there.
- [One service worker, written at the deploy](backlog/one-service-worker.md), in place of three copies
  with lists kept by hand. On a connection that hangs, neither the hub nor murmur opens within 40 s,
  though all of it is in the cache: they wait for the network first.
- [The hub, wizard and murmur are one app to a browser](backlog/app-ids.md): the `id` in each app
  manifest comes out as `https://lkurcak.github.io/`. Drop the `id` from all three. `forge web`
  could check it.
- Light: a failed deploy can't be rerun: its one job uploads the site a second time, and `deploy-pages`
  refuses two (run 51715514551, 25 Dec). Upload in one job and deploy in the next, as auburn and t-lang
  do, so that only the second is rerun. Till then, start a new run: `gh workflow run deploy-pages.yml`.
- Check the site before `deploy-pages.yml` uploads it: that `games.json` parses, that each game in
  it has its page and icon, and that every file a `sw.js` lists is there. Nothing does, and one
  file missing from the list leaves a new visitor with nothing offline (tried in Chromium).
- [One publish workflow, kept here](backlog/publish-workflow.md), for the games to call: murmur and
  wizard each have the same 52 lines of it, and the README a third copy that's behind both.
- Light: `sw.js` lists the launcher's icons by hand, which the README's "Add A Game" doesn't say, so
  a new game's icon is broken offline after a first visit. Have it take them from `games.json`. In
  the same change, drop what `app.js` still reads and `games.json` never had (`cover`, a bare list),
  and add `sw.js` and `assets/` to the README's layout.

## Done

- games had its second review, which left two findings, under Later.
- Every pull request has its title checked, by forge's shared workflow, and Dependabot moves the
  actions' pins once a month.
- A review of games, its first: five findings, under Later.
