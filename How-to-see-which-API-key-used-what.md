---
title: "How to see which API key used what"
description: "Record every call against the key that made it — the key's id, the UTC day, requests, tokens and estimated cost — and total those records per key behind the same sign-in that manages the keys."
category: Security and data
tags: [secrets, costs, analytics]
order: 6
checked: 2026-11-28
---

<!-- NAV:START -->
[Home](README.md) › [Security and data](Category-Security-and-data.md) · Tags: [secrets](Tag-secrets.md), [costs](Tag-costs.md), [analytics](Tag-analytics.md)
<!-- NAV:END -->

# How to see which API key used what

**To see which API key used what, record every call at the one place that sees both the caller's key and the provider's answer — usually a proxy you run — keeping the calling key's id, the UTC day, the request count, the token counts and an estimated cost, then total those records per key.** An app-wide counter answers "how much did the app use"; only records that carry the key answer "which person or job spent it", which is what a revocation, a budget or a chargeback turns on.

## One key per person or job

A shared key makes every question unanswerable at once: who to revoke when a laptop is lost, which job is running up the bill, and whether a usage spike is one caller or many. OWASP's key-management guidance is to avoid the situation: "a single key should be used for only one purpose", because "Limiting the use of a key limits the damage that could be done if the key is compromised" ([OWASP Key Management Cheat Sheet](https://cheatsheetseries.owasp.org/cheatsheets/Key_Management_Cheat_Sheet.html), checked 2026-11-28).

Once keys are per person or per job, the records have to identify them: the sheet's accountability list includes "Uniquely identifying keys", "Identifying the key user" and "Identifying the dates and times of key use, along with the data that is protected" ([OWASP Key Management Cheat Sheet](https://cheatsheetseries.owasp.org/cheatsheets/Key_Management_Cheat_Sheet.html), checked 2026-11-28). Volume matters too, not only age: "Key rotation must account for usage volume in addition to calendar time."

## Never store the key to count it

The usage record names the key; it must not contain the key. Store only a hash of each key plus a short display prefix (the first few characters) and who it belongs to — OWASP is blunt that "Keys should never be stored in plaintext format." A copy of the usage file then leaks counts, not access.

A rollup kept for history needs the label and prefix copied in the first time a key is seen, because the key store may delete the key when it is revoked. The history row then still reads "CI job · hp_ab12…" instead of an opaque id.

## What one day holds

One small record per key per day:

- the [API key](Glossary.md#api-key) id — never the key itself — and the UTC date (`YYYY-MM-DD`);
- requests, and how many of them failed;
- input and output [tokens](Glossary.md#token);
- an estimated cost, from a price table you maintain.

UTC matters: a "day" that follows the reader's timezone gives two different totals for the same data, and a chart that changes when you travel is not evidence. Keep integers, add a retention window (90 days is plenty for a chart), and drop older days on load and once a day while running.

Estimated cost is only as good as the price table. A model with no price should record `0` and say so — not a number invented to fill the column.

## Record it where the key is

The proxy, gateway or server that substitutes its own provider credential is the only place that sees the caller's key and the provider's reply together. Write the record after the provider answers, using the token counts it returns rather than your own estimate when it gives them.

Keep two sets of counters on the same event: deployment-wide totals (requests, errors, tokens, cost) for a health view, and the per-key day rollup for attribution. Write both from one function so no path records once and not the other — every route, streamed or not, success or failure.

The data belongs on storage that outlives the container — a file on a volume or a row in a table ([Where an AI-built app keeps its data](Where-an-AI-built-app-keeps-its-data.md)). Flush on a timer and on exit; process memory alone loses the history at the next deploy.

## Show it

A stacked column chart — one column per day, one colour per key — answers "who, and when" in one look. Keep it readable:

- Order the keys by all-time volume and give each a fixed colour, so changing the range or the measure never repaints a series; cap at about eight and fold the rest into a grey "Other".
- Offer a table view with the same numbers, for colour-blind readers and for copy-paste.
- Show requests, tokens and estimated cost as separate views, not two y-axes on one chart.

The page that shows it exposes teammate emails and labels, so put it behind the same sign-in as key management: the dashboard and its `/api` endpoints check the session, not just the page ([Security for AI apps and agents](Security-for-AI-apps.md)). An endpoint that lists usage needs the session check as much as the key page does.

## Caveats

- A response served from a cache never reaches the provider. Decide whether cache hits count as requests and state the choice; otherwise two dashboards disagree and neither is wrong on its own terms.
- A relayed or streamed reply may not report token counts. Record the request anyway, with zero tokens, rather than dropping it.
- Counts are per call, not per message: one agent turn can be dozens of calls. Say "requests", not "messages".
- Revoking a key must not erase its history; the spend already happened.

## A deployed example

A proxy serving one company's team does this: every call needs an API key created in an admin page behind the company's sign-in; each call is counted against that key per UTC day on the container's volume; and the dashboard draws a daily stacked chart of requests, tokens and estimated cost, with a table underneath. Cloudish (made by Hal9, which started this wiki) hosts this one; a proxy on any host can do the same.

## Related pages

- [Where your keys come from: attribution for AI apps](Where-your-keys-come-from.md)
- [Security for AI apps and agents](Security-for-AI-apps.md)
- [How paid API calls work](How-paid-API-calls-work.md)
- [Where an AI-built app keeps its data](Where-an-AI-built-app-keeps-its-data.md)

## See also

<!-- SEEALSO:START -->
Glossary terms used on this page: [Agent](Glossary.md#agent), [API](Glossary.md#api), [API key](Glossary.md#api-key), [Container](Glossary.md#container), [Deploy](Glossary.md#deploy), [Host](Glossary.md#host), [Model](Glossary.md#model), [Provider](Glossary.md#provider), [Token](Glossary.md#token).
<!-- SEEALSO:END -->

## Sources

All checked on 2026-11-28.

- OWASP, [Key Management Cheat Sheet](https://cheatsheetseries.owasp.org/cheatsheets/Key_Management_Cheat_Sheet.html) — the quotes on one purpose per key, limiting damage, accountability (unique keys, key user, dates and times of use), usage volume in rotation, and plaintext storage.

---

First version written with AI assistance and checked against the [sources](#sources) on 2026-11-28. Found a mistake? [Fix it or open an issue](CONTRIBUTING.md). Text licensed under [CC BY 4.0](LICENSE).
