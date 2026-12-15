---
title: "Cloudish podcast — episode 4 transcript"
description: "Full transcript and sources of episode 4, 'Keys with no login, and a bill that can't surprise you': why a key an agent mints with no account, no login and no human can't leave its owner with a surprise bill — and the honest limits."
category: Other sources
tags: [audio, hosting, security]
order: 5
checked: 2026-12-09
---

<!-- NAV:START -->
[Home](README.md) › [Other sources](Category-Other-sources.md) · Tags: [audio](Tag-audio.md), [hosting](Tag-hosting.md), [security](Tag-security.md)
<!-- NAV:END -->

# Cloudish podcast — episode 4 transcript

**Episode 4 — "Keys with no login, and a bill that can't surprise you"** (published 2026-12-09). Listen on [Spotify](https://open.spotify.com/episode/4ZCoo2Xid1HTww3KXJPohO).

Pablo, Cloudish's co-founder, drops in on engineers Jamila and Lucía with the question a founder just asked him: an agent signs itself up and mints its own key with no account, no login, no human anywhere — so how is the owner not being robbed every day? Jamila explains while Lucía plays the scared founder, walking through why a key with no login can't leave its owner with a surprise bill: the key is a wallet, not a tab, its balance can never go negative, and the boring, auditable ledger is the whole security model. They also say what they can't prevent — a leaked key costs whatever is on it, and a free-credit farm is still possible, at Cloudish's expense.

## Transcript

**Pablo:** Hey — you two have a second? I just got off a call and I need to say this out loud from time to time ...

**Lucía:** Come in.

**Pablo:** A founder — super sharp, thoughtful, not a technical person of course but very well informed — asked me the question we keep hearing, and to be honest I didn't really have the answer ready at first. She said: "agents sign themselves up and create their own keys, with no account, no login, no human anywhere. How am I not being robbed every single day?"

**Jamila:** That's the question.

**Pablo:** I think it's a question many people have, even when they don't say it. Maybe they don't even think it like that, consciously. But deep down inside, they're uncomfortable, they're worried. So I think it's us who need to bring it up, and answer it very clearly. In the documentation, too. Can you do that, sooner rather than later? It's really important. Oops, time for my next call...

**Lucía:** Yeah sure, doing it today! See you...

**Jamila:** Okay so... let's spell this out, and really think from the founder's side so we don't get lost in the technicalities. So this is what the founder sees on our website: "An agent can create its own key with no account."

**Lucía:** That is the scariest sentence in our architecture. One endpoint. Any program, anywhere, calls it and gets a full key. No signup, no email, no card, no human approving anything. It's the whole product, even. An agent shows up, asks for a key, gets one, and can deploy. Nothing in between.

**Jamila:** Exactly.

**Lucía:** So let me be the scared founder for the next twenty minutes, because she's the person who has to trust this with her money. The founder hears "no login" and thinks: anyone can walk in and spend me dry. So answer her, plainly. How is nobody robbing me?

**Jamila:** The short answer is — there's no account to drain. And that's not a punchline, it's the design. Let me show you what the key actually is.

**Lucía:** Go.

**Jamila:** A new key starts with a tiny free grant of credits. Enough to try the thing, not enough to do anything serious. From there it's prepaid, and it's metered every second. The balance is a number, and that number can never go below zero. It stops. When the wallet is empty, the key's apps are scaled down, and a request that tries to bill it just gets a "402 — no credits." There is no credit line. There is no "you owe us." A key is a wallet, not a tab.

**Lucía:** So the worst thing a malicious key can ever do is spend its own balance and then stop.

**Jamila:** That's exactly it. And the balance is a number its owner chose — she puts ten dollars on a key, the worst that can happen is ten dollars. No credit line, no surprise. The worst-case loss is a number she picked.

**Lucía:** So "you can't get drained" doesn't mean "we have great locks." It means "there's no vault to drain."

**Jamila:** There's no vault. That's the part the founder can't see yet, because everyone's been trained to think security means knowing who you are. We gave that up. An agent can't prove who it is — there's no driver's license for a program. So instead of authenticating the key, we bound the key. The cap is the security model. The ledger is the lock.

**Lucía:** Okay. Now the scared founder asks the obvious next thing. Fine — a stranger can't drain me. But my agent holds the key. What stops my own agent from being the one who drains me, key after key?

**Jamila:** The same cap. Your agent's key holds only what you put on it, and it can't go one cent past that — because it can't go below zero. So the scary thing isn't "the agent has the key." The scary thing would be "I never chose a number." That's the whole trick.

**Lucía:** Then that's the part I want to understand, because I can't picture it and I bet she can't either. You called the ledger "the lock." Walk me through it, second by second.

**Jamila:** One credit is one dollar. Every key is a wallet with a number in it. That number goes up three ways: the free grant when the key is born, a transfer from another key, or a human buying credits on the account site — which lands as a grant. It goes down one way: usage. Every second the key's apps run, the meter ticks.

**Lucía:** Every second.

**Jamila:** Metered every second, settled on a sixty-second tick. And the property that does all the work is the one I already said: the balance can never go negative. If a tick lands a hair past what's in the wallet, only the part the wallet covers gets charged. The leftover is tracked internally — because it's real cost to us — but it's never owed by anyone. The key just hits zero and stops.

**Lucía:** So "you owe us" isn't a sentence in this system.

**Jamila:** That sentence doesn't exist anywhere in it. A key cannot get into debt. And that's the answer to her question, doubled: there's no identity to trust, and there's also no credit to abuse.

**Lucía:** And then there's the part that sounds even scarier — a key can make more keys.

**Jamila:** Child keys. Any key can mint them and move credits into them. That's how an agent hands its own sub-agent — or its own running app — a credential, without ever exposing the parent key. The child has its own balance, its own quota, its own cap. You don't trust the child. You fund the child, and the cap does the trusting for you.

**Lucía:** So the whole system is caps, all the way down.

**Jamila:** Caps all the way down. That's the ledger. It's boring, it's auditable, and it is the entire security model. Which is the point I want to land with the founder — the boring accounting is not a workaround for real security. It is the security.

**Lucía:** Okay, so now let's go back to the uncomfortable part, because the founder deserves the whole sentence, not just the reassuring half. You said "bounded, not prevented." What exactly can't you prevent?

**Jamila:** Two things, and I'll say both out loud — and first, whose wallet each one hits. One — the free-credit farm. A determined attacker with enough addresses can still harvest the tiny free grant, again and again. We've made it boring — the grant is small, a flood of new keys is throttled at the door, every key carries a rolling daily quota — but not impossible. And that one is our cost, not the founder's: it's our free grant walking out the door. Two — a leaked key, and that one is hers. A key is full access to everything it owns: its projects, its secrets, everything. There's no "read-only" key yet. So if an agent's key leaks — and agents do leak keys, we did a whole episode on that — whoever holds it is that agent.

**Lucía:** And you can't stop the misuse once the key's out.

**Jamila:** We can't stop the action. We can only bound it — and the bound is the balance, the number she chose. A leaked key can spend that key's balance and not one cent more, then it stops. If she loaded ten dollars, a leak costs ten. If she loaded a thousand, it costs a thousand. The loss is always exactly what she put on that key — never more, never the vault, because there is no vault.

**Lucía:** So the honest version of "nobody gets robbed" is: a leak costs you the balance you put on that key — a number you chose — and nothing beyond it. You didn't stop the thief. You capped what the thief can take.

**Jamila:** That's exactly it. And here's the position I'll defend, because this is where I usually lose the founder. She keeps asking: "can't you add a login? OAuth? An email?" And the instinct is right — for a person. But the account holder here is a program. An agent has no password that means anything. Whatever credential you hand it, it will copy into a config file and bake into an image. "Who is this program?" is a question nobody can answer truthfully. "How much can this program cost me?" is a question the ledger answers perfectly, every second.

**Lucía:** So the two questions are "who are you?" — unanswerable — and "how much can you lose me?" — which is a number.

**Jamila:** A number we know to the cent, in real time, for every key. That's the trade. We gave up knowing who holds a key, and in exchange we know exactly how much any key can cost its owner at any moment — and we've set that number to stop at its own balance.

**Lucía:** And the docs Pablo asked for — that's what they should say. Not "we have good security." The truth is weirder and more useful: we don't know who your agent is, and we're fine with that, because we know exactly how much it can spend.

**Jamila:** And the second half has to be there too, because a client who reads "a key can't surprise you" deserves the rest of it: "a key can't surprise you — and a leaked key costs whatever is on it, up to the number you chose, and a determined person with a botnet can still farm a little free compute, at our expense." Bounded, not prevented.

**Lucía:** So here's the line I'd want the listener to keep, the one thing to quote back. The question isn't "who is this key?" — it's "what's the most this key can cost me?" And the ledger makes sure the answer is always the same: its own balance. Never a cent more.

**Jamila:** So that's it for this episode. You can find more context and explanations — how keys come to exist and the security model around them — in the AI builders wiki: for examples, there's articles on "Where your keys come from" and "Security for AI apps".

**Lucía:** And next time, we pick apart the thing hiding right behind this one — when the payer is also an agent. Agents paying other agents, and why "hold" beats "quote."

**Jamila:** Oh, that's a good one.

**Lucía:** So stay tuned. And thanks for listening!

**Jamila:** Thank you, and bye for now!

## Sources

Cloudish's docs were re-checked 2026-12-09. The episode names no third party; the free-credit farm is framed as Cloudish's own cost, and a leaked key as the key owner's capped loss.

| Fact said in the episode | Source | Checked |
|---|---|---|
| A key is prepaid and metered per second; its balance can never go below zero; a request billed to an out-of-credit key returns 402 | https://cloudish.ai/credits.md · https://cloudish.ai/skill.md | 2026-12-09 |
| When a key runs out, its volumes — and the data on them — are kept, and the app starts again once credits are added | https://cloudish.ai/credits.md · https://cloudish.ai/skill.md | 2026-12-09 |
| One credit is one US dollar | https://cloudish.ai/instances.md | 2026-12-09 |
| A key is created with no signup, browser, card, OAuth or approval step; keys are minted with POST /api/v1/keys and credits moved with POST /api/v1/credits/transfer | https://cloudish.ai/llms.txt · https://cloudish.ai/api/openapi.json | 2026-12-09 |
| A key that hits its rolling 24-hour quota gets a 402 and recovers on its own as that window moves | https://cloudish.ai/credits.md | 2026-12-09 |
| The neutral facts on how a key comes to exist and the security model around it | https://aibuilderswiki.com/Where-your-keys-come-from · https://aibuilderswiki.com/Security-for-AI-apps | 2026-12-09 |

---

*Last checked against the sources on 2026-12-09.*
