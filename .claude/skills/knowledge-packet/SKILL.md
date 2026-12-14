---
name: knowledge-packet
description: Prepare a raw knowledge packet in outbox/ for Max's wiki, after a large stage or an intake review, in the wiki's session-record format (Russian), and hand over the paths. The hub never writes into the wiki.
when_to_use: Max said yes to a packet at the end of a stage; an intake review is finished; your brief says "подготовь знания для вики".
argument-hint: "<topic>"
---

# knowledge-packet

Topic: $ARGUMENTS

Process: `docs/process.md`, flow 4. ADR 0002. The wiki's rules for this source type are in `<WIKI>/CLAUDE.md`, section on `raw/library/`; grep it first, because the wiki's format wins over this skill.

## Output

`outbox/YYYY-MM-DD-<topic>/YYYY-MM-DD-<topic>.md` (latin, kebab-case). Russian, no em dashes, no letter "yo".

## Record structure

```markdown
# <claim-style title: what was built, learned or evaluated>

Дата: YYYY-MM-DD. Статус: закрыто | открыто. Хаб: <HUB>.

## Ситуация
What the stage or the review was about and why, with links to replies [R1].

## Ход работы
Forks: what was chosen and why, what was rejected and why; dead ends with their symptom.

## Итог
What exists now, with absolute paths; for an intake review, the verdict and its reason. What stays open.

## Коммиты этапа
`git log --oneline <first>^..<last>` for the hub and any architecture touched.

## Реплики
[R1] Max's words, verbatim, one per line.
```

## Rules

- Max's words verbatim, never paraphrased. Self-contained: absolute paths, a source on every claim, interpretation marked `*(толкование)*`, claims resting on your own account marked *(по рассказу агента)*.
- Nothing private from `data/` unless Max asks.
- Never write into the wiki or run its ingest; settings and the sandbox block it anyway.

## Handover

End with one line Max can forward: `Знания готовы: <absolute path(s)>`
