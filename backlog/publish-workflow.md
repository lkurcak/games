[← Backlog](../BACKLOG.md)

# One publish workflow, kept here

Found in the review of 25 December 2026.

From "Create GitHub App token" on, murmur's and wizard's `web-artifact.yml` are the same 52 lines,
but for the actions' versions and the names of the two WASM files they test for. The README's
template is a third copy, and it's behind: its actions go by tag where murmur's are pinned to
commits, and it lacks the check that the copied files aren't ignored by git. A change to how a game
gets here has to be made in all three.

## What to do

- Add `.github/workflows/publish.yml` here, `on: workflow_call`, with the game's slug and the name
  of its uploaded artifact as inputs, and the App's id and private key passed in. It downloads the
  artifact, makes the token, replaces `play/<slug>/`, commits and pushes. This repo is public, so
  the games' private repos can call it, as they do forge's.
- In murmur and wizard, a job after `build-web` calls it, on main only, in place of those steps.
  Both upload the artifact already.
- In the README, the template becomes that one call.
- Two games that publish at once can still race between the pull and the push, as the README says:
  a retry there would now be written once.

Publish murmur with it before moving wizard over, whose deploy has
[something to lose](wizard-offline.md) first.
