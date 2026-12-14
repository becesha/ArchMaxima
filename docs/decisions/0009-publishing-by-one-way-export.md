# 0009. Publishing by one-way export

Date: 2026-12-13. Status: accepted; its engine and procedure moved to the publisher architecture ([ADR 0010](0010-publisher-architecture.md)), the principles stay. Decided by: Max, in the publishing plan (`data/publish/plan.md`, private) and the thread that carried it out.

## Context

Max wanted his work as an AI architect visible on GitHub: the hub and the harness of ArguMaxima. The personal repositories cannot be pushed as they are: every old commit carries his personal email, old diffs hold personal paths, and some files are private by nature (state, checkpoints, plans, `data/`). Project instructions say packaging belongs to a future publisher architecture once the hub has 5 to 10 cases; Max started this first case himself, so it is done by hand with a script, and its lessons are kept for that architecture.

## Decision

- **One way.** The personal repositories are upstream; the public ones are downstream copies that nobody edits by hand. A release is an export: `data/publish/export.py <name> <ref>` copies files from git objects at a ref (never the working tree), applies public-only overlay files (READMEs, CONTRIBUTING, licenses), commits with the GitHub noreply identity only, and tags when asked.
- **Whitelist.** The hub's public files are listed in `data/publish/manifest-ArchMaxima.txt`; a file not listed stays home. `argumaxima` exports every tracked file.
- **Checks before every commit.** `data/publish/scan.py`: the file list equals the export list, no personal paths, private words or foreign emails, no images, every relative link resolves, gitleaks finds nothing. A fresh reviewer read the first export as a stranger before the push.
- **Fresh history.** The public history started at the first release (argumaxima `v2.1.4`); old personal history is never pushed.
- **Names and languages.** Public names: `ArchMaxima` and `argumaxima-arch` (on the PC the harness stays `argumaxima`; the name `argumaxima` is kept for the future project). Public repos are English; the main README of each is also in Ukrainian and Russian.
- **Submodule.** The public hub's `.gitmodules` points to `https://github.com/becesha/argumaxima-arch.git`, and its gitlink to the public commit, written by the export. Private architectures (`cv-core`, `cv-cowork`) are not in the public library.
- **Push.** Max pushes from `<PUB>/repos/<name>/` over one SSH deploy key per repository with write access (`core.sshCommand` in each public copy); no account-wide token.
- **Licenses.** Apache-2.0 for code, CC BY 4.0 for texts (`LICENSE`, `LICENSE-docs`), in the personal repositories too.
- **Contributions.** Issues and pull requests are proposals; changes are made in the personal repository and arrive with the next export. An open community library is the most realistic future, postponed on purpose: a foreign architecture brings its own `.claude/` hooks.

## Consequences

- Publishing is repeatable: change, commit, tag in the personal repo, run the export, push.
- The export kit lives in private `data/publish/`, never next to what gets pushed.
- Overlay files are a second home for the public READMEs: they are rewritten by hand when the project changes, and the scan catches dead links and stale translations.

## Rejected

- Pushing the personal repositories, or rewriting their history with `git filter-repo`: old messages and deleted files carry personal data.
- One public repository with both: the library must stay usable one architecture at a time (ADR 0001).
- A GitHub token for the push (`gh auth login`): it reaches every repository of the account; deploy keys reach one.
- A separate publisher architecture now: one case is not enough to design it; lessons go to `data/publish/publisher-notes.md`.
