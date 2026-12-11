# 2027 releases, month switching, remembered collapse (2026-12-11)

- [x] Load this year and next (`loadYears([YEAR, YEAR + 1])`)
- [x] Refresh workflow fetches both years; fetcher writes far-future empty months
      instead of failing, still refuses to blank a month that has listings
- [x] Seed empty 2027 month files so nothing 404s before the first refresh
- [x] Sticky month jump bar on both lists: chip per month (jump + open),
      active chip follows scroll, Expand all / Collapse all
- [x] Calendar: swipe grid to change month, tap title to return to today
- [x] Collapse state: persist only user taps (search no longer overwrites it);
      rereleases months use their own `rep:` keys
- [x] Bump SW cache

## Review
- Root cause of "forgets collapsed": `<details open>` queues its own `toggle`
  event, so the toggle listener saved search's forced-open state over the
  user's choice. Now only summary clicks persist, and not while searching.
- Playwright: 37 pass, same 5 embedded-mode spacing failures as on main
  before the change (pre-existing, unrelated).
- Scripted check: 2027 month + chip appear, chip jump opens and pins month
  under the bar, collapse survives search + reload, expand/collapse all
  persists, calendar swipe/title work.
