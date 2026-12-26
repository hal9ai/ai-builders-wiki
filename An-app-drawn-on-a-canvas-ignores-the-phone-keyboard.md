---
title: "An app drawn on a canvas that ignores the phone keyboard"
description: "A canvas app (remote desktop, terminal, game) gets no typing on a phone because the on-screen keyboard only types into a focused editable field: put a real input on the page, focus it, and turn what it receives into the app's own key events."
category: Problems & solutions
tags: [basics]
order: 12
checked: 2026-12-26
---

<!-- NAV:START -->
[Home](README.md) › [Problems & solutions](Category-Problems-solutions.md) · Tags: [basics](Tag-basics.md)
<!-- NAV:END -->

# An app drawn on a canvas that ignores the phone keyboard

**An app that draws its own screen in a `<canvas>` — a remote desktop, a terminal, a game, a diagram editor — gets no typing on a phone, because the on-screen keyboard only types into a focused editable field and a canvas is not one.** On a laptop a hardware keyboard sends key events to whatever has focus, so the app works; on a phone there is nothing to open the keyboard onto. The fix is to put one small text input on the page, focus it when the person asks, and send what it receives to the app as the key events it already understands.

## What it looks like

- Touching the canvas, or typing on the phone, does nothing — the on-screen keyboard never appears.
- The same page works on a laptop: clicking the canvas and typing reaches the app.
- Tapping a real text field elsewhere on the page does open the keyboard, so the keyboard itself works.
- Pasting into the app through its own clipboard button works — that path did not need a keyboard.

## Why it happens

A phone's on-screen keyboard is a text input method, not a keyboard. The HTML standard describes `inputmode` as telling the browser which kind of virtual keyboard to show for "users entering content", and the default `text` value asks for "a virtual keyboard capable of text input in the user's locale" ([HTML: `inputmode`](https://html.spec.whatwg.org/multipage/interaction.html#input-modalities:-the-inputmode-attribute), checked 2026-12-26). Focusing an element can make a dynamic keyboard appear on some touch devices ([MDN: `autofocus`](https://developer.mozilla.org/en-US/docs/Web/HTML/Global_attributes/autofocus), checked 2026-12-26).

