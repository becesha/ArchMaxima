# Hydra: reject for now: one `config.yaml` per experiment is enough

Date: 2026-12-05. Link: https://github.com/facebookresearch/hydra. Found by: architect (CV plan, `data/cv-mentor/10-tool-candidates.md`). Status: closed.
Inputs read: the GitHub REST API and official docs, through `web-researcher` on 2026-12-05; short intake (stage B5): license and maintenance only, no new search. Nothing was installed or run.

## What it is

A configuration framework: composable YAML configs and command-line overrides, sweeps.

## Criteria

| Criterion | Finding | Source |
|---|---|---|
| Relevance to building architectures | experiment configs | ADR 0010 |
| Overlap with what the hub has | overlaps `templates/experiment/config.yaml` | cv-core |
| Conflict with hub rules | adds a layer between Max and his config, against start minimal (principle 1) | hub principle 1 |
| Maturity: age, pace, open issues | MIT; pushed 2026-12-01; release not checked | [doc: GitHub API, checked 2026-12-05] |
| Risk: install-time code, network, disk writes, auto-update, prompt injection | a normal pip package; writes output folders per run | docs not re-read |

## Verdict

`reject`. One change at a time against a parent config needs no composition engine.

## What to take

Sign to revisit: sweeps over more than three parameters become a daily need.

## Max

