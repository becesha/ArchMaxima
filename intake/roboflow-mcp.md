# Roboflow MCP: reject for now: no official server found; needs an account and sends data out

Date: 2026-12-05. Link: https://github.com/roboflow. Found by: architect (CV plan, `data/cv-mentor/10-tool-candidates.md`). Status: closed.
Inputs read: the GitHub REST API and official docs, through `web-researcher` on 2026-12-05; short intake (stage B5): license and maintenance only, no new search. Nothing was installed or run.

## What it is

Datasets and models of Roboflow through an MCP server.

## Criteria

| Criterion | Finding | Source |
|---|---|---|
| Relevance to building architectures | dataset sourcing | `10-tool-candidates.md` |
| Overlap with what the hub has | none |  |
| Conflict with hub rules | needs an account and a token; data flows to a cloud service (threat T11, T14) | cv-core `docs/harness.md` |
| Maturity: age, pace, open issues | `github.com/roboflow/mcp-server` returned 404; existence not verified | [doc: checked 2026-12-05] |
| Risk: install-time code, network, disk writes, auto-update, prompt injection | unknown |  |

## Verdict

`reject`. No verified official source; Max does not use Roboflow now.

## What to take

Sign to revisit: Max starts using a Roboflow dataset; then a full intake with the data flow.

## Max

