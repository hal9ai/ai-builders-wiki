---
title: "How paid API calls work"
description: "A paid API names its price before the work, the caller accepts under a cap, the ledger settles once, and a signed receipt lets the worker check it was paid."
category: Foundations
tags: [costs, security]
order: 5
checked: 2026-11-26
---

<!-- NAV:START -->
[Home](README.md) › [Foundations](Category-Foundations.md) · Tags: [costs](Tag-costs.md), [security](Tag-security.md)
<!-- NAV:END -->

# How paid API calls work

**A paid [API](Glossary.md#api) call names its price before it does the work: the server answers an unpaid request with HTTP 402 Payment Required and a price, the caller accepts it — or a maximum — and the platform settles one charge, with a signed receipt the worker checks before it serves.**

The opposite is to trust the caller, record usage, and bill later. Stripe describes usage-based billing as a way to "Charge customers based on how much they use your product or service" ([Stripe, Basic usage-based billing](https://docs.stripe.com/billing/subscriptions/usage-based), checked 2026-11-26). A paid call moves the agreement into the request itself: someone who will not or cannot pay does not get the work done.

## Why it matters now

A normal call is easy to price — you know the cost before you run it. An AI call is not: the number of output tokens is unknown until the model stops. Quote a flat price and you misprice in both directions; bill afterwards and you get surprise invoices and runaway agents. Price-before-the-work is the shape built for exactly that.

## 402 is a code with no format

HTTP reserves 402 but never said what a payment looks like. RFC 9110 spends one sentence on it: "The 402 (Payment Required) status code is reserved for future use." ([RFC 9110, §15.5.3](https://www.rfc-editor.org/rfc/rfc9110.html#section-15.5.3), checked 2026-11-26). The code is standard; the payment scheme is not — each paid API decides how a price travels on the wire, which is why two APIs can both answer 402 and share no header names.

402 is not 401. 401 means "your credentials are wrong." A caller with a valid key and no money should be told the price, not that its key is broken.

## Four rules

**1. The price comes from the seller.** The price list lives on the server side and travels to the caller before the work starts. A server that accepts the caller's idea of the price is asking to be lied to about the amount owed.

**2. The caller sets a ceiling.** A price is only safe if the caller can refuse it, so these designs let the caller answer with the exact price or a maximum it is willing to pay. Cloudflare's pay-per-crawl does this: a crawler can agree to the quoted price, or state "the maximum price the AI crawler is configured to pay," and if the page costs more it gets another 402 ([Cloudflare, Crawl pages](https://developers.cloudflare.com/ai-crawl-control/features/pay-per-crawl/use-pay-per-crawl-as-ai-owner/crawl-pages/), checked 2026-11-26). A cap turns a pricing mistake or a hostile page into one refused call instead of an empty account.

**3. One settlement, once.** After acceptance, money moves one of two ways: prepaid credit, a balance each call draws down, or invoice after usage, a bill that follows. Cloudish — the hosting product made by Hal9, which started this wiki — is a disclosed example of a prepaid platform, not a recommendation: credits are paid up front and metered as they are used, and a request with no credit is refused rather than billed ([Cloudish, skill.md](https://cloudish.ai/skill.md?ref=cc-wiki), checked 2026-11-26). Whichever the arrangement, the ledger has one rule: one call, one charge. A retry carries a reference the platform has already seen, so a repeat is a no-op rather than a second sale; a call whose work failed is not charged, or both sides are reversed.

**4. The worker checks a receipt.** The charge and the work happen in two places: a gateway takes the money, a service does the job. The service must know the call was paid — a caller that can reach it directly would otherwise skip the meter. So the gateway signs a short receipt that answers four questions: who called, which request, how much was charged, and until when the proof is valid. The service verifies the signature and the claims, and only then does the work. The order is the point: verify first, act second.

## The shape in five steps

1. The caller sends the request without payment.
2. The server answers 402 with the price and what it buys.
3. The caller retries with acceptance — the exact price or a maximum.
4. The server checks the balance or quota, does the work, settles one charge, and returns the result with a receipt.
5. If the work fails after settlement, reverse it; if the caller retries, reuse the reference so the ledger charges once.

## Related pages

- [The cloud, for AI apps](Cloud-for-AI-apps.md): the three jobs you pay for, and how idle and always-on apps are billed.
- [From idea to deployed AI app](Idea-to-deployed-AI-app.md): where costs enter the build-and-deploy workflow.
- [Where your keys come from](Where-your-keys-come-from.md): recording who is calling when agents sign up instead of people.
- [Security for AI apps and agents](Security-for-AI-apps.md): runaway costs as one of the risks specific to agent apps.
- [Why a page can't read another site's API, and how to serve it from your own](Fetching-an-API-from-your-page.md): what changes when the caller is a browser page.

## See also

<!-- SEEALSO:START -->
Glossary terms used on this page: [Agent](Glossary.md#agent), [API](Glossary.md#api), [Model](Glossary.md#model), [Token](Glossary.md#token).
<!-- SEEALSO:END -->

## Sources

All checked on 2026-11-26.

- IETF, [RFC 9110: HTTP Semantics](https://www.rfc-editor.org/rfc/rfc9110.html) (June 2022): the definitions of 402 (§15.5.3) and 401 (§15.5.2)
- Cloudflare, [What is Pay Per Crawl?](https://developers.cloudflare.com/ai-crawl-control/features/pay-per-crawl/what-is-pay-per-crawl/) and [Crawl pages](https://developers.cloudflare.com/ai-crawl-control/features/pay-per-crawl/use-pay-per-crawl-as-ai-owner/crawl-pages/): the 402 with `crawler-price`, the acceptance headers, and the closed-beta status
- x402, [x402.org](https://x402.org) and [README](https://github.com/coinbase/x402): a payments protocol built on HTTP
- Stripe, [Basic usage-based billing](https://docs.stripe.com/billing/subscriptions/usage-based): post-paid metering
- Cloudish, [skill.md](https://cloudish.ai/skill.md?ref=cc-wiki): a disclosed example of a prepaid platform

---

Rewritten into a conceptual version on 2026-11-30 (the four rules, no code); sources still as checked 2026-11-26. Found a mistake? [Fix it or open an issue](CONTRIBUTING.md). Text licensed under [CC BY 4.0](LICENSE).
