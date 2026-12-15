---
title: "What's in a Cloud — episode 1 transcript"
description: "Full transcript and sources of episode 1, 'Your \"agent\" isn't an agent (and that's fine)': chatbot vs copilot vs automation vs agent, and who decides the next step."
category: Other sources
tags: [audio, agents]
order: 6
checked: 2026-12-04
---

<!-- NAV:START -->
[Home](README.md) › [Other sources](Category-Other-sources.md) · Tags: [audio](Tag-audio.md), [agents](Tag-agents.md)
<!-- NAV:END -->

# What's in a Cloud — episode 1 transcript

**Episode 1 — "Your 'agent' isn't an agent (and that's fine)"** (2026-12). [Listen on Spotify](https://open.spotify.com/episode/2h2Ca3J8pI7zPJYSpJbiV6); [watch on YouTube](https://youtu.be/ety4uzNOLW8).

Pablo, the less-technical co-founder, and Mykola, the newest intern on his first day, pull the word "agent" apart: chatbot, copilot, automation, agent — four words, one spectrum, and the thing that moves you along it is who decides the next step.

## Transcript

**Mykola:** Yeah, and to be honest — I've kinda spent the last few years training models and doing optimization. I mean, with my thesis, I've been in some sort of a parallel universe, all mathy and technical... but in the real world, things can be confusing... For example, it's still not really clear to me what people actually mean when they say "I'm using AI", or "an agent", or "a bot". Everyone's using the same words, and I'm pretty sure they don't all mean the same thing...

**Pablo:** Yes, and that actually comes up a lot in our work...

**Mykola:** I can imagine. I'm super impatient to get started. Half a year ago, I didn't really anticipate finding myself interning at Hal9 this year already ...

**Pablo:** And we're very happy to have you! Again, welcome to Hal9. Yeah, you know, I'm on calls with customers all day. And I keep hearing those exact words you just said, used like they're all the same thing. "We added an agent." "Our AI does that." "There's a bot." And the word that's worst right now is "agent".

**Mykola:** It's everywhere. In my lab people called everything an agent. The autocomplete in the editor. The chatbot on the website. The cron job that regenerates a report every Monday.

**Pablo:** The cron job! That's a good one. So let's do this properly, because the wiki we started — the github repo, AI builders wiki — defines an AI agent, but it does not answer the question people actually fight about, which is: where's the line? Between a chatbot, a copilot, automation, and an agent.

**Pablo:** So you tell me, technically, where the line is. I'll tell you where the line is in the real world, and we'll see how far apart those two lines are.

**Mykola:** Okay. The clean answer, the one I'd defend, is: it's about who decides the next step. That's it. That's the whole taxonomy.

**Pablo:** Who decides the next step. Go on.

**Mykola:** A chatbot answers. That's all it does. You write something, it writes something back, the turn is over. The person decides everything — what to ask, what to do with the answer. One call to the model per message, more or less.

**Pablo:** So a chatbot is the thing on a website that says "how can I help" and then apologizes a lot.

**Mykola:** Right. And it's not less than an agent, it's just a different shape. Then you have automation, which people call a workflow. The steps are known in advance, and your code decides them, every time, in the same order. New invoice comes in: extract the fields, check the totals, save it to the database. Same three steps, forever. The model is just one gear in that machine — it reads the invoice, maybe. But the path is fixed.

**Pablo:** So automation is "your code decides." Chatbot is "the person decides."

**Mykola:** Exactly. And an agent is the third case: the model decides, at run time. You give it a goal and some tools, and it picks the next action, sees the result, picks again. You don't know how many steps it'll take. The wiki's example is "this test fails — find out why and fix it." The model runs the test, reads the file, edits the line, runs it again. Nobody wrote that path in advance.

**Pablo:** So "agent" means "it decides as it goes." Not "it's smart" or "it uses AI." Specifically "it decides the next step."

**Mykola:** That's the line I'd draw. And then a copilot is the odd one out, because it's more a role than a separate category. A copilot is an agent with the autonomy turned way down — it suggests, you approve. It's sitting next to you rather than running ahead of you. So "copilot" and "autonomous agent" aren't two different machines; they're the same machine at two different settings on the permission dial.

**Pablo:** Okay. So I've got your clean line. Now let me tell you what a customer means when they say "agent", because this is where your first day is going to get interesting. They don't mean any of those four. They mean — "the AI thing we bought."

**Mykola:** That's... not a category.

**Pablo:** It's the only category they need. I was on a call last week — a founder, smart person, runs a small logistics company. She says, "we've added an agent that answers our customer emails." And I asked what it does, and it's a form on the website that sends the text to ChatGPT and puts the reply in a ticket. One call. No tools, no loop, no decision. It's a chatbot with extra steps. But in her head — and in her investor deck — it's "our AI agent."

**Mykola:** So when the word gets used that loosely, does my taxonomy even matter? If the customer already decided it's an agent, my correction is just... pedantry.

**Pablo:** That's the real question, and I don't think the answer is "no, it doesn't matter." I think the answer is: it matters, but for a completely different reason. Not for labeling. For risk.

**Mykola:** Say more.

**Pablo:** You said a chatbot makes one call per message. Automation follows a fixed path. An agent — a real one — keeps going. Nobody knows how many steps. Every step costs money, and every step can be wrong, and it keeps going after the wrong one. So the word "agent" isn't a badge of honor. It's a warning label about how wrong things can go, and how expensive.

**Mykola:** That maps to something concrete, actually. When a model is picking the next step, its mistakes compound. A chatbot gets one answer wrong, and that's the end of the story — one wrong answer. An agent picks a wrong action, then reads the result of that wrong action, and picks the next action based on it. The wrongness feeds back in. That's why an agent can loop for a long time doing something you never wanted, and you're paying for every turn.

**Pablo:** Every turn. So now the word matters again, doesn't it? Because if the founder who says "we have an agent" actually has a chatbot, the risk is low and she should stop paying for the word. But if she has a real agent and calls it a chatbot — she's about to get a bill she didn't see coming.

**Mykola:** So the line isn't about being correct. It's about predicting the two things that actually hurt: cost and blame.

**Pablo:** Cost and blame. Exactly. And here's the part I've learned from talking to customers that you won't find in any documentation. Nobody gets burned by the chatbot. Nobody files a support ticket because the autocomplete was unhelpful. People get burned by the agent — the thing that decided to act, repeatedly, at their expense, and then they can't point at who decided.

**Mykola:** That's the "who decides" line doing double duty, isn't it? I meant it as a technical definition. You're pointing out it's also a responsibility definition. Who decides the next step — that's also who's responsible for the next step.

**Pablo:** That's exactly it. And that's why I get a little allergic when every vendor on Earth slaps "agent" on a button. Not because it's inaccurate. Because it hides the one fact the buyer actually needs: does this thing decide on its own, or not? Because if it decides on its own, I need to know before it decides something expensive.

**Mykola:** So maybe the whole argument — "is it really an agent?" — is people fighting about the wrong half of the sentence. They're arguing about the noun. The part that matters is the verb: decides.

**Pablo:** I like that. But now push back on me, because you're the one who's supposed to keep me honest. I'm about to say "the taxonomy doesn't matter, only the risk does." Is that too far?

**Mykola:** It's too far in one direction. Because the taxonomy decides what you build. If a founder thinks she needs an agent when she needs a function, she builds a loop — something that decides as it goes — where a fixed three-step program would be cheaper, faster, and testable. Microsoft says it bluntly: if you can write a function to do it, do that. Don't use an agent. So the taxonomy isn't just for labeling. It's a design warning: an agent is what you reach for when you don't know the steps in advance. Using one when the steps are known is paying for uncertainty you didn't need.

**Pablo:** Right, so we've actually found the line, and it's not where the fight usually happens. The fight is usually "chatbot versus agent." And the real line is "known versus unknown steps." If you know the steps, it's automation — write the function. If you don't, and a model has to figure them out, that's when you've got an agent. And the moment you say "agent," you're also saying "this can act without me, and I need a cap on that."

**Mykola:** And the copilot — the thing everyone actually wants — is just the agent with you standing next to the dial. Which means the four words aren't four different inventions. They're one spectrum, and the thing that moves you along it is how much you let the model decide.

**Pablo:** So here's my position, and I'll say it once so you can quote it back to me. Stop asking "is it an agent?" — that's the wrong question, and it's why the word is a mess. Ask "who decides the next step?" Because the answer to that one question tells you the cost, the risk, and who's to blame when it goes wrong. And a chatbot and an agent differ on all three.

**Mykola:** And if you can't answer "who decides," you don't have an agent problem or a chatbot problem. You have a documentation problem. You don't actually know what you built.

**Pablo:** There it is. That's the one-line version: the question isn't "is it an agent?" — it's "who decides the next step?"

**Mykola:** Yeah so, I guess in general I'm all for the clean definitions... The definitions do matter. But they're only useful because of what they predict. A definition that doesn't predict cost or risk is just a vocabulary quiz.

**Pablo:** That's the show in one sentence. For the person who listened and wants the neutral definition in writing — with sources and dates — that's the wiki page "What an AI agent is", at aibuilderswiki.com. Link in the description. And next episode, we do the same thing to a word that's even more overused: what a GPU actually is.

**Mykola:** I'll be there.

**Pablo:** Okay, so let's say bye to our listeners for today — thanks so much for joining us!

**Mykola:** Ciao! ... So Pablo, my first project — that's the ... *(fades out)*

## Sources

| Fact said in the episode | Source | Checked |
|---|---|---|
| The neutral definition: the difference is "who decides the next step" | https://aibuilderswiki.com/AI-agent | 2026-12-04 |
| Microsoft: "if you can write a function to handle the task, do that instead of using an AI agent" (paraphrased in the episode as "if you can write a function to do it, do that") | Microsoft Learn — Microsoft Agent Framework, Agent vs Workflow guidance | to verify on publish |

The episode is a position, not the neutral definition. For the sourced, dated definition, see [What an AI agent is](AI-agent.md).

---

*Last checked against the sources on 2026-12-04.*
