---
title: "Restricting an AI app to your team"
description: "A sign-in page proves who someone is, not that they belong on your team. Put sign-in in front of the app, check the verified email domain (or an explicit allowlist) on the server, and give machine callers their own keys."
category: Security and data
tags: [auth, security, hosting]
order: 5
checked: 2026-11-28
---

<!-- NAV:START -->
[Home](README.md) › [Security and data](Category-Security-and-data.md) · Tags: [auth](Tag-auth.md), [security](Tag-security.md), [hosting](Tag-hosting.md)
<!-- NAV:END -->

# Restricting an AI app to your team

**Signing in tells your app who someone is; it does not tell your app they belong on your team, so a private app has to check the identity's verified email address (or an explicit allowlist) on the server before it answers.** An unguessable URL is not a password, and a login page from a big provider lets anyone with an account of their own walk in.

## Sign-in is not authorization

An [OpenID Connect](https://openid.net/specs/openid-connect-core-1_0.html) (OIDC) provider confirms an identity. It does not know which identities your app should accept. Cloudish's own guidance to app builders says it plainly: "Authenticating the visitor is not the same as authorizing them: any Cloudish user can complete this flow, so an admin panel still needs its own allowlist of `email`/`sub` claims and must reject everyone else" ([Cloudish skill.md](https://cloudish.ai/skill.md), checked 2026-11-28). The same holds for Google, GitHub or any other sign-in provider.

So the check has to live in your app: after sign-in, compare the identity the provider hands you with the people you mean to let in, and refuse the rest. Two ways:

- **An explicit allowlist** of email addresses or provider subject ids. Best for a small team or a single admin panel.
- **An email-domain check** — for example, only addresses ending in `@your-company.com`. Good when the team changes often, but it trusts the provider to have verified the address and your company to control that domain.

## What the provider hands you

An OIDC sign-in returns an `id_token`, a signed [token](Glossary.md#token) whose claims include the person's identity. Two of the standard claims matter here ([OpenID Connect Core 1.0, Standard Claims](https://openid.net/specs/openid-connect-core-1_0.html#StandardClaims), checked 2026-11-28):

- `email` — the "End-User's preferred e-mail address". The specification tells the relying party it "MUST NOT rely upon this value being unique", so do not use it as a database key.
- `email_verified` — "True if the End-User's e-mail address has been verified; otherwise false." Only accept an address when this is true; otherwise anyone could sign up as `someone@your-company.com` without controlling that mailbox.

Verify the token's signature in your app before reading either claim. A reverse proxy or hosting platform in front of you may add headers, but Cloudish states that its platform "adds no trusted headers to the request ... verify the `id_token` in your app" ([Cloudish skill.md](https://cloudish.ai/skill.md), checked 2026-11-28). Treat an incoming `X-User-Email`-style header as a value a client can set unless your own proxy stripped and set it.

## The flow, without a client secret

A web app is a *public client*: anyone can read its code, so it cannot keep a client secret. The Authorization Code flow with PKCE (Proof Key for Code Exchange) is the flow built for exactly that case ([RFC 7636](https://www.rfc-editor.org/rfc/rfc7636), checked 2026-11-28). Cloudish's provider, for example, offers "a standard discovery document, Authorization Code + PKCE, no client secret to manage" ([Cloudish skill.md](https://cloudish.ai/skill.md), checked 2026-11-28).

The shape is the same with any OIDC provider:

1. A signed-out visitor is sent to the provider's authorize endpoint with your client id, a `redirect_uri` back to your app, a random `state`, and the S256 challenge of a random PKCE verifier.
2. The provider signs the person in and sends the browser back to `redirect_uri` with a one-time `code` (and your `state`).
3. Your server exchanges the code plus the verifier for an `id_token`, checks its signature, issuer, audience, expiry and nonce, then reads `email` / `email_verified`.
4. If the address is allowed, your server starts its own session — for example a signed cookie — and only then serves the private pages.

Keep `state` and the PKCE verifier in a short-lived, signed, `HttpOnly` cookie scoped to the callback path; that ties the callback to the browser that started it. Build `redirect_uri` from the host the request came in on, or from one configured public address, and register that exact string with the provider — small differences count. See [A sign-in that breaks behind a proxy](A-sign-in-that-breaks-behind-a-proxy.md).

## Machines need their own keys

An agent, a script or a CI job cannot sign in through a browser. Give each one an API key instead of sharing one secret:

- A signed-in person creates a key in an admin page; the server shows the key once.
- The server stores only a hash of each key, plus who it belongs to and when it was last used, so a copy of the data file does not hand out access.
- Every request carries the key in a header (or a query parameter for clients that cannot set headers), and the server checks it before doing any work.
- Keys can be revoked one at a time, and a revoked key fails on the next request.

Never put a shared key in a web page: anyone who opens the page can read it, and it works for everyone. See [Fetching an API from your page](Fetching-an-API-from-your-page.md) and [Security for AI apps and agents](Security-for-AI-apps.md).

## Signing out

Ending your app's session only ends *your app's* session. If the provider keeps its own session, the next visit can sign the same person straight back in. Cloudish's docs make the same point and suggest sending the browser to the provider's own logout page afterwards ([Cloudish skill.md](https://cloudish.ai/skill.md), checked 2026-11-28). Do that when "Sign out" should mean "sign out of everything".

## A deployed example

A proxy deployed for one company's team does this:

- the dashboard and the key-management page sit behind Cloudish's OIDC provider, with an allowlist that requires a verified `@hal9.ai` address;
- the proxy's data routes answer `401` without an API key created in that key-management page;
- `/health` and the Markdown guides stay public, so a monitor and an LLM can read them without an account.

Cloudish is made by Hal9, which started this wiki; other OIDC providers and hosting platforms can play the same role.

## Related pages

- [Security for AI apps and agents](Security-for-AI-apps.md)
- [Fetching an API from your page](Fetching-an-API-from-your-page.md)
- [A sign-in that breaks behind a proxy: the redirect URI](A-sign-in-that-breaks-behind-a-proxy.md)
- [Previewing a signed-in page on localhost](Previewing-a-signed-in-page-on-localhost.md)

## See also

<!-- SEEALSO:START -->
Glossary terms used on this page: [Agent](Glossary.md#agent), [API](Glossary.md#api), [API key](Glossary.md#api-key), [Host](Glossary.md#host), [LLM](Glossary.md#llm), [Provider](Glossary.md#provider), [Secret](Glossary.md#secret), [Token](Glossary.md#token).
<!-- SEEALSO:END -->

## Sources

All checked on 2026-11-28.

- Cloudish, [skill.md](https://cloudish.ai/skill.md) — the OIDC section, the "authenticating is not authorizing" warning and the logout note.
- OpenID Foundation, [OpenID Connect Core 1.0, Standard Claims](https://openid.net/specs/openid-connect-core-1_0.html#StandardClaims) — the `email` and `email_verified` definitions.
- IETF, [RFC 7636 — Proof Key for Code Exchange by OAuth Public Clients](https://www.rfc-editor.org/rfc/rfc7636) — PKCE for public clients.

---

First version written with AI assistance and checked against the [sources](#sources) on 2026-11-28. Found a mistake? [Fix it or open an issue](CONTRIBUTING.md). Text licensed under [CC BY 4.0](LICENSE).
