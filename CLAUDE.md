# tmux-projects

Jeff's tmux config and helpers, used on both the work Mac and the personal Mac.
`README.md` explains what is here.

## Changes land by pull request

- Every change reaches `main` through a pull request, from either Mac. Never
  push to `main` directly.
- Work on a branch (a construct job branch is fine), push the branch, open a
  PR against `main`. On the personal Mac, construct's `ws-close` does the push
  and the PR at close; on the work Mac, open it by hand or with that hub's tools.
- Jeff merges. Do not merge your own PR unless he says so.
- Give the full PR URL when you report one.
- Both Macs run this config live (`~/.tmux.conf` is a symlink here), so say in
  the PR how the change was tested and on which Mac.

## Conventions

- No em dashes. Use a colon, comma or parentheses.
