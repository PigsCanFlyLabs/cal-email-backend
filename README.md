# cal-email-backend — DEPRECATED

**Status: superseded. Nothing in this repo was ever deployed. Consider
archiving it on GitHub (Settings → Archive this repository).**

This repo was a short-lived experiment (Jan–Feb 2023): a "Ray based backend
for calendar and email magic." It consisted of git-subtree copies of two
other repos plus deployment scaffolding that was copy-pasted from other
projects and never wired up:

- `backend/web` — subtree copy of pcfweb (the pigscanfly.ca site)
- `backend/web/cal_sync_magic` — subtree copy of
  [cal-sync-magic](https://github.com/PigsCanFlyLabs/cal-sync-magic)
- `run.sh` — Ray job launcher borrowed from spacebeaver; it invoked a
  `messaging/main.py` that never existed in this repo
- `.github/workflows` — an unedited copy of spark-testing-base's CI
- `check.sh` — pointed at a `backend.pcf_web.src.config.settings` module
  that never existed here

The first line of this README previously read, in full: *"eh I don't think
I need this we'll just use replicas of django."* That was the right call —
the subtree copies went stale immediately (they predate cal-sync-magic's
`forms.py` and migrations 0015+, and pcfweb's Django 5.2 upgrade), and the
only deploy manifest in here was pcfweb's own.

## Where things live now

- **pigscanfly.ca site**: pcfweb, which installs cal-sync-magic as an
  optional dependency at build time — no vendored copies.
- **Calendar sync Django app**: cal-sync-magic (single source of truth).
- **Cross-account calendar syncing** (the original goal): being evaluated
  against [keeper.sh](https://github.com/ridafkih/keeper.sh) instead of
  finishing a bespoke sync engine.

Everything removed from this repo is preserved in git history.
