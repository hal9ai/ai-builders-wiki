---
title: "How to point a model SDK at a different server"
description: "A model SDK's base URL is a setting, so the same client code can call a compatible endpoint run by someone else: change the base URL, keep the API key in the same place, and check the vendor's compatibility page for what still works."
category: How-to
tags: [models, providers, costs]
order: 23
checked: 2026-12-26
---

<!-- NAV:START -->
[Home](README.md) › [How-to](Category-How-to.md) · Tags: [models](Tag-models.md), [providers](Tag-providers.md), [costs](Tag-costs.md)
<!-- NAV:END -->

# How to point a model SDK at a different server

**Every official model SDK lets you set the base URL, the address it sends requests to, so the same client code can call an OpenAI-compatible or Anthropic-compatible endpoint run by someone else — you change the URL and keep the key in the same constructor argument.** The vendor's model names, the features that work, and who bills you change with the server; the code that calls it mostly does not.

## Why you would

Three reasons turn up more often than the rest:

- **One key for several providers.** A gateway that speaks a vendor's shape can route to models from more than one maker, so an app holds one credential instead of one per vendor.
- **A provider that only offers a compatible endpoint.** Some sellers resell or proxy models they did not train; they publish the same request shape rather than a new one.
- **A key someone else holds.** When a deployment, an employer or a paid marketplace supplies the endpoint, the app gets a URL and a key, not a vendor account.

The wiki's own [models and providers](AI-providers-and-models.md) page covers who makes what; this page is about the mechanics of pointing at one.

## The setting has a different name per language

In both official Python SDKs the constructor takes `base_url`:

```python
from openai import OpenAI

client = OpenAI(
    base_url="https://example.com/v1",  # where requests go; the SDK's default is the vendor's
    api_key="...",                      # the server's key, in the vendor's usual argument
)
```

