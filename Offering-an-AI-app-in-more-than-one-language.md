---
title: "How to offer an AI app in more than one language"
description: "Translate in the client, have the server send English text plus a stable code, and set the language separately for the model's replies and for speech, because translating the buttons changes neither."
category: How-to
tags: [product, models, audio]
order: 22
checked: 2026-12-23
---

<!-- NAV:START -->
[Home](README.md) › [How-to](Category-How-to.md) · Tags: [product](Tag-product.md), [models](Tag-models.md), [audio](Tag-audio.md)
<!-- NAV:END -->

# How to offer an AI app in more than one language

**Keep every translation in the client, let the server send plain English plus a stable code, and set the language separately for the model's replies and for speech.** An AI app has three things to translate, not one: the text you wrote, the text the [model](Glossary.md#model) writes, and the voice. Translating the buttons changes only the first.

## Keep one list of languages

**Put each language's facts in one place, and have everything else read it.** A list like this replaces checks such as `if (lang === 'es')`, which have to be found and edited again for every new language.

```js
const LANGUAGES = {
  en: { label: 'English', htmlLang: 'en' },
  pt: {
    label: 'Português',
    htmlLang: 'pt-BR',
    speechCode: 'pt',
    reply: 'natural Brazilian Portuguese, addressing the user as "você"',
  },
};
```

Also set the page's `lang` attribute from it: MDN explains that this lets screen readers choose the correct pronunciation ([MDN](https://developer.mozilla.org/en-US/docs/Web/HTML/Reference/Global_attributes/lang), checked 2026-12-23).

## Send errors as a code and English text

**The server sends a code, an English message and any values; the client translates by code and falls back to the English.**

```json
{ "error": "Files must be under 25 MB.", "code": "file_too_large", "params": { "max": 25 } }
```

- **Do not match on the sentence.** Fixing a typo on the server would silently break the translation, and a message that contains a number or a name never matches twice. The standard for HTTP error bodies says the same of its human-readable field: "Consumers SHOULD NOT parse the "detail" member for information" ([RFC 9457, section 3.1.4](https://www.rfc-editor.org/rfc/rfc9457.html#section-3.1.4), checked 2026-12-23).
- **The fallback lets you translate gradually.** An unknown code shows a useful English message instead of a blank one.
- **Errors do not all arrive the same way.** A failure in the middle of a streamed reply, or in a background job, does not come back as an HTTP error. Give those a code too.

## Store codes, not translated sentences

**Anything saved with a conversation should be saved as a code and values.** Lines such as "Searched 5 sources" are often written once and stored. If the stored text is already translated, it stays in that language after the user switches. With `{ "code": "searched", "params": { "count": 5 } }` the client can show it in the current language, with the right plural.

## Tell the model which language to write

**Name the language, the variety and the form of address in the system prompt.** Say what it covers (replies, documents, titles) and what must stay as it is: code, file paths, URLs and quotations. Small background calls need the same instruction, because each has its own prompt: chat titles, summaries and saved memories are easy to miss.

## Choose a voice, not just a language code

**A language code and a voice are separate settings, and you should check both.** As an example, ElevenLabs' text-to-speech API takes a `language_code` "used to enforce a language for the model and text normalization", which is ignored if the model does not support that language — and its reference adds that the parameter "is not supported for multilingual_v2 models", so the model that handles many languages does not take the hint ([API reference](https://elevenlabs.io/docs/api-reference/text-to-speech/convert), checked 2026-12-28). The voice is a different choice: its docs say of the Multilingual v2 model that it keeps "the speaker's unique characteristics and accent" across languages ([models](https://elevenlabs.io/docs/overview/models), checked 2026-12-23). So list the voices your account has, and have a native speaker listen before you launch.

## Test it

- **Compare dictionaries automatically.** For every language, check that the keys, plural forms and placeholders such as `{count}` match the original.
- **Check the narrowest and the most crowded screen sizes.** Longer words wrap, and each new language makes a language switcher wider. See [how to tell whether a page overflows](How-to-tell-whether-a-page-overflows.md).
- **Have a native speaker read it.** Tests find missing text, not awkward text.

## Related pages

- [How to tell whether a page overflows](How-to-tell-whether-a-page-overflows.md)
- [How to check a web app an AI built](Checking-an-AI-built-web-app.md)
- [How to keep an AI reply running when the browser refreshes](Keeping-an-AI-reply-running-when-the-browser-refreshes.md)

## See also

<!-- SEEALSO:START -->
Glossary terms used on this page: [API](Glossary.md#api), [Model](Glossary.md#model), [Prompt](Glossary.md#prompt), [System prompt](Glossary.md#system-prompt).
<!-- SEEALSO:END -->

## Sources

All checked on 2026-12-23.

- IETF, [RFC 9457: Problem Details for HTTP APIs](https://www.rfc-editor.org/rfc/rfc9457.html), section 3.1.4.
- MDN, [HTML lang global attribute](https://developer.mozilla.org/en-US/docs/Web/HTML/Reference/Global_attributes/lang).
- ElevenLabs, [Create speech](https://elevenlabs.io/docs/api-reference/text-to-speech/convert); [Models](https://elevenlabs.io/docs/overview/models).

---

First version written with AI assistance and checked against the [sources](#sources) on 2026-12-23. Found a mistake? [Fix it or open an issue](CONTRIBUTING.md). Text licensed under [CC BY 4.0](LICENSE).
