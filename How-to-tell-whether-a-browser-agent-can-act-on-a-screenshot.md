---
title: "How to tell whether a browser agent can act on a screenshot"
description: "Whether an agent can click what it sees depends on whether its model takes image input: check the model's input, not the tool's name, and when it cannot, drive the page by element references and hand off picture-only controls."
category: Agents
tags: [agents, vision]
order: 6
checked: 2026-12-28
---

<!-- NAV:START -->
[Home](README.md) › [Agents](Category-Agents.md) · Tags: [agents](Tag-agents.md), [vision](Tag-vision.md)
<!-- NAV:END -->

# How to tell whether a browser agent can act on a screenshot

**An agent can press a point it saw in a screenshot only if its [model](Glossary.md#model) accepts images as input; if the model is text-only, a screenshot comes back as a file the agent cannot read, and any coordinate it produces was guessed.** So check the model's input before you trust a screenshot-and-click pair, and when the model takes text only, have the agent act on element references and hand off the controls that are drawn as pictures.

## Two ways an agent can act on a page

Browser tools for models settle into two ways of naming what to press, and only one of them needs the model to see.

| Way | What the agent is given | Needs the model to read pixels? |
|---|---|---|
| By pixel | A screenshot, and a click tool that takes `x`, `y` | Yes |
| By reference | A read of the page that lists elements with an id (`ref_2`), and a click that takes the id | No |

Anthropic's browser use tool accepts both: its acting tools take a `target` that is "either a viewport-pixel coordinate or a reference to an element that `read_page` or `find` returned", and "Coordinates are viewport pixels, the pixel space of a full-viewport `screenshot`" ([Anthropic, Browser use tool](https://platform.claude.com/docs/en/agents-and-tools/tool-use/browser-use-tool), checked 2026-12-28). The reference path works from text alone: each element in a read carries a tag such as `[ref_2]`, and the agent passes it back on a later click ([same page](https://platform.claude.com/docs/en/agents-and-tools/tool-use/browser-use-tool), checked 2026-12-28).

The computer use tool is the pixel path end to end: its `screenshot` action is "Capture the full display and return it as an image", and every coordinate is "in the pixel space of the full-display screenshots you return" ([Anthropic, Computer use tool](https://platform.claude.com/docs/en/agents-and-tools/tool-use/computer-use-tool), checked 2026-12-28). That design assumes the model can look.

## A text-only model still gets handed the picture

Images travel to a model as a content block in the message, not through an endpoint of their own — Anthropic's `image` block takes a `base64` or `url` source, and OpenAI's is an `image_url` part that holds a URL or a data URL ([How to send an image to an AI model](How-to-send-an-image-to-an-AI-model.md) collects both vendor pages). A model that takes text only has nothing to put that block into, so the tool that produced it has to decide what the agent receives instead.

The trap is a tool pair that reads as one capability. A screenshot tool described as "take a screenshot to look at the page" and a click tool described as "a point in the viewport the screenshot shows" both invite the agent to look. A text-only model calls the screenshot, gets back a URL or a file name and no description of the picture, and then has to invent the coordinates for the click. That is the one step in a form-filling loop where the agent guesses, and a guess on a page can press the wrong button as easily as the right one.

Anthropic's vision page is explicit that images can arrive inside a tool result — it counts "images nested inside `tool_result` content (for example, screenshots returned to the computer use tool)" ([Anthropic, Vision](https://platform.claude.com/docs/en/build-with-claude/vision), checked 2026-12-28) — which is exactly the path a browser tool uses, and exactly the path a text-only model drops.

## Check the model's input, not the tool's name

OpenAI frames the same requirement from the other side: "Use a vision-capable model to describe images", and "Vision models convert image inputs into billable input tokens" ([OpenAI, Images and vision](https://developers.openai.com/api/docs/guides/images-vision), checked 2026-12-28). A model page lists the input modalities it supports; that list, not the tool inventory, answers the question.

So ask two things before relying on pixels:

1. **Does the model's own documentation list image input?** If the model is described for text, or its [provider](Glossary.md#provider) lists only text input, a screenshot is not model input.
2. **What does the screenshot tool return?** A tool that answers with bytes or a link the model cannot open is a tool for a person. The description should say so.

If both answers point at text, the agent cannot press a point from what it sees, and the coordinate tools are there for coordinates that came from something else — a position the task supplied, a link the read gave. Anthropic notes the general limit anyway: "Claude's spatial reasoning has limits" and coordinate accuracy should be spot-checked before use at scale ([Anthropic, Coordinates and bounding boxes](https://platform.claude.com/docs/en/build-with-claude/vision-coordinates), checked 2026-12-28).

## What to do when the model is text-only

- **Act by reference.** Have the page read return every field, button and link with an id, and have the click tool take that id. This is the same shape Anthropic's browser tool exposes, and it costs no image tokens.
- **Say in the tool descriptions that a screenshot is for a person.** A description that says "this returns a link for a person; you cannot see the image" stops the guess at the source.
- **Hand off the picture-only controls.** A canvas, a map, a widget drawn on an image, a captcha: if the page's text cannot locate it, the agent should stop and tell the person what to press, rather than take a screenshot it cannot read. Stopping to ask is the escape hatch an [agent](Glossary.md#agent) has for a step it cannot do.
- **Bound the coordinates it does have.** If a known point must be pressed by pixel, return the viewport size with the screenshot (scroll offset, width, height) so the number is checked against a frame rather than invented.

## Related pages

- [How to send an image to an AI model](How-to-send-an-image-to-an-AI-model.md)
- [How an agent finds a tool](How-an-agent-finds-a-tool.md)
- [What an AI agent is](AI-agent.md)

## See also

<!-- SEEALSO:START -->
Glossary terms used on this page: [Agent](Glossary.md#agent), [Model](Glossary.md#model), [Provider](Glossary.md#provider), [Token](Glossary.md#token), [Tool](Glossary.md#tool).
<!-- SEEALSO:END -->

## Sources

All checked on 2026-12-28.

- Anthropic, [Browser use tool](https://platform.claude.com/docs/en/agents-and-tools/tool-use/browser-use-tool) — a `target` is a viewport-pixel coordinate or a `ref` from `read_page`/`find`; coordinates are viewport pixels; element tags such as `[ref_2]` are passed back on a later click.
- Anthropic, [Computer use tool](https://platform.claude.com/docs/en/agents-and-tools/tool-use/computer-use-tool) — the `screenshot` action captures the full display and returns it as an image; click coordinates are in screenshot pixels.
- Anthropic, [Vision](https://platform.claude.com/docs/en/build-with-claude/vision) — images are content blocks with a `base64` or `url` source; images nested inside `tool_result` content, such as screenshots returned to the computer use tool.
- Anthropic, [Coordinates and bounding boxes](https://platform.claude.com/docs/en/build-with-claude/vision-coordinates) — spatial reasoning limits and spot-checking coordinate output.
- OpenAI, [Images and vision](https://developers.openai.com/api/docs/guides/images-vision) — "Use a vision-capable model to describe images"; vision models convert image inputs into billable input tokens.

---

First version written with AI assistance out of a session fixing a browser agent's tool descriptions, and checked against the [sources](#sources) on 2026-12-28. Found a mistake? [Fix it or open an issue](CONTRIBUTING.md). Text licensed under [CC BY 4.0](LICENSE).
