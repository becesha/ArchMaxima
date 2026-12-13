# Two languages: English and a Russian mirror

Decision: [ADR 0003](../decisions/0003-language-and-mirror.md).

## Which files

| File | Language |
|---|---|
| `X.md` for people: README, docs, knowledge, intake cards | English, the source of truth |
| `X.ru.md` next to it | Russian, full mirror |
| `CLAUDE.md`, skills, settings, hooks, code, comments, commit messages, file names, JSON and YAML keys | English only |
| `GLOSSARY.md` | both languages in one table |
| `STATE.md`, `knowledge/INDEX.md` | English only: operational state and machine maps |
| knowledge packets in `outbox/` | Russian only, the wiki's language |
| files in `inbox/` and `data/` | as Max wrote them, never translated |

## How a mirror is kept

1. **Write English first.** Short sentences, one idea per sentence. A sentence that is hard to translate is usually unclear in English too.
2. **Same skeleton.** The Russian file has the same headings in the same order and at the same levels, the same tables, the same code blocks. Only prose and table text are translated.
3. **Code stays.** Code blocks, paths, commands, identifiers and links stay as they are. Comments inside code blocks for people may be translated.
4. **Terms from the glossary.** Every term with an entry in `GLOSSARY.md` is translated as listed there. On first use in a Russian file the English term follows in brackets: «навык (skill)».
5. **The source stamp.** Line 1 of every `.ru.md` file is `<!-- translation-of: X.md sha256: <first 12 hex> -->`. The hash is of the English file at the moment of translation. The hash is `sha256sum X.md | cut -c1-12`. The `ru-mirror` skill writes the stamp and lists stale and missing mirrors with plain shell commands.
6. **Language switch.** Under the title: `**English** · [Русский](X.ru.md)` and `[English](X.md) · **Русский**`.

## Style

- No em dashes in either language. In Russian, no letter "yo" (Max's keyboard has no such key, and both marks read as machine text). The `ru-mirror` check lists files that contain them.
- Meaning over word order. A mirror keeps every idea, example and caveat; it does not have to keep the English sentence shape.
- Claude's interpretation, Max's words and sources are marked the same way in both languages.
