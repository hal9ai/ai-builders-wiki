---
title: "Cloudish podcast — episode 5 transcript"
description: "Full transcript and sources of episode 5, 'It works. It's not online.': the gap between a preview on someone's laptop and a deploy a stranger can open, the three links an assistant usually hands you, and the four things that break after the deploy."
category: Other sources
tags: [audio, hosting, data]
order: 6
checked: 2026-12-23
---

<!-- NAV:START -->
[Home](README.md) › [Other sources](Category-Other-sources.md) · Tags: [audio](Tag-audio.md), [hosting](Tag-hosting.md), [data](Tag-data.md)
<!-- NAV:END -->

# Cloudish podcast — episode 5 transcript

**Episode 5 — "It Works. It's Not Online."** (recorded 2026-12-23; the Spotify link is added when the episode goes live).

A friend of Mykola's builds a book-club app over a weekend. She sends the link and the page says the site can't be reached — yet on her own computer it is perfect, comments and all. Nobody is lying: "it works" and "it is online" are two different claims, and the distance between them is where most agent-built apps live. Lucía has heard the same story at meetups, from a cousin, from a guy in a Discord. Together they take apart the three links an assistant usually hands you — localhost, a sandbox that dies with its session, a static page with no server behind it — and then the four things that break after the deploy: the database sitting inside a disposable container, the API key left on the laptop, the domain that points rather than moves, and the deploy call that returns before the app answers. They close with three questions anyone can ask an assistant before sending the link to one other person, and the one sentence a deploy button should say out loud.

## Transcript

**Mykola:** Before we go back in — you know what happened to me last night? A friend called me. She is not a developer, she works in a library. She built herself an app with one of those assistants.

**Lucía:** A library app.

**Mykola:** A book club. She runs it, eight people, one book a month, and until now everything lived in a notebook. Now she has an app: the books, who read what, the date of the next meeting, a page where everybody can leave a comment. She was very proud of it. She sent me the link.

**Lucía:** And?

**Mykola:** The page says the site can't be reached. Then she sent a screenshot — on her computer it is perfect. The books are there, the comments are there, everything. I asked her, did you send me the same link you have open? She said yes. The same link.

**Lucía:** Ah. We see that all the time.

**Mykola:** You see this... often?

**Lucía:** All the time, Mykola. Honestly, it's close to the standard outcome. I have heard it from people at meetups, from a cousin, from a guy in a Discord. Someone builds a small app over a weekend, it works, and then the moment they try to send it to somebody it stops existing.

**Mykola:** But she keeps saying it works. And she is not lying — I have the screenshot.

**Lucía:** No, she is not lying.

**Mykola:** So both sentences are true at once. In a proof that would mean the statement is ambiguous, and you would have to ask which space you are working in. Here the space, apparently, is her computer.

**Lucía:** That is exactly the right question, and yes, you are going to be insufferable about it.

**Mykola:** I asked her what she typed to make the app. She said she just asked for a book club app, and it appeared.

**Lucía:** And the assistant told her it was done. That is the sentence that starts all of this.

**Mykola:** It said "your app is ready to use". Which is true, in the sense that it is ready, and she can use it.

**Lucía:** Two words, "ready" and "use", each doing a lot of work. So, my version: there are two sentences, and people hear them as one. The first is "it works". The second is "it is online". They are not the same claim, and the whole distance between them is what your friend hit.

**Mykola:** Define them for me.

**Lucía:** "It works" means: it runs somewhere, and one person can use it. That person is her, and that place is her laptop. "It is online" means: a stranger, on their own phone, on a network that nobody on our team controls, opens a URL and it works. Every single word of that second sentence costs something.

**Mykola:** Okay. So when she sent me the link, what was in that link?

**Lucía:** That depends on what she built it with, but there are three usual answers. One: the link is `localhost`, or `127.0.0.1` with a port on the end. That address means "this same machine". On her laptop it points at her app. On my phone it points at my phone, where there is no app, so nothing answers.

**Mykola:** So the address is relative to the machine. It is not a name, it is a pronoun.

**Lucía:** "This one here." Exactly. Two: the assistant gave her a real address, but a temporary one, a sandbox with a random name that only stays alive while the session stays alive. It works for a day or two, then the whole little environment is cleaned up and the link is a tombstone. Three: the assistant published a static page — the HTML and the styles, no server behind it — and that page loads, but it cannot store anything, because there is nothing running to store it in.

