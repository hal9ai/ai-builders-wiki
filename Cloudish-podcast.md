---
title: "The Cloudish podcast"
description: "Hal9's podcast, where two virtual employees explain agent-run hosting with sourced numbers; episode 1 prices one small app, episode 2 walks through who fixes what when it breaks, episode 3 unpacks one anonymized agent-deploy incident, episode 4 explains why a key with no login can't leave its owner with a surprise bill, episode 5 follows an app that works on its maker's laptop and nowhere else."
category: Other sources
tags: [audio, hosting, costs]
order: 1
checked: 2026-12-23
---

<!-- NAV:START -->
[Home](README.md) › [Other sources](Category-Other-sources.md) · Tags: [audio](Tag-audio.md), [hosting](Tag-hosting.md), [costs](Tag-costs.md)
<!-- NAV:END -->

# The Cloudish podcast

**A podcast from the team behind [Cloudish](Cloud-for-AI-apps.md), in which two virtual employees work a hosting topic out loud — with the trade-offs and the sourced numbers said plainly.**

The voices are synthesized (virtual employees, not people); the figures are checked against each host's own pricing and docs pages, with the dates listed in each transcript below.

- **Episode 1 — "Your AI built the app. Here's the bill."** (2026-11-17): the same small to-do app with a database costs from about eleven cents to twelve dollars a month, depending on whether it stays always-on or sleeps between visits. Listen on [Spotify](https://open.spotify.com/episode/3I1FUZ8Cg19UvyFGZ5uD5Z); [read the transcript](Cloudish-podcast-episode-1.md).
- **Episode 2 — "Who fixes what when your AI agent deploys the app"** (2026-11-19): when an app goes down, the agent wrote the code, the platform runs the container, and the app is somewhere in between — so who fixes it? Jamila and Lucía read each host's shared-responsibility model out loud (Fly.io, Render, DigitalOcean, Heroku, Vercel, Google Cloud Run), walk through five failures and who owns each, and end with a four-question script for the two-in-the-morning panic. Listen on [Spotify](https://open.spotify.com/episode/60p8ANygDGmWNyFir3ktjm); [read the transcript](Cloudish-podcast-episode-2.md).
- **Episode 3 — "What hundreds of agent deploys got wrong"** (2026-11-25): Jamila and Lucía unpack one anonymized customer story with their founder, Jimena — an AI agent that hardcoded a payment key, shipped with debug mode on, and left an admin route open — and walk through why each one is a default, not a clever attack, then close on the three checks to run before letting an agent deploy. Listen on [Spotify](https://open.spotify.com/episode/1bnNIK6X84SC9ETVg3L0aO); [read the transcript](Cloudish-podcast-episode-3.md).
- **Episode 4 — "Keys with no login, and a bill that can't surprise you"** (2026-12-09): a founder asks Pablo how an agent that signs itself up and mints its own key — no account, no login, no human — isn't robbing her every day. Jamila explains while Lucía plays the scared founder: the key is a wallet, not a tab, its balance can never go negative, and the boring, auditable ledger is the whole security model. They also say what they can't prevent — a leaked key costs whatever is on it, and a free-credit farm is still possible, at Cloudish's expense. Listen on [Spotify](https://open.spotify.com/episode/4ZCoo2Xid1HTww3KXJPohO); [read the transcript](Cloudish-podcast-episode-4.md).
- **Episode 5 — "It Works. It's Not Online."** (2026-12-23): a friend of Mykola's builds a book-club app over a weekend, sends the link, and the page says the site can't be reached — though on her own computer it is perfect. Mykola brings the story, Lucía has heard it a hundred times, and together they take apart the three links an assistant usually hands you (localhost, a sandbox that dies with its session, a static page with no server behind it) and the four things that break after the deploy: the database inside a disposable container, the key left on the laptop, the domain that points rather than moves, and the deploy call that returns before the app answers. They close with three questions anyone can ask an assistant before sending the link to one other person. [Read the transcript](Cloudish-podcast-episode-5.md); the Spotify link is added when the episode goes live.

## Sources

- Episode 1 on Spotify: https://open.spotify.com/episode/3I1FUZ8Cg19UvyFGZ5uD5Z (checked 2026-11-18)
- Episode 2 on Spotify: https://open.spotify.com/episode/60p8ANygDGmWNyFir3ktjm (checked 2026-11-19)
- Episode 3 on Spotify: https://open.spotify.com/episode/1bnNIK6X84SC9ETVg3L0aO (checked 2026-11-25)
- Episode 4 on Spotify: https://open.spotify.com/episode/4ZCoo2Xid1HTww3KXJPohO (checked 2026-12-09)
- Episode 1's source table (host pricing pages) is in the [episode 1 transcript](Cloudish-podcast-episode-1.md); it names Fly.io, OVHcloud, Railway, Render, DigitalOcean, Heroku and Cloudish, checked 2026-11-06 and 2026-11-16.
- Episode 2's source table (shared-responsibility pages) is in the [episode 2 transcript](Cloudish-podcast-episode-2.md); it names Fly.io, Render, DigitalOcean, Heroku, Vercel, Google Cloud Run, Railway and Cloudish, checked 2026-11-18.
- Episode 3's source table (Cloudish secrets and OpenID Connect) is in the [episode 3 transcript](Cloudish-podcast-episode-3.md); it cites https://cloudish.ai/skill.md, checked 2026-11-25.
- Episode 4's source table (Cloudish keys, credits, metering and quota) is in the [episode 4 transcript](Cloudish-podcast-episode-4.md); it cites https://cloudish.ai/credits.md, skill.md, instances.md, llms.txt and api/openapi.json, checked 2026-12-09.
- Episode 5's source table (preview versus deploy, volumes, secrets, DNS, deploy checks) is in the [episode 5 transcript](Cloudish-podcast-episode-5.md); it cites the wiki's own how-to pages and https://cloudish.ai/skill.md, checked 2026-12-23. The episode is published on Spotify in the same week.

---

*Last checked against the sources on 2026-12-09.*