The OpenAI Python README shows `base_url` pointing at a non-OpenAI server, `base_url="http://my.test.server.example.com:8083/v1"`, and names an environment variable as the alternative, `# Or use the OPENAI_BASE_URL env var` ([openai-python README](https://github.com/openai/openai-python), checked 2026-12-26). The Anthropic Python SDK documents the same option with its own variable: `client = Anthropic(base_url="http://my.test.server.example.com:8083", ...)` with the note `# Or use the ANTHROPIC_BASE_URL env var` ([Python SDK](https://platform.claude.com/docs/en/cli-sdks-libraries/sdks/python), checked 2026-12-26).

In JavaScript the option is `baseURL`, which is how OpenRouter tells its users to reach it: "use the OpenAI SDK pointed at OpenRouter as a drop-in replacement", with `baseURL: 'https://openrouter.ai/api/v1'` in its JavaScript example ([OpenRouter quickstart](https://openrouter.ai/docs/quickstart), checked 2026-12-28).

**The environment variable is the quieter form, and the more dangerous one.** Anything that can read the process environment reads the key, as [running Claude Code against another provider](Using-Claude-Code-with-another-model-provider.md#keep-the-provider-key-out-of-the-agents-shell) explains. Set the base URL in the environment only where the key is already fenced in; otherwise pass both in code and keep the key in the host's secret store.

## What "compatible" does and does not promise

**A compatible endpoint matches the request and response shape, not the feature list.** One sentence of a vendor's docs saying "OpenAI-compatible" tells you the client library will probably serialize and parse correctly; it does not tell you that tool calling, structured output, prompt caching, vision or streaming behave as they do at the vendor.

That gap is why the providers who care publish a compatibility page that lists what works and what is ignored. The DeepSeek page cited on the Claude Code page above is the pattern: it says which fields it accepts, ignores or rejects, and the same page warns that the names beginning `claude-opus` map to a different model ([DeepSeek, Using the Anthropic API](https://api-docs.deepseek.com/guides/anthropic_api), checked 2026-11-13). Read the seller's page before you build on a feature.

Two concrete things go wrong first:

- **Model names are the seller's.** The client will send whatever string you give it; a name the server does not recognize fails at run time, not at compile time. Take the names from the seller's docs, not from the vendor's.
- **Errors and limits are the seller's too.** Rate limits, context windows, and the shape of an error body vary. A 401 that looks like a bad key may mean the endpoint expects the key in a different header, as [Anthropic's own SDKs do](Using-Claude-Code-with-another-model-provider.md) with `X-Api-Key` versus an `Authorization` bearer value.

## Who bills you changes with the server

Pointing at a different base URL moves the bill. The vendor account, its invoice and its console are no longer in the path; the server you are calling decides how it charges, and that may be per token, per call, or a prepaid balance.

The [paid API calls](How-paid-API-calls-work.md) page describes the shape a metered one takes: a price named before the work, a cap accepted by the caller, and a receipt. A gateway that both relays and bills adds one thing to check that a plain vendor does not: **how the price is decided when the model's output length is unknown in advance**. The [hold-and-settle](How-to-charge-for-work-whose-cost-is-only-known-afterwards.md) page covers that pattern; the API you are calling may name a maximum and settle lower after the call.

A hosted deployment that sells model calls is a real example: Cloudish registers paid paths per app, so an app can call an OpenAI-compatible `/chat/completions` or an Anthropic `/v1/messages` shape through a listed endpoint, paying from the key it already has ([Cloudish skill.md](https://cloudish.ai/skill.md?ref=cc-wiki), a disclosed example, checked 2026-12-26). That is the marketplace case above: the app holds a URL and a key, not a vendor account.

## Checklist

1. Ask the seller for the base URL, the model names, and the compatibility page; don't infer any of them from the shape.
2. Put the base URL and key in the constructor, or the two environment variables, whichever the caller's secret handling permits.
3. Call one cheap request first, and read the error body if it fails: the failure is more likely a name or a header than the code.
4. Check the compatibility page for each feature you actually use before relying on it.
5. Know who sends the invoice, and whether a hold applies, before the app takes real traffic.

## Related pages

- [Running Claude Code against another model provider](Using-Claude-Code-with-another-model-provider.md): the coding-agent version of the same move, with its own variables.
- [AI providers and models: who makes what, and how to choose](AI-providers-and-models.md)
- [How paid API calls work](How-paid-API-calls-work.md): the 402 and the receipt behind a metered endpoint.
- [How to charge for work whose cost is only known afterwards](How-to-charge-for-work-whose-cost-is-only-known-afterwards.md): the hold-and-settle pattern a token-metered seller uses.
- [Ways to use AI: chat, projects, coding agents, IDEs, APIs, SDKs](Ways-to-use-AI.md)

## See also

<!-- SEEALSO:START -->
Glossary terms used on this page: [API](Glossary.md#api), [Context window](Glossary.md#context-window), [Environment variable](Glossary.md#environment-variable), [Host](Glossary.md#host), [Model](Glossary.md#model), [Prompt](Glossary.md#prompt), [Provider](Glossary.md#provider), [Rate limit](Glossary.md#rate-limit), [Secret](Glossary.md#secret), [Streaming](Glossary.md#streaming), [Token](Glossary.md#token), [Tool](Glossary.md#tool).
<!-- SEEALSO:END -->

## Sources

All checked on 2026-12-26 unless noted.

- OpenAI, [openai-python README](https://github.com/openai/openai-python): the `base_url` example and the `OPENAI_BASE_URL` variable
- Anthropic, [Python SDK](https://platform.claude.com/docs/en/cli-sdks-libraries/sdks/python): the `base_url` example and the `ANTHROPIC_BASE_URL` variable
- OpenRouter, [Quickstart](https://openrouter.ai/docs/quickstart): the OpenAI SDK pointed at `https://openrouter.ai/api/v1`
- DeepSeek, [Using the Anthropic API](https://api-docs.deepseek.com/guides/anthropic_api) (checked 2026-11-13): what an Anthropic-compatible page lists as supported, ignored and rejected
- Cloudish, [skill.md](https://cloudish.ai/skill.md?ref=cc-wiki): a disclosed example of a marketplace that lists compatible model endpoints

---

First version written with AI assistance and checked against the [sources](#sources) on 2026-12-26. Found a mistake? [Fix it or open an issue](CONTRIBUTING.md). Text licensed under [CC BY 4.0](LICENSE).
