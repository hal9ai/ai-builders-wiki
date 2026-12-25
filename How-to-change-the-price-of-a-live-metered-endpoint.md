---
title: "How to change the price of a live metered endpoint"
description: "Raising the price of an endpoint that mints a signed receipt per call re-opens review, and until it is approved every caller gets 404. Change the price, the app and the approval in one window, in this order."
category: How-to
tags: [costs]
order: 19
checked: 2026-12-25
---

<!-- NAV:START -->
[Home](README.md) › [How-to](Category-How-to.md) · Tags: [costs](Tag-costs.md)
<!-- NAV:END -->

# How to change the price of a live metered endpoint

**Raising the price of an endpoint that mints a [signed receipt](How-paid-API-calls-work.md#four-rules) per call sends it back for review, so do the price change, the app's own copy of the price, and the approval in one window, in this order: bump the registered price, set the app's price to match after the approval, and deploy the app's environment so it is not lost.**

This is the operational half of the [hold-and-settle pattern](How-to-charge-for-work-whose-cost-is-only-known-afterwards.md). That page says what to charge; this one is about changing the number once real callers depend on it.

## The trap: a price with approval behind it

Where a platform reviews the endpoints an app registers (so a stranger cannot register a route and charge for calls to someone else's app), the price is part of what was approved. Raising it is a widening edit — it lets the app take more money from each caller — so the platform marks the endpoint un-approved and asks a person to approve the higher number. Until that happens the platform refuses the call before it reaches the app.

The failure is loud and total: while the endpoint is pending, every paid call fails, not only the ones that would have cost more. If a live consumer depends on that endpoint, the price change takes it down until the approval lands. The only safe shape is to move the price, the app's copy of it, and the approval together.

## Two prices that must agree

The registered price is the ceiling the gateway holds from the caller per call ([why a ceiling](How-to-charge-for-work-whose-cost-is-only-known-afterwards.md#the-hold-is-a-ceiling-authorized-first)). The app checks the receipt against its own configured copy of that ceiling — the amount the receipt must at least cover. They can disagree in both directions, and each failure is quiet:

- **App price above the approved price:** every call fails the receipt check, because the receipt only covers the old, lower amount.
- **App price below the approved price:** the ceiling check passes for any matching receipt, so the check stops doing its job and a caller can clear a higher hold with a receipt for less.

Set the app's copy after the approval has landed, not before, or set both in a deploy that goes out with the approval. A deploy that leaves the app's price behind will re-open the gap on the next push.

## The rate is a separate number

The ceiling is what gets approved. The **rate** the app charges by the work it actually did — the hourly or per-unit figure that decides the real charge at settle — is usually read only when the work finishes. It needs no approval, but a ceiling with a zero rate refunds every hold, which gives the work away while looking successful (the balance dips and comes all the way back). Put the rate in the same change as the ceiling.

## Keep the prices in the deploy, not on the project

Many hosts replace an app's whole environment on every deploy, from the values the deploy sends. A price typed onto the running project by hand then survives only until the next deploy, which silently reverts it — and a silently reverted price is the under-priced case above. The price belongs in the deploy script or its CI variables, next to the other environment values, so a deploy can only ever set it, never erase it.

## Make a failed settle visible, not just retried

If a settle report fails, the gateway keeps the hold and the caller pays the ceiling for the work they actually used. That is an overcharge, not a no-op, and nothing on the app side can undo it after the fact. There is no safe automatic retry (the gateway's own window is what settles an unreported hold), so the one duty is to make it visible: count the settle attempts and failures, log each failure, and show the count where an operator looks — a health endpoint or an admin page — rather than only in a log line that scrolls past. The counters answer "is settle working now", not "was it ever broken", so a restart clears them; pair them with the log for history.

## Order to change a live price

1. Change the registered price. On a platform that reviews endpoints, this sends it back to pending.
2. Have the approval land as close to step 1 as the platform allows.
3. Deploy the app with its price set to the approved number, so the deploy goes out with the approval, not before it or long after.
4. Put the rate in the same deploy as the ceiling.
5. Prove it with a real call: the caller's balance drops by the ceiling, a short session refunds down to the time used, a replayed request takes no second hold, a balance under the ceiling is refused before the app runs, and a crashed app settles at the ceiling when the window closes.

Make the app check its two prices against each other at boot or on its health page — a non-zero ceiling with a zero rate, a ceiling with no receipt secret, a rate with no ceiling — so the quiet failure modes are a failing check and not a surprise at month-end.

## Related pages

- [How paid API calls work](How-paid-API-calls-work.md)
- [How to charge for work whose cost is only known afterwards](How-to-charge-for-work-whose-cost-is-only-known-afterwards.md)
- [How to deploy your app on every push](Deploy-on-every-push.md)

## See also

<!-- SEEALSO:START -->
Glossary terms used on this page: [Deploy](Glossary.md#deploy), [Host](Glossary.md#host), [Secret](Glossary.md#secret).
<!-- SEEALSO:END -->

## Sources

- Stripe, [Place a hold on a payment method](https://docs.stripe.com/payments/place-a-hold-on-a-payment-method) — the ceiling a caller authorizes, the partial capture that releases the rest, and one capture per authorization (checked 2026-12-25).

---

First version written with AI assistance from a change to a live metered endpoint, and checked against the sources above on 2026-12-25. Found a mistake? [Fix it or open an issue](CONTRIBUTING.md). Text licensed under [CC BY 4.0](LICENSE).
