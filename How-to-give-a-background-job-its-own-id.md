---
title: "How to give a background job its own id"
description: "A job that runs on a session must not be keyed by the session: give each run an id of its own, update the row you appended, and let only the job's own terminal status answer \"is it finished?\" — otherwise a caller polls a stale \"running\" until it times out and calls finished work stopped."
category: How-to
tags: [agents, hosting]
order: 28
checked: 2026-12-29
---

<!-- NAV:START -->
[Home](README.md) › [How-to](Category-How-to.md) · Tags: [agents](Tag-agents.md), [hosting](Tag-hosting.md)
<!-- NAV:END -->

# How to give a background job its own id

**Every background job gets an id of its own — not the id of the session, page or account it runs on — because the caller polls that id, the run store updates the row it appended, and "is it finished?" is answered only by a terminal status the job itself wrote.** This page is about the bookkeeping around a long-running job, and the one bug that bookkeeping causes most often: work that finished, reported as still running.

## Why the job's id cannot be the session's id

A long-running job is started on something that outlives it: a browser session, a chat thread, a user account, a workspace. It is tempting to name the job after that thing — `run_<session>`, `job_<user>` — because the caller already has that id and nothing has to be passed back. That works exactly once.

The second job on the same session gets the same name. Two rows now share it. The store's `finish()` looks the name up, finds the *first* row (the finished one), and writes the outcome there; the new row, the one this caller is about, stays `running` forever. A poller that answers "the newest row for this session" reads that stale row, and the caller waits out its timeout, stops a job that had already done its work, and reports it as `stopped`.

Google's API design guide for long-running operations is explicit that the operation carries its own identity: "the user is given a token that can be used to track progress and retrieve the result", and "the `name` field **must** be set, to allow clients to poll the long-running validation operation until it has completed" ([AIP-151, Long-running operations](https://google.aip.dev/151), checked 2026-12-29). The same guide says a finished operation is `done=true` with either a `response` or an `error` ([same page](https://google.aip.dev/151), checked 2026-12-29). A name reused by the next job breaks both halves: the token no longer points at one job, and the row it names can never become `done`.

The underlying rule is AIP-122's: "All resource names defined by an API **must** be unique within that API", and "A resource ID segment identifies the resource within its parent collection" ([AIP-122, Resource names](https://google.aip.dev/122), checked 2026-12-29). Two jobs in the same session are two resources in the same collection, so they need two ids.

## The three rules

1. **Mint the id when the job starts, and be unique even inside one millisecond.** A session id plus a timestamp plus a counter is enough; the id is opaque, so nothing should ever parse it back into a session. What matters is that two starts never collide.
2. **Update exactly the row you appended.** If `start` pushes a row, `finish` must find that row, not "the row with this id" — an older build's rows may share the id (every run was once named `run_<session>`), and a first-match lookup rewrites history instead of the running job. Look for the *last* match, or keep the row's position in memory.
3. **One job per session at a time.** A second `start` while the first is live is refused, and the refusal names the rule. Otherwise the poller's "latest row for this session" has two live candidates and no way to choose.

## "Is it finished?" needs a status the job wrote

A poll endpoint is easy to write as a read of whatever the store last held, and that is the second half of the bug: a status read from the store is only trustworthy if the code that finishes the job is the code that writes the terminal status. If the finisher can miss the row (rule 2), the status is stale, and no amount of polling fixes it.

HTTP has a name for this shape of answer. `202 Accepted` "indicates that a request has been accepted for processing, but processing has not been completed or may not have started", and "there is no way to later send an asynchronous HTTP response to indicate the outcome of the processing" ([MDN, 202 Accepted](https://developer.mozilla.org/en-US/docs/Web/HTTP/Reference/Status/202), checked 2026-12-29). So the response has to hand the caller something to poll: MDN's own example sends "A URL is sent in the response body so the client can track changes to the status of the task" ([same page](https://developer.mozilla.org/en-US/docs/Web/HTTP/Reference/Status/202), checked 2026-12-29). That URL is per job, for the same reason the operation has a name per job.

When the job finishes, write one of a small closed set of terminal states — `done`, `failed`, `stopped`, `timeout` — and make the caller's "finished?" a question about that set, never about "not running yet". A caller that treats every non-`running` status as an answer also survives a job that was stopped from outside.

## Check it with a second job

A single run never shows this bug: the first job on a fresh session works, so a manual test or a demo passes. The regression test is the same job twice — start, wait for it to settle, start again, wait again — and assert that each answer carries *its own* id, its own task and its own status. In the case this page comes from, three runs of a one-step job on one session each filled their field, and the run store's suite failed on the old code with the second run answering `{"status":"running","steps":0}` for two minutes, then passing once ids were per run.

`findLastIndex` and friends exist for the update half; the uniqueness half needs a counter if two starts can land in the same millisecond.

## Related pages

- [How to keep an AI reply running when the browser refreshes](Keeping-an-AI-reply-running-when-the-browser-refreshes.md)
- [How to run a daily job on a host that sleeps idle apps](How-to-run-a-daily-job-on-a-host-that-sleeps-idle-apps.md)
- [How to find a request that makes your app wait 30 seconds](How-to-find-a-request-that-makes-your-app-wait-30-seconds.md)
- [How to tell whether a deploy actually worked](Checking-whether-a-deploy-worked.md)

## See also
<!-- SEEALSO:START -->
Glossary terms used on this page: [API](Glossary.md#api), [Token](Glossary.md#token).
<!-- SEEALSO:END -->

## Sources

All checked on 2026-12-29.

- Google API Improvement Proposals, [AIP-151: Long-running operations](https://google.aip.dev/151) — "the user is given a token that can be used to track progress and retrieve the result"; the `name` field "**must** be set, to allow clients to poll the long-running validation operation until it has completed"; a finished operation is `done=true` with a `response` or an `error`.
- Google API Improvement Proposals, [AIP-122: Resource names](https://google.aip.dev/122) — "All resource names defined by an API **must** be unique within that API."; "A resource ID segment identifies the resource within its parent collection."
- MDN, [202 Accepted](https://developer.mozilla.org/en-US/docs/Web/HTTP/Reference/Status/202) — the request "has been accepted for processing, but processing has not been completed or may not have started"; "there is no way to later send an asynchronous HTTP response to indicate the outcome"; the example sends "A URL is sent in the response body so the client can track changes to the status of the task".

---

First version written with AI assistance out of a session debugging a browser agent's background runs against a real form, and checked against the [sources](#sources) on 2026-12-29. Found a mistake? [Fix it or open an issue](CONTRIBUTING.md). Text licensed under [CC BY 4.0](LICENSE).
