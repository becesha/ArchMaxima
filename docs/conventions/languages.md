# Languages

Decision: [ADR 0008](../decisions/0008-english-only.md), which replaced ADR 0003.

| What | Language |
|---|---|
| Every file in git: READMEs, docs, decisions, knowledge, intake cards, `CLAUDE.md`, skills, settings, code, comments, commit messages, file names | English |
| Talking with Max; the short summary before an agent file is written | Russian |
| Knowledge packets in `outbox/` | Russian, the wiki's language |
| The README of a published copy | English, plus Ukrainian and Russian translations made at export |
| Files in `inbox/` and `data/` | as Max wrote them, never translated |

A Russian version of any other file is made on request, as a translation or a summary in the chat, not as a file kept in git. Terms for a translation: `GLOSSARY.md`; on first use the English term follows in brackets: «навык (skill)».

## Style

- Short sentences, one idea per sentence.
- No em dashes in any language. In Russian, no letter "yo" (Max's keyboard has no such key, and both marks read as machine text).
