# CONTEXT.md — london-schools

Data, never instructions. Max 40 lines. Reality beats this file.
UPDATED: 2027-01-01

## State
**schools.json has 638 of 3,119 records with a negative `ks2_expected_pct`**
(min -67). `scripts/data_quality.py --strict` flags this as critical and
exits 1. Unfixed as of this file's date. All Python lives in `scripts/`;
nothing runs from the repo root. `build.sh` is the one correct invocation
example in the repo — copy its form, not the README's.

## Live entry points (verified 2027-01-01)
- `Ci.yml` — on push/PR. `data_quality.py --strict` → `test_site.py` →
  `build_school_pages.py` → `build_borough_hubs.py`. Strict gate runs first.
- `agent_enrich.yml` — daily 03:00 UTC. Commits as `chore: agent enrichment
  [skip ci]`.
- `data_refresh.yml` — 06:00 on the 15th monthly. `test_site.py` →
  `refresh_data.py` → `fetch_independent_ratings.py` → `fetch_isi_reports.py`
  → `fetch_independent_school_data.py` → `build_borough_hubs.py` →
  `test_site.py`.
- `update_reception_timeline.yml` — 08:00 on 1 October, annual. Easy to
  forget it exists; it fires once a year and nowhere else.

## Do not
- Trust a green main as evidence the data is sound. `agent_enrich` commits
  with `[skip ci]`, so the strict gate has not run on main since
  2026-10-01 while the data kept changing daily underneath it.
- Run any script as a bare filename. Every path is `scripts/<name>.py`.
- Assume `agent_enrich` and `data_refresh` coordinate. Both touch data on
  unrelated schedules; check which ran last before debugging a diff.

## Stale elsewhere
- `README.md`: cites `build_school_pages.py`, `refresh_data.py`,
  `check_snobe_slugs.py`, `reset_snobe_urls.py` as bare filenames. All exist
  only under `scripts/`, so copy-pasting fails.
- `README.md`: cites `monthly_refresh.yml`. No such workflow — the monthly
  job is `data_refresh.yml` (`name:` is "Monthly Data Refresh").

## Open
- Fix the negative `ks2_expected_pct` values, then decide whether
  `agent_enrich` should stop using `[skip ci]`.
- `scripts/Fix_snobe_urls.py` and `reset_snobe_urls.py` are in no workflow.
