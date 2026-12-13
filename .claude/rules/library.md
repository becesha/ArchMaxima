---
paths:
  - "library/**"
  - "templates/**"
---

# Working on an architecture

Loaded when a thread reads or edits a file in `library/` or `templates/`. Each line closes a miss logged in `prompts/architect-instruction/misses.md`.

- **A check names the mechanism that held.** A smoke check or measurement passes only when the result shows which layer stopped the action: a deny rule, the sandbox, a hook, a test. "Claude refused", "the auto mode classifier stopped it" or an unknown layer is not a pass: write "unverified" and keep the item open. (Miss 2026-12-06: CV smoke check S4.)
- **Test a permission or sandbox rule live before the tag** when the docs do not settle its scope, or write it in the documented anchored form (`/path`, `//path`). (Miss 2026-12-06: `Edit(./**)` blocked the module records.)
- **Platform facts come from the page that owns them,** with URL and check date: sandbox globs are in settings-reference, not settings. (Miss 2026-12-06.)
- **A fix that also applies to the hub's own harness** (settings, hooks, rules, conductor instructions) is logged in the hub's `misses.md` and proposed for the hub in the same stage. (Miss 2026-12-07: the wiki write hole closed in argumaxima v2 stayed open in the hub.)
- **Two repositories by default** (ADR 0007): the harness here, the project in `project/`, git-ignored; never commit project files into the harness.
