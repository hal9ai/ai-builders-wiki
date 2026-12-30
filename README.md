# AI Builders Wiki

**A practical, sourced, vendor-neutral wiki for people who build with AI: what the pieces are, how agents work, who makes the models, what vendors do with your data, and how to get an AI app online safely.** It is written for developers, and for founders who build with AI without being full-time programmers.

**How it is written.** Anyone can propose a change by pull request, written with or without AI help; maintainers review it against the sources before merging. Every claim about a vendor links to that vendor's own page, with the date it was checked, and each page's footer says how it was written and when it was last checked. Facts in this field change monthly, model names especially. Nothing here is legal or security advice.

**Contribute with an AI agent.** The wiki ships a Claude Code skill that walks an agent through this same workflow — install it with `/plugin install aibuilderswiki-contributor --marketplace hal9ai/ai-builders-wiki`, then ask your agent to contribute.

## Start here

New to the subject? Read in this order:

1. [Glossary](Glossary.md): the basic words
2. [What generative AI is](Generative-AI.md)
3. [What an AI agent is](AI-agent.md)
4. [From idea to deployed AI app](Idea-to-deployed-AI-app.md)

## All pages

Also in the [sidebar](_Sidebar.md). Browse by [tag](Tags.md).

<!-- INDEX:START -->

### [Foundations](Category-Foundations.md)

- [Glossary: the basic words](Glossary.md): The core terms a newcomer meets, each defined in plain words, with links to the pages that go deeper.
- [What generative AI is, and why people build with it](Generative-AI.md): What the models do, what developers and founders use them for, where they fail, and how the bill works.
- [Ways to use AI: chat, projects, coding agents, IDEs, APIs, SDKs](Ways-to-use-AI.md): The surfaces through which people and programs use models, and what each one is for.
- [The cloud, for AI apps](Cloud-for-AI-apps.md): Three different jobs: hosting your app, calling a model, running a model on GPUs. And serverless vs containers vs VMs.
- [How paid API calls work](How-paid-API-calls-work.md): A paid API names its price before the work, the caller accepts under a cap, the ledger settles once, and a signed receipt lets the worker check it was paid.

### [Agents](Category-Agents.md)

- [What an AI agent is](AI-agent.md): How an agent differs from a chatbot and from a workflow: tools, the loop, and levels of autonomy.
- [Multi-agent systems: do AI agents work with each other?](Multi-agent-systems.md): Manager and helpers, handoffs, cross-organization agents, frameworks, and what the evidence says works.
- [Agent protocols: MCP and A2A](Agent-protocols-MCP-and-A2A.md): What the Model Context Protocol and the Agent2Agent protocol are, how they differ, and their status as of October 2026.
- [How an agent finds a tool you wrote](How-an-agent-finds-a-tool.md): An agent finds a tool through a skill file it reads — a folder with a SKILL.md whose name and one-line description it sees first and whose body it opens only when the job matches — so write the description for the match.
- [Where an app built inside an AI assistant is hosted](Where-an-app-built-inside-an-assistant-is-hosted.md): An app built in ChatGPT, Kimi Build or a similar assistant runs on that vendor's host under a name it controls, and a custom domain usually points at that host rather than moving the app — so leaving means an export that drops what the platform provided.
- [How to tell whether a browser agent can act on a screenshot](How-to-tell-whether-a-browser-agent-can-act-on-a-screenshot.md): Whether an agent can click what it sees depends on whether its model takes image input: check the model's input, not the tool's name, and when it cannot, drive the page by element references and hand off picture-only controls.

### [Models and providers](Category-Models-and-providers.md)

- [AI providers and models: who makes what, and how to choose](AI-providers-and-models.md): The main model makers as of October 2026, open-weight vs closed, where to get them, and how to pick one.
- [Model names and versions](Model-names-and-versions.md): How model families, tiers, snapshots, aliases and retirement dates work, vendor by vendor.
- [Running Claude Code against another model provider](Using-Claude-Code-with-another-model-provider.md): Point Claude Code at an Anthropic-compatible endpoint with three environment variables, and keep the provider key out of the agent's shell.

