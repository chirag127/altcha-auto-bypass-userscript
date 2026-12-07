---
type: Architecture
description: Flow of the single-file ALTCHA auto-bypass userscript.
tags: [userscript, altcha, architecture]
generated: {by: claude-code, at: 2026-12-07}
---

# Architecture

- One IIFE in `altcha-auto-bypass.user.js`. Runs at `document-start` on all URLs.
- Exits if `GM_getValue("on:<host>", true)` is false or the frame is not top.
- `begin()` runs once when an `altcha-widget` exists. Triggered on DOM ready and by a MutationObserver on `document.documentElement`.
- Loop: up to 12 ticks, 600 ms then 2000 ms apart, until solved.
- `tick()`: per widget, calls `widget.verify()` and dispatches pointerdown and click (composed) on the shadow-root checkbox or button.
- Solved means an `input[name="altcha"]` or `input[name="altcha-payload"]` has a value, or no widget remains.
- Menu: `CAT_registerMenuInput` boolean, only if ScriptCat provides it.
- Logs go to `console.debug` with prefix `[tsb]` and to `GM_log` with `[altcha]`.
