---
name: ru-mirror
description: Create or update the Russian mirror X.ru.md of an English file for people, keeping the same skeleton and glossary terms, then stamp the source hash and check all mirrors.
when_to_use: After writing or changing any English file meant for people (README, docs, knowledge pages, intake cards, architecture docs), here or in a library architecture.
argument-hint: "<path to the English .md file(s)>"
---

# ru-mirror

Files: $ARGUMENTS

Rules: `docs/conventions/bilingual.md`. Terms: `GLOSSARY.md`.

## Steps

1. Read `X.md` whole. If `X.ru.md` exists and only part of `X.md` changed (`git diff X.md`), update only the matching parts.
2. Same skeleton: headings, tables, code blocks in the same order and levels. Translate prose and table text only; code, paths, commands, identifiers, links and keys stay.
3. Glossary terms as listed; on first use add the English term in brackets: «навык (skill)».
4. Language switch under the title: `[English](X.md) · **Русский**`; links point to `.ru.md` where one exists.
5. Meaning over word order. No em dashes, no letter "yo".
6. Stamp line 1 of `X.ru.md` with the hash of the English file:
   ```bash
   h=$(sha256sum X.md | cut -c1-12)
   sed -i "1s/.*/<!-- translation-of: X.md sha256: $h -->/" X.ru.md
   ```
   (For a new mirror, write that line first.)
7. Check all mirrors: prints the stale and missing ones, nothing when all is well.
   ```bash
   for ru in $(git ls-files '*.ru.md'); do en="${ru%.ru.md}.md"; [ -f "$en" ] || { echo "no source: $ru"; continue; }; want=$(sha256sum "$en" | cut -c1-12); grep -q "sha256: $want" <(head -1 "$ru") || echo "stale: $ru"; done
   for en in $(git ls-files '*.md' | grep -v '\.ru\.md$'); do ru="${en%.md}.ru.md"; [ -f "$ru" ] || echo "no mirror: $en"; done
   grep -l -E $'\u2014|\u0451|\u0401' $(git ls-files '*.ru.md')
   ```
   The "no mirror" list also shows English-only files by design (`CLAUDE.md`, `STATE.md`, skills, prompts): see the table in `docs/conventions/bilingual.md`.
8. A term missing from the glossary that appears twice or more: propose a glossary row to Max.
