# tlxq

The GitHub profile README (public, shown on github.com/tlxq). Facts and names come from cv.tex.

## Rules
- One branch and one PR per change (squash). No GitHub checks (Actions is off): the pre-push hook runs `mise run check` on the PC, and the PR says it passed.
- `mise run check` is the whole check. `mise run format` formats.
- Safe to make public at any time: test and seed data are made up (names, emails, a neutral public place). Real
  accounts, family, home and device names never go in files, commit messages, issues or PR text. Pictures in this repo (the README header) live in `assets/` and come from demo data. `tools/public-guard` checks this at every commit.

## Pointers
- Run it: nothing to run; GitHub renders README.md.
- Deploy: a push to main is live on the profile.
