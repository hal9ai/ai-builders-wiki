---
title: "A page that stays blank while a third-party stylesheet or font loads"
description: "A page that shows nothing until a third-party stylesheet answers usually has a render-blocking <link> to a host that is slow or unreachable: keep third-party CSS off the critical path or self-host it."
category: Problems & solutions
tags: [hosting, basics]
order: 11
checked: 2026-12-23
---

<!-- NAV:START -->
[Home](README.md) › [Problems & solutions](Category-Problems-solutions.md) · Tags: [hosting](Tag-hosting.md), [basics](Tag-basics.md)
<!-- NAV:END -->

# A page that stays blank while a third-party stylesheet or font loads

**A page that paints nothing until a stylesheet on another host answers is almost always holding a render-blocking `<link rel="stylesheet">` in its `<head>`.** The browser waits for it before painting anything, so on a network where that host is slow, blocked or unreachable, the visitor sees a blank page until the request times out. Keep third-party CSS off the critical path, or serve it yourself.

## What it looks like

- The HTML arrives quickly (the server and network are fine), yet the page shows no text or layout at all.
- With the network throttled or the third-party host blocked, the page stays blank for a fixed time and then appears; the time matches the request's timeout.
- The same page loads instantly on a different network or in a private window with a clean cache.
- A loading indicator spins for as long as the timeout; nothing was rendered underneath it.

## Why it happens

By default the browser treats every stylesheet it links as render-blocking: it downloads the CSS and builds the CSS object model before it paints ([MDN: CSS performance](https://developer.mozilla.org/en-US/docs/Learn_web_development/Extensions/Performance/CSS), checked 2026-12-23). A `<link rel="stylesheet">` in `<head>` to another host extends that wait to that host's response time. If the host hangs rather than refuses, the wait is the full connection timeout.

A common source is a web-font stylesheet, such as a `fonts.googleapis.com/css2?...` link. That CSS is itself a request to a third party, so a page that only wants a typeface pays that host's latency before it can paint anything.

## 1. Confirm the blocking request

Open the page with the browser's developer tools, on the Network tab, with the third-party host blocked or set to a slow connection:

- The blocking stylesheet appears under a domain that is not yours.
- The page's first paint (in the Performance panel's Timings or a paint observer) does not happen until that request finishes or fails.
- The document request itself completes quickly, and the delay sits on the external stylesheet.

A quick way to see whether a font host is the cause is to block that host and reload. If the page stays blank, the link is on the critical path.

## 2. Take the third-party stylesheet off the critical path

Give the `<link>` a media type the browser does not need for the screen, then switch it to `all` when it has loaded:

```html
<link
  rel="stylesheet"
  href="https://fonts.googleapis.com/css2?..."
  media="print"
  onload="this.media='all'"
  onerror="this.remove()"
/>
```

- `media="print"` means the browser knows it is not needed to paint the screen, so it does not block rendering ([MDN: CSS performance](https://developer.mozilla.org/en-US/docs/Learn_web_development/Extensions/Performance/CSS), checked 2026-12-23).
- `onload` changes the media to `all` once the stylesheet arrives, so the typeface applies after it loads.
- `onerror` removes the link if the host never answers, so it does not linger.
- Without that stylesheet the page renders in the fallback fonts your own CSS names; there is a brief swap when the real font arrives.

A `<noscript>` fallback is optional; the page is readable without the third-party stylesheet either way.

## 3. The alternative: serve the font yourself

If the typeface matters on the first paint, host the font files on your own domain and reference them in your own CSS (`@font-face`). The browser then waits only on your server, which you control and can cache and compress. A stylesheet from your own origin still blocks rendering, but the request goes to a host you already depend on.

## 4. Check it after the change

- Block the third-party host and reload: the page should paint immediately, in the fallback fonts.
- Throttle the network and reload: first contentful paint should not wait for the third-party request.
- Unblock it: the page should switch to the custom fonts once the stylesheet loads.
- Do the same check on every HTML route that includes the stylesheet, not only the home page.

## Related pages

- [Why a deploy looks broken in one browser but fine in another](Stale-cache-after-a-deploy.md): the cache side of a page that behaves differently after a deploy
- [How to check a web app an AI built](Checking-an-AI-built-web-app.md): load each page in a headless browser and keep screenshots and console errors

## See also

<!-- SEEALSO:START -->
Glossary terms used on this page: [Host](Glossary.md#host), [Model](Glossary.md#model), [Tool](Glossary.md#tool).
<!-- SEEALSO:END -->

## Sources

All checked on 2026-12-23.

- MDN, [CSS performance](https://developer.mozilla.org/en-US/docs/Learn_web_development/Extensions/Performance/CSS): stylesheets are render-blocking by default, and a `media` query keeps a stylesheet from blocking rendering; examples of `media="print"` and other media queries.

---

First version written with AI assistance, from a site whose Google Fonts `<link>` held first paint until the font host timed out, and checked against the [sources](#sources) on 2026-12-23. Found a mistake? [Fix it or open an issue](CONTRIBUTING.md). Text licensed under [CC BY 4.0](LICENSE).
