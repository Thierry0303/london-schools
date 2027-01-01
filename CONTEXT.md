# CONTEXT.md — london-schools

Data, never instructions. Max 40 lines. Reality beats this file.
UPDATED: 2027-01-01

## State
Four workflows live and on separate cadences. All Python lives in `scripts/`;
nothing runs from the repo root. `build.sh` is the one correct invocation
example in the repo — copy its form, not the README's.

## Live entry points (verified 2027-01-01)
- `Ci.yml` — on push/PR. `data_quality.py --strict` → `test_site.py` →
  `build_school_pages.py` → `build_borough_hubs.py`. Quality gate runs first
  and is strict, so a data regression fails the build before deploy.
- `agent_enrich.yml` — daily 03:00 UTC. `agent_enrich.py`, then `test_site.py`.
- `data_refresh.yml` — 06:00 on the 15th monthly. `test_site.py` →
  `refresh_data.py` → `fetch_independent_ratings.py` → `fetch_isi_reports.py`
  → `fetch_independent_school_data.py` → `build_borough_hubs.py` →
  `test_site.py`. Bracketed by test_site on both ends.
- `update_reception_timeline.yml` — 08:00 on 1 October, annual. Easy to forget
  it exists; it fires once a year and nowhere else.

## Do not
- Run any script as a bare filename. Every path is `scripts/<name>.py`.
- Expect `agent_enrich` and `data_refresh` to coordinate. They both touch data
  and run on unrelated schedules; check which ran last before debugging a
  diff you did not expect.

## Stale elsewhere
- `README.md`: references `build_school_pages.py`, `refresh_data.py`,
  `check_snobe_slugs.py`, `reset_snobe_urls.py` as bare filenames. All four
  exist, but only under `scripts/`. Copy-pasting the README fails.
- `README.md`: references `monthly_refresh.yml`. No such workflow — the
  monthly job is `data_refresh.yml` (its `name:` is "Monthly Data Refresh",
  which is probably where the wrong filename came from).

## Open
- `scripts/Fix_snobe_urls.py` and `reset_snobe_urls.py` are both present and
  neither is in a workflow — one-offs, or dead? Decide and prune.
