> Maintained in [chirag127/altcha-auto-bypass-userscript](https://github.com/chirag127/altcha-auto-bypass-userscript). [Install](https://raw.githubusercontent.com/chirag127/altcha-auto-bypass-userscript/main/altcha-auto-bypass.user.js) · [Catalog](https://chirag127.github.io/userscripts/)

# altcha-auto-bypass

[⭐ Star this repo ⭐](https://github.com/chirag127/userscripts)

Runs ALTCHA's local proof-of-work without you: clicks the widget checkbox in its shadow root and calls `widget.verify()`. Free, no solver API, no network.

## Install

[Click here to install in ScriptCat](https://raw.githubusercontent.com/chirag127/altcha-auto-bypass-userscript/main/altcha-auto-bypass.user.js)

Any userscript manager that supports `unsafeWindow`, `GM_getValue`, `GM_setValue` and `GM_log` should run it. The on/off menu needs ScriptCat (`CAT_registerMenuInput`).

## Run

The script matches every page (`*://*/*`) at `document-start`, top frame only. It does nothing on pages without `<altcha-widget>`.

## Configuration

One switch per site, on by default. Toggle "Auto-bypass on <host>" in the ScriptCat menu. The value is stored as `on:<host>` and the page reloads.

## Test

```sh
node --check altcha-auto-bypass.user.js
```

Exit 0 means the syntax is valid. Then install and try a page with the challenge. There are no automated tests.

## How it works

Finds `<altcha-widget>`, calls its `verify()` method, clicks the shadow-root checkbox, watches `input[name="altcha"]` and `input[name="altcha-payload"]`. 12 attempts, 2 s apart (first after 600 ms). A MutationObserver starts it when a widget appears later.

## Project layout

- `altcha-auto-bypass.user.js`: the whole product.
- `AGENTS.md`: agent rules.
- `okf/`: knowledge bundle.
- `LICENSE`: MIT.

## Limits

ALTCHA is client-side by design, so this is near-deterministic. If the server hands out an image challenge variant, the checkbox still needs a human.

## License

MIT. See [LICENSE](LICENSE).
