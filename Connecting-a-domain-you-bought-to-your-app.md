---
title: "How to connect a domain you bought to the app you deployed"
description: "The ownership check, the CNAME for www, the apex record, and the redirect that leaves one canonical address — shown end to end on Cloudish (an example that verifies with TXT) and GitHub Pages."
category: How-to
tags: [hosting, basics]
order: 20
checked: 2026-12-15
---

<!-- NAV:START -->
[Home](README.md) › [How-to](Category-How-to.md) · Tags: [hosting](Tag-hosting.md), [basics](Tag-basics.md)
<!-- NAV:END -->

# How to connect a domain you bought to the app you deployed

**Add the domain in your host's settings, prove you own it with whatever record the host asks for, point `www` at the host with a CNAME and the apex with an A record, then redirect one of the two to the other so the app has a single canonical address.** Ownership check first, routing second, certificate last.

The order matters. Verification first, because the hosts that ask for proof refuse to serve — or to issue a certificate for — a name they have not confirmed you own. Routing second, because a name that points at the host before the host knows it owns the name answers with an error.

## 1. Tell the host the domain exists

Most hosts with custom domains have an "add domain" step, and some of them answer with a TXT record for you to publish. Not all do: Cloudish and GitHub Pages ask for proof this way, while Netlify asks only for the routing records and no ownership record at all ([Netlify, external DNS](https://docs.netlify.com/domains-https/custom-domains/configure-external-dns/), checked 2026-12-15). So look in your host's settings for the records it lists, and treat the TXT step below as the common case, not a rule.

On Cloudish (made by Hal9, which started this wiki, so it is the disclosed example here) the call is `POST /api/v1/projects/OWNER/NAME/domains` with `{"host": "example.com"}`, and the reply carries:

```
_cloudish-challenge.example.com    TXT    cloudish-verify=…
```

That record "is checked every minute; once it matches, the domain turns `active` and stays that way. It's only checked once, so the record can be removed afterwards" ([Cloudish skill.md](https://cloudish.ai/skill.md?ref=cc-wiki), checked 2026-12-11). GitHub Pages uses the same shape with a different name and a value you copy from its settings: `_github-pages-challenge-USERNAME` or `_github-pages-challenge-ORGANIZATION` ([GitHub, verifying a custom domain](https://docs.github.com/en/pages/configuring-a-custom-domain-for-your-github-pages-site/verifying-your-custom-domain-for-github-pages), checked 2026-12-11).

The `_` prefix is the point: the record sits on its own name, so it never collides with the records that route mail (`MX`, `SPF` TXT) or with the apex. Publish it exactly as given — provider forms differ on whether you type the whole name (`_cloudish-challenge.example.com`) or just the left part (`_cloudish-challenge`), and some want a trailing dot. If the lookup below returns nothing, the name is wrong, not the value.

```sh
dig +short TXT _cloudish-challenge.example.com
```

## 2. Point the names at the host

Two records, because `example.com` and `www.example.com` are separate names in DNS and each needs its own.

```
www.example.com    CNAME   <your host's hostname>
example.com        A       <your host's IP address>
```

**An A record maps a name to an IP address; a CNAME maps one name to another name** ([Cloudflare, DNS record types](https://developers.cloudflare.com/dns/manage-dns-records/reference/dns-record-types/), checked 2026-12-11). The CNAME is the better one when you can use it, because it follows the host's address if it changes, while an A record keeps sending traffic to yesterday's IP.

The apex usually cannot be a CNAME: "If a CNAME RR is present at a node, no other data should be present" ([RFC 1034, section 3.6.2](https://www.rfc-editor.org/rfc/rfc1034.html#section-3.6.2), checked 2026-12-11), and the apex always carries the zone's `NS` and `SOA` records. So hosts publish an address for the apex instead. Cloudish's instruction is to use "an `A` record to that host's IP address (`dig +short cloudish.ai`), or your provider's CNAME flattening/ALIAS if it has one" ([Cloudish skill.md](https://cloudish.ai/skill.md?ref=cc-wiki), checked 2026-12-11).

If your DNS provider offers CNAME flattening, you get the best of both at the apex: the provider "finds the IP address that a CNAME points to" and returns "the final IP address instead of a CNAME record" ([Cloudflare, CNAME flattening](https://developers.cloudflare.com/dns/cname-flattening/), checked 2026-12-11). That keeps the apex following the host's hostname, so an address change needs no edit at the apex.

Run both lookups before moving on. A name with no answer is missing; a name answering with a stale address is cached until its TTL runs out.

```sh
dig +short www.example.com CNAME
dig +short example.com A
```

## 3. Let the host issue the certificate

Once the name resolves to the host and the TXT record is published, the host obtains an HTTPS certificate for it. Cloudish says "the certificate issues once both steps are done" ([Cloudish skill.md](https://cloudish.ai/skill.md?ref=cc-wiki), checked 2026-12-11); GitHub Pages queues a certificate automatically when the DNS records are correct ([GitHub, securing your Pages site with HTTPS](https://docs.github.com/en/pages/getting-started-with-github-pages/securing-your-github-pages-site-with-https), checked 2026-12-11).

You do not normally manage this by hand. The one time it matters is when the domain has to be validated by DNS rather than HTTP — wildcard certificates "must use the DNS-01 challenge", which means a TXT record at `_acme-challenge.<YOUR_DOMAIN>` ([Let's Encrypt, challenge types](https://letsencrypt.org/docs/challenge-types/), checked 2026-12-11). If a host asks you to create a `_acme-challenge` record, this is why.

## 4. Pick one canonical hostname and redirect the other

Visitors will type both `example.com` and `www.example.com`, and search engines treat them as two sites. Choose one, serve the app there, and redirect the other.

Cloudish does it with a per-domain flag: add the domain with `"redirect": true`, or `PATCH /api/v1/projects/OWNER/NAME/domains/www.example.com` with `{"redirect": true}` later; it then "308s to the project's primary domain" ([Cloudish skill.md](https://cloudish.ai/skill.md?ref=cc-wiki), checked 2026-12-11). The equivalent at a DNS provider or on a web server is a permanent redirect from the alias to the canonical name.

**Prefer 308 over 301 when the app accepts form submissions.** A 308 "indicates that the target resource has been assigned a new permanent URI" and, unlike 301, forbids rewriting a `POST` into a `GET` ([RFC 7538, section 3](https://www.rfc-editor.org/rfc/rfc7538.html#section-3), checked 2026-12-11). With a 301, a visitor who posts a form to the alias can have the submission silently retried as a GET — the values are dropped and nothing errors.

Which one to make canonical is a preference. The apex is shorter to say and to type; `www` gives you a name the CDN and certificate tools can CNAME without flattening. Pick one on purpose and redirect the other, so the app never answers on two hostnames.

## 5. Make the app agree with the choice

DNS is only half of it. Three things in the app usually encode the old address:

- **The canonical URL and sitemap.** Point `rel="canonical"` and the sitemap entries at the canonical hostname, or search engines see the redirect chain and the page disagreeing about where it lives.
- **The sign-in callback.** A host that builds `redirect_uri` from the request host works on any name; a fixed URL does not, and some providers only accept callbacks "under your project's subdomain or one of its active custom domains" ([Cloudish skill.md](https://cloudish.ai/skill.md?ref=cc-wiki), checked 2026-12-11). If sign-in works on the subdomain but not on the domain, add the domain before debugging the code.
- **The share image and absolute links.** Social cards need absolute URLs, so the host they are built from has to be the canonical one — otherwise the card points at the old hostname, and a redirect there drops the image.

## Check it end to end

```sh
# 1. Ownership was seen (may be removed once the domain is active)
dig +short TXT _cloudish-challenge.example.com

# 2. Both names reach the host
dig +short www.example.com CNAME
dig +short example.com A

# 3. The alias redirects to the canonical name
curl -sI https://www.example.com/ | head -3

# 4. The app answers on the canonical name with a valid certificate
curl -sI https://example.com/ | head -3
```

Step 3 should show a `308` (or `301`) with a `location:` on the canonical host; step 4 should show `200` with no certificate error. A browser page that loads but whose form posts disappear is the 301-over-308 trap from above, not a DNS problem.

## Related pages

- [How to point a domain at your app, with one record for every subdomain](Pointing-a-domain-at-your-app.md)
- [What DNS records GitHub Pages needs for a custom domain](What-DNS-records-GitHub-Pages-needs-for-a-custom-domain.md)
- [Serve one custom domain from more than one datacenter](Serve-one-domain-from-more-than-one-datacenter.md)
- [Deploy on every push](Deploy-on-every-push.md)

## See also

<!-- SEEALSO:START -->
Glossary terms used on this page: [Host](Glossary.md#host), [Provider](Glossary.md#provider), [Tool](Glossary.md#tool).
<!-- SEEALSO:END -->

## Sources

All checked on 2026-12-15.

- Cloudish, [skill.md](https://cloudish.ai/skill.md?ref=cc-wiki) — custom domains, TXT verification, apex and `www` records, `redirect`, certificate timing, sign-in `redirect_uri` scope. Disclosed example: Cloudish is made by Hal9, which started this wiki.
- Netlify, [External DNS](https://docs.netlify.com/domains-https/custom-domains/configure-external-dns/) — the routing records it asks for, and no ownership TXT record
- Cloudflare, [DNS record types](https://developers.cloudflare.com/dns/manage-dns-records/reference/dns-record-types/); [CNAME flattening](https://developers.cloudflare.com/dns/cname-flattening/)
- GitHub, [Verifying a custom domain for GitHub Pages](https://docs.github.com/en/pages/configuring-a-custom-domain-for-your-github-pages-site/verifying-your-custom-domain-for-github-pages); [Securing your site with HTTPS](https://docs.github.com/en/pages/getting-started-with-github-pages/securing-your-github-pages-site-with-https)
- Let's Encrypt, [Challenge types](https://letsencrypt.org/docs/challenge-types/)
- IETF, [RFC 1034](https://www.rfc-editor.org/rfc/rfc1034.html#section-3.6.2); [RFC 7538](https://www.rfc-editor.org/rfc/rfc7538.html#section-3)

---

Last checked against the sources on 2026-12-15. First version written with AI assistance, from connecting a real domain to a deployed app. Found a mistake? [Fix it or open an issue](CONTRIBUTING.md). Text licensed under [CC BY 4.0](LICENSE).

---

First version written with AI assistance and checked against the [sources](#sources) on 2026-12-11. Found a mistake? [Fix it or open an issue](CONTRIBUTING.md). Text licensed under [CC BY 4.0](LICENSE).
