---
title: "A trend chart that shows one point when you ran the job twice"
description: "Two runs on consecutive evenings, one dot on the chart: the day is a UTC calendar day, so both runs were stamped with the same date and the chart kept only one of them — and several runs in one day are collapsed the same way. How to spot it and what to store so the chart can tell runs apart."
category: Problems & solutions
tags: [analytics, data]
order: 51
checked: 2026-12-29
---

<!-- NAV:START -->
[Home](README.md) › [Problems & solutions](Category-Problems-solutions.md) · Tags: [analytics](Tag-analytics.md), [data](Tag-data.md)
<!-- NAV:END -->

# A trend chart that shows one point when you ran the job twice

**A chart that shows one point after you ran the same job on two consecutive evenings is usually not missing data: both runs were stamped with the same calendar day, and the chart draws one point per day, so one of the two was dropped.** The date a run is stored under is almost always a UTC day, and the chart's "one point per day" rule then treats a second run as a correction to the first rather than as a second measurement.

## What it looks like

- You trigger a job, or let it run on its schedule, once in the evening and once the next morning.
- The job's own history lists four or more completed runs, with the times you expect.
- The trend chart shows a single point — often more than one run's worth of data is simply absent.
- Changing nothing and waiting a day adds a point, so the chart looks like it works; only the runs that shared a day went missing.

The mistake is easy to make because both halves look correct on their own. The run list is per run, and it is honest. The chart is per day, and it is honest. The loss happens where they meet.

## Why the runs share a day

The common way to stamp a run is to take the current time as an ISO string and keep the first ten characters — the date:

```js
const today = () => new Date().toISOString().slice(0, 10);
```

`toISOString()` is always UTC: it returns the date "in the date time string format ... which is always 24 or 27 characters long (`YYYY-MM-DDTHH:mm:ss.sssZ` ...). The timezone is always UTC, as denoted by the suffix `Z`" ([MDN, `Date.prototype.toISOString()`](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Date/toISOString), checked 2026-12-29). So the date is not the date wherever the person who pressed the button was standing; it is the UTC date at that moment.

For anyone west of UTC, the UTC date changes in the middle of their afternoon or evening. Two runs a few hours apart — one before that boundary, one after — are stamped with different days only if the boundary fell between them. Two runs the same evening, or a run late in the evening and one the next morning, frequently land on the **same** UTC day. Nothing in the run's own record shows the difference, because the day is all it kept.

## Why the chart then hides one

A chart drawn from daily points deduplicates on the day, keeping the last point in the list for that day:

```js
// keep only the last point for each day
points.filter((p, i, all) => all.findLastIndex((x) => x.day === p.day) === i);
```

That rule exists for a real reason: a rerun after a fix should replace the broken measurement, not sit beside it. But it cannot tell a *correction* from a *second measurement*, so it silently drops the first whenever both are legitimate. A day that holds a regenerate, a manual re-run and the scheduled pass can lose two of the three the same way.

Two related symptoms are worth recognising, because they point at the same cause:

- **The caption and the plot disagree.** A header built from the run list says "4 runs" over a chart of one point, because the header counts records and the chart counts days.
- **A score looks like it jumped or fell oddly.** The surviving point is whichever run came last in the list, not the day's. If that run was the one that partly failed, the chart shows the thin run's score for the whole day.

## Confirm it in a minute

Read the stored days directly rather than the chart:

```sql
SELECT id, day, status, started_at FROM runs ORDER BY id;
```

If two rows share a `day` but have different `started_at` times, this is the bug. Then read the API payload the chart is drawn from and count its points against the rows:

```js
// in the browser console, against the dashboard's own endpoint
const d = await (await fetch('/api/brands/your-brand')).json();
d.seriesByMode.search.map((p) => `${p.day} run ${p.runId}`);
```

If the run list is longer than that array, the collapse is happening on the server (or in the chart) after the data was stored correctly. The interval between runs is often the clue: about twelve hours, not about twenty-four, means the two runs sat either side of the UTC date change in the reader's local afternoon or evening.

## What to store so the chart can tell runs apart

The fix is to make the run, not the day, the unit of a point, and to keep enough on each point to label it honestly:

- **Store the run's instant, not only a day.** A full timestamp (`started_at`) is what a dedupe rule and a hover label need. The date can be derived from it.
- **Plot one point per run**, and keep the run id on the point so two points with the same date are distinguishable and each can be opened.
- **If you collapse to a day on purpose, choose the rule deliberately** and say so where the chart is generated: the newest run of the day, or the sum, or the mean — each answers a different question, and none of them is "keep the last one, silently".
- **Put the day boundary where your readers are, or say that it is UTC.** A "day" that follows the server's clock but is charted to a reader in another timezone will disagree with them about which day a run belongs to.

If you keep a daily chart, a useful middle step is to show the number of runs behind each day's point — a day with three runs is then visibly different from a day with one, even if the point itself is a single number.

## Check that it is fixed

- Run the job twice in a day, then load the chart: two points, both openable, with the same date if that is what was stored.
- The header's run count matches the points drawn, or the two are labelled as different things on purpose.
- A deliberately failed or partial run is still visible as its own point, not merged into a healthy neighbour.

## Related pages

- [How to keep history when the questions you track change](How-to-keep-history-when-the-questions-you-track-change.md): the same "runs and answers" shape, and the other way a measurement silently stops counting.
- [How to see which API key used what](How-to-see-which-API-key-used-what.md): why a per-day rollup of usage is kept in UTC on purpose, and when that is the right choice.

## See also

<!-- SEEALSO:START -->
Glossary terms used on this page: [API](Glossary.md#api).
<!-- SEEALSO:END -->

## Sources

All checked on 2026-12-29.

- MDN, [`Date.prototype.toISOString()`](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Date/toISOString) — the returned string always uses UTC, "as denoted by the suffix `Z`", in the `YYYY-MM-DDTHH:mm:ss.sssZ` form.

---

First version written with AI assistance, from a daily benchmark dashboard that plotted two evenings of runs as one point, and checked against the [sources](#sources) on 2026-12-29. Found a mistake? [Fix it or open an issue](CONTRIBUTING.md). Text licensed under [CC BY 4.0](LICENSE).
