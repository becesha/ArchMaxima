# DVC: adopt, later: hash manifests first

Date: 2026-12-05. Link: https://github.com/iterative/dvc. Found by: architect (CV plan, `data/cv-mentor/10-tool-candidates.md`). Status: closed.
Inputs read: the GitHub REST API and official docs, through `web-researcher` on 2026-12-05; short intake (stage B5): license and maintenance only, no new search. Nothing was installed or run.

## What it is

Data version control: tracks large files by hash next to git, with remotes and pipelines.

## Criteria

| Criterion | Finding | Source |
|---|---|---|
| Relevance to building architectures | data versions and hashes (ADR 0010) | cv-core |
| Overlap with what the hub has | overlaps `MANIFEST.sha256` per dataset | `env/MANIFEST.howto` |
| Conflict with hub rules | analytics on by default: must be turned off | [doc: doc.dvc.org/user-guide/analytics, checked 2026-12-05] |
| Maturity: age, pace, open issues | Apache-2.0; pushed 2026-12-04; release not checked | [doc: GitHub API, checked 2026-12-05] |
| Risk: install-time code, network, disk writes, auto-update, prompt injection | sends analytics from a background process unless `dvc config core.analytics false` or `DVC_NO_ANALYTICS` | same |

## Verdict

`adopt, later`. A manifest of sha256 lines gives the dataset version for free; DVC pays off when versions are switched often.

## What to take

Sign to adopt: two dataset versions are switched back and forth, or data must be fetched on another machine. Turn analytics off first.

Knowledge page: none; this short intake keeps the facts in the card (decisions log of the CV plan, 2026-12-05).

## Max

