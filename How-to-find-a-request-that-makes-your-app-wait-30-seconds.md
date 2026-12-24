---
title: "How to find a request that makes your app wait 30 seconds"
description: "One call is fast on its own and answers in 27 s right after another call: something is holding a shared lock, not doing slow work. How to tell a lock from a slow endpoint, how to find the job that holds it, and why the caller's timeout is not enough."
category: How-to
tags: [hosting, coding-agents]
order: 22
checked: 2026-12-24
---

<!-- NAV:START -->
[Home](README.md) › [How-to](Category-How-to.md) · Tags: [hosting](Tag-hosting.md), [coding-agents](Tag-coding-agents.md)
<!-- NAV:END -->

# How to find a request that makes your app wait 30 seconds

**If a call is fast on its own and slow right after another call, the slow one is holding a lock that everyone needs — look there, not at the endpoint that appears slow.** The tell is that the slow answer is the *same number* every time: a steady 27 s is a deadline somewhere, being waited out, not work being done.

## The shape of the bug

The app here drives a browser for an agent: one browser per process, and every call into it — read the page, click, take a screenshot — goes through one queue so two callers never drive the page at once. That design is right. The bug was that one job on the queue could stay pending for 30 seconds:

- Reading the page on its own: **28–85 ms** across the app's own checks; **73 ms** on a direct probe.
- Reading it through `wait` — a call that does nothing but poll the page until a condition holds — right after a form submit: **27 s**, against a 15 s timeout it was given. Every run, the same number.
- The call that clicked the submit button: **30.1 s** in some runs.

Nothing returned wrong data. The reads were slow because they were *waiting*, and the queue was the give-away: a slow endpoint is slow every time, while a constant delay that only appears after one particular call is a resource being held by that call.

## 1. Time the same call in both states

Time the suspect call twice — once while the app is quiet, once right after the request you suspect. Fast then constant means a lock-holder. `curl --write-out` gives you the number without a profiler: `time_total` is "the total time, in seconds, that the full operation lasted" ([curl man page](https://curl.se/docs/manpage.html), checked 2026-12-24).

```
curl -s -o /dev/null -w 'quiet:  %{time_total}s\n' "$APP/state?refs=1"
curl -s -o /dev/null -w 'submit: %{time_total}s\n' -X POST "$APP/act" \
  -H 'content-type: application/json' -d '{"actions":[{"click":"e5"}]}'
curl -s -o /dev/null -w 'after:  %{time_total}s\n' "$APP/state?refs=1"
```

In the case here the quiet read was 73 ms and the read after the submit was 27 s. The first line is the control; the third is the evidence.

## 2. Decide whether you are waiting or doing

Two questions separate the two, and both are cheap:

- **Does the number change when you ask for less work?** If reading a shorter page is just as slow, nothing about the work is being measured.
- **Does it stay the same when you give the caller more time?** A 15 s timeout that answers at 27 s is not obeying its own deadline — something below it is setting a different one.

Both pointed the same way here: the read did almost no work, and the 27 s did not move with the caller's timeout. So the delay belonged to whatever the queue was busy with.

## 3. Find the job on the queue that sets the clock

This is where the bug was, and it was not the obvious call. The app took a **log screenshot** after every action. On the process that owns the browser, that screenshot ran inside the same queue a read needs — and with **no timeout of its own**. A capture taken while the page is navigating stays pending until the client library's default, which was **30 s**:

- The caller on the other side gave up after 3 s and ended its HTTP request.
- The queued capture kept waiting, because nobody had told *it* to stop.
- Every read behind it inherited the wait.

So the read was never slow; it was queued behind a screenshot whose caller had already walked away. Look for work that is:

- on the same queue as the calls users wait for,
- able to block on something slow (a navigation, a network fetch, a capture), and
- **given no deadline**.

The job with no deadline is the job that decides when the queue moves.

## 4. Bound the job where the queue is

A timeout at the caller is not a bound on the queue. It ends the caller's request, and the queued work carries on:

- **Put the bound on the operation itself**, inside the queue, so the queue is released when the bound expires.
- **Make the inner bound the smaller one.** If the caller may wait 3 s, let the queued job expire at 2 s, so it releases first and answers — instead of leaving the caller to drop a connection it can no longer explain.

After the fix the same `wait` answered in tens of milliseconds: 32 and 35 ms on the two runs that followed it, and between 17 and 230 ms across later runs, where before it had been 27 s. The step that clicks the submit button fell from 30.1 s to a few hundred milliseconds.

## Why a constant is the tell

Work varies; a deadline does not. 27.03 s, 27.08 s, 27.11 s, 27.31 s — that spread is a clock, not a calculation. When you see it, the useful question is not "why is this read slow" but "what has a 30-second limit, and why is this read queued behind it".

## Related pages

- [How to tell whether a deploy actually worked](Checking-whether-a-deploy-worked.md)
- [How to deploy your app on every push](Deploy-on-every-push.md)
- [How to check a web app an AI built](Checking-an-AI-built-web-app.md)

## See also

<!-- SEEALSO:START -->
Glossary terms used on this page: [Agent](Glossary.md#agent).
<!-- SEEALSO:END -->

## Sources

Checked on 2026-12-24.

- Chrome DevTools Protocol, [browser_protocol.json](https://github.com/ChromeDevTools/devtools-protocol/blob/master/json/browser_protocol.json) — `Page.captureScreenshot` ("Capture page screenshot") and `Page.navigate` ("Navigates current page to the given URL"). The protocol describes the commands, not a deadline for them: no timeout appears in either definition, which is why a client library's default is what runs out.
- curl, [man page](https://curl.se/docs/manpage.html) — `-w` / `--write-out`, and `time_total`: "The total time, in seconds, that the full operation lasted."
- The numbers (73 ms quiet read, 27 s wait against a 15 s timeout, 30.1 s submit against a 3 s bound, and the times after the fix) are from one app that drives a browser for an agent, measured against its deployment with `curl --write-out` and its own smoke checks on 2026-12-24. They describe that app, not a general benchmark, and the 30 s figure is that app's client-library default, not a documented protocol value.

---

First version written with AI assistance and checked against the [sources](#sources) on 2026-12-24. Found a mistake? [Fix it or open an issue](CONTRIBUTING.md). Text licensed under [CC BY 4.0](LICENSE).
