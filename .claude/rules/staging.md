---
paths:
  - "data/_setup/**"
---

# Staging Claude Code controls (ADR 0005)

Loaded when a thread reads or edits a file in `data/_setup/`. `.claude/` is denied to every session; Max installs what is staged here.

1. Stage the full new file at the same relative path under `data/_setup/claude/` (a file for Max's user settings goes to `data/_setup/` with a note saying where it goes).
2. Give Max a short Russian summary: what changes, which risk it closes, what to check after install.
3. Show `diff -r .claude data/_setup/claude` (expect `.cc-writes` only in `.claude`).
4. Give the host commands to install, with the layer label "host", and the measurement that proves the change works (the mechanism that must hold, named).
5. After Max installs, rerun the diff; until it is clean the staged change is not in force.
