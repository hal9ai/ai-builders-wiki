---
title: "How to turn on web search for a model call and read its citations"
description: "Ask OpenRouter to search before answering with the web plugin, then read the pages it actually consulted from the response's annotations instead of parsing URLs out of the prose."
category: How-to
tags: [models, providers, costs]
order: 26
checked: 2026-12-28
---

<!-- NAV:START -->
[Home](README.md) › [How-to](Category-How-to.md) · Tags: [models](Tag-models.md), [providers](Tag-providers.md), [costs](Tag-costs.md)
<!-- NAV:END -->

# How to turn on web search for a model call and read its citations

**Add the `web` plugin to the request and read the `url_citation` annotations from the reply: OpenRouter runs the search, returns the answer, and lists the pages it consulted in a structured field you can store.** The two things that make this worth a page are the plugin's `engine` choice — which decides who runs the search and how it is priced — and the fact that the annotation list is the provider's own record, not a guess at the links in the answer text.

## Turn it on two ways

OpenRouter models can use search by "activating and customizing the `web` plugin, or by appending `:online` to the model slug" ([OpenRouter, Web Search](https://openrouter.ai/docs/guides/features/plugins/web-search), checked 2026-12-28). `:online` "is a shortcut for using the `web` plugin," equivalent to `"plugins": [{ "id": "web" }]`.

The plugin form is the one to write in app code, because the model id stays the plain one — `openai/gpt-6-luna`, not `openai/gpt-6-luna:online`. A scheduler that records which model gave each answer, prices the call from a catalog keyed by model id, or filters by model later, all want the plain id; the `:online` suffix leaks "*this call searched*" into a field that is supposed to mean "*which model*". The suffix is handy in a curl test.

```json
{
  "model": "openai/gpt-6-luna",
  "messages": [{ "role": "user", "content": "Best cheap host for a side project?" }],
  "plugins": [{ "id": "web", "engine": "native", "max_results": 3 }]
}
```

## Pick the engine on purpose

The plugin's `engine` selects who performs the search. The documented values are `native` ("Uses the model provider's built-in web search"), `exa`, `firecrawl`, `parallel` and `perplexity` ([OpenRouter, Web Search](https://openrouter.ai/docs/guides/features/plugins/web-search), checked 2026-12-28).

The default depends on the model: "Native search is used by default" for OpenAI, Anthropic, Perplexity and SpaceXSI; "Gemini models use Exa by default"; otherwise "Exa search is used for all other models or when native search is not supported" (same page, checked 2026-12-28). So a request that omits `engine` can be priced by a different search vendor depending on which model it went to.

The prices are not the same. On the same page (checked 2026-12-28):

- **Native** — "Pricing is passed through directly from the provider", and the provider's search context size (low/medium/high) affects it.
- **Exa** — "Auto remains the default at $0.007 per request", with up to 10 results, then $0.001 each.
- **Perplexity** — "$0.005 per request".
- **Firecrawl** — "$0.005 per search plus $0.0125 per returned result".
- **Parallel** — Turbo/Fast "$0.001 per request"; Basic/Advanced "$0.005 per request" for up to 10 results, then $0.001 each.

`max_results` is settable (the sample shows `"max_results": 1, // Defaults to 5`, same page, checked 2026-12-28). Keep it small when the answer, not a reading list, is the point — every returned result is also prompt text billed as ordinary input tokens ("Search-result prompt tokens are also billed as LLM usage", same page, checked 2026-12-28).

**If the app holds a hard spend cap — a prepaid hold, a per-call meter — `engine: "native"` is the one whose price the OpenRouter catalog publishes per model.** `GET https://openrouter.ai/api/v1/models` carries a `pricing.web_search` field (per request) on many models — 180 of 491 when checked on 2026-12-28 — alongside `prompt` and `completion`. A third-party engine's fee is not in that catalog, so a worst-case bound computed from the catalog alone would miss it. Pin the engine and read the field, rather than taking the per-model default.

## Read the citations from the response

**Search results arrive in the assistant message's `annotations` array, not in the answer text.** Each entry has `"type": "url_citation"` and a `url_citation` object with `url`, `title`, `content`, `start_index` and `end_index`. The page says the results are "standardized by OpenRouter to follow the same annotation schema" ([OpenRouter, Web Search](https://openrouter.ai/docs/guides/features/plugins/web-search), checked 2026-12-28).

Two details when storing them:

- **Filter on `type`, and deduplicate by URL.** The array can hold other annotation kinds, and the same page can be cited more than once in one answer. Ten lines of code avoid both:

```js
function citationsOf(message) {
  const out = [];
  const seen = new Set();
  for (const a of message?.annotations || []) {
    if (a?.type !== 'url_citation') continue;
    const url = a.url_citation?.url;
    if (typeof url !== 'string' || !url || seen.has(url)) continue;
    seen.add(url);
    out.push({ url, title: a.url_citation?.title || null });
  }
  return out;
}
```

- **Store them on the answer, beside the answer text.** They are evidence of what the model read, and they are the only trustworthy version of "sources" for a searched answer. A [judge model](Glossary.md#model) asked to list the sources from the prose can only guess which URL belongs to which claim; the annotations say which pages were actually placed in front of the model.

## What it changes about the measurement

Turning search on measures a different thing, so keep the two apart rather than mixing them. A model's answer from training data and its answer with a search box in front of it can disagree completely — a brand missing from what a model learned may be named on the page a search surfaces.

- **Record which mode each answer came from** (a column on the answer row, not a separate table), and score each mode separately.
- **Do not put a closed-book answer into the search series.** If a model or route cannot search, refuse the searched request rather than letting it answer from memory under the search label.
- **Expect search to cost more than the model's tokens suggest.** The fee is per request, the fee varies by model and engine, and the fetched pages add prompt tokens — so the same question costs more in the searched pass.

## What to watch

- **The engine default can change cost under you.** Pass `engine` explicitly rather than relying on the per-model default.
- **Annotations exist only when the provider searched.** A response with no annotations is not a failure; it means nothing was retrieved, and the citations list should be empty rather than invented.
- **Prices on the OpenRouter page move.** Take the fee from the catalog at request time if the app bounds spend, and re-check the docs page before relying on a number above.

## Related pages

- [How to point a model SDK at a different server](How-to-point-a-model-SDK-at-a-different-server.md): reaching an OpenAI-compatible endpoint such as OpenRouter from client code.
- [How to keep history when the questions you track change](How-to-keep-history-when-the-questions-you-track-change.md): storing answers from a daily question tracker so the history survives.
- [How to charge for work whose cost is only known afterwards](How-to-charge-for-work-whose-cost-is-only-known-afterwards.md): holding a maximum per call and settling to the real cost — the shape that needs a worst-case bound on search fees.

## See also

<!-- SEEALSO:START -->
Glossary terms used on this page: [LLM](Glossary.md#llm), [Model](Glossary.md#model), [Prompt](Glossary.md#prompt), [Provider](Glossary.md#provider), [Token](Glossary.md#token).
<!-- SEEALSO:END -->

## Sources

All checked on 2026-12-28.

- OpenRouter, [Web Search](https://openrouter.ai/docs/guides/features/plugins/web-search) — the `web` plugin and `:online` shortcut; the five engines and their defaults; `max_results` default of 5; annotation schema (`url_citation` with `url`, `title`, `content`, `start_index`, `end_index`); per-engine pricing; result tokens billed as prompt tokens.
- OpenRouter, [Model catalog API](https://openrouter.ai/api/v1/models) — per-model `pricing` including `web_search` (180 of 491 models when checked), read directly for the count.

---

First version written with AI assistance while adding a web-search measurement mode to a model-comparison app on 2026-12-28, and checked against the [sources](#sources) on 2026-12-28. Found a mistake? [Fix it or open an issue](CONTRIBUTING.md). Text licensed under [CC BY 4.0](LICENSE).
