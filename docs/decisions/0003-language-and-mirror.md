# 0003. Language: English first, Russian mirror

Date: 2026-12-04. Status: replaced by [ADR 0008](0008-english-only.md) on 2026-12-13. Decided by: Max, in the project brief.

## Context

Max wants an English version for a worldwide audience and a Russian version for comfortable reading and checking, with the translation planned in advance so that ideas survive it [Max]. Earlier environments wrote architecture files in English and records in Russian (Architecture Tone v1, rule 2.11; ArguMaxima ADR 0003). R007 already chose English as the main language with `README.ru.md` and `<slug>.ru.md` mirrors.

## Decision

- English is the source of truth for every file meant for people; each has a Russian mirror `X.ru.md` next to it.
- Files for the agent (`CLAUDE.md`, skills, settings, hooks, code) are English only. Before changing them, the architect gives Max a short Russian summary and waits for "ok" (Tone v1, rule 2.11).
- Mirrors keep the same skeleton, use `GLOSSARY.md` for terms, and carry a hash of their English source on line 1. Stale and missing mirrors are found with the shell commands in the `ru-mirror` skill (the `tools/check_translations.py` script was removed on 2026-12-04, interview round I).
- Knowledge packets for the wiki are Russian only.
- Full rules were in `docs/conventions/bilingual.md`, removed with ADR 0008.

## Consequences

- Two files per document for people. The hash stamp makes a stale mirror visible instead of silently wrong.
- Writing English in short, plain sentences is now a requirement, not a style preference.

## Rejected

- Russian only, with an English translation later: translating a finished repository is the step that never happens.
- One file with both languages: unreadable for both audiences.
