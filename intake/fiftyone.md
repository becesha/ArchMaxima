# FiftyOne: adopt, later: for the first dataset audit, with tracking off

Date: 2026-12-05. Link: https://github.com/voxel51/fiftyone. Found by: architect (CV plan, `data/cv-mentor/10-tool-candidates.md`). Status: closed.
Inputs read: the GitHub REST API and official docs, through `web-researcher` on 2026-12-05; short intake (stage B5): license and maintenance only, no new search. Nothing was installed or run.

## What it is

A dataset browser and evaluation tool: find label errors, duplicates, failure cases by segment.

## Criteria

| Criterion | Finding | Source |
|---|---|---|
| Relevance to building architectures | dataset inspection and evaluation by segment (Datasheets, ADR 0011) | `10-tool-candidates.md` |
| Overlap with what the hub has | none in the hub | hub-lookup not needed: no knowledge page |
| Conflict with hub rules | usage tracking is on by default: must be turned off (`FIFTYONE_DO_NOT_TRACK=true`) | [doc: docs.voxel51.com/user_guide/config.html, checked 2026-12-05] |
| Maturity: age, pace, open issues | Apache-2.0; pushed 2026-12-04; latest release not checked | [doc: GitHub API, checked 2026-12-05] |
| Risk: install-time code, network, disk writes, auto-update, prompt injection | runs a local MongoDB under `~/.fiftyone`; sends usage events unless turned off | [doc: docs.voxel51.com/user_guide/config.html] |

## Verdict

`adopt, later`. Useful for the Composition and Uses sections of dataset cards, but heavy and chatty by default.

## What to take

Sign to adopt: the first labelled dataset whose errors must be found by eye. Set `FIFTYONE_DO_NOT_TRACK=true` in the devShell first.

Knowledge page: none; this short intake keeps the facts in the card (decisions log of the CV plan, 2026-12-05).

## Max

