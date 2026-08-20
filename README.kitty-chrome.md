# ptyxis, patched for Kitty Chrome

This branch is upstream [Ptyxis](https://gitlab.gnome.org/chergert/ptyxis) at
`2ec6763` plus three commits. Kitty Chrome builds only `agent/ptyxis-agent`
from it, and uses that agent to create PTYs on the host for a kitty running
inside a Flatpak sandbox.

The packaging repo,
[io.github.kreed.KittyChrome](https://github.com/kreed/io.github.kreed.KittyChrome),
pins this branch by tag.

## Repository layout

`main` is a byte-identical mirror of upstream `main` — **never commit to it**,
not even to add this README, or every future sync becomes a merge instead of a
fast-forward. All local work lives on `kitty-chrome`.

## Syncing with upstream

```sh
git fetch upstream --prune --tags
git push origin upstream/main:refs/heads/main
git push origin --tags
git rebase --onto upstream/main <old-base> kitty-chrome
```

**Never run `git push --mirror` against this remote again.** The initial import
used it, but from here on it would delete `refs/heads/kitty-chrome` and every
`kitty-chrome-*` tag, since neither exists upstream. Selective refspecs only.

Because the packaging manifest pins a tag, a stale mirror can never break a
build. Syncing is a deliberate act, done when you want to move the pin.
