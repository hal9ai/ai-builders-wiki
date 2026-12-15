---
title: "How to charge for work whose cost is only known afterwards"
description: "Hold the maximum a call may cost, do the work, capture the real amount and release the rest — the pattern for work priced by what it produces."
category: How-to
tags: [costs]
order: 18
checked: 2026-11-29
---

<!-- NAV:START -->
[Home](README.md) › [How-to](Category-How-to.md) · Tags: [costs](Tag-costs.md)
<!-- NAV:END -->

# How to charge for work whose cost is only known afterwards

**Hold a ceiling before the work and capture the real cost after it: authorize the maximum the call may cost, do the work, charge what it actually used, and release the difference.** It fits any call whose size is decided while it runs — a [token](Glossary.md#token)-metered generation call, a render, a GPU job — where a price fixed before the work would overcharge a short job or sell a long one at a loss.

## Why a fixed quote does not fit

The usual paid-[API](Glossary.md#api) pattern is a quote: an unpaid request gets a price and the caller retries accepting it ([How paid API calls work](How-paid-API-calls-work.md)). That works when the server can size the request before running it. For a generation call the input is known and the output is not: the model stops when it decides it is done, so the number of output tokens is not available when the request arrives.

## The hold is a ceiling, authorized first

Authorize the endpoint's maximum before the work starts. Sending the request is how the caller accepts it, and the hold is the proof that the amount is available: "When you create a payment, you can place a hold on an eligible payment method to reserve funds that you can capture later." and "Authorizing a payment guarantees the amount by holding it on the customer's payment method." ([Stripe, Place a hold on a payment method](https://docs.stripe.com/payments/place-a-hold-on-a-payment-method), checked 2026-11-29).

Two consequences shape the design:

- The caller's balance has to cover the ceiling on every call, even though most calls settle below it. A ceiling far above the real cost makes small balances unusable.
- The ceiling is the most you can collect for that call, so it has to be your genuine worst case, not an average.

## Capture the real total afterwards

After a successful call, charge what the work actually used. The provider reports one number; the input/output breakdown belongs in the response to the caller. Payment systems call this a partial capture, and the unused part is released automatically: "This captures the total authorized amount by default. To capture less or (for certain online card payments) more than the initial amount, pass the `amount_to_capture` option. A partial capture automatically releases the remaining amount." ([Stripe, Place a hold on a payment method](https://docs.stripe.com/payments/place-a-hold-on-a-payment-method), checked 2026-11-29).

A ceiling-based design should still refuse to capture more than the hold, even where the payment method would allow it: the caller agreed to the ceiling and nothing above it.

Hook the capture to success only. A failed, refused or timed-out call is not charged; release the whole hold. A repeated report is not a second charge: "Although some card payments are eligible for multicapture, you can only perform one capture on an authorized payment for most payments." ([Stripe, Place a hold on a payment method](https://docs.stripe.com/payments/place-a-hold-on-a-payment-method), checked 2026-11-29).

## The window

The hold does not last forever, so the window has to cover the slowest legitimate call: "You need to capture the funds before the authorization expires. If the authorization expires before you capture the funds, the funds are released and the payment status changes to `canceled`." ([Stripe, Place a hold on a payment method](https://docs.stripe.com/payments/place-a-hold-on-a-payment-method), checked 2026-11-29). "Usually, an authorization for an online card payment is valid for 7 days."

Decide what an unreported call does when the window passes — keep the ceiling the caller accepted, or release the whole hold — and write it down, because both sides need to know which one they get.

## The app proves the call was paid

When a gateway forwards paid calls to an app, the app checks a signed receipt before doing the work — a caller that can reach the app directly would otherwise skip the meter. Verify the signature and the claims that name the app, the method and path, the amount and the expiry, and reject a reused receipt id. Use the verified claims, not a header the caller controls, to identify the caller. The receipt check is on [How paid API calls work](How-paid-API-calls-work.md#four-rules).

The report needs its own credential — a [secret](Glossary.md#secret) shared by the gateway and the app, kept out of client code and out of the caller's reach.

## Refuse work you cannot price

If a paid request names a model or a method with no rate, refuse it before running the work. A refusal is refunded, so nobody pays, and it is cheaper than inventing a rate or giving the call away after the vendor has already charged you.

## What the design trusts

The app reports the number, so the gateway cannot verify it against a token count or a render length. The ceiling bounds the caller's worst case and the provider's exposure; it does not replace trust.

## Related pages

- [How paid API calls work](How-paid-API-calls-work.md)
- [AI providers and models](AI-providers-and-models.md)

## See also

<!-- SEEALSO:START -->
Glossary terms used on this page: [API](Glossary.md#api), [GPU](Glossary.md#gpu), [Model](Glossary.md#model), [Provider](Glossary.md#provider), [Secret](Glossary.md#secret), [Token](Glossary.md#token).
<!-- SEEALSO:END -->

## Sources

All checked on 2026-11-29.

- Stripe, [Place a hold on a payment method](https://docs.stripe.com/payments/place-a-hold-on-a-payment-method) — the hold, the partial capture that releases the remainder, one capture per authorization, and the authorization expiry.

---

First version written with AI assistance and checked against the [sources](#sources) on 2026-11-29. Found a mistake? [Fix it or open an issue](CONTRIBUTING.md). Text licensed under [CC BY 4.0](LICENSE).
