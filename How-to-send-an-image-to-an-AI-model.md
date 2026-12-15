---
title: "How to send an image to an AI model"
description: "An image travels as a content block beside the text — bytes as a base64 data URL or a link to the file — and it is billed in tokens, so a proxy that flattens that block, or counts base64 as text, breaks it."
category: How-to
tags: [models, vision, costs]
order: 17
checked: 2026-11-29
---

<!-- NAV:START -->
[Home](README.md) › [How-to](Category-How-to.md) · Tags: [models](Tag-models.md), [vision](Tag-vision.md), [costs](Tag-costs.md)
<!-- NAV:END -->

# How to send an image to an AI model

**An image reaches a model as a content block in the message, not through a separate endpoint: the block carries the picture as base64 bytes or a URL (or a file id), next to the text that asks about it, and the API counts the image in input [tokens](Glossary.md#token) whether or not your code handles it.** Two things then break in practice: a translation layer that drops the block, and a token estimate that counts base64 characters as if they were words.

## The same picture in two envelopes

Anthropic and OpenAI name the block differently but carry the same three things — media type, bytes, an optional detail hint.

Anthropic's Messages [API](Glossary.md#api) uses an `image` block whose `source` is either `base64` (with `media_type` and `data`) or `url` (with `url`): Claude "can read image URLs … use the `url` source type instead of `base64` in the `image` content block" ([Anthropic, Vision](https://platform.claude.com/docs/en/build-with-claude/vision), checked 2026-11-29). Supported formats are JPEG, PNG, GIF and WebP; animations are not supported and only the first frame is used.

OpenAI's chat completions use an `image_url` part whose `image_url.url` is either an http(s) URL or a `data:` URL. The guide lists providing "a fully qualified URL to an image file" and providing "an image as a Base64-encoded data URL"; the `detail` parameter "controls image preprocessing" and "defaults to `auto`" ([OpenAI, Images and vision](https://developers.openai.com/api/docs/guides/images-vision), checked 2026-11-29).

A `data:image/png;base64,…` URL is the common denominator. If you run a proxy that translates between the two shapes, map `image` to `image_url`, keep a URL source as a URL, and pass the detail hint through when the caller sets one.

## An image is tokens, and not four characters per token

Both providers charge the picture as input tokens. OpenAI says it plainly: "Vision models convert image inputs into billable input tokens." Anthropic quotes the size in *patches*: "Each patch is a 28×28-pixel block of the image, referred to as a visual token. An image, therefore, costs `⌈width / 28⌉ × ⌈height / 28⌉` visual tokens", capped by a per-model maximum resolution ([Anthropic, Vision](https://platform.claude.com/docs/en/build-with-claude/vision), checked 2026-11-29). A 1000×1000 image is about 1,300 visual tokens, not a handful.

That matters most in a proxy or a client that estimates tokens before the provider answers: base64 is four characters per three bytes, so counting JSON as `length / 4` turns a 1 MB screenshot into roughly a quarter of a million "tokens". Replace each image payload with a placeholder and add a flat per-image estimate (about 1,500 tokens covers an ordinary screenshot) instead.

## The image may arrive inside a tool result

When an agent reads an image file or takes a screenshot, the picture comes back as a tool result, not as a user message. Anthropic's limits section counts "images nested inside `tool_result` content (for example, screenshots returned to the computer use tool)" ([Anthropic, Vision](https://platform.claude.com/docs/en/build-with-claude/vision), checked 2026-11-29).

If your translation layer flattens a tool result to its text — the usual shortcut, because an OpenAI `tool` message holds text only — the image silently disappears. The model still answers, often plausibly, because the filename or the earlier text mentions the subject; that is a forwarding bug that looks like a model failure. Carry images from a tool result onto the user turn that follows it, as `image_url` parts, and leave a short text placeholder in the tool message.

Two smaller traps in the same place:

- An image-only user turn is legal (a picture and no text), but a translator that only emits turns with text drops it, and the provider rejects the request as having no messages. Emit a turn whenever any content part exists.
- Carry every supported source. Dropping a `url` source because only `base64` was coded leaves those requests with no image at all.

## Limits worth knowing

Anthropic's API accepts up to 10 MB per image, base64-encoded (5 MB on Amazon Bedrock), 8000×8000 px, and 100 images per request for models with a 200k-token context window ([Anthropic, Vision](https://platform.claude.com/docs/en/build-with-claude/vision), checked 2026-11-29). Your own request-body limit has to sit above the largest image you accept, with room for base64's 4/3 growth.

## How to check it actually works

Send a picture whose content contradicts its filename: a solid green triangle saved as `asset-7731.png`. Ask "describe the shape and colour", with no hints. If the answer is green triangle, the image reached the model. If it says red circle — or answers from the name — the block was dropped somewhere between your client and the provider. Repeat the test once with the image pasted into the message and once through a tool result; the two travel different code paths.

## Related pages

- [How paid API calls work](How-paid-API-calls-work.md)
- [AI providers and models](AI-providers-and-models.md)
- [How an agent finds a tool](How-an-agent-finds-a-tool.md)

## See also

<!-- SEEALSO:START -->
Glossary terms used on this page: [Agent](Glossary.md#agent), [API](Glossary.md#api), [Context window](Glossary.md#context-window), [Model](Glossary.md#model), [Provider](Glossary.md#provider), [Token](Glossary.md#token), [Tool](Glossary.md#tool).
<!-- SEEALSO:END -->

## Sources

All checked on 2026-11-29.

- Anthropic, [Vision](https://platform.claude.com/docs/en/build-with-claude/vision) — the `image` block and `url` source, patch-based visual tokens, the 28×28 formula, images nested in `tool_result` content, the size and count limits, and supported formats.
- OpenAI, [Images and vision](https://developers.openai.com/api/docs/guides/images-vision) — the URL and base64 data-URL ways to supply an image, the `detail` parameter, and the statement that images become billable input tokens.

---

First version written with AI assistance and checked against the [sources](#sources) on 2026-11-29. Found a mistake? [Fix it or open an issue](CONTRIBUTING.md). Text licensed under [CC BY 4.0](LICENSE).
