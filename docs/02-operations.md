# Operations runbook

Date: 8 September 2026. What to look at when a nightly run is red or a built day looks wrong, and
how to do by hand what the workflow does. The workflow itself is described in
[ARCHITECTURE.md](../ARCHITECTURE.md), section 7.2.

Publishing the built site is the business of whoever runs an instance, and is deliberately not
covered here: the workflow's last step is skipped when its secrets are absent, and everything
below works the same either way.

## 1. What a run does

`Nightly` (`.github/workflows/nightly.yml`) runs at 04:45 and 10:45 UTC and on manual dispatch:

1. `stibviz fetch` downloads the feed when its ETag changed, otherwise keeps the cached copy.
2. The published `index.json` is read from `SITE_URL`, when that variable exists.
3. `stibviz week` plans the window (yesterday to five days ahead, within the feed validity).
   Nothing is built when the feed version and every covered day are already published; the
   whole window is rebuilt otherwise, because publishing replaces the whole directory.
4. Each day is built and checked on its own; a failing day is set aside, the others are written.
5. The site is built with the data, then published, only when at least one day was built.
6. The run ends red when a day failed, after the valid days were written.

## 2. Reading a run

Open the run in the Actions tab and download the `nightly-report` artifact (kept fourteen
days). It holds one line per day of the window and a summary:

```
2026-09-05: built
2026-09-06: FAILED blocked: stop_order: 31 anomalies exceed 0.1% of 24310 trips
2026-09-07: skipped, outside the feed validity
built: 6, failed: 1, skipped: 1
```

The step "Build the week" prints the same lines with the figures of each day: trips, vehicles,
peak, slices, bytes and seconds. A run that had nothing to do prints
`up to date: feed <version> and every covered day published` and ends within a minute, green.

| Outcome | Meaning |
|---|---|
| Green, "up to date" | Feed unchanged and every day published; nothing was rebuilt |
| Green, days built | The window was rebuilt |
| Red at "Fetch the feed" | The portal did not answer; nothing else ran |
| Red at "Fail if a day failed" | At least one day failed its checks; the other days were written |

## 3. When something goes wrong

**The fetch failed.** The Belgian Mobility portal is unreachable or answered an error. The days
already published are untouched. The 10:45 run retries; dispatch the workflow by hand once the
portal is back. Nothing to fix in the repository unless the feed URL moved, in which case
`DEFAULT_GTFS_URL` in `pipeline/src/stibviz/cli.py` follows it. No test pins the value: the
fetch tests each pass their own URL, so there is nothing else to update.

**One day failed.** The report line names the blocking check. Reproduce it locally, from
`pipeline/`, with the same feed:

```bash
uv run stibviz fetch --out ../cache
```

```bash
uv run stibviz build --gtfs ../cache/gtfs.zip --date 2026-09-06 --out ../dist/data
```

`build` prints the check report, then either `written:` and the figures, or `build failed:` and
the reason. A day fails in one of three ways, and the message says which:

- the build itself raised: the date is outside the feed (`DateNotCoveredError`), or a trip
  pattern references a shape or a stop the feed does not define (`ShapeError`);
- `blocked:` followed by the checks of `pipeline/src/stibviz/checks.py` that failed: trip,
  vehicle or peak counts that disagree with the manifest, a slice or a day above its byte budget,
  a route without name or colour, a median stop offset above the threshold, or a per-object
  anomaly counter above 0.1% of the trips (stop offset, stop order, shape length, trips dropped
  before the span, trips still running after 30:00, trips without stop times, overlapping
  blocks);
- `written files failed their checks:` the files on disk do not match their manifest; the day
  directory is removed. This one points at a bug in `encode.py`, not at the feed.

Two ways out of a `blocked:` day:

- The feed is wrong for that day only, and the anomaly is harmless on the map: build the day
  locally with a relaxed threshold, `--anomaly-tolerance 0.005` for example, and look at it. The
  workflow has no such switch on purpose: the day stays out and the run stays red until the feed
  is fixed upstream, while the other days are written. If the day matters more than the rule, the
  switch is a `workflow_dispatch` input to add to `nightly.yml` and pass to `stibviz week`, for
  that dispatch only.
- The pipeline mishandles a legitimate case: write the failing case as a test in
  `pipeline/tests/`, fix the code, and let the next run rebuild the window.

Never raise the default tolerance in `checks.py` to make a run green: the check exists so that an
aberrant trip cannot deprive the site of a whole day silently, and the 0.1% share was chosen so
that the real feed passes it with margin.