A canvas has no text to edit. A client can still make it focusable — noVNC sets `tabIndex = -1` on the canvas it creates — and then listen for `keydown` and `keyup` on it ([noVNC `core/input/rfb.js`](https://github.com/novnc/noVNC/blob/master/core/rfb.js), [noVNC `core/input/keyboard.js`](https://github.com/novnc/noVNC/blob/master/core/input/keyboard.js), checked 2026-12-26). Key events are routed to the focused area ([HTML: focusing](https://html.spec.whatwg.org/multipage/interaction.html#focusable-area), checked 2026-12-26), so a hardware keyboard works. On the phone there is no field for the keyboard to open onto and nothing for it to insert into, so it does not appear and the app hears nothing — a dead tap, with no error anywhere.

## 1. Confirm it is the keyboard, not the app

On the phone, with the page open in a browser you can inspect (or over remote debugging), check that the app still works when a real key event arrives. On a desktop, focus the canvas and type: if that works, the app's key handling is fine and only the phone's way of getting keys to it is missing. An app whose input works through its clipboard or paste button confirms the rest of the connection too.

## 2. Put an editable field on the page

One `<input type=text>` is enough. It should be present and focusable, not `display:none`: an element that is not rendered is not a focusable area ([HTML: focusable area](https://html.spec.whatwg.org/multipage/interaction.html#focusable-area), checked 2026-12-26), so a hidden one cannot take the focus that opens the keyboard.

Keep it out of the layout and out of sight, without removing it from rendering:

```css
#type {
  position: fixed;
  top: 0;
  left: 0;
  width: 1px;
  height: 1px;
  padding: 0;
  border: 0;
  outline: none;
  opacity: 0;
  background: transparent;
  color: transparent;
  caret-color: transparent;
  font-size: 16px;
}
```

Give people a control that names what it does — a **Keyboard** button, not a mystery icon — and focus the field inside that button's click handler, so the keyboard is asked for at the moment the person chose rather than while the page loads:

```js
button.addEventListener('click', () => {
  input.value = '';
  input.focus({ preventScroll: true });
});
```

`preventScroll` keeps the 1px field at the top of the page from scrolling the view away from the canvas ([MDN: `HTMLElement.focus()`](https://developer.mozilla.org/en-US/docs/Web/API/HTMLElement/focus), checked 2026-12-26).

Do not rely on `inputmode="none"` here: that value asks the browser for no virtual keyboard, which is the opposite of what this page needs ([HTML: `inputmode`](https://html.spec.whatwg.org/multipage/interaction.html#input-modalities:-the-inputmode-attribute), checked 2026-12-26). The default text keyboard is right for a remote browser or a terminal.

## 3. Turn what the field receives into the app's key events

The `input` event fires when the value of an input changes as a direct result of a user action such as typing, and for text controls it fires as the user edits the value rather than when the field is committed ([MDN: `input` event](https://developer.mozilla.org/en-US/docs/Web/API/Element/input_event), checked 2026-12-26). That is the event to listen for: send what is in the value, then clear the field so the next word starts from nothing. When someone types through an IME, the composition ends with `compositionend`, which carries the composed text ([MDN: `compositionend`](https://developer.mozilla.org/en-US/docs/Web/API/Element/compositionend_event), checked 2026-12-26) — either hook works, because the composition's result also lands in the value and fires `input`.

```js
input.addEventListener('input', () => {
  const typed = input.value;
  if (!typed) return;
  sendKeys(typed);
  input.value = '';
});
```

A newline the keyboard inserted is an Enter key press, not a character, so map it as a key. Send only what is actually in the value: an Enter the person did not type would submit whatever form is under focus on the remote side.

A hardware keyboard attached to the phone, or a desktop, also types into this field. Its editing and control keys (Backspace, Tab, the arrow keys, Enter, Escape) produce `keydown` but often no `input`, so listen for those too, send them as keys, and call `preventDefault()` so they do not edit the field's value.

## 4. Map characters to key codes, not to text

If the app already accepts key events, give it keys. For a VNC client that is `RFB.sendKey(keysym, code[, down])`, which sends a key event to the server ([noVNC API](https://github.com/novnc/noVNC/blob/master/docs/API.md), checked 2026-12-26). The keysym is not simply the character's code point: noVNC's own table maps Unicode to X11 keysyms because they differ above Latin-1 — an en dash is codepoint `0x2013` but keysym `0x0aaa` ([noVNC `core/input/keysymdef.js`](https://github.com/novnc/noVNC/blob/master/core/input/keysymdef.js), checked 2026-12-26). Use the client's table rather than a formula of your own, or accented and non-Latin text will arrive as the wrong characters.

For an app that accepts text, paste is the cheaper path: noVNC's `RFB.clipboardPasteFrom(text)` sends clipboard data to the server ([noVNC API](https://github.com/novnc/noVNC/blob/master/docs/API.md), checked 2026-12-26). Keys are still what a keyboard, a shortcut and a form submit need.

## 5. Check it on the device

- Tap **Keyboard**: the on-screen keyboard opens, and typing appears in the remote app.
- Type a word with an accent and a symbol or two from the phone's layout (é, €, –): the right characters arrive, not their code points.
- Press the keyboard's Enter: it acts as Enter, not as a character.
- Tap the canvas, then the button again: the keys do not go to a stale focus.
- With a hardware keyboard paired, or on a desktop: the same field types, and the field does not fill with the text you are also sending.

## Do not draw a keyboard in the canvas

A keyboard painted inside the canvas is the wrong layer: it cannot use the phone's layout, autocorrect, dictation or IME, and it has to re-implement every language. The browser's own keyboard is the one people already know; the page only has to give it a field to type into.

## Related pages

- [A page that scrolls sideways on a phone](A-page-that-scrolls-sideways-on-a-phone.md): the other phone-width problem a canvas app meets, when the page around it does not shrink to the screen
- [An app that looks fine but its buttons do nothing](App-looks-fine-but-buttons-do-nothing.md): when the page is there but its JavaScript never ran — check this before blaming the input handling
- [How to check a web app an AI built](Checking-an-AI-built-web-app.md): keep screenshots and console errors from a headless browser as evidence — and test the one path a headless browser cannot cover, the phone keyboard, by hand

## See also

<!-- SEEALSO:START -->
Glossary terms used on this page: [API](Glossary.md#api).
<!-- SEEALSO:END -->

## Sources

All checked on 2026-12-26.

- HTML Living Standard, [`inputmode`](https://html.spec.whatwg.org/multipage/interaction.html#input-modalities:-the-inputmode-attribute): a virtual keyboard for entering content, and `none` for no virtual keyboard
- HTML Living Standard, [focusable area](https://html.spec.whatwg.org/multipage/interaction.html#focusable-area): an element must be rendered to be focusable, and key events are routed to the focused area
- MDN, [`HTMLElement.focus()`](https://developer.mozilla.org/en-US/docs/Web/API/HTMLElement/focus): the focused element receives keyboard events; the `preventScroll` option
- MDN, [`autofocus`](https://developer.mozilla.org/en-US/docs/Web/HTML/Global_attributes/autofocus): focus can cause dynamic keyboards to display on some touch devices
- MDN, [`input` event](https://developer.mozilla.org/en-US/docs/Web/API/Element/input_event): fires when the value changes as a direct result of a user action, as the user edits
- MDN, [`compositionend`](https://developer.mozilla.org/en-US/docs/Web/API/Element/compositionend_event): fires when an IME completes or cancels a composition
- noVNC, [`core/input/keyboard.js`](https://github.com/novnc/noVNC/blob/master/core/input/keyboard.js): the keyboard handler attaches to the canvas
- noVNC, [`core/rfb.js`](https://github.com/novnc/noVNC/blob/master/core/rfb.js): creates the canvas and makes it focusable with `tabIndex`
- noVNC, [API](https://github.com/novnc/noVNC/blob/master/docs/API.md): `RFB.sendKey()` sends a key event; `RFB.clipboardPasteFrom()` sends clipboard text
- noVNC, [`core/input/keysymdef.js`](https://github.com/novnc/noVNC/blob/master/core/input/keysymdef.js): the Unicode to keysym table (`0x2013` is `0x0aaa`)

---

First version written with AI assistance, from a browser-based live view whose canvas took no input from a phone until the page focused a hidden field and sent what it received as key events; checked against the [sources](#sources) on 2026-12-26. Found a mistake? [Fix it or open an issue](CONTRIBUTING.md). Text licensed under [CC BY 4.0](LICENSE).
