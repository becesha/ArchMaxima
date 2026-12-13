# jupytext: adopt, now: the notebook rule of cv-core ADR 0009

Date: 2026-12-05. Link: https://github.com/mwouts/jupytext. Found by: architect (CV plan, `data/cv-mentor/10-tool-candidates.md`). Status: closed.
Inputs read: the GitHub REST API and official docs, through `web-researcher` on 2026-12-05; short intake (stage B5): license and maintenance only, no new search. Nothing was installed or run.

## What it is

Pairs a notebook with a text file (`.py` percent format); inputs come from the most recently modified file, outputs stay in the `.ipynb`.

## Criteria

| Criterion | Finding | Source |
|---|---|---|
| Relevance to building architectures | removes the JupyterLab overwrite of Claude's writes | `09`, section 3 |
| Overlap with what the hub has | none |  |
| Conflict with hub rules | none; the hook `notebook-guard` relies on it | cv-core ADR 0009 |
| Maturity: age, pace, open issues | MIT; 1.19.7 on PyPI (a mirror shows 1.20.0, unverified); pushed 2026-11-29 | [doc: pypi.org/pypi/jupytext/json, checked 2026-12-05] |
| Risk: install-time code, network, disk writes, auto-update, prompt injection | a pip package and a JupyterLab extension; no network | jupytext docs |

## Verdict

`adopt, now`. Chosen by Max (Q7); the documented pairing rule fits the guard.

## What to take

In `library/cv-core/env/pyproject.toml` and `library/cv-core/env/jupytext.toml`; measurement M4 checks the round trip.

Knowledge page: none; this short intake keeps the facts in the card (decisions log of the CV plan, 2026-12-05).

## Max

