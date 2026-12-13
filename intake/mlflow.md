# MLflow (local): idea, later: plain files cover v1

Date: 2026-12-05. Link: https://github.com/mlflow/mlflow. Found by: architect (CV plan, `data/cv-mentor/10-tool-candidates.md`). Status: closed.
Inputs read: the GitHub REST API and official docs, through `web-researcher` on 2026-12-05; short intake (stage B5): license and maintenance only, no new search. Nothing was installed or run.

## What it is

Experiment tracking: parameters, metrics and artifacts per run; local `mlruns` folder without a server.

## Criteria

| Criterion | Finding | Source |
|---|---|---|
| Relevance to building architectures | experiment records | ADR 0011 of cv-core |
| Overlap with what the hub has | overlaps the experiment folder (`config.yaml`, `results/`, `REPORT.md`): a second home for numbers | hub principle 4 |
| Conflict with hub rules | none |  |
| Maturity: age, pace, open issues | Apache-2.0; pushed 2026-12-05; release not checked | [doc: GitHub API, checked 2026-12-05] |
| Risk: install-time code, network, disk writes, auto-update, prompt injection | local file store by default; telemetry not stated on the tracking page | [doc: mlflow.org/docs/latest/ml/tracking, checked 2026-12-05] |

## Verdict

`idea, later`. The record format already holds config, numbers and environment per experiment; a tracker would duplicate it.

## What to take

Sign to adopt: comparing runs from `results/` files gets slow (more than about 30 runs per question). Then MLflow reads the same `config.yaml` and writes to `mlruns/`, and `REPORT.md` still owns the conclusion.

## Max