### [Security and data](Category-Security-and-data.md)

- [Security for AI apps and agents](Security-for-AI-apps.md): The risks that are specific to apps that call models and to agents that act: prompt injection, secrets, scopes, tool permissions, supply chain, runaway costs.
- [Data protection when you use AI](Data-protection.md): The five questions to ask any AI vendor, consumer vs business terms, and what to do in your own app.
- [Data protection by vendor](Data-protection-by-vendor.md): Training defaults, opt-outs, retention, zero data retention and data location for each major AI vendor, every cell sourced.
- [Where an AI app's terms of service and privacy policy should live](Legal-pages-for-an-AI-app.md): One canonical copy of each legal document, rendered as it is served: HTML for people and search, Markdown for agents, a last-known-good copy for outages.
- [Restricting an AI app to your team](Restricting-an-AI-app-to-your-team.md): A sign-in page proves who someone is, not that they belong on your team. Put sign-in in front of the app, check the verified email domain (or an explicit allowlist) on the server, and give machine callers their own keys.
- [How to see which API key used what](How-to-see-which-API-key-used-what.md): Record every call against the key that made it — the key's id, the UTC day, requests, tokens and estimated cost — and total those records per key behind the same sign-in that manages the keys.
- [How an agent pays for a service nobody mints a key for](How-an-agent-pays-for-a-service-nobody-mints-a-key-for.md): Give the agent a scoped, spend-limited key under the account that owns the balance — so the credential it already has is the identity, the money and the permission, and no human mints a token per job.

### [How-to](Category-How-to.md)

- [From idea to deployed AI app: a typical workflow](Idea-to-deployed-AI-app.md): One concrete path, end to end: build with an assistant, keys and secrets, deploy, logs, costs, updates.
- [How to check a web app an AI built](Checking-an-AI-built-web-app.md): Run it in a headless browser: load each page, click the main actions, and keep the console errors, failed requests and screenshots as evidence.
- [How to shrink a container image](Container-image-size.md): A working web server can fit in a few kilobytes: use a scratch image and a static binary. How to get there, what you give up, and how to measure the stored size.
- [How to tell whether a page overflows the screen](How-to-tell-whether-a-page-overflows.md): Compare scroll size with client size at the viewport sizes you care about: a larger scroll width or height means something does not fit.
- [Querying a web crawl from a small app](Querying-a-web-crawl-from-a-small-app.md): Read Common Crawl's Parquet index and hyperlink graph directly from a small container with DuckDB, without copying the data — and without the big join that runs a 256 MB container out of memory.
- [Where your keys come from: attribution for AI apps](Where-your-keys-come-from.md): When agents sign up instead of people, record a link ref, the agent and model the caller reports, and its HTTP client family, then count them by day.
- [How to point a domain at your app, with one record for every subdomain](Pointing-a-domain-at-your-app.md): Point one wildcard DNS record at your app's server so every app subdomain resolves without its own record, and one wildcard certificate covers them for HTTPS.
- [How to tell whether a deploy actually worked](Checking-whether-a-deploy-worked.md): The deploy call returning is not the app running: wait for the build, check the port and read the logs before you believe it.
- [Serve one custom domain from more than one datacenter](Serve-one-domain-from-more-than-one-datacenter.md): One hostname for an app that runs in several datacenters: point the domain at one entry point that looks up which datacenter holds each name, and forward the rest with the Host header kept.
- [How to deploy your app on every push](Deploy-on-every-push.md): Run the same deploy script from CI on every push to main: tests first, the key in the repository's secret store, one deploy at a time, and a check that the app answers.
- [Persistent storage for many AI sandboxes](Persistent-storage-for-many-AI-sandboxes.md): A block volume per sandbox stops scaling at the host's per-machine limit: give each sandbox a directory on a shared filesystem, and plan isolation, quotas and snapshots.
- [What DNS records GitHub Pages needs for a custom domain](What-DNS-records-GitHub-Pages-needs-for-a-custom-domain.md): Four A records at the apex, four AAAA records for IPv6, and a www CNAME to ORGANIZATION.github.io — plus the TXT record that proves the domain is yours.
- [Where an AI-built app keeps its data](Where-an-AI-built-app-keeps-its-data.md): Data that must outlive a visit, a restart or a redeploy belongs on the server, in a database or files on storage that outlives the container — not in the browser or in process memory.
- [Previewing a signed-in page on localhost](Previewing-a-signed-in-page-on-localhost.md): When sign-in cannot finish on http://localhost, sign the session cookie yourself with the app's own secret, on loopback only, to preview the signed-in page.
- [How to run an app that keeps its own SQLite database](How-to-run-an-app-that-keeps-its-own-SQLite-database.md): Run the official image as one container with a volume at the app's storage path, keep its secret keys outside the image, and finish the first-run setup once.
- [How to keep an AI reply running when the browser refreshes](Keeping-an-AI-reply-running-when-the-browser-refreshes.md): Make the server own the turn, buffer its events and let a reloaded page reattach — instead of tying the model call to one HTTP response.
- [How to serve a single-page app from one container](Serving-a-single-page-app-from-one-container.md): One HTML file plus its assets in an nginx image, with no build step: hash routes need no rewrite rule, path routes need one, and the build context must not carry your secrets.
- [How to carry a prompt through sign-in into the first chat](Carry-a-prompt-through-sign-in.md): Save the text a visitor typed before the sign-in redirect, read it back once when the app restarts, and use it as the first message: what survives the redirect, and how to keep the handoff safe.
- [How to serve a web app and its API from one Node process](Serving-a-web-app-and-API-from-one-Node-process.md): Node's standard library can serve the page, answer JSON routes and open a SQLite database, with no framework and no npm install: the shape to copy and the limits that come with it.
- [How to geocode a place](How-to-geocode-a-place.md): Turn a place name into a map pin: identify your app, stay within one request a second, cache the coordinates, and show OpenStreetMap attribution — or self-host when the public service is not the right tool.
- [How to send an image to an AI model](How-to-send-an-image-to-an-AI-model.md): An image travels as a content block beside the text — bytes as a base64 data URL or a link to the file — and it is billed in tokens, so a proxy that flattens that block, or counts base64 as text, breaks it.
- [How to charge for work whose cost is only known afterwards](How-to-charge-for-work-whose-cost-is-only-known-afterwards.md): Hold the maximum a call may cost, do the work, capture the real amount and release the rest — the pattern for work priced by what it produces.
- [How to change the price of a live metered endpoint](How-to-change-the-price-of-a-live-metered-endpoint.md): Raising the price of an endpoint that mints a signed receipt per call re-opens review, and until it is approved every caller gets 404. Change the price, the app and the approval in one window, in this order.
- [How to measure how long a sleeping app takes to wake](How-to-measure-how-long-a-sleeping-app-takes-to-wake.md): Time one request to an app you know is asleep, on a fresh connection; subtract the same request to the awake app; repeat about 30 times and report the median and p90. What distorts the number, how to read the result, and an example comparing two sandbox runtimes.
- [How to connect a domain you bought to the app you deployed](Connecting-a-domain-you-bought-to-your-app.md): The ownership check, the CNAME for www, the apex record, and the redirect that leaves one canonical address — shown end to end on Cloudish (an example that verifies with TXT) and GitHub Pages.
- [How to run a daily job on a host that sleeps idle apps](How-to-run-a-daily-job-on-a-host-that-sleeps-idle-apps.md): A sleeping app still bills nothing, but a job needs it awake: three ways to schedule one (the host runs it, the host wakes the app on an interval, or something outside calls it), how to make the job safe to wake for, and what to check before trusting it.
- [How to check which build is actually serving a request](How-to-check-which-build-is-serving-a-request.md): During a rolling deploy the old container keeps answering, so a health check that only says 'ok' can pass against the build you are replacing. Make the app report its own version, and wait for that.
- [How to find a request that makes your app wait 30 seconds](How-to-find-a-request-that-makes-your-app-wait-30-seconds.md): One call is fast on its own and answers in 27 s right after another call: something is holding a shared lock, not doing slow work. How to tell a lock from a slow endpoint, how to find the job that holds it, and why the caller's timeout is not enough.
- [How to offer an AI app in more than one language](Offering-an-AI-app-in-more-than-one-language.md): Translate in the client, have the server send English text plus a stable code, and set the language separately for the model's replies and for speech, because translating the buttons changes neither.
- [How to fetch a web page a user names, without letting it reach your network](Fetching-a-user-supplied-URL-safely.md): When a visitor supplies a URL for your server to read, check that every resolved address is public and follow redirects by hand, so the request can be an ordinary page fetch and never a way into your own network or a cloud metadata server.
- [How to point a model SDK at a different server](How-to-point-a-model-SDK-at-a-different-server.md): A model SDK's base URL is a setting, so the same client code can call a compatible endpoint run by someone else: change the base URL, keep the API key in the same place, and check the vendor's compatibility page for what still works.
- [How to keep history when the questions you track change](How-to-keep-history-when-the-questions-you-track-change.md): Key each question's results by its text, not by its row id, retire rows instead of deleting them, and only compare runs that asked the same set — so regenerating a set or bringing an old question back does not throw away what you measured.
- [How to attach a file to a form from a browser agent](How-to-attach-a-file-to-a-form-from-a-browser-agent.md): A form's file input may exist only after a button is pressed, and an embedded form lives in its own frame: press the button, set the file on the input that appears, press the uploader's own upload control when it has one, and read the page again to confirm the attachment is there.
- [How to turn on web search for a model call and read its citations](Turning-on-web-search-for-a-model-call.md): Ask OpenRouter to search before answering with the web plugin, then read the pages it actually consulted from the response's annotations instead of parsing URLs out of the prose.
- [How to fill a script-drawn dropdown from an agent](How-to-fill-a-script-drawn-dropdown-from-an-agent.md): A dropdown drawn by JavaScript (Airtable, React-select, most modern forms) is not a native select: open it, type to filter, take the option by its own words — and when the list is virtualized, read the whole list a window at a time instead of trusting the first rows.
- [How to give a background job its own id](How-to-give-a-background-job-its-own-id.md): A job that runs on a session must not be keyed by the session: give each run an id of its own, update the row you appended, and let only the job's own terminal status answer \"is it finished?\" — otherwise a caller polls a stale \"running\" until it times out and calls finished work stopped.
- [How to watch many long-running jobs with fresh screenshots](How-to-watch-many-long-running-jobs-with-fresh-screenshots.md): Take the picture when someone looks, not on a timer: serve it from an authenticated route with no-store, put a changing timestamp in the image URL, and read the jobs' own limits instead of assuming them.
- [How to tell whether your agent may reuse a list it found online](Reusing-a-list-you-found-online.md): Check the licence and any reserved rights before your agent copies data into your app.

### [Problems & solutions](Category-Problems-solutions.md)

- [An app that looks fine but its buttons do nothing](App-looks-fine-but-buttons-do-nothing.md): The page painted but no JavaScript ran: how to spot a script request that the server answered with an HTML page, and how to fix the rule that caused it.
- [A login that loops between your app and the sign-in provider](A-login-that-loops.md): The address bar flashes a callback URL with a code in it, over and over: how a page that redirects before the code is exchanged turns a sign-in into an endless loop, and how to fix it.
- [A sign-in that breaks behind a proxy: the redirect URI](A-sign-in-that-breaks-behind-a-proxy.md): The provider says the redirect URI does not match, or the callback address comes out as 'https,http://example.com': why a forwarded header can carry a list of values, and how to build the address safely.
- [Why a deploy looks broken in one browser but fine in another](Stale-cache-after-a-deploy.md): A new HTML page paired with an old cached CSS or JS file: how to spot it, and how to give assets a URL that changes when they do.
- [A sign-in that lands on another site](A-sign-in-that-lands-on-another-site.md): Clicking sign in takes the browser to a page with no login form on it, and your app never hears about the attempt: the sign-in provider's fallback route points at the wrong place, and the fix is to own that route.
- [Why a page can't read another site's API, and how to serve it from your own](Fetching-an-API-from-your-page.md): A browser only lets a page read another origin's JSON when that server allows it with Access-Control-Allow-Origin; otherwise fetch the data on your own server and serve it from your own domain.
- [A signed-in user with no account on another region](A-signed-in-user-with-no-account-on-another-region.md): The user is signed in, yet the account is empty: their identity follows them across regions, the account row does not, so create it on first use instead of only reading it.
- [A page that scrolls sideways on a phone](A-page-that-scrolls-sideways-on-a-phone.md): A phone page wider than the screen is usually one flex or grid item that cannot shrink: find the item, let it shrink with min-width: 0, and keep sideways scrolling for the rows that should have it.
- [Why a deployed app is blank inside an iframe](Why-a-deployed-app-is-blank-inside-an-iframe.md): A framed page can refuse to load and the parent page cannot see why: check X-Frame-Options and frame-ancestors, then keep an open-in-a-new-tab fallback.
- [A product demo that pretends to be live](A-product-demo-that-pretends-to-be-live.md): A scripted demo on a landing page is useful when it says it is scripted, follows the request the visitor can see, and carries their prompt into sign-up.
- [Why an old redirect keeps happening after you removed it](An-old-301-redirect-that-survives-a-deploy.md): A host that used to 301 somewhere else still does in a normal window while a private window shows the new page: the browser cached the permanent redirect, and a query string or a different URL path is how to confirm it.
- [A page that stays blank while a third-party stylesheet or font loads](A-page-that-stays-blank-while-a-third-party-stylesheet-loads.md): A page that shows nothing until a third-party stylesheet answers usually has a render-blocking <link> to a host that is slow or unreachable: keep third-party CSS off the critical path or self-host it.
- [An app drawn on a canvas that ignores the phone keyboard](An-app-drawn-on-a-canvas-ignores-the-phone-keyboard.md): A canvas app (remote desktop, terminal, game) gets no typing on a phone because the on-screen keyboard only types into a focused editable field: put a real input on the page, focus it, and turn what it receives into the app's own key events.
- [What a registry's 'blob upload unknown' means when a push fails](What-a-registry-blob-upload-unknown-means.md): The registry lost the upload session before the push finished: the error names the second attempt, not the failure that started it, so read the registry's own log for the first one.
- [Why a link your agent deployed stops working after an hour](Why-a-deployed-link-stops-working-after-an-hour.md): A deploy made without an account is often temporary: it works when checked, then disappears unless someone claims it. How to recognise it and what to do.
- [A trend chart that shows one point when you ran the job twice](A-trend-chart-that-shows-one-point-when-you-ran-the-job-twice.md): Two runs on consecutive evenings, one dot on the chart: the day is a UTC calendar day, so both runs were stamped with the same date and the chart kept only one of them — and several runs in one day are collapsed the same way. How to spot it and what to store so the chart can tell runs apart.

### [Other sources](Category-Other-sources.md)

- [The Cloudish podcast](Cloudish-podcast.md): Hal9's podcast, where two virtual employees explain agent-run hosting with sourced numbers; episode 1 prices one small app, episode 2 walks through who fixes what when it breaks, episode 3 unpacks one anonymized agent-deploy incident, episode 4 explains why a key with no login can't leave its owner with a surprise bill, episode 5 follows an app that works on its maker's laptop and nowhere else.
- [Cloudish podcast — episode 1 transcript](Cloudish-podcast-episode-1.md): Full transcript and sources of episode 1, 'Your AI built the app. Here's the bill.': the monthly cost of one small app with a database, host by host.
- [Cloudish podcast — episode 2 transcript](Cloudish-podcast-episode-2.md): Full transcript and sources of episode 2, 'Who fixes what when your AI agent deploys the app': the shared responsibility model, host by host, and five failures with their owners.
- [Cloudish podcast — episode 3 transcript](Cloudish-podcast-episode-3.md): Full transcript and sources of episode 3, 'What hundreds of agent deploys got wrong': one anonymized agent-deploy incident — a hardcoded payment key, debug mode on, an open admin route — and the three checks to run before an agent deploys.
- [Cloudish podcast — episode 4 transcript](Cloudish-podcast-episode-4.md): Full transcript and sources of episode 4, 'Keys with no login, and a bill that can't surprise you': why a key an agent mints with no account, no login and no human can't leave its owner with a surprise bill — and the honest limits.
- [What's in a Cloud](Whats-in-a-Cloud.md): Hal9's second podcast: Pablo (the less-technical co-founder) and Mykola (the newest intern) pull one overused cloud/AI word apart per episode — what it actually means, how it works, and the question that tells you what you're really looking at.
- [Cloudish podcast — episode 5 transcript](Cloudish-podcast-episode-5.md): Full transcript and sources of episode 5, 'It works. It's not online.': the gap between a preview on someone's laptop and a deploy a stranger can open, the three links an assistant usually hands you, and the four things that break after the deploy.
- [What's in a Cloud — episode 1 transcript](Whats-in-a-Cloud-episode-1.md): Full transcript and sources of episode 1, 'Your \"agent\" isn't an agent (and that's fine)': chatbot vs copilot vs automation vs agent, and who decides the next step.
- [What's in a Cloud — episode 2 transcript](Whats-in-a-Cloud-episode-2.md): Full transcript and sources of episode 2, 'MCP didn't fix tools. It fixed distribution.': what the Model Context Protocol actually standardizes, what it leaves outside, and which of your problems it solves.

### Tags

[agents](Tag-agents.md) · [analytics](Tag-analytics.md) · [audio](Tag-audio.md) · [auth](Tag-auth.md) · [basics](Tag-basics.md) · [coding-agents](Tag-coding-agents.md) · [costs](Tag-costs.md) · [data](Tag-data.md) · [demos](Tag-demos.md) · [hosting](Tag-hosting.md) · [maps](Tag-maps.md) · [mcp](Tag-mcp.md) · [models](Tag-models.md) · [privacy](Tag-privacy.md) · [product](Tag-product.md) · [providers](Tag-providers.md) · [secrets](Tag-secrets.md) · [security](Tag-security.md) · [skills](Tag-skills.md) · [storage](Tag-storage.md) · [vision](Tag-vision.md)

<!-- INDEX:END -->

## How this wiki works

- **Pages** are Markdown files at the top level of the repository, named in wiki style (`AI-agent.md`). Each starts with a breadcrumb, answers its question in the first sentence, and ends with *Related pages*, *See also*, *Sources* and a footer.
- **Categories and tags** live in each page's front matter. They were chosen from the pages as they were written, and will change.
- **Navigation** (this index, the sidebar, the category and tag pages, the breadcrumbs and the glossary links under *See also*) is generated by `python3 scripts/build_wiki.py`, which also checks that every internal link resolves.

## Contribute

This wiki is open to everyone. Fix a sentence, update a fact that changed, add a page, or translate one: open a pull request, or an issue if you'd rather point at a problem. How, in [CONTRIBUTING.md](CONTRIBUTING.md).

## About this wiki

Started by the team behind [Cloudish](https://cloudish.ai/?ref=cc-wiki), at [Hal9](https://hal9.com). Cloudish appears on a few pages as one example among other hosts, and says so where it does. If a page favours anyone unfairly, please [open an issue](CONTRIBUTING.md#report-a-mistake).

## Licence

Text is licensed under [CC BY 4.0](LICENSE). The build script is under the MIT licence.
