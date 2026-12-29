---
title: "How an agent pays for a service nobody mints a key for"
description: "Give the agent a scoped, spend-limited key under the account that owns the balance — so the credential it already has is the identity, the money and the permission, and no human mints a token per job."
category: Security and data
tags: [security, agents, costs]
order: 7
checked: 2026-12-24
---

<!-- NAV:START -->
[Home](README.md) › [Security and data](Category-Security-and-data.md) · Tags: [security](Tag-security.md), [agents](Tag-agents.md), [costs](Tag-costs.md)
<!-- NAV:END -->

# How an agent pays for a service nobody mints a key for

**An agent can pay for an API with no human in the loop when its durable credential is a scoped, spend-limited key under the account that holds the balance — the key is at once who it is, the money it may spend, and the only thing it is allowed to call.** The alternative is a token the seller mints per job, which makes a person part of every run.

## The problem: a credential that outlives one job

A service that sells access usually hands a paying caller a short-lived credential for the one job it bought: a session token for that session, good for nothing else. That works until the agent needs to do two jobs in a row. Between them it needs to list what it has open, end a run, upload a file, start the next job — and the short-lived token from the first job is gone. Something has to be durable across jobs.

The obvious answer is a long-lived API token for that caller. But somebody has to create it, and the caller's own balance is not the seller's ledger. If the seller mints the token, a person is in the loop on every new customer, and the token has to carry its own idea of money, reconciled against the real ledger somewhere else. If the caller mints nothing and the seller trusts the caller, anyone who can reach the endpoint spends the seller's money.

## The shape that removes the human

The credential the caller already has is the one that survives: its own platform key, scoped to spend and nothing else.

- **One key, three jobs.** The key proves who is calling (an opaque id the platform derives, stable for that key), it holds the balance the call is paid from, and its **scope** is the list of things it may do at all. A scope that only allows spending means the key cannot deploy, delete a project or move credits — it can only buy the calls it names.
- **The platform strips the key and signs a receipt.** The key never reaches the app. The platform takes the hold from the key's balance, replaces the key with a signed receipt that says who called, which call, how much and until when, and forwards the request. The app checks the signature and the claims before it does the work ([How paid API calls work](How-paid-API-calls-work.md) is the general pattern).
- **The scope is the door.** A key that may only spend is refused on any path the seller has not registered as payable. That refusal is a feature: it is the difference between "this key can be handed to an agent" and "this key can be handed to an agent and also delete things if a prompt injection tells it to."
- **Nothing is minted on the seller's side.** Because the caller's platform key is the credential, the seller has no key-issuing step at all, and no human meeting at that step. A new customer is a key under the customer's own account, funded by transfer from that account.

## Priced and free routes both need the receipt

A route registered at a price of zero is not an open door. Registration, not price, is what makes the platform sign a receipt at all; a free route still requires a valid one. That is how a service offers the durable, occasional calls an agent needs between jobs — list your sessions, end a run, read your own resource — at no charge while still knowing who is calling, without charging per read.

The calls that run *inside* one job — hundreds of small reads and writes — are a different problem. Billing each one writes a ledger row per read and makes a form cost more than a session. Those stay on the short-lived per-job token the first paid call returned; the scoped key does the few calls around the job.

## What the seller still has to do

Three things do not disappear when the human leaves the minting step:

- **Register every path the key may reach, and get it approved.** An unregistered path is refused by the platform regardless of scope, so the list of registered routes *is* the surface the agent gets.
- **Decide who gets a shared, persistent resource.** A new caller usually gets its own throwaway instance; letting it use a real one is a decision a person makes, written down somewhere the app reads. In the Cloudish Computer service built alongside this page, that is an operator-managed grant from the caller's platform id to a real computer, with its own submit policy and the person a captcha reaches — and it is the only thing that changes the default.
- **Settle on every way the job can end.** A hold captured before the work and reported down afterwards has to be reported on every end path — the explicit stop, the timeout, a stop-all, a failed boot — not only the polite one. Otherwise the caller pays the full hold whenever a session ends any other way.

## Related pages

- [How paid API calls work](How-paid-API-calls-work.md): 402, the hold, the receipt and the settle, in general.
- [How to charge for work whose cost is only known afterwards](How-to-charge-for-work-whose-cost-is-only-known-afterwards.md): the hold-and-capture pattern the settle step uses.
- [Security for AI apps and agents](Security-for-AI-apps.md): scopes, over-scoped tokens, and runaway costs.
- [How to see which API key used what](How-to-see-which-API-key-used-what.md): recording which key spent what, per day.

## See also

<!-- SEEALSO:START -->
Glossary terms used on this page: [Agent](Glossary.md#agent), [API](Glossary.md#api), [Deploy](Glossary.md#deploy), [Prompt](Glossary.md#prompt), [Prompt injection](Glossary.md#prompt-injection), [Token](Glossary.md#token).
<!-- SEEALSO:END -->

## Sources

All checked on 2026-12-24.

- Cloudish, [marketplace.md](https://cloudish.ai/marketplace.md) — a disclosed example: `scopes: ["meter"]` "is the only non-admin scope: it may call the apps in `apps` through metering and nothing else in the product API — it cannot deploy, delete, list your projects, or move credits out"; `apps` names the sellers the key may pay; `credits` funds the child key from its parent in one request.
- Cloudish, [metering.md](https://cloudish.ai/metering.md) — a disclosed example: "the caller's key pays, yours is credited"; "`maxPrice` is a **hold**: the most the call may cost, charged before the work starts"; "The caller's Cloudish credential is stripped before your app sees the request, and `X-Cloudish-Caller` carries an opaque, stable-per-caller id instead"; "Your app receives the call with an `X-PAYMENT` header — a signed receipt it can verify"; "De-duplicate `jti` so a replayed header can't get a second free call." (The page wraps these sentences across lines; the quotes join them.)
- Cloudish, [credits.md](https://cloudish.ai/credits.md) — a disclosed example: minting a key with a key makes a child under it, and the advice to give one to a sub-agent or a container is to "fund it by transfer"; also "A key never goes below zero."

---

First version written with AI assistance, out of building the Cloudish Computer service, and checked against the [sources](#sources) on 2026-12-24. Found a mistake? [Fix it or open an issue](CONTRIBUTING.md). Text licensed under [CC BY 4.0](LICENSE).
