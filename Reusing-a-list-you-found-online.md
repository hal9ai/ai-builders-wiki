---
title: "How to tell whether your agent may reuse a list it found online"
description: "Check the licence and any reserved rights before your agent copies data into your app."
category: How-to
tags: [data, agents]
order: 50
checked: 2026-12-23
---

<!-- NAV:START -->
[Home](README.md) › [How-to](Category-How-to.md) · Tags: [data](Tag-data.md), [agents](Tag-agents.md)
<!-- NAV:END -->

# How to tell whether your agent may reuse a list it found online

**Look for a licence or terms that allow it; being able to download a page is not permission to copy it.** This matters when you ask an [AI agent](AI-agent.md) to build a directory, a dataset or a seed table from public sources. This page is a checklist, not legal advice.

## Check each source

1. **Find the licence.** Look in the page footer, the terms, and the repository's `LICENSE` file.
2. **No licence on a repository is not a yes.** GitHub's documentation says that without a licence, default copyright laws apply and others may not reproduce or distribute the work ([GitHub: licensing a repository](https://docs.github.com/en/repositories/managing-your-repositorys-settings-and-features/customizing-your-repository/licensing-a-repository), checked 2026-12-23).
3. **Look for reserved rights.** In the EU, the text and data mining exception in Article 4 does not apply where the rightholder has expressly reserved that use, for example by machine-readable means ([Directive 2019/790](https://eur-lex.europa.eu/eli/dir/2019/790/oj/eng), checked 2026-12-23). Some sites write the reservation as comments in `robots.txt`, so have your agent read the file, not only its rules.
4. **Do not treat `robots.txt` as a licence.** The standard says its rules are not a form of access authorization ([RFC 9309](https://www.rfc-editor.org/rfc/rfc9309.txt), checked 2026-12-23). It tells crawlers what the site asks of them.

## What common licences ask of you

| Licence | Reuse | What you must do |
|---|---|---|
| [CC0](https://creativecommons.org/publicdomain/zero/1.0/) | Any purpose, including commercial | Nothing under copyright; patent and trademark rights are not affected (checked 2026-12-23) |
| [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/) | Any purpose, including commercial | Give credit, link the licence, say if you changed it (checked 2026-12-23) |
| [CC BY-SA 4.0](https://creativecommons.org/licenses/by-sa/4.0/) | Any purpose, including commercial | As CC BY, and share what you build from it under the same licence (checked 2026-12-23) |

## Ask your agent to do this

> Before copying data from any source, tell me its licence or terms and where you read them. Skip sources that reserve their rights or have no licence, and list what you skipped. Keep the source of each record.

Keeping the source on each record lets you add credits, and remove one source later without rebuilding everything.

## Related pages

- [Querying a web crawl from a small app](Querying-a-web-crawl-from-a-small-app.md)
- [Legal pages for an AI app](Legal-pages-for-an-AI-app.md)

## See also

<!-- SEEALSO:START -->
Glossary terms used on this page: [Agent](Glossary.md#agent).
<!-- SEEALSO:END -->

## Sources

- [GitHub: licensing a repository](https://docs.github.com/en/repositories/managing-your-repositorys-settings-and-features/customizing-your-repository/licensing-a-repository)
- [Directive (EU) 2019/790](https://eur-lex.europa.eu/eli/dir/2019/790/oj/eng)
- [RFC 9309: Robots Exclusion Protocol](https://www.rfc-editor.org/rfc/rfc9309.txt)
- [CC0 1.0](https://creativecommons.org/publicdomain/zero/1.0/), [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/), [CC BY-SA 4.0](https://creativecommons.org/licenses/by-sa/4.0/)

---

*Written with an AI assistant. Last checked against the sources on 2026-12-23. To fix something, open an issue or a pull request. Licensed [CC BY 4.0](LICENSE).*
