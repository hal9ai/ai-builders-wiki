---
title: "How to watch many long-running jobs with fresh screenshots"
description: "Take the picture when someone looks, not on a timer: serve it from an authenticated route with no-store, put a changing timestamp in the image URL, and read the jobs' own limits instead of assuming them."
category: How-to
tags: [agents, hosting]
order: 28
checked: 2026-12-29
---

<!-- NAV:START -->
[Home](README.md) › [How-to](Category-How-to.md) · Tags: [agents](Tag-agents.md), [hosting](Tag-hosting.md)
<!-- NAV:END -->

# How to watch many long-running jobs with fresh screenshots

**Take each screenshot when somebody asks to see it, not on a timer, and give every picture a URL that changes on every capture.** A wall of thumbnails over several jobs is then one request every few seconds, each request is as fresh as the moment it was made, and a job that stopped sending pictures is visibly old rather than silently showing the same frame.

## Why not capture on a timer

A timer captures on its own schedule, which is wrong in both directions. A job that runs for a minute takes sixty pictures nobody asked for, and a page opened between two ticks shows a picture taken up to a tick ago — the run looks stalled while it is working. Capturing inside the request that lists the jobs inverts it: the picture is as new as the request, and a job nobody is watching costs nothing.

The switch on the page is the browser's own: stop polling while the tab is hidden.[^visibility] A screen that is off or in a background tab is a person not looking, and those screenshots cost the same as the ones they would have seen. MDN defines `visibilityState` as `"hidden"` when "the page's content is not visible to the user, either due to the document's tab being in the background or part of a window that is minimized, or because the device's screen is off" ([MDN, Page Visibility API](https://developer.mozilla.org/en-US/docs/Web/API/Page_Visibility_API), checked 2026-12-29).

## A URL that changes, and a cache that does not keep it

A browser that is told a picture never expires will not ask again, and the same URL is the same picture as far as it knows. Two things are needed, and they are not the same thing:

- **The response says not to store it.** `Cache-Control: no-store` is the stronger of the two directives: "The `no-store` response directive indicates that any caches of any kind (private or shared) should not store this response" ([MDN, Cache-Control](https://developer.mozilla.org/en-US/docs/Web/HTTP/Reference/Headers/Cache-Control), checked 2026-12-29). `no-cache` is not a substitute — it lets a cache keep the response and only requires that it "be validated with the origin server before each reuse" ([same page](https://developer.mozilla.org/en-US/docs/Web/HTTP/Reference/Headers/Cache-Control), checked 2026-12-29).
- **The page asks for a new URL.** Put the capture time in the query string (`/jobs/abc/screen.png?t=1767065310`). A changed URL is a new resource even in a cache that ignored the header, and it is the one line that makes a wall move.

If only the timestamp is used, an image URL from elsewhere in the app still serves what the browser has. If only the header is used, a proxy that ignores `no-store` still freezes the wall. Both, or the failure comes back later.

## Put the screenshot behind the same door as the job

A picture of a signed-in browser is the most sensitive view of the job there is. Serve it from the same authenticated route as the job's own page, and check the same access rule — the owner, an operator, a share link — on the screenshot itself, not only on the list that names it. A wall route that returns every job's picture because the caller is signed in is a second way into other people's browsers.

When the picture cannot be taken, say which kind of "not now" it is, because the page treats them differently:

| Answer | Meaning | What the page does |
|---|---|---|
| `401` / `403` | not signed in, or not this job's | stop; do not retry |
| `409` with a code | the job is over, there is nothing to photograph | drop the card |
| `503` with a code | the screen did not answer in time | keep the last good picture, ask again |

The `503` case is not rare: a page mid-navigation can leave the capture call pending past its bound, and replacing a good picture with an error box makes a working job look broken. Chromium's screenshot call answers with "Base64-encoded image data. (Encoded as a base64 string when passed over JSON)" ([Chrome DevTools Protocol, `Page.captureScreenshot`](https://chromedevtools.github.io/devtools-protocol/tot/Page/), checked 2026-12-29), and its `captureBeyondViewport` parameter "Capture[s] the screenshot beyond the viewport. Defaults to false" ([same page](https://chromedevtools.github.io/devtools-protocol/tot/Page/), checked 2026-12-29). The viewport default is the one a thumbnail wall wants: many small pictures, and a tall document scaled to a card is unreadable.

## Read the jobs' limit from the service, not from memory

How many jobs a wall can show at once is usually capped per person as well as in total, and the cap is a setting somebody can change. A client that hard-codes it fills jobs until the service refuses one in the middle of a batch, and that refunds nothing — the work already started. Have the service report the per-person number next to the total in the same status call the client already makes, and have the client take the smaller of its request and that number.

The same rule covers the picture itself: a service that returns the limit it enforced, in the error it returns when it refuses, turns "it broke" into "it is at its cap until this time", which is a page a person can read.

## What this looks like on the page

One card per job, keyed by the job's id, and a poll that patches each card in place instead of rebuilding the wall. Rebuilding on every tick replaces every `<img>` element, so every picture flashes and the browser re-fetches all of them. Patch the `src` only when the timestamp changed, add a card when a job appears, and remove one when the list no longer has it — a job the run has ended should leave the wall, not linger as a stale picture.

## Related pages

- [How to tell whether a browser agent can act on a screenshot](How-to-tell-whether-a-browser-agent-can-act-on-a-screenshot.md)
- [Stale cache after a deploy](Stale-cache-after-a-deploy.md)

## See also
<!-- SEEALSO:START -->
Glossary terms used on this page: [API](Glossary.md#api).
<!-- SEEALSO:END -->

## Sources

All checked on 2026-12-29.

- MDN, [Page Visibility API](https://developer.mozilla.org/en-US/docs/Web/API/Page_Visibility_API) — `visibilityState` is `"hidden"` when the tab is in the background or the screen is off; `visibilitychange` fires when it changes.
- MDN, [Cache-Control](https://developer.mozilla.org/en-US/docs/Web/HTTP/Reference/Headers/Cache-Control) — `no-store` means a cache "should not store this response"; `no-cache` stores but requires validation before each reuse.
- Chrome DevTools Protocol, [`Page.captureScreenshot`](https://chromedevtools.github.io/devtools-protocol/tot/Page/) — returns `data`, "Base64-encoded image data"; `captureBeyondViewport` defaults to false.

[^visibility]: The API is on `Document`, so the check is `document.visibilityState === "visible"` and the event is `document.addEventListener("visibilitychange", …)` ([MDN, Page Visibility API](https://developer.mozilla.org/en-US/docs/Web/API/Page_Visibility_API), checked 2026-12-29).

---

First version written with AI assistance out of a session building a live wall over several browser-agent runs, and checked against the [sources](#sources) on 2026-12-29. Found a mistake? [Fix it or open an issue](CONTRIBUTING.md). Text licensed under [CC BY 4.0](LICENSE).
