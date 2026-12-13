---
name: close-stage
description: Close a large stage or prepare a thread switch so nothing lives only in this chat - update STATE.md, write the next start prompt, log decisions and misses, offer a knowledge packet, propose the commit.
when_to_use: A large stage is done ("этап закрыт"), the conductor's brief asks to close the stage, or a switch to a new thread is coming.
---

# close-stage

A new chat inherits nothing, and a long chat gets compacted (principle 8). Before the stage closes:

1. **`STATE.md`:** rewrite it whole, under 40 lines: where we are (one paragraph), open, next, rejected. History goes to `docs/checkpoints/` or the commit message, not into `STATE.md`. Remove steps already done.
2. **Next start prompt:** if a next stage is known, write its start prompt into `prompts/<task>/`, here where its sources were read (block order: `conductor-briefs.md` in project files, or ask the conductor).
3. **Decisions:** each decision taken in this stage goes to its home (an ADR, the plan's decisions log, or the architecture's `docs/design.md`) with who decided and the date.
4. **Misses:** every error of this stage that a rule would have prevented gets one line in `prompts/architect-instruction/misses.md`. If the fix also applies to the hub's own harness, say so in the report.
5. **Knowledge packet:** after a large stage, offer one (`knowledge-packet`); write it only after Max's yes.
6. **Commit:** propose it with the list of files; `git commit` is an `ask` rule, Max answers.
7. **Report:** "Этап закрыт: <что сделано>. Предлагаю коммит. Переходим в новый тред или остаемся?"
