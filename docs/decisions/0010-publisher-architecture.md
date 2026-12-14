# 0010. Publishing moves to the publisher architecture

Date: 2026-12-14. Status: accepted. Decided by: Max, in the publisher plan (2026-12-13, private) and its stages.

## Context

ADR 0009 published the hub and `argumaxima` by hand, with a script and a manifest in the hub's private `data/publish/`. The project instructions said packaging belongs to a separate publisher architecture once there are enough cases. Max decided on 2026-12-13 to build it now: the hub and the conductor build everything for Max personally; a separate role takes finished projects, removes what is personal and prepares public copies.

## Decision

- **A library architecture.** `library/publisher` is the publisher's harness, a submodule like every architecture (ADR 0001). Its working copy is `<PUB>`, with the library as `upstream`; the private kit (targets, word list, overlays, release log) is a second git in `<PUB>/project/` (ADR 0007); the public copies are separate gits in `<PUB>/repos/`.
- **Prepare, never release.** A publisher session exports from a tag into `stage/`, scans and writes a handoff file; Max commits, pushes and makes repositories public by hand on the host (Max, 2026-12-13).
- **The principles of ADR 0009 hold:** one way, whitelist, fresh public history with the noreply identity, scan before every push, deploy key per repository, clone check.
- **The hub no longer publishes.** `data/publish/` was migrated into the kit and keeps a pointer; a hub release is a publisher target (`ArchMaxima`).
- **Code that runs on the host is read-only for the session** that prepares it, and is checked against the committed library version before it runs (`engine/preflight.py`); found by two fresh reviews (2026-12-14).

## Consequences

- Publishing any architecture is a request to the publisher: "подготовь к публикации <name> <tag>".
- Harness changes to the publisher happen here, in `library/publisher`, and reach `<PUB>` by `git merge upstream/main`.
- The hub's own threads never touch `<PUB>`; a publisher session never writes the hub (deny rules, sandbox).

## Rejected

- Keeping the export scripts in the hub's `data/`: private, untested, and mixed with the hub's own work.
- Letting the publisher commit or push public copies: irreversible steps stay Max's.
- History-preserving mirrors (Josh) and `git filter-repo` for releases: public history must start fresh.
