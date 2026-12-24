---
title: "Why an old redirect keeps happening after you removed it"
description: "A host that used to 301 somewhere else still does in a normal window while a private window shows the new page: the browser cached the permanent redirect, and a query string or a different URL path is how to confirm it."
category: Problems & solutions
tags: [hosting, basics]
order: 8
checked: 2026-12-23
---

<!-- NAV:START -->
[Home](README.md) › [Problems & solutions](Category-Problems-solutions.md) · Tags: [hosting](Tag-hosting.md), [basics](Tag-basics.md)
<!-- NAV:END -->

# Why an old redirect keeps happening after you removed it

**If a [host](Glossary.md#host) that used to redirect elsewhere now serves a new page, but your normal browser window still jumps to the old destination while a private window shows the new page, the browser is replaying a cached permanent redirect.** The server no longer sends a redirect — the 301 from before the change is still stored in that window's cache, and only the visitor's browser can drop it.

The same thing happens when you rename a URL: the old path keeps redirecting to the new one long after the server stopped answering that way.

## Why the browser keeps it

**A `301 Moved Permanently` is heuristically cacheable: a browser may store it and reuse it without asking the server, unless the response says otherwise with explicit cache headers.** RFC 9110 says a 301 "is heuristically cacheable; i.e., unless otherwise indicated by the method definition or explicit cache controls", and defines `308 Permanent Redirect` the same way ([RFC 9110, §15.4.2 and §15.4.9](https://www.rfc-editor.org/rfc/rfc9110.html), checked 2026-12-23). RFC 9111 says a cache "MAY assign a heuristic expiration time when an explicit time is not specified", using other fields such as the `Last-Modified` time to estimate one ([RFC 9111, §4.2.2](https://www.rfc-editor.org/rfc/rfc9111.html), checked 2026-12-23). A browser does not have to spell out how long; it may simply keep using the stored answer.

So the old server answer is gone from the network, but the browser never asks the server again for that URL. The redirect "is" the page as far as that tab is concerned.

## How to confirm it is the cache

1. **Compare two windows.** Reload in the normal window: it redirects. Open the same address in a private or incognito window, which starts with an empty cache: it shows the new page. That difference is the diagnosis.
2. **Ask the server directly**, with no browser cache in the way:

```sh
curl -sI https://example.com/ | head -5
```

   A `200` with no `location:` header means the server is fine and the browser is the one still redirecting. A `301` still in the headers means the redirect is live and you are not looking at browser cache.
3. **Add a query string.** `https://example.com/?check=1` is a different URL, so the cached redirect for `/` does not apply, and the fresh request reaches the server. If the query-string URL shows the new page while the plain one redirects, the cache is confirmed. The same trick with an old path — `https://example.com/old-path?x=1` — checks whether the redirect really is gone from the server.

## The fix: the visitor clears it

There is nothing to change on the server this time: the new response is already correct. The visitor clears it on their side.

- **Hard-refresh or force-reload** the page (in most desktop browsers Shift+Reload, or the reload button with the modifier key held), or clear the site's cached data in the browser settings. MDN's caching guide says force reload is "an additional way to bypass cached responses", and describes the request it sends as `Pragma: no-cache` and `Cache-Control: no-cache` ([MDN, HTTP caching](https://developer.mozilla.org/en-US/docs/Web/HTTP/Guides/Caching), checked 2026-12-23).
- **A server can ask a browser to clear its data** for that origin with a `Clear-Site-Data: "cache"` response header, which tells the client to remove locally cached data for the origin of the response URL — but it has to be delivered, and only works in a secure context (HTTPS) ([MDN, Clear-Site-Data](https://developer.mozilla.org/en-US/docs/Web/HTTP/Reference/Headers/Clear-Site-Data), checked 2026-12-23). A visitor who is still being redirected never reaches a page that could send it, so treat it as a cleanup aid, not the cure.

## Doing it better next time

- **Use a temporary redirect while you are deciding, and a permanent one only when the old address is gone for good.** `302 Found` and `307 Temporary Redirect` are not heuristically cacheable, so a browser cannot store them the way it stores a 301: RFC 9110 lists the heuristically cacheable status codes (200, 203, 204, 206, 300, 301, 308 and others) and says "all other status codes are not heuristically cacheable" ([RFC 9110, §15.1, §15.4.3 and §15.4.8](https://www.rfc-editor.org/rfc/rfc9110.html), checked 2026-12-23).
- **If a permanent redirect must be replaced soon, give it an explicit short lifetime**, e.g. `Cache-Control: max-age=...`, instead of leaving the default to the browser. RFC 9111 says a cache "MUST NOT use heuristics to determine freshness when an explicit expiration time is present in the stored response" ([RFC 9111, §4.2.2](https://www.rfc-editor.org/rfc/rfc9111.html), checked 2026-12-23).
- **Know that other caches may hold it too.** The server loses control of a URL once a response is cached with a long lifetime: MDN notes there is no way to delete responses stored on an intermediate server with a long `max-age`, and `Clear-Site-Data` does not reach those caches either ([MDN, HTTP caching](https://developer.mozilla.org/en-US/docs/Web/HTTP/Guides/Caching), checked 2026-12-23).

## Related pages

- [Why a deploy looks broken in one browser but fine in another](Stale-cache-after-a-deploy.md): the same private-window test, for a cached stylesheet or script instead of a redirect
- [How to connect a domain you bought to the app you deployed](Connecting-a-domain-you-bought-to-your-app.md): the redirect that gives an app one canonical address
- [How to tell whether a deploy actually worked](Checking-whether-a-deploy-worked.md): check what the server answers before blaming the deploy

## See also

<!-- SEEALSO:START -->
Glossary terms used on this page: [Host](Glossary.md#host).
<!-- SEEALSO:END -->

## Sources

All checked on 2026-12-23.

- IETF, [RFC 9110: HTTP Semantics](https://www.rfc-editor.org/rfc/rfc9110.html) — §15.1 (the heuristically cacheable status codes), §15.4.2 (301 Moved Permanently), §15.4.3 (302 Found), §15.4.8 (307 Temporary Redirect), §15.4.9 (308 Permanent Redirect)
- IETF, [RFC 9111: HTTP Caching](https://www.rfc-editor.org/rfc/rfc9111.html) — §4.2.2 (Calculating Heuristic Freshness)
- MDN, [HTTP caching](https://developer.mozilla.org/en-US/docs/Web/HTTP/Guides/Caching) — force reload and clearing the browser cache
- MDN, [Clear-Site-Data](https://developer.mozilla.org/en-US/docs/Web/HTTP/Reference/Headers/Clear-Site-Data) — the `"cache"` directive and its limits

---

First version written with AI assistance, from a production [deploy](Glossary.md#deploy) where the `cloudish.app` apex stopped redirecting to `cloudish.ai` and began serving an app directory, and a normal browser window kept following the old 301 while a private window showed the new site; checked against the [sources](#sources) on 2026-12-23. Found a mistake? [Fix it or open an issue](CONTRIBUTING.md). Text licensed under [CC BY 4.0](LICENSE).
