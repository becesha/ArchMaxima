# 0001. The hub, and a library of submodules

Date: 2026-12-04. Status: accepted. Decided by: Max, in the project thread.

## Context

Max wants one hub that holds everything, and every architecture also as a standalone tool, so that nobody has to download the whole hub to use one architecture [Max]. He wants to keep a personal copy of an architecture, customize it, update it when the library releases a new version, and compare how the two changed over time [Max].

Earlier choices disagree. ArguMaxima chose a monorepo and rejected a repository per module as "too early" (its ADR 0001). The ComfyUI lab research R007 chose a repository per tool plus an umbrella repository. Both are Max's.

## Decision

- `ArchMaxima/` at `<HUB>/` is the hub repository [Max].
- Every architecture is its own git repository, linked into `library/<name>/` as a git submodule. The hub records an exact commit of each, so the hub is a catalog of versions.
- Versions are git tags in the architecture repository: `v1`, `v2`, and so on. `v1` is what the architect delivers; later versions only after Max decides.
- Max's personal copy lives outside the hub, cloned from the architecture repository, with the library as the `upstream` remote. Update with `git fetch upstream --tags` and `git merge vN`; compare with `git diff v1 v2` and `git diff upstream/main`.
- Local only for now [Max]. The submodule URL is a local path until a GitHub repository exists; then only the URL in `.gitmodules` changes. (Status 2026-12-14: superseded for published architectures by ADR 0009 and ADR 0010; the public copy points its submodules at GitHub.)
- Two-step updates (commit in the architecture, then move the pointer in the hub) are plain git commands, written in the `new-architecture` skill (the `tools/library.py` script was removed on 2026-12-04, interview round I).

## Consequences

- Each architecture can be handed over alone, with its own history.
- The hub shows at a glance which version of what is current.
- Cloning the hub needs `--recursive`. Local file submodules may need `git config protocol.file.allow always` on newer git.
- Every architecture has a section "How to take it and keep it updated" in its README.

## Rejected

- Monorepo with `git subtree split` for publishing: simpler day to day, but tools are less independent and each one's history is extracted, not native.
- Copies of architectures inside the hub: copies drift apart silently (principle "one fact, one home").
