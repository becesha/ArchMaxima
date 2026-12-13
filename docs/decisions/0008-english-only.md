# 0008. English only, no Russian mirrors

Date: 2026-12-13. Status: accepted, replaces [ADR 0003](0003-language-and-mirror.md). Decided by: Max, in the publishing thread.

## Context

ADR 0003 kept a Russian mirror `X.ru.md` next to every English file for people. Max, 2026-12-13: he did not need the mirrors; when a file is unclear, he asks for a translation or a summary of that one file. Mirrors cost tokens and context in every session that touched them, and needed a stamp and a check to stay in step. The public copy of the hub is already English only (publishing plan, Q9).

## Decision

- Every file in git is English. No `.ru.md` mirrors; the existing ones are deleted and stay in git history.
- Russian stays where Max uses it: the conversation, the short summary before an agent file is written, and knowledge packets for his wiki.
- The README of a published repository gets Ukrainian and Russian translations, made at export (`data/publish/`).
- The `ru-mirror` skill is removed. `GLOSSARY.md` stays, for translations on request.
- Rules: [docs/conventions/languages.md](../conventions/languages.md).

## Consequences

- One file per document, fewer tokens, nothing to keep in step.
- Lost: a ready Russian copy of each document. Max asks for a translation when he needs one.

## Rejected

- Keep the mirrors in place, no longer updated: they drift and mislead.
- Move them to an archive folder: a folder of stale texts; git history already keeps them.
