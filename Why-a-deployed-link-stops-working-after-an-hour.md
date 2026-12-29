---
title: "Why a link your agent deployed stops working after an hour"
description: "A deploy made without an account is often temporary: it works when checked, then disappears unless someone claims it. How to recognise it and what to do."
category: Problems & solutions
tags: [hosting, coding-agents]
order: 50
checked: 2026-12-27
---

<!-- NAV:START -->
[Home](README.md) › [Problems & solutions](Category-Problems-solutions.md) · Tags: [hosting](Tag-hosting.md), [coding-agents](Tag-coding-agents.md)
<!-- NAV:END -->

# Why a link your agent deployed stops working after an hour

**The [deploy](Glossary.md#deploy) was probably made without an account, and nobody claimed it before it expired.** Some [hosts](Glossary.md#host) let an [agent](Glossary.md#agent) deploy without logging in. The link is real and answers when the agent checks it, but the host removes the site later unless a person takes ownership through a *claim link*.

## How to recognise it

- The link worked right after the deploy and now returns the host's own "not found" page, although nobody changed anything.
- The deploy command had a flag such as `--allow-anonymous` or `--temporary`.
- The deploy output, perhaps far back in the chat, included a claim link.
- The site is missing from your dashboard, because it never belonged to your account.

A local file that links the folder to a site, or an API that still describes the site, does not prove the site is up. Open the URL itself.

## What three hosts document

| Host | How it is deployed without an account | If nobody claims it |
|---|---|---|
| Netlify | `netlify deploy --allow-anonymous` | Unclaimed projects are removed after one hour ([Netlify CLI docs](https://docs.netlify.com/api-and-cli-guides/cli-guides/get-started-with-cli/), checked 2026-12-27) |
| Cloudflare Workers | `wrangler deploy --temporary` | The claim must be completed within 60 minutes, or the account and its resources are deleted; opening the link in time is not enough ([Cloudflare docs](https://developers.cloudflare.com/workers/platform/claim-deployments/), checked 2026-12-27) |
| Vercel | `vercel deploy --temporary`, or Vercel Drop | It expires after a period the server sets and shows when you deploy, and can no longer be claimed ([Vercel docs](https://vercel.com/docs/deployments/deploy-without-logging-in), checked 2026-12-27) |

Not every deploy without a signup works this way. On Cloudish (*made by Hal9, which started this wiki*), claiming is optional and the limit is the prepaid balance: when it reaches zero, the app stops until credits are added ([Cloudish, skill.md](https://cloudish.ai/skill.md?ref=cc-wiki), checked 2026-12-27). Ask of any host: what makes this link stop working, and when?

## What to do

1. **If time remains, claim it now.** Open the claim link, sign in, and finish the steps.
2. **If it has expired, deploy again** from the same files. Expect a new address, and replace the old one wherever you shared it.
3. **If the link must last, log in to the host first** and deploy without the temporary flag.

Treat the claim link like a password: Cloudflare and Vercel both warn that anyone who has it can claim the deployment. Send it only to the person who should own the site.

## What to ask of an agent

**An agent should report the expiry together with the link.** "It is live" is true and still misleading if the site disappears in an hour. A useful instruction: *when you deploy without an account, give me the URL, the claim link, and the time it stops working.*

## Related pages

- [How to tell whether a deploy actually worked](Checking-whether-a-deploy-worked.md)
- [Why a deploy looks broken in one browser but fine in another](Stale-cache-after-a-deploy.md)
- [From idea to deployed AI app: a typical workflow](Idea-to-deployed-AI-app.md)

## See also

<!-- SEEALSO:START -->
Glossary terms used on this page: [Agent](Glossary.md#agent), [API](Glossary.md#api), [Deploy](Glossary.md#deploy), [Host](Glossary.md#host).
<!-- SEEALSO:END -->

## Sources

All checked on 2026-12-27.

- Netlify, [Get started with Netlify CLI](https://docs.netlify.com/api-and-cli-guides/cli-guides/get-started-with-cli/)
- Cloudflare, [Claim deployments (temporary accounts)](https://developers.cloudflare.com/workers/platform/claim-deployments/)
- Vercel, [Deploying to Vercel Without Logging In](https://vercel.com/docs/deployments/deploy-without-logging-in)
- Cloudish, [skill.md](https://cloudish.ai/skill.md?ref=cc-wiki)

---

First version written with AI assistance. Last checked against the sources on 2026-12-27. Found a mistake? [Fix it or open an issue](CONTRIBUTING.md). Text licensed under [CC BY 4.0](LICENSE).