**Worked example, 2026-10-10.** Two days of the window, Saturday the 10th and Monday the 12th,
were refused night after night with `blocked: shapes: 1 recomputed lengths differ from
shape_dist_traveled by over 1 %`, while the same feed built every other day. The message did not
name the shape, so the feed was fetched and every shape compared with its own
`shape_dist_traveled`. One shape out of 732 failed: `001m0146`, metro line 1, 18,954 m
recomputed against 19,371 m declared (-2.15 %). The whole gap sat in one segment that measures
211 m on the map and that the feed counts as 589 m; the 25 sibling shapes of the line agree to
0.2 %. One trip a day followed that shape, one in 13,581 on the 10th and one in 18,587 on the
12th. The pipeline places vehicles and projects stops on the geometry and never on
`shape_dist_traveled`, so the defect costs one straight chord of 211 m on one trip. The check
counted shapes and blocked on the first; it now counts trips and tolerates them under 0.1%, like
the other per-object anomalies, and names the shapes in the report (`info shape_length_shapes`).
Both days then build, each with `shape_length: 1`. A pure feed defect of this kind needs no
action on the site; if the same shape ever exceeds 0.1% of a day, the line is in the report.

**Worked example, 2026-12-28.** 31 December entered the window on the 26th and was refused twice a
day from then on: `truncated_after_28h: 58 anomalies exceed 0.1% of 15785 trips;
dropped_after_span: 95 anomalies exceed 0.1% of 15785 trips`. The other six days were published.
The feed was right: on New Year's Eve eleven Noctis lines and tram 81 run until morning, the last
departure at 29:45 and the last arrival at 29:56, where every other day of the feed ends before
28:00. The two counters took a real service for wrong times. They are now reported without
blocking, and `running_after_30h` took their place among the tolerated anomalies: no service
reaches 30:00, so a feed whose times are off is still refused. 31 December then builds with 15,785
trips. The day still ends at 28:00, so the 95 departures between 04:00 and 05:45 on 1 January are
on neither day of the site; the count is in the manifest and in the report.

**Every day failed.** Nothing was written and whatever is already published stays as it is; the
report says why. Almost always a change in the feed that the readers do not expect (a new column,
a missing file, a route type): `uv run pytest` and a local `build` show it. Fix with a test, then
dispatch.

**A published site shows an old week.** `index.json` is served without caching and the day files
with a one-hour cache (`web/public/_headers`), so a fresh publication appears within the hour at
worst. Check the run first: a green "up to date" run means the published index already listed the
window, so nothing was rebuilt; compare the published `data/index.json` with the report. A day
that disappears from the selector at the end of the feed validity is expected: the window only
offers the days the feed covers, and the run that sees the next feed rebuilds the full window.

**A new feed version.** The plan rebuilds the whole window, under three minutes. Nothing to do.
The about panel shows the feed version the site runs on.

## 4. Doing it by hand

From `pipeline/`, with the feed in `../cache`:

```bash
uv run stibviz plan --gtfs ../cache/gtfs.zip --published published.json
```

```bash
uv run stibviz week --gtfs ../cache/gtfs.zip --out ../web/public/data --report ../week.txt
```

`plan` prints the days the window needs, one per line; `published.json` is the live
`index.json`, saved with `curl`, and without it every covered day is planned. `week` builds them,
removes the day directories that left the window, writes `index.json`, and returns 1 when a day
failed. `--today 2026-09-09` moves the window; `--days-before` and `--days-after` resize it.
`check --day ../web/public/data/2026-09-09` re-reads a written day and lists what is wrong with
it, if anything.

The workflow can also be run from the Actions tab, "Run workflow": same steps, same report.

## 5. Rebuilding a window the feed has not changed

A run only builds when the window is not already published. So on a day when the data has not
changed, a code fix pushed to `main` changes nothing by itself: the next scheduled run picks it up
the following morning, when the window slides and a new day is missing from the published index.

To rebuild immediately, run the workflow by hand from the Actions tab and tick **Rebuild and
deploy even if the site already publishes the whole week**. The window is rebuilt from the same
feed, about three minutes. The same switch exists on the command line:

```bash
uv run stibviz week --gtfs ../cache/gtfs.zip --out ../web/public/data --force
```

Use it for that purpose only. Left on, it would rebuild seven days every night for nothing.

## 6. Budgets

| Item | Target | Measured |
|---|---|---|
| One day in the pipeline | under 60 s | 15 to 25 s on a laptop, a weekday being the heaviest |
| The week in Actions | under 8 minutes for the seven days | 1 minute 23 for the seven days (6 September 2026) |
| A run with nothing to do | stop within a minute | not observed yet: it needs a published index to compare against |
| Actions minutes | two runs a day | about 5 minutes a day while every run rebuilds, less once the index is published; a public repository is not charged for standard runners |
| Seven days of data | under 900 files, none above 3 MB | 651 files, none above 3 MB, 260 MB on disk (6 September 2026) |
| Built site | one hashed bundle per engine | maplibre and deck in their own chunks, about 460 KB gzipped, application chunk under 10 KB |

These come from the first full run, which built the whole window. Update them here when a figure
moves; the M4 checklist counts them as verified.
