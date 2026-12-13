# BlenderProc: not-relevant now; revisit at stage H for synthetic data

Date: 2026-12-05. Link: https://github.com/DLR-RM/BlenderProc. Found by: architect (CV plan, `data/cv-mentor/10-tool-candidates.md`). Status: closed.
Inputs read: the GitHub REST API and official docs, through `web-researcher` on 2026-12-05; short intake (stage B5): license and maintenance only, no new search. Nothing was installed or run.

## What it is

A Blender-based pipeline for procedural synthetic images with labels.

## Criteria

| Criterion | Finding | Source |
|---|---|---|
| Relevance to building architectures | synthetic data, the ArguMaxima pipeline (stage H), not cv-lab v1 | plan, stage H |
| Overlap with what the hub has | Max's synthetic road is Houdini and Unreal | `09-coursework-and-evidence-structure.md`, section 4 |
| Conflict with hub rules | GPL-3.0: code that ships with it inherits the license | [doc: GitHub API, checked 2026-12-05] |
| Maturity: age, pace, open issues | last push 2026-01-20, about ten months ago | same |
| Risk: install-time code, network, disk writes, auto-update, prompt injection | installs Blender and its own Python environment | README, not re-read |

## Verdict

`not-relevant`. Not used by any v1 architecture; slow maintenance and GPL.

## What to take

Its idea of rendering labels together with images is worth keeping for the generator contract of stage H.

## Max

