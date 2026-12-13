# nbstripout: adopt, now, scoped to long experiment notebooks

Date: 2026-12-05. Link: https://github.com/kynan/nbstripout. Found by: architect (CV plan, `data/cv-mentor/10-tool-candidates.md`). Status: closed.
Inputs read: the GitHub REST API and official docs, through `web-researcher` on 2026-12-05; short intake (stage B5): license and maintenance only, no new search. Nothing was installed or run.

## What it is

A git filter that strips outputs and some metadata from notebooks in git, keeping them on disk.

## Criteria

| Criterion | Finding | Source |
|---|---|---|
| Relevance to building architectures | keeps 68 MB notebooks out of git history | `02-audit-cowork-original.md`, W5 |
| Overlap with what the hub has | none |  |
| Conflict with hub rules | final notebooks must keep outputs for readers: scope it by path | cv-core skill `cv-notebooks` |
| Maturity: age, pace, open issues | MIT; 0.9.2 released 2026-11-17 | [doc: pypi.org/pypi/nbstripout/json, checked 2026-12-05] |
| Risk: install-time code, network, disk writes, auto-update, prompt injection | `nbstripout --install` writes git config; `--attributes .gitattributes` makes the rule committable | [doc: github.com/kynan/nbstripout] |

## Verdict

`adopt, now`. Small, maintained, solves a measured problem.

## What to take

`library/cv-core/env/gitattributes.example` scopes it to `experiments/**/*_experiments.ipynb`; numbers live in `results/`.

Knowledge page: none; this short intake keeps the facts in the card (decisions log of the CV plan, 2026-12-05).

## Max

