---
title: "How to fill a script-drawn dropdown from an agent"
description: "A dropdown drawn by JavaScript (Airtable, React-select, most modern forms) is not a native select: open it, type to filter, take the option by its own words — and when the list is virtualized, read the whole list a window at a time instead of trusting the first rows."
category: How-to
tags: [agents]
order: 27
checked: 2026-12-28
---

<!-- NAV:START -->
[Home](README.md) › [How-to](Category-How-to.md) · Tags: [agents](Tag-agents.md)
<!-- NAV:END -->

# How to fill a script-drawn dropdown from an agent

**A dropdown drawn by JavaScript is answered by opening its own popover, typing into its search box and taking the option in the menu's own words — never by setting the text input's value — and when the menu only draws the rows in view, the agent has to step through the list before it can say which options exist.** This page covers the shape of those menus, the four steps that fill one, and the two places a browser agent gets them wrong.

## The control looks like a text field and behaves like a menu

A form built on [Airtable](https://www.airtable.com/), [React-select](https://react-select.com/), or most modern component libraries does not use `<select>`. It draws a text input, a button that says something like "Add to Country field", and a popover of options that the button opens. The text input is not the answer: typing into it filters the popover, and the choice is made by pressing an option or pressing Enter on the highlighted one.

That shape is the [combobox pattern](https://www.w3.org/WAI/ARIA/apg/patterns/combobox/) in the WAI-ARIA Authoring Practices: "It is displayed when the Down Arrow key is pressed or the Open button is activated", and "Enter: Accepts the focused option in the listbox by closing the popup, placing the accepted value in the combobox" ([W3C, Combobox pattern](https://www.w3.org/WAI/ARIA/apg/patterns/combobox/), checked 2026-12-28). The popup itself is a `listbox` of `option`s, and "the option, gridcell, row, or treeitem containing that value has aria-selected set to true" once it is chosen ([same page](https://www.w3.org/WAI/ARIA/apg/patterns/combobox/), checked 2026-12-28). MDN's `listbox` page adds that "One or more nested options are required" and that for a single-select list only the selected option "needs the `aria-selected` attribute, and it must be set to `true`" ([MDN, listbox role](https://developer.mozilla.org/en-US/docs/Web/Accessibility/ARIA/Reference/Roles/listbox_role), checked 2026-12-28).

So a field reader that classifies by HTML tag sees a text box and a button and misses the menu entirely. The reader has to look at the control's `role`, and report it as something that takes a choice, not a typed word.

## The four steps that fill one

1. **Read the field again after opening it.** The popover is drawn only after the field's button is pressed, so a page read taken before that press lists no options at all. Open the menu, then read it.
2. **Wait for the rows.** The popover's box appears on the press, but its rows arrive a moment later, drawn asynchronously. A read taken too early sees an open menu with zero options; a loop that re-reads for a second or two sees the rows.
3. **Type the answer into the menu's own search box, then take the option.** Narrowing the list is what makes Enter land on the right row. Press Enter when the wanted row is the highlighted first one; click the row otherwise.
4. **Read the field back.** Only the committed chip counts as evidence the choice was made: a widget clears its search input once the choice is taken, so the input's value never is.

An agent is normally given a verb that does these steps as one call (in a browser automation stack, the `choose` action). The important part is that the verb re-reads the field after the press instead of assuming the press worked.

## Wrong turn one: answering a near match as a refusal

A menu's options rarely spell the answer the way the caller does. A profile says "United States"; the menu offers "United States of America". A near match is still the choice — the menu's own wording is how a form is answered — but a verifier that compares the committed chip against the *asked words* alone reads that as a failure.

The fix is to record what the press was going to commit (the exact row, or the single row a narrowing search left) and accept the chip when it equals *that*, reporting what the field actually took. Otherwise the agent retries a control that is already filled, and the form ends up short one field for no reason.

## Wrong turn two: a virtualized list that only draws what is in view

Long menus — a country list, an industry taxonomy — are often *virtualized*: the component renders only the rows in the viewport and re-draws them as the list scrolls. TanStack Virtual describes itself as "a headless UI utility for virtualizing long lists of elements", and its example says "Only the visible items in the virtualizer, manually positioned to be in view" ([TanStack, Virtual introduction](https://tanstack.com/virtual/latest/docs/introduction), checked 2026-12-28).

For an agent, a virtualized menu is a list that looks short. Its first read returns eight rows — the first eight letters of the alphabet — and a model asked to map an answer onto that list has no option to map onto, so it asks a question instead of choosing.

The menu is readable if the agent steps it: press Down Arrow to move the highlight, which scrolls the window and draws the next rows, and collect rows until a window adds nothing new. In one form, a 41-option industry menu drew 8 rows at a time and the whole list came back after a handful of down presses with a read after each. Screen readers face the same problem and the ARIA authors note it: "If one or more entries are not DOM children of listbox, additional `aria-*` properties will need to be set" ([MDN, listbox role](https://developer.mozilla.org/en-US/docs/Web/Accessibility/ARIA/Reference/Roles/listbox_role), checked 2026-12-28) — a list that keeps its rows out of the DOM is a list whose contents have to be walked, not just read.

Only after the whole list is in hand should the model's mapping be trusted, and even then the mapping has to land on a row the menu actually lists, character for character. A model answer that is not one of the menu's own options is a question for a person, not a word to type.

## Which answers these menus can and can't take

- **Synonyms and taxonomy.** "AI infrastructure" is not a menu row in a generic industry list, but the row it belongs to ("Information and Communications Technology") often is. One bounded model call, given the full option list and told it may only return one of those rows, is the right amount of help.
- **Counts and bands.** A profile says 7; the menu offers "4-10 team members". A bare number is placed in the one band whose range holds it, and only when exactly one does.
- **Ambiguous answers.** "1M" sits in both "$250K – $1M" and "$1M – $5M". Two candidate rows is a question for a person, never the first row the menu happens to list.

## Related pages

- [How to tell whether a browser agent can act on a screenshot](How-to-tell-whether-a-browser-agent-can-act-on-a-screenshot.md)
- [Checking an AI-built web app](Checking-an-AI-built-web-app.md)
- [How an agent finds a tool](How-an-agent-finds-a-tool.md)

## See also
<!-- SEEALSO:START -->
Glossary terms used on this page: [Agent](Glossary.md#agent), [Model](Glossary.md#model).
<!-- SEEALSO:END -->

## Sources

All checked on 2026-12-28.

- W3C, [Combobox pattern (WAI-ARIA Authoring Practices)](https://www.w3.org/WAI/ARIA/apg/patterns/combobox/) — the popup opens on Down Arrow or the Open button; Enter accepts the focused option; the chosen option gets `aria-selected="true"`.
- MDN, [listbox role](https://developer.mozilla.org/en-US/docs/Web/Accessibility/ARIA/Reference/Roles/listbox_role) — one or more nested options are required; only the selected option needs `aria-selected="true"` in a single-select list; entries kept out of the DOM need adding `aria-*` properties.
- TanStack, [Virtual introduction](https://tanstack.com/virtual/latest/docs/introduction) — "a headless UI utility for virtualizing long lists of elements"; "Only the visible items in the virtualizer".

---

First version written with AI assistance out of a session building a browser agent's auto-apply ladder against a real form, and checked against the [sources](#sources) on 2026-12-28. Found a mistake? [Fix it or open an issue](CONTRIBUTING.md). Text licensed under [CC BY 4.0](LICENSE).
