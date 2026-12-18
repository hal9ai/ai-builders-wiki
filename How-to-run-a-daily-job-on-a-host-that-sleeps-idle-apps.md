---
title: "How to run a daily job on a host that sleeps idle apps"
description: "A sleeping app still bills nothing, but a job needs it awake: three ways to schedule one (the host runs it, the host wakes the app on an interval, or something outside calls it), how to make the job safe to wake for, and what to check before trusting it."
category: How-to
tags: [hosting, costs]
order: 21
checked: 2026-12-18
---

<!-- NAV:START -->
[Home](README.md) › [How-to](Category-How-to.md) · Tags: [hosting](Tag-hosting.md), [costs](Tag-costs.md)
<!-- NAV:END -->

# How to run a daily job on a host that sleeps idle apps

**Pick a host that runs the job outside your app when you can; otherwise wake the app on an interval and let the app decide whether the job is due.** The first keeps the app asleep between runs, the second costs a few seconds of runtime per wake, and both need the job to be safe to start twice.

An app that sleeps when nobody uses it costs little, and a scheduled job is the usual reason to stop letting it sleep. Scheduling "every day at 01:00" is a small feature, but on a host that stops idle containers it is a scheduling problem *and* a lifecycle problem: something has to start the container, and the container has to know whether it is the one that should run the job.

## Three ways to get a job to run

**1. The host runs the job, not your app.** The job is its own resource with its own schedule and its own container, so your web app can stay asleep the whole time. Heroku Scheduler runs a command on a fixed clock in a fresh one-off dyno; Render's cron jobs are a separate service "created in the Render Dashboard, just like you create any other service type". This is the cleanest arrangement and the one to prefer: the schedule does not depend on traffic, and a sleeping app costs nothing while the job runs somewhere else.

The limits live in the schedule. Heroku Scheduler offers three frequencies — "every 10 minutes, every hour, or every day, at a specified time" — and daily jobs run in UTC. Render takes a cron expression, all "day and time ranges use UTC", allows "at most one run" active at a time, stops a run "after 12 hours", and charges a minimum of $1 a month per cron job.

**2. The host wakes the app on an interval.** Some hosts can start a sleeping app on a timer, so the app is up briefly and runs the job itself. That is what Cloudish's `wakeEveryMinutes` does, with a range of 5 to 10080 minutes: the app starts, runs, and sleeps again after its own `sleepAfterMinutes`.

The catch is in the name: it is an **interval, not a time of day**. `1440` minutes means "a day after the app last started", not "at 01:00". Redeploy the app at 15:00 and the daily job moves to 15:00. An interval also cannot express "weekdays only", "the first of the month", or "06:00 and 18:00" — the maximum of 10080 minutes is seven days, so a monthly job does not fit at all.

**3. Something outside calls the app.** A free cron service, a CI job on a schedule, or another host pings the app's URL, and the request wakes it. This works on any host that wakes on a request and needs no scheduling feature at all. What it costs is control: the call comes from outside your platform's network, the URL has to be reachable and unguessable, and a failed call is a job that silently did not run. A scheduled GitHub Actions workflow is the version with the least new infrastructure.

## The pattern that makes an interval behave like a schedule

If you are using option 2 or 3, do not put the job's logic behind the clock. Wake the app often — hourly is the usual choice — and let it decide whether this wake is the one that does the work:

```python
from datetime import datetime, timezone

def should_run(now, last_run):
    """True if the daily job has not run today (UTC)."""
    return last_run is None or last_run.date() < now.date()

now = datetime.now(timezone.utc)
if should_run(now, read_last_run()):
    run_the_job()
    write_last_run(now)
```

Hourly wakes with one real run a day cost a few minutes of runtime a month, against a whole month for an app that never sleeps. The job then survives both failure modes of an interval schedule: a wake that arrives at the "wrong" hour still runs the job, because the hour was never the trigger; and a missed wake is caught by the next one, because "has it run today?" is still false.

Two things make this safe. **The job must be idempotent**, because a retry, an overlapping wake or a restart can start it twice — the same rule Heroku gives for release-phase migrations. **The last-run marker must outlive the container**, or a restart forgets that the job already ran and it runs again: keep it on a persistent volume, in your database, or in an external store.

## What to check before you rely on it

**Does your job fit in the idle window?** Hosts decide "idle" differently, and a long job is where the difference shows. Some measure only inbound requests, so a job that runs for twenty minutes without answering a request can look idle to the host and be stopped in the middle of its work. Others count activity more broadly, or exempt a container that is busy. No general rule covers them: read what each host's documentation says it counts, and if it is not stated, test it with a job that deliberately outlasts `sleepAfterMinutes`. If the work gets cut short, an interval schedule can only carry short jobs on that host, and a long job needs the first arrangement, where the host runs the job in its own container.

**Is the clock the one you think?** Heroku's daily Scheduler jobs run in UTC, and Render's cron expressions are UTC too — so a job that ran at 02:00 UTC before a move, recreated against a host that reads local time, fires in the middle of the business day, and nobody reports that as a bug. An interval setting such as `wakeEveryMinutes` has no clock at all: it counts from the last start, so "daily" drifts with every deploy and every restart unless the job decides for itself whether it is due.

**Does anything keep the app awake by accident?** An uptime monitor that pings every five minutes resets the idle timer, so an app set to sleep after fifteen minutes never sleeps. The bill then looks like always-on while the app still pays for a cold start on every "wake".

## Related pages

- [How to measure how long a sleeping app takes to wake](How-to-measure-how-long-a-sleeping-app-takes-to-wake.md): what a wake costs in time, and how to measure it.
- [The cloud for AI apps](Cloud-for-AI-apps.md): what a container host gives an app, and what sleeping changes.
- [Where an AI-built app keeps its data](Where-an-AI-built-app-keeps-its-data.md): the last-run marker has to survive a restart.

## Sources

| Claim | Source | Checked |
|---|---|---|
| Heroku Scheduler: three frequencies, daily jobs in UTC | https://devcenter.heroku.com/articles/scheduler | 2026-12-18 |
| Render cron jobs: own service, cron expression, UTC, one active run, 12-hour maximum, $1 a month minimum | https://render.com/docs/cronjobs | 2026-12-18 |
| Cloudish: `sleepAfterMinutes` (1 to 1440, 15 if neither), `wakeEveryMinutes` (5 to 10080), billed only while awake | https://cloudish.ai/skill.md | 2026-12-18 |
| A failed release-phase migration should check whether it already ran, because releases can run concurrently | https://devcenter.heroku.com/articles/release-phase | 2026-12-18 |

---

*Last checked against the sources on 2026-12-18.*
