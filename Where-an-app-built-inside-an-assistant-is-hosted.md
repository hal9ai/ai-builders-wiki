---
title: "Where an app built inside an AI assistant is hosted"
description: "An app built in ChatGPT, Kimi Build or a similar assistant runs on that vendor's host under a name it controls, and a custom domain usually points at that host rather than moving the app — so leaving means an export that drops what the platform provided."
category: Agents
tags: [agents, hosting]
order: 5
checked: 2026-12-14
---

<!-- NAV:START -->
[Home](README.md) › [Agents](Category-Agents.md) · Tags: [agents](Tag-agents.md), [hosting](Tag-hosting.md)
<!-- NAV:END -->

# Where an app built inside an AI assistant is hosted

**When an assistant builds a website or app for you, it runs on the assistant's own host under a name the assistant gives out, and a custom domain usually points at that host rather than moving the app.** That is convenient until you need the app somewhere else, because what the platform provided — the database, the sign-in, the storage — is often part of the host, not part of your code.

## The pattern: the assistant hands out a name under its own domain

Each assistant that ships this feature publishes to an address it owns:

- **ChatGPT Sites** lets you "create, host, and share websites, apps, and games with ChatGPT", and refers to the result as a "ChatGPT-hosted URL" ([ChatGPT Sites](https://chatgpt.com/features/sites), checked 2026-12-14).
- **Kimi Build** is preview-only until you publish the site, and the address is a subdomain of `ok.kimi.link`: "Customize the site subdomain, such as the `abc` in `abc.ok.kimi.link`" ([Kimi, websites overview](https://www.kimi.com/en/help/websites/websites-overview), checked 2026-12-14).

The name is part of the product: it is on the vendor's domain, it resolves to the vendor's infrastructure, and you choose a label inside it rather than a hostname.

## A custom domain points at the host, it does not move the app

ChatGPT Sites lets you "Rename your ChatGPT-hosted URL or connect a custom domain you own", and "If you rename the hosted URL, the old address redirects automatically" ([ChatGPT Sites](https://chatgpt.com/features/sites), checked 2026-12-14). Read carefully: the site is still at a ChatGPT-hosted URL. The domain is a name in front of it, so the app keeps running on the assistant's host, with the assistant's storage ("built-in storage to save information and uploaded files", same page).

Kimi's guide goes further: it lists "Business sites that require long-term stable hosting with a custom domain" among what Kimi Build is *not* suitable for, and its publishing page describes only customizing the `ok.kimi.link` subdomain, not connecting a domain of your own ([Kimi, websites FAQ](https://www.kimi.com/en/help/websites/websites-faq) and [websites overview](https://www.kimi.com/en/help/websites/websites-overview), checked 2026-12-14).

So do not read "custom domain supported" as "portable". Ask where the process runs, not what the URL looks like.

## Leaving: the export takes the code, not the platform

This is the part that decides whether the app is yours. Kimi states it plainly: sign-in is "a platform-provided login capability that cannot be used directly after leaving the Kimi platform", and for a full-stack site, "The exported code does not include this data, nor will it automatically connect to your own database" ([Kimi, websites FAQ](https://www.kimi.com/en/help/websites/websites-faq), checked 2026-12-14).

Both of those were "provided by the Kimi platform and will not migrate with the code" (same page). What leaves is the source files; what stays is the database, the accounts, and anything else the platform ran for you.

That is the same split you meet with a generic platform too: storage that the host manages is not in your repository. The difference is that an assistant often adds login and a database without ever showing you that you are depending on its host — you asked for a website, and got a full-stack app whose back half is the vendor's.

## Moving it: plan for the export before you build

If the app may ever need to run elsewhere, decide before the assistant writes it:

1. **Ask for a database you own.** A connection string to a Postgres you provisioned is portable; a database the platform assigns to the site is not, and the export will not carry it.
2. **Write your own sign-in.** An OAuth provider you registered yourself moves with the app; a platform login does not.
3. **Keep the app deployable on its own.** A repository with its own Dockerfile or build script can go anywhere. The export is more useful as a starting point than as the only copy.
4. **Treat the assistant's host as a preview.** It is the fastest way to a URL, and the wrong place to keep the only version of anything.

## Why this keeps happening

Handing back a URL is the difference between a demo and something you can show someone, so an assistant that builds an app has to say where it lives — and the cheapest place for the vendor to put it is its own host. That also makes the vendor's address the default answer to "where is my app". Check it: look for the vendor's domain in the URL, not for the shape of your own.

## Related pages

- [How to point a domain at your app, with one record for every subdomain](Pointing-a-domain-at-your-app.md): what the DNS half of a custom domain actually does
- [From idea to deployed AI app: a typical workflow](Idea-to-deployed-AI-app.md): the path when you host the app yourself
- [The cloud, for AI apps](Cloud-for-AI-apps.md): hosting, model calls and GPUs as three separate jobs
- [How an agent finds a tool you wrote](How-an-agent-finds-a-tool.md): how a hosting provider becomes something an agent can call

## See also

<!-- SEEALSO:START -->
Glossary terms used on this page: [Dockerfile](Glossary.md#dockerfile), [Host](Glossary.md#host), [Provider](Glossary.md#provider).
<!-- SEEALSO:END -->

## Sources

All checked on 2026-12-14.

- OpenAI, [ChatGPT Sites](https://chatgpt.com/features/sites): "create, host, and share websites, apps, and games with ChatGPT", "ChatGPT-hosted URL", connecting a custom domain, the rename-and-redirect behaviour, and built-in storage
- Kimi, [Websites overview](https://www.kimi.com/en/help/websites/websites-overview): publishing to the public internet, and customizing the `ok.kimi.link` subdomain
- Kimi, [Websites FAQ](https://www.kimi.com/en/help/websites/websites-faq): the platform login and database that do not migrate with exported code, and the custom-domain case listed as unsuitable

---

First version written with AI assistance, from researching which AI assistants build and host apps and what their own help pages say about exporting one; checked against the [sources](#sources) on 2026-12-14. Found a mistake? [Fix it or open an issue](CONTRIBUTING.md). Text licensed under [CC BY 4.0](LICENSE).
