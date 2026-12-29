---
title: "How to attach a file to a form from a browser agent"
description: "A form's file input may exist only after a button is pressed, and an embedded form lives in its own frame: press the button, set the file on the input that appears, press the uploader's own upload control when it has one, and read the page again to confirm the attachment is there."
category: How-to
tags: [agents]
order: 25
checked: 2026-12-28
---

<!-- NAV:START -->
[Home](README.md) › [How-to](Category-How-to.md) · Tags: [agents](Tag-agents.md)
<!-- NAV:END -->

# How to attach a file to a form from a browser agent

**To attach a file to a form from a browser [agent](Glossary.md#agent), find the control that opens the uploader (often a button such as "Attach file"), press it, put the file on the `<input type="file">` that appears — or accept the file chooser it opens — press the uploader's own upload button if it shows one, and read the page again to confirm the attachment is listed.** A file input is not always in the page, and setting the file is not always the end of the upload.

## The file input may not exist until its button is pressed

A browser's file input is the control that lets the user choose files: MDN says `<input>` elements with `type="file"` "let the user choose one or more files from their device storage", and the file input "provides a button that opens up a file picker dialog that allows the user to choose a file" ([MDN, `<input type="file">`](https://developer.mozilla.org/en-US/docs/Web/HTML/Reference/Elements/input/file), checked 2026-12-28). Many forms wrap that button in their own styled control, and some mount the `<input type="file">` only when the control is pressed.

So the first step is a read of the page, looking for a file field **or** a button that opens an uploader: a word such as attach, upload, choose or browse next to file, files, attachment or image. On the 1337 Ventures Pitch Tuesday form, an Airtable embed, the read listed no file field at all — only an "Attach file" button; the input appeared after the button was pressed (observed 2026-12-28, [source](#sources)).

Browser automation libraries handle this in one of two ways:

- **By setting the input once it exists.** Playwright's `locator.setInputFiles()` takes a locator for the file input: "It expects first argument to point to an input element with the type \"file\"" ([Playwright, Upload files](https://playwright.dev/docs/input#upload-files), checked 2026-12-28). Press the button, wait for the input to be present, then set the file on it.
- **By catching the file chooser the press opens.** When "you don't have input element in hand (it is created dynamically)", Playwright says to handle the `page.on('filechooser')` event, and its example warns to "Start waiting for file chooser before clicking" ([Playwright, Upload files](https://playwright.dev/docs/input#upload-files), checked 2026-12-28). Selenium puts the same idea another way: "Because Selenium cannot interact with the file upload dialog, it provides a way to upload files without opening the dialog" — the path goes onto an `input` of type `file` with send keys ([Selenium, File Upload](https://www.selenium.dev/documentation/webdriver/elements/file_upload/), checked 2026-12-28).

Playwright, once the input is on the page:

```js
// The input does not exist yet: press the button that creates it, then set the file.
await page.getByRole('button', { name: /attach file/i }).click();
await page.locator('input[type="file"]').setInputFiles('/path/to/deck.pdf');
```

With the Chrome DevTools Protocol directly, the two pieces are `DOM.setFileInputFiles`, which "Sets files for the given file input element", and `Page.setInterceptFileChooserDialog`, which intercepts file chooser requests and emits `Page.fileChooserOpened` instead of showing the native dialog ([CDP, DOM](https://chromedevtools.github.io/devtools-protocol/tot/DOM/), [CDP, Page](https://chromedevtools.github.io/devtools-protocol/tot/Page/), [CDP, browser_protocol.json](https://github.com/ChromeDevTools/devtools-protocol/blob/master/json/browser_protocol.json), checked 2026-12-28).

## The uploader may hold the file until its own Upload button is pressed

Some uploaders accept the file into a list and wait for a separate upload press. Uppy, the widget library, documents `autoProceed` as "Upload as soon as files are added (boolean, default: false). By default Uppy will wait for an upload button to be pressed in the UI, or the `.upload()` method to be called before starting an upload", and its Dashboard's upload button is shown unless `hideUploadButton` is set ([Uppy, Uppy options](https://uppy.io/docs/uppy/), [Uppy, Dashboard](https://uppy.io/docs/dashboard/), checked 2026-12-28).

So after setting the file, **read the page again**. If a button whose words are "Upload … file" is on the page, press it. Then keep reading until the form shows the attachment — the file's name, or a control such as "View attachment". On the Pitch Tuesday form the page showed a "Pause upload" button while the bytes were still going to Airtable, and only after the upload finished did it show "View attachment" and "Delete attachment" controls naming the file (observed 2026-12-28).

Do not report the attachment as done because the input took the file: the input taking it is the start of the upload, not its end.

## Read the file name back off the page

The proof is on the page, not in the call's return value. Read the page and look for the file's name in an attachment control or a file field's value; that is what a person would see and what the form will submit. If the page already lists the file, it is attached — check before uploading again rather than attaching the same file twice.

## The form may live in an embedded frame

An embedded Airtable form is an iframe: "An embed is an iframe that the page hosting it renders" and "Embeds only work on pages that allow third-party iframes" ([Airtable, Embedding Airtable views and bases](https://support.airtable.com/articles/6973404921-embedding-airtable-views-and-bases), checked 2026-12-28). The page's own read covers the parent document only; a script in the parent cannot reach a cross-origin frame's DOM because "Script access to a frame's content is subject to the same-origin policy. Scripts cannot access most properties in other window objects if the script was loaded from a different origin" ([MDN, `<iframe>`](https://developer.mozilla.org/en-US/docs/Web/HTML/Reference/Elements/iframe), checked 2026-12-28).

There are two ways in:

- **Follow the frame's URL.** Read the page's list of frames and navigate to the embed's address. On the Pitch Tuesday page, reading `https://1337.ventures/pitch-tuesday/` listed the Airtable iframe's URL, and opening that URL showed the form itself, with its fields and its "Attach file" button.
- **Address the frame directly.** Playwright: "A page can have additional frames attached with the `iframe` HTML tag. These frames can be accessed for interactions inside the frame", through `page.frameLocator()` ([Playwright, Frames](https://playwright.dev/docs/frames), checked 2026-12-28). The upload steps are the same inside the locator:

```js
const form = page.frameLocator('iframe[src*="airtable.com/embed"]');
await form.getByRole('button', { name: /attach file/i }).click();
await form.locator('input[type="file"]').setInputFiles('/path/to/deck.pdf');
```

On the Chrome DevTools Protocol, the `Page.fileChooserOpened` event carries the frame's id along with the chooser ([CDP, browser_protocol.json](https://github.com/ChromeDevTools/devtools-protocol/blob/master/json/browser_protocol.json), checked 2026-12-28), so a chooser opened inside a child frame is not mistaken for one on the top page.

## Related pages

- [How to tell whether a browser agent can act on a screenshot](How-to-tell-whether-a-browser-agent-can-act-on-a-screenshot.md)
- [What an AI agent is](AI-agent.md)
- [Why a deployed app is blank inside an iframe](Why-a-deployed-app-is-blank-inside-an-iframe.md)

## See also

<!-- SEEALSO:START -->
Glossary terms used on this page: [Agent](Glossary.md#agent).
<!-- SEEALSO:END -->

## Sources

All checked on 2026-12-28.

- MDN, [`<input type="file">`](https://developer.mozilla.org/en-US/docs/Web/HTML/Reference/Elements/input/file) — file inputs let the user choose files from their device; the browser provides a button that opens a file picker dialog.
- MDN, [`<iframe>`](https://developer.mozilla.org/en-US/docs/Web/HTML/Reference/Elements/iframe) — script access to a frame's content is subject to the same-origin policy; scripts cannot access most properties of cross-origin windows.
- Playwright, [Upload files](https://playwright.dev/docs/input#upload-files) — `locator.setInputFiles()` expects an `input` of type `"file"`; inputs created dynamically are handled with the `filechooser` event; wait for the chooser before clicking.
- Playwright, [FileChooser](https://playwright.dev/docs/api/class-filechooser) — the `filechooser` event; `setFiles` sets the value of the associated file input.
- Playwright, [Frames](https://playwright.dev/docs/frames) — frames attached with the `iframe` tag are accessed with `page.frameLocator()`.
- Selenium, [File Upload](https://www.selenium.dev/documentation/webdriver/elements/file_upload/) — cannot interact with the file upload dialog; send keys with the path to an `input` of type `file`.
- Chrome DevTools Protocol, [DOM](https://chromedevtools.github.io/devtools-protocol/tot/DOM/) and [Page](https://chromedevtools.github.io/devtools-protocol/tot/Page/) — the generated protocol reference for `DOM.setFileInputFiles`, `Page.setInterceptFileChooserDialog` and `Page.fileChooserOpened`.
- Chrome DevTools Protocol, [browser_protocol.json](https://github.com/ChromeDevTools/devtools-protocol/blob/master/json/browser_protocol.json) — `DOM.setFileInputFiles` is described as "Sets files for the given file input element."; `Page.setInterceptFileChooserDialog` as "Intercept file chooser requests and transfer control to protocol clients"; `Page.fileChooserOpened` is "Emitted only when `page.interceptFileChooser` is enabled." and its parameters include `frameId`.
- Uppy, [Uppy options](https://uppy.io/docs/uppy/) — `autoProceed` defaults to `false`; by default Uppy waits for an upload button or `.upload()`.
- Uppy, [Dashboard](https://uppy.io/docs/dashboard/) — the upload button is shown unless `hideUploadButton` is set; `trigger` is a CSS selector for a button that opens the Dashboard.
- Airtable, [Embedding Airtable views and bases](https://support.airtable.com/articles/6973404921-embedding-airtable-views-and-bases) — an embed is an iframe that the page hosting it renders; embeds only work on pages that allow third-party iframes.
- Airtable, [Getting started with Airtable form views](https://support.airtable.com/articles/8588280258-getting-started-with-airtable-form-views) — forms support file attachments; visitors can upload attachments when filling in a form.
- 1337 Ventures, [Pitch Tuesday form](https://1337.ventures/pitch-tuesday/) with its embedded Airtable form ([embed URL](https://airtable.com/embed/shrT2N1a0UssDh2jC?backgroundColor=green)) — observed 2026-12-28: the parent page listed the form in a frame; the embed showed the fields and an "Attach file" button; while uploading the page showed "Pause upload"; afterwards it showed "View attachment" and "Delete attachment" controls naming the file.

---

First version written with AI assistance out of a session attaching a deck PDF to the 1337 Ventures Pitch Tuesday form through an agent-driven browser, and checked against the [sources](#sources) on 2026-12-28. Found a mistake? [Fix it or open an issue](CONTRIBUTING.md). Text licensed under [CC BY 4.0](LICENSE).
