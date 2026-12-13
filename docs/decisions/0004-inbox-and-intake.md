# 0004. Inbox for everything, intake for other people's work

Date: 2026-12-04. Status: accepted. Decided by: Max, in the project thread.

## Context

Max will keep finding material: documentation, papers, repositories, skills, pages. He wants one folder to drop it all into, say "added something", and have the architect look at it [Max]. Other people's projects must pass an evaluation of how useful they are for designing architectures before they become data for the architect [Max]. The ComfyUI lab already has a working evaluation (R004: five criteria, a verdict, "what to take as an idea"), and Max's wiki keeps tools with statuses "not checked, checked, in use, did not work".

## Decision

- `inbox/` is the one drop zone. Its contents are private and not in git; only its README is tracked.
- On "added", the architect triages new items (not yet in `inbox/.triage.log`), shows a routing table and waits for "ok": documentation and papers to `knowledge/`, other people's work to `intake/`, Max's own past work to library candidates, personal material to `data/<topic>/`.
- Nothing is deleted from `inbox/` by the architect; the log records what was handled.
- `intake/` holds one evaluation card per item, from `intake/_template.md`, with the five R004 criteria and a verdict: `adopt`, `idea`, `reject`, `not-relevant`.
- Nothing from intake is installed or run during evaluation. Only Max marks an item as tested or in use.

## Consequences

- Max never has to sort material himself before handing it over.
- Evaluations are public and reusable; the raw material stays private.

## Rejected

- Dropping material straight into `knowledge/`: unchecked material would look like checked knowledge.
- Moving processed items out of `inbox/` automatically: moving needs delete rights, and a log is enough.
