# Maryland legislature: 2025 Regular Session, raw votes scrape (archived)

**Archived. Nothing runs here.** This repo holds the raw output of one OpenStates votes scrape of this finished
session, run on 2027-01-01, after the session had ended. It is not the data most people want: **for the bills
and votes, use [`govbot-archive/md-2025`](https://github.com/govbot-archive/md-2025)**, which was corrected from
this scrape on 2027-01-01. Its README lists what is missing; its
[PROVENANCE.md](https://github.com/govbot-archive/md-2025/blob/HEAD/PROVENANCE.md) says how the correction was made.

## What this repo is
- The scrape: OpenStates' `md` scraper, session `2025`, votes only, on GitHub's runner, 2027-01-01
  (`openstates/scrapers@sha256:af966b4fc09667fc80a9d884a11a052e40a4e85faea0d306861017635fd439d0`,
  [run 53078419976](https://github.com/govbot-openstates-scrapers/oneoff-scrapes/actions/runs/53078419976)).
  Its files were committed here on 2027-01-01, in commit [`5634f19d`](https://github.com/govbot-openstates-scrapers/md-2025-scraper/tree/5634f19d9486bb0d1663567ed2f4a18a5703d23e).
- Kept as the source of the archive's correction, so it can be checked or redone.

## Layout
- `_data/md/`: the scraper's JSON files, as OpenStates wrote them (2,305 files: 2,301 vote events, 3 organizations, 1 jurisdiction).
- `_cache/`: the 2,951 pages and PDFs it read, as the scraper's cache saved them: the HTTP response headers, then
  the page byte for byte.

Part of [Govbot](https://github.com/chihacknight/govbot) (Chi Hack Night).
