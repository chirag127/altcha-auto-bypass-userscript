---
type: Reference
description: Design decisions evident in the code and AGENTS.md.
tags: [userscript, decisions]
generated: {by: claude-code, at: 2026-12-07}
---

# Decisions

- No solver API, paid service or key. ALTCHA's proof-of-work runs locally, so calling `verify()` is enough.
- Per-site switch, on by default, stored in GM storage. Toggling reloads the page.
- Top frame only; the widget is expected in the main document. [GUESS] embedded iframe widgets are not handled.
- Bounded retries (12) to avoid looping forever on image challenges.
- `@version` bumps on every behavior change; update URLs point at `main` of this repo.