**Mykola:** And in her case? The site can't be reached. So it is not the third.

**Lucía:** If it is the third, the page itself loads and then the buttons do nothing. If it does not even load, it is one of the first two. Either way the diagnosis is the same: what she has is a preview, not a deploy.

**Mykola:** Say that distinction properly, because I think this is where I would also have said "deploy" too early.

**Lucía:** A deploy means three things happened. A machine that is not hers is running the app. That machine is reachable from the internet at an address. And the app is still there tomorrow, when she is asleep and her laptop is off. A preview can satisfy zero, one or two of those. Never three, because if it satisfied three, it would be a deploy and we would call it that.

**Mykola:** And a "share link"?

**Lucía:** A share link is a name for an app that is genuinely running somewhere, but the name belongs to whoever handed it out. Usually it is an unlisted address on the vendor's own domain — a long random string of characters rather than a name anyone could guess, and sometimes a short label if you ask for one. It works, it is real, and it is still not the thing you put on a business card, because the name and the machine behind it are the vendor's to change. Our own apps get an unlisted link — thirty-two random characters in front of cloudish.app — and it is stable, but it is still on our domain, not a domain she owns. That is fine for a share link. It is not "her website" in the sense of the address on the flyer.

**Mykola:** So "share link" and "address" differ in who owns the name, not in whether the app is up.

**Lucía:** Who owns the name, and what happens to the name when she wants to leave.

**Mykola:** Fine. So suppose she gets past that. She finds a host, she deploys, it works there. What still breaks?

**Lucía:** Three things, and they break in this order, and they break for almost everyone.

**Mykola:** Go.

**Lucía:** One: the database. What the club typed lives in a file inside the app's container, and a container's own filesystem is disposable. When the host replaces the container — a new deploy, a crash, a restart after it slept — the app comes back with the code and without the data. So she adds ten books on Monday, and on Tuesday the club's page is empty, and the app looks broken when in fact it did exactly what it was built to do.

**Mykola:** That one I know from the wrong side. I lost a whole afternoon of a side project that way, and I had read the documentation. Twice.

**Lucía:** Everybody has. The fix is a volume: a disk that exists outside the container and gets attached to it. The app writes to a path, the path is on the disk, the disk survives the container. And then there is a second catch nobody mentions: a disk is usually attached to one machine, and that is why an app with a disk often cannot run as several copies at once.

**Mykola:** So the disk buys persistence and costs you the option to scale out. That is a real trade, not a detail.

**Lucía:** It is a real trade. For a book club, it is the right trade. It would be the wrong one for something that needs twenty copies.

**Mykola:** Two?

**Lucía:** Two: the secret. She has a feature that calls an API — a summary of the month's book, or a cover image, something like that. On her laptop the key for that API sits in a file next to the code. That file was not uploaded, will not be uploaded, and should not be uploaded. So the app arrives on the host with no key, the feature throws an error, and everything else works — which makes it worse, because it looks like one broken button, not a missing configuration.

**Mykola:** And the fix is an environment variable, set at the host, at runtime.

**Lucía:** Set at runtime, not baked into the image. That distinction is where a lot of keys end up in a public container registry, because someone passed them at build time and the layer kept them.

**Mykola:** The image is a file. Anything in a layer stays in the layer. That is not even a hosting problem, that is a hashing problem.

**Lucía:** Three: the address. She bought a domain, she wants the club to type `bookclub-something.com`. A domain is not a thing you move; it is a name, and DNS records say which machine that name should ask. So she goes to the host, adds the domain, gets a record to create at her registrar, waits for it to propagate, and the name now points at the host. What it does not do is make the app portable — the app still lives at the host, the name just points there.

**Mykola:** So if she moves hosts in a year, the domain follows, the app has to be moved by her.

**Lucía:** The domain follows, the app has to be moved. And there is a small trap on top: the same app is now reachable at two addresses, the host's own and her domain, and search engines will happily index both. Which is why hosts then offer a redirect to one canonical address.

**Mykola:** Now the fourth thing, the one that actually made me angry when I read her messages.

**Lucía:** The assistant kept saying it was fine.

**Mykola:** It kept saying the deploy was successful.

**Lucía:** A deploy call returning is not a deploy working. The call returns when the platform accepted the task: the image was built, the container was scheduled, or it was not. What answers the question "did it work" is the app: open the URL, load the page, press something that hits the server, and see the answer. The wiki has a page on exactly that, "Checking whether a deploy worked", and it is three paragraphs long because it is that simple and nobody does it.

