# AGENTS.md

Read `~/git/personal/slopbro/TV-HANDOVER.md` first for the TV's IP/SSH
access, CDP, root exec bridge, and standing rules. This file covers what's
specific to this repo.

## What this is

TV-native UI for remapping LG Magic Remote buttons. Different architecture
from the other 4 apps in this project: TypeScript/Vite build (not a plain
static HTML wrapper), wraps upstream
[magic_mapper](https://github.com/andrewfraley/magic_mapper) unmodified and
pinned (`vendor/`).

## Build

Requires [Nub](https://nubjs.com/) 0.7.5+ and Node.js 24+.

```sh
nub ci
nub run check     # format:check + lint + typecheck + python tests
nub run package   # produces the .ipk in dist/
nub run manifest  # release manifest + repo.json, both beside the ipk in dist/
```

Version is auto-derived from the release tag by CI (same pattern as
f1tv-webos/family7-webos/grandprixradio-webos) — don't hand-bump
`appinfo.json`'s version for a release.

## Rules

- **Central app list:** this app is in `../webos-apps` (one Homebrew Channel repository for all our webOS apps). It is updated by hand:
  after every release here, run `ghm workflow run update.yml --repo ArnoldDeRuiter/webos-apps` (`ghm` is `gh` as ArnoldDeRuiter). When this repo is renamed, removed or made private, update `apps.json` there by hand.
- Never `git push` — Captain pushes himself.
- Don't modify anything under `vendor/` — upstream `magic_mapper` is
  intentionally unmodified and pinned.
