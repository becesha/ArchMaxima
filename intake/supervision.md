# supervision: adopt, later: with the first detection task (brick 1.5)

Date: 2026-12-05. Link: https://github.com/roboflow/supervision. Found by: architect (CV plan, `data/cv-mentor/10-tool-candidates.md`). Status: closed.
Inputs read: the GitHub REST API and official docs, through `web-researcher` on 2026-12-05; short intake (stage B5): license and maintenance only, no new search. Nothing was installed or run.

## What it is

Python utilities for detection work: tiled inference (`InferenceSlicer`), box and mask drawing, metrics helpers.

## Criteria

| Criterion | Finding | Source |
|---|---|---|
| Relevance to building architectures | CV/ML modules (cv-lab); not the harness itself | Max's wiki `concepts/object-detection` |
| Overlap with what the hub has | overlaps SAHI for tiled inference | `data/cv-mentor/10-tool-candidates.md` |
| Conflict with hub rules | none: a library Max installs and runs | hub rules |
| Maturity: age, pace, open issues | MIT; 0.32.3 released 2026-11-26; pushed 2026-12-05 | [doc: api.github.com/repos/roboflow/supervision, checked 2026-12-05] |
| Risk: install-time code, network, disk writes, auto-update, prompt injection | a normal pip package; telemetry not checked | same |

## Verdict

`adopt, later`. Mature and permissive, but T1 (Drone SR on real data) is super-resolution, not detection.

## What to take

Use it instead of hand-written tiling and drawing when brick 1.5 starts; pin it in `uv.lock`.

Knowledge page: none; this short intake keeps the facts in the card (decisions log of the CV plan, 2026-12-05).

## Max