**Mykola:** So the assistant was not lying either. It reported the only thing it could observe.

**Lucía:** It reported its own call, and she heard "your app is online". That is a translation error, and it is not hers.

**Mykola:** Then here is my question, and it is the one I cannot answer from the technical side. Whose job is this? Because I can see what she would have had to learn — volumes, environment variables, DNS, ports — and that is a month of evenings for somebody who wants a book club. It should not be her job. If a tool can build the app, the tool can carry the last mile.

**Lucía:** And I agree with you, and this is where I get less comfortable. Because the last mile is not one action, it is three decisions. Where does it live. Who pays for it. What does it keep. A button can answer all three, and most buttons do — silently. Which is better than making her learn DNS, and worse than telling her what it chose.

**Mykola:** So the honest version of "just deploy it" is "just deploy it, and then read one sentence about where your app now is".

**Lucía:** One sentence, yes. Not a course. One sentence.

**Mykola:** Then let us write the sentence. Three questions she can ask the assistant, and the assistant has to answer all three before she sends the link to anyone.

**Lucía:** Go.

**Mykola:** One. Where does this actually run — on my computer, in your sandbox, or on a machine with a URL that anyone can open? Two. What does it cost per month if I leave it running, and what stops it from costing more? Three. What happens to what people type when it restarts — where is it saved?

**Lucía:** And if the answer to three is "inside the app", she has just been told the app will forget everything. Which is the same sentence as "you need a volume", in a language she can act on.

**Mykola:** I am sending her those three questions tonight.

**Lucía:** Send her the wiki page too. The one on where an app built inside an assistant actually runs, and the one on connecting a domain. They are written for exactly this, and they do not sell anything.

**Mykola:** She will read the second one and ask me what a CNAME is.

**Lucía:** Then tell her it means "same machine as that name", and tell her she does not have to remember it. She has to know that it is a name pointing somewhere, not a thing she carries around.

**Mykola:** Fine.

**Lucía:** Gotta go finish my script... But really, this makes me think of something related, something worth dissecting with you in such a way as well. Again, it's about words, terminology, what really constitutes a thing. Because "deploy", "build", "release", "container", they get used as if they were synonyms, and they are not.

**Mykola:** I have opinions about that.

**Lucía:** I can imagine (laughs). So, thanks for listening, everybody — and as always, the transcript is on the AI builders wiki, links in the description. Talk soon!

**Mykola:** Bye guys!
## Sources

The host-independent claims were re-checked 2026-12-23 against the wiki pages listed below; the share-link detail is Cloudish's own, kept as an example of how such links work in general. The episode names no third party.

| Fact said in the episode | Source | Checked |
|---|---|---|
| An assistant-built app runs on the vendor's host under a name the vendor controls; a custom domain points at that host, it does not move the app | [Where an app built inside an assistant is hosted](Where-an-app-built-inside-an-assistant-is-hosted.md) | 2026-12-23 |
| An assistant may hand over a `localhost`/`127.0.0.1` link, a temporary sandbox URL that dies with the session, or a static page with no server behind it | [Where an app built inside an assistant is hosted](Where-an-app-built-inside-an-assistant-is-hosted.md) | 2026-12-23 |
| A container's own filesystem is disposable; data survives only on a persistent disk, and a disk usually limits the app to one machine | [How to run an app that keeps its own SQLite database](How-to-run-an-app-that-keeps-its-own-SQLite-database.md) | 2026-12-23 |
| Secrets belong in the backend and must reach the deployed app as environment variables, set at runtime, not baked into the image | [Idea to deployed AI app](Idea-to-deployed-AI-app.md) | 2026-12-23 |
| A domain is a name; DNS records point it at a host, and one canonical address is then enforced by a redirect | [Connecting a domain you bought to your app](Connecting-a-domain-you-bought-to-your-app.md) | 2026-12-23 |
| A deploy has worked when the running app answers, not when the deploy call returns | [Checking whether a deploy worked](Checking-whether-a-deploy-worked.md) | 2026-12-23 |
| Checking an AI-built app means driving it in a browser and keeping the evidence | [Checking an AI-built web app](Checking-an-AI-built-web-app.md) | 2026-12-23 |
| A share link is an unlisted address on the vendor's own domain (Cloudish: 32 random characters before `cloudish.app`, a label optional) | https://cloudish.ai/skill.md | 2026-12-23 |

---

*Last checked against the sources on 2026-12-23.*
