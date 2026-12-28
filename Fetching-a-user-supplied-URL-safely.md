---
title: "How to fetch a web page a user names, without letting it reach your network"
description: "When a visitor supplies a URL for your server to read, check that every resolved address is public and follow redirects by hand, so the request can be an ordinary page fetch and never a way into your own network or a cloud metadata server."
category: How-to
tags: [security, hosting]
order: 23
checked: 2026-12-27
---

<!-- NAV:START -->
[Home](README.md) › [How-to](Category-How-to.md) · Tags: [security](Tag-security.md), [hosting](Tag-hosting.md)
<!-- NAV:END -->

# How to fetch a web page a user names, without letting it reach your network

**If your server fetches a URL someone typed, the URL is the visitor's input, not your code's: resolve the hostname first and refuse any address that is not public, allow only `http` and `https`, and follow redirects yourself so every hop gets the same check.** Otherwise the feature is a [server-side request forgery](https://cheatsheetseries.owasp.org/cheatsheets/Server_Side_Request_Forgery_Prevention_Cheat_Sheet.html) (SSRF) — a way to make your server call its own private services or a cloud provider's metadata endpoint on the visitor's behalf.

This page is for the common case: a user submits a website for your app to read — a link preview, a page summary, a site profile — and the server fetches it. OWASP's SSRF Prevention Cheat Sheet is the reference for the whole problem; the steps below are the smallest set that makes a user-supplied URL safe to fetch from an app that runs on a cloud host.

## Why the obvious fetch is unsafe

A plain `fetch(url)` with the default redirect mode does two things that defeat a naive check:

- **It follows redirects.** The Fetch standard's default for `Request.redirect` is `"follow"`: "Follow all redirects incurred when fetching a resource." ([WHATWG Fetch Standard](https://fetch.spec.whatwg.org/), checked 2026-12-27). A public page you approved can answer `302 Location: http://169.254.169.254/latest/meta-data/`, and the fetch follows it past your check.
- **It resolves the hostname when it connects.** You checked `https://example.com`, but by the time the connection is made the name can resolve to a private address — OWASP calls this DNS rebinding and says "Domain allowlisting alone does not prevent DNS rebinding." ([OWASP, SSRF Prevention Cheat Sheet](https://cheatsheetseries.owasp.org/cheatsheets/Server_Side_Request_Forgery_Prevention_Cheat_Sheet.html), checked 2026-12-27).

And the target isn't only your own service: every major cloud host runs a metadata endpoint on a link-local address. AWS's Instance Metadata Service is reached at `169.254.169.254` (IPv6: `[fd00:ec2::254]`) ([AWS, Use the Instance Metadata Service](https://docs.aws.amazon.com/AWSEC2/latest/UserGuide/configuring-instance-metadata-service.html), checked 2026-12-27). Google Cloud's metadata server is at `169.254.169.254` too, and Google says requests to it "never leave the physical host that is running the VM" — reachable from the VM, not from outside ([Google Cloud, Metadata server overview](https://docs.cloud.google.com/compute/docs/metadata/overview), checked 2026-12-27). A server that fetches a user's URL can be asked to read from that address; the reply would go back to whoever supplied the URL.

## Five checks before the request goes out

1. **Only `http` and `https`.** OWASP: "SSRF is not limited to the HTTP protocol" — file, gopher, data and other schemes are the other half of the attack — and the fix is "an allowed list of protocols (`HTTP` or `HTTPS`)" (same OWASP sheet). Parse the URL with a real URL parser, and reject anything whose scheme is not `http:` or `https:` before any DNS lookup.
2. **Resolve the hostname and check every address.** `dns.lookup(host, { all: true })` in Node returns "all resolved addresses in an array" ([Node.js, `dns.lookup`](https://nodejs.org/api/dns.html), checked 2026-12-27). Check all of them, not the first: a name with one public `A` record and one private `AAAA` record is still a risk if the connection tries the second.
3. **Refuse every non-public range.** OWASP's list includes `10.0.0.0/8`, `172.16.0.0/12`, `192.168.0.0/16`, loopback (`127.0.0.0/8`, `0.0.0.0/8`, `::1`), link-local (`169.254.0.0/16`, `fe80::/10`), unique-local IPv6 (`fc00::/7`), multicast, and the metadata addresses `169.254.169.254` and `fd00:ec2::254` (same OWASP sheet). Also cover carrier-grade NAT (`100.64.0.0/10`), and IPv4-mapped IPv6 (`::ffff:127.0.0.1`) and NAT64, which must be unwrapped and checked as IPv4. OWASP: "Unmap or canonicalize an address to its native IPv4 form *before* checking it against these ranges."
4. **Do not trust the hostname string alone.** `localhost`, names ending in `.localhost` or `.internal`, and anything that resolves to a private address are out. Checking the string is cheap and catches typos; checking the resolved addresses is what actually blocks the attack.
5. **Fetch with redirects off, then check each hop.** Set `redirect: 'manual'` (Fetch: `"manual"` "Retrieves an opaque-redirect filtered response when a request is met with a redirect" — the response says where to go without the client going there; same Fetch standard). Read the `Location` header, resolve it against the current URL, check the new host with the same rules, and repeat up to a small limit. OWASP's advice is to "disable the support for the following of the redirection in your web client" (same OWASP sheet).

## What the code looks like

The shape is the same in any language: validate → resolve → check every address → fetch without following → repeat for redirects.

```js
import { lookup } from 'node:dns/promises';

function isPublicAddress(ip) {
  // ... strip ::ffff:, then refuse loopback, 10/8, 172.16/12, 192.168/16,
  // 169.254/16, 100.64/10, multicast, ::1, fe80::/10, fc00::/7 ...
}

async function assertPublicHost(url) {
  const all = await lookup(url.hostname, { all: true });
  if (!all.length || all.some((a) => !isPublicAddress(a.address))) {
    throw new Error('only public websites can be read');
  }
}

async function readSite(input) {
  let url = new URL(/^https?:\/\//i.test(input) ? input : `https://${input}`);
  for (let hop = 0; hop <= 5; hop++) {
    if (url.protocol !== 'http:' && url.protocol !== 'https:') throw new Error('bad scheme');
    await assertPublicHost(url);
    const res = await fetch(url, { redirect: 'manual' });
    if (res.status >= 300 && res.status < 400) {
      url = new URL(res.headers.get('location'), url);
      continue;
    }
    return res;
  }
  throw new Error('too many redirects');
}
```

Two practical notes from building this into a small app:

- **Use `redirect: 'manual'` and handle the hop yourself.** `redirect: 'error'` would refuse every real site that redirects `http` to `https` or `example.com` to `www.example.com`, which is most of them. Manual gives you the check *and* the site.
- **A sub-page can be client-rendered while the home page is not.** A `/pricing` page built by a JavaScript framework may come back with almost no text even though the home page is readable. Falling back to the origin's home page — and saying so — turns a dead end into a working result, without weakening any check.

## What this does not cover

- **DNS rebinding between the check and the connection.** Looking up the name, checking the address, then letting `fetch` look the name up again leaves a small window in which the second lookup returns a different address. OWASP's stronger fix is to use an HTTP client that connects to the validated address "while preserving the original hostname for the HTTP `Host` header, TLS Server Name Indication (SNI), and certificate verification" (same OWASP sheet). For a low-traffic reader, the window is small; for a security-sensitive endpoint, pin the connection.
- **Content tricks inside the fetched page.** A public page can be huge, slow, or return HTML whose text tries to instruct the model that reads it. Cap the bytes you read, cap the text you pass on, and treat the page text as data, not instructions (see [Security for AI apps and agents](Security-for-AI-apps.md)).
- **Your own infrastructure as the target.** Checking addresses stops the common SSRF, but the strongest fix is network-level: the app's egress should reach only the internet, not the internal network. OWASP lists firewalls and network segmentation as defense in depth (same OWASP sheet).

## Related pages

- [Security for AI apps and agents](Security-for-AI-apps.md): prompt injection, secrets, and the risks specific to apps that call models.
- [Why a page can't read another site's API, and how to serve it from your own](Fetching-an-API-from-your-page.md): the browser-side version of cross-site fetching, and why the server is the place to proxy it.
- [Why a deployed app is blank inside an iframe](Why-a-deployed-app-is-blank-inside-an-iframe.md): another case where a header the server sends decides what a page can do.

## See also

<!-- SEEALSO:START -->
Glossary terms used on this page: [Agent](Glossary.md#agent), [Cloud](Glossary.md#cloud), [Host](Glossary.md#host), [Model](Glossary.md#model), [Provider](Glossary.md#provider).
<!-- SEEALSO:END -->

## Sources

All checked on 2026-12-27.

- OWASP, [Server-Side Request Forgery Prevention Cheat Sheet](https://cheatsheetseries.owasp.org/cheatsheets/Server_Side_Request_Forgery_Prevention_Cheat_Sheet.html) — the private and metadata address ranges, normalising IPv4-mapped and NAT64 addresses, disabling redirects, protocol allowlist, DNS rebinding, and connecting to a validated address.
- WHATWG, [Fetch Standard](https://fetch.spec.whatwg.org/) — `Request.redirect` default `"follow"` and the `"manual"` and `"error"` modes.
- Node.js, [DNS](https://nodejs.org/api/dns.html) — `dns.lookup` with `all: true` returning every resolved address.
- AWS, [Use the Instance Metadata Service to access instance metadata](https://docs.aws.amazon.com/AWSEC2/latest/UserGuide/configuring-instance-metadata-service.html) — the `169.254.169.254` and `[fd00:ec2::254]` endpoints and IMDSv2.
- Google Cloud, [About VM metadata](https://docs.cloud.google.com/compute/docs/metadata/overview) — the metadata server at `169.254.169.254` and that its responses never leave the host.

---

First version written with AI assistance and checked against the [sources](#sources) on 2026-12-27. Found a mistake? [Fix it or open an issue](CONTRIBUTING.md). Text licensed under [CC BY 4.0](LICENSE).
